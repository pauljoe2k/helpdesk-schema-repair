# Helpdesk Schema Repair — LU 2.4 Assignment

Fixed PostgreSQL schema for the Helpdesk customer support platform. The original migration had wrong column types, missing constraints, wrong ON DELETE behaviours, and a rejected table shape. This repository corrects all of those issues so the schema faithfully implements the ER diagram and is safe to run in production.

---

## Setup

Requires PostgreSQL running locally or via Docker.

```bash
npm install
npm run db:reset   # drops and recreates the helpdesk_test database
npm test           # runs all 36 pgTAP schema tests
```

---

## ERD-to-Schema Decisions

### Decision 1: UUID Primary Keys and Timestamp with Time Zone

**ERD said:**
All entities define primary keys as `uuid id PK`. All timestamps are specified as `timestamp created_at`, `timestamp resolved_at "nullable"`, `timestamp deactivated_at "nullable"`, and `timestamp added_at`. String fields are specified conceptually as `string` and `text`.

**Schema decided:**
- Configured `id UUID PRIMARY KEY DEFAULT gen_random_uuid()` across all 6 tables (`organizations`, `agents`, `tickets`, `comments`, `tags`, `ticket_tags`), with `CREATE EXTENSION IF NOT EXISTS "pgcrypto";` enabled.
- Replaced non-timezone `TIMESTAMP` with `TIMESTAMPTZ` (`timestamp with time zone`) for all timestamp columns.
- Replaced fixed-width `VARCHAR` types with `TEXT` (along with explicit `CHECK` constraints for enumerated values).

**Reason:**
Using `SERIAL`/`BIGSERIAL` auto-incrementing integers violates the ERD specification and prevents distributed ID generation without centralized database roundtrips. `UUID` prevents sequence contention and enables deterministic cross-system data exchange. For timestamps, plain `TIMESTAMP` lacks timezone offset awareness and leads to data inconsistencies across different daylight savings and regional server deployments. `TIMESTAMPTZ` standardizes storage to UTC on write and converts accurately on read.

---

### Decision 2: Explicit Foreign Key ON DELETE Rules

**ERD said:**
The ER diagram defines ownership and relational cardinality between entities (`Organization ||--o{ Agent`, `Organization ||--o{ Ticket`, `Agent ||--o{ Ticket : "created_by"`, `Agent o|--o{ Ticket : "assigned to"`, `Agent ||--o{ Comment : "authored"`, `Ticket ||--o{ Comment : "has comments"`, `Ticket ||--o{ TicketTag : "tagged with"`, `Tag ||--o{ TicketTag : "applied to"`, `Agent ||--o{ TicketTag : "added_by"`), but does not express specific referential action rules on delete.

**Schema decided:**
Defined explicit, domain-accurate `ON DELETE` behaviours for every foreign key:
- `org_id` on `agents` and `tickets`: `ON DELETE RESTRICT` (an organization cannot be deleted while agents or tickets are attached to it).
- `created_by` on `tickets`, `author_id` on `comments`, and `added_by` on `ticket_tags`: `ON DELETE RESTRICT` (strict audit records must never be deleted if an agent record is removed).
- `assignee_id` on `tickets`: `ON DELETE SET NULL` (a ticket remains open and becomes unassigned if the assigned agent is removed).
- `ticket_id` on `comments` and `ticket_tags`: `ON DELETE CASCADE` (comments and tag associations have no independent existence without their parent ticket).
- `tag_id` on `ticket_tags`: `ON DELETE CASCADE` (removing a tag removes its application from tickets).
- `org_id` on `tags`: `ON DELETE CASCADE` (tags are organization-owned taxonomy metadata).

**Reason:**
Defaulting to PostgreSQL's implicit `NO ACTION` leads to deferred constraint checks and confusing operational failures. Explicitly specifying `RESTRICT`, `SET NULL`, and `CASCADE` enforces domain data retention rules, guarantees tamper-proof audit trails for ticket authors and commenters, and prevents orphaned child records.

---

### Decision 3: Default Values for Operational Invariants

**ERD said:**
Entities feature status notes (`status "open|pending|resolved|closed"`), visibility flags (`boolean internal "visible to agents only"`), and creation timestamps (`created_at`, `added_at`).

**Schema decided:**
- Added `DEFAULT NOW()` to all creation timestamps (`created_at` on `organizations`, `agents`, `tickets`, `comments`, and `added_at` on `ticket_tags`).
- Added `DEFAULT 'open'` alongside `NOT NULL CHECK (status IN ('open', 'pending', 'resolved', 'closed'))` for `tickets.status`.
- Added `DEFAULT FALSE` alongside `NOT NULL` for `comments.internal`.
- Kept optional/terminal timestamps (`resolved_at`, `deactivated_at`) nullable with no defaults.

**Reason:**
Default values ensure schema-level consistency and protect against client omission bugs. A new ticket is logically `'open'` upon creation unless explicitly specified otherwise, comments are public by default unless flagged as internal notes, and timestamps must accurately capture server transaction time (`NOW()`) without relying on potentially out-of-sync client system clocks.

---

## Rejected Table Shape

### Shape: `tags TEXT[]` Array Column on `tickets`

**What it was:**
The initial broken migration attempted to represent tag associations by appending a denormalized text array directly onto the tickets table: `ALTER TABLE tickets ADD COLUMN tags TEXT[];`.

**Why rejected:**
The ER diagram models `Tag` and `TicketTag` as independent first-class entities linked in a Many-to-Many (M:N) relationship. Storing tags as a `TEXT[]` array violates relational normalization principles (1NF) and completely disregards the `Tag` (which holds `name` and `color_hex` scoped to an `org_id`) and `TicketTag` (which holds audit metadata `added_by` and `added_at`) entities.

**What would break:**
- **Referential Integrity:** An array of plain strings cannot enforce foreign key constraints against valid organization tags, permitting corrupted, mistyped, or cross-tenant tags.
- **Audit Trails:** There is no mechanism to record who applied the tag (`added_by`) or when it was added (`added_at`) on an array element.
- **Cascading Updates & Deletions:** Deleting or renaming a tag in the organization settings would fail to propagate to tickets, leaving orphaned string values.
- **Performance:** Filtering tickets by tag would require costly full table scans or specialized `GIN` array index overhead instead of indexed B-tree relational joins.
- **Automated Tests:** pgTAP test 35 (`SELECT hasnt_column('tickets', 'tags', ...);`) explicitly asserts that this array column must not exist.
