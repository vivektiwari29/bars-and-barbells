# Architecture

## Approved technology stack

| Technology | Intended responsibility |
| --- | --- |
| React | User interface |
| TypeScript | Typed application code |
| Vite | Development and production builds |
| Tailwind CSS | Styling |
| Zustand | Client state management |
| Supabase Auth | Authentication |
| PostgreSQL | Persistent relational data |
| Supabase Storage | File storage capability |
| Row-Level Security (RLS) | Database-enforced access control |
| IndexedDB | On-device persistence |
| Dexie.js | IndexedDB access |
| Recharts | Data visualization |
| Vite PWA | PWA build integration |
| Cloudflare Pages | Planned web hosting |
| GitHub | Version control collaboration |

## Architectural requirements

- Deliver an independently designed, mobile-installable PWA for iOS and Android with no paid Apple Developer membership or runtime ChatGPT subscription.
- Enforce authenticated user access at data boundaries, using appropriate RLS and storage policies. Treat the client as untrusted.
- Keep privileged credentials on trusted infrastructure. Client-visible configuration must contain only values intended for public use.
- Design for maintainability and assess operating expenses against the zero recurring cost target before provisioning services.
- Validate production installation, authentication and data access on supported devices before release.

## Decisions pending design

| Area | Status |
| --- | --- |
| Application directory structure and dependency versions | TBD |
| Routing and client state boundaries | TBD |
| Supabase project configuration and auth flows | TBD |
| Database model and security policies | TBD |
| Offline persistence, sync and conflict handling | TBD |
| Caching, service worker updates and installation UX | TBD |
| Hosting configuration, environments, domain and CI/CD | TBD |
| Free-tier quotas, current eligibility and cost controls | TBD |
| Monitoring, backup, recovery and operational ownership | TBD |

The service limits and actual operating budget require verification before deployment. The production release target is 30 days, with the start date and release milestones TBD.
