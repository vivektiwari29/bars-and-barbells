# Database

## Confirmed technologies

PostgreSQL provides persistent data storage, Supabase Auth provides user identity, Supabase Storage provides file storage capability, and Row-Level Security (RLS) enforces database access controls. IndexedDB with Dexie.js supports on-device storage.

## Security requirements

- Design and test data access across multiple authenticated users before release.
- Enable and validate RLS for application data exposed to clients. Establish explicit permissions for applicable read and write operations.
- Establish storage access policies for any files that are introduced, reflecting approved ownership and sharing requirements.
- Keep privileged database and service credentials outside client builds and version control.
- Define how device-persisted data is handled when switching users or signing out before offline functionality is implemented.

## Data design pending approval

| Area | Status |
| --- | --- |
| Entities, relationships, columns and constraints | TBD |
| Identity linkage, ownership and sharing rules | TBD |
| RLS and storage policies | TBD |
| Indexes, migrations and seed data | TBD |
| File storage requirements | TBD |
| Local data model and synchronization strategy | TBD |
| Retention, deletion, exports and recovery | TBD |

Schema design will follow the approved functional requirements in [PRD](PRD.md). No database schema or migration is established by the foundation story.
