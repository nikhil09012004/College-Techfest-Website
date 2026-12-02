# 🎉 College TechFest Website

> **Plan together. Build together. Celebrate technology.**

![Status](https://img.shields.io/badge/status-planning-orange) ![Project](https://img.shields.io/badge/project-team%20development-blue) ![Frontend](https://img.shields.io/badge/frontend-React-61DAFB) ![Backend](https://img.shields.io/badge/backend-Express-green) ![Database](https://img.shields.io/badge/database-MySQL-4479A1)

A team project for planning and building a college technical festival website. The platform will centralize event discovery, schedules, participant registration, team formation, announcements, and festival administration.

**Repository:** `college-techfest-website`  
**Status:** Planning / proposed implementation. Features and files below are development targets, not claims of completed work.

## 📚 Table of contents

- [Objectives and scope](#objectives-and-scope)
- [Users and features](#users-and-features)
- [Technology and architecture](#technology-and-architecture)
- [Project plan and WBS](#project-plan-and-wbs)
- [Repository structure](#repository-structure)
- [Database schema](#database-schema)
- [API design](#api-design)
- [Application workflows](#application-workflows)
- [Local development](#local-development)
- [Testing and acceptance](#testing-and-acceptance)
- [Team collaboration](#team-collaboration)
- [Risks and deployment](#risks-and-deployment)

## Objectives and scope

- Create a responsive, accessible website representing the college tech fest.
- Publish verified event details, rules, venues, schedules and announcements.
- Enable individual and team registrations with capacity and deadline checks.
- Give organizers tools to manage events, registrations, attendance and results.
- Maintain secure, consistent records and provide a reliable festival-day experience.

**MVP:** public pages, event catalog, schedules, authentication, individual/team registration, participant dashboard, organizer/admin management, announcements and attendance. Results and feedback are planned for the post-event stage. Online payments, AI recommendations, live streaming and native mobile apps are optional future enhancements; no payment collection is assumed in the MVP.

## Users and features

| Role | Responsibilities / capabilities |
| --- | --- |
| Visitor | Browse home, about, events, schedule, gallery, sponsors, FAQ and contact pages |
| Participant | Create account, join or create team, register, view status, cancel before deadline, access check-in reference and results |
| Organizer | Manage assigned events, review registrations, record attendance, publish permitted updates and prepare results |
| Administrator | Manage all users, roles, events, organizers, content, registration settings and reports; approve results |

### Website modules

| Module | Development activities |
| --- | --- |
| Landing page | Hero, countdown, featured events, registration CTA, navigation and footer |
| Event catalog | Categories, filters, search, event details, rules, eligibility, capacity and deadlines |
| Schedule | Date-wise agenda, venue, time, event status and conflict visibility |
| Authentication | Registration, login, logout, password recovery, role checks |
| Team management | Team creation, invitations, acceptance, member limits and ownership |
| Registration | Eligibility checks, duplicate prevention, capacity allocation, confirmation and cancellation |
| Participant dashboard | Registrations, teams, status, check-in references and published results |
| Admin dashboard | CRUD operations, assignment of organizers, registration review, reports and audit trail |
| Content management | Announcements, sponsors, gallery, FAQ and contact details |
| Festival operations | Attendance, check-in validation, schedule updates, result approval and feedback |

## Technology and architecture

The following stack is a **proposal** for a manageable full-stack team project; confirm it during initiation.

| Layer | Proposed tools |
| --- | --- |
| Frontend | React, Vite, CSS/Tailwind CSS, React Router |
| Backend | Node.js, Express, REST API |
| Database | MySQL 8.x, SQL migrations |
| Authentication | Server-side sessions, secure cookies, Argon2id or bcrypt password hashing |
| Testing | Vitest, Supertest, Playwright |
| Collaboration | Git, GitHub Issues, Projects, pull requests, GitHub Actions |
| Deployment | Static frontend or same-origin hosting, Node server, managed MySQL |

```mermaid
flowchart LR
    U[Visitors and participants] --> F[React frontend]
    O[Organizers and administrators] --> F
    F -->|HTTPS REST API| B[Express backend]
    B --> A[Authentication and authorization]
    B --> E[Events and registration services]
    B --> C[Content and reporting services]
    A --> D[(MySQL database)]
    E --> D
    C --> D
    B --> M[Optional email service]
```

## Project plan and WBS

Suggested baseline: **8 weeks / 40 working days**, assuming a small student team and a five-day workweek. Durations below are planning estimates; adjust according to the actual festival date, team availability and faculty approval. Workstreams may overlap.

### Schedule and dependencies

| WBS | Phase | Week | Effort window | Predecessor | Deliverable |
| --- | --- | --- | --- | --- | --- |
| 1 | Initiation | 1 | 2 days | — | Project charter |
| 2 | Requirements | 1 | 3 days | 1 | Approved SRS |
| 3 | UX and architecture | 2 | 5 days | 2 | Wireframes, architecture |
| 4 | Repository and database | 2 | 5 days | 2 | Scaffold, ERD, migrations |
| 5 | Public frontend | 3–4 | 10 days | 3, 4 | Public pages |
| 6 | Authentication and backend | 3 | 5 days | 3, 4 | Secure API foundation |
| 7 | Events and scheduling | 4 | 5 days | 6 | Event APIs and management |
| 8 | Teams and registration | 5 | 5 days | 5, 7 | Registration workflow |
| 9 | Dashboards and operations | 6 | 5 days | 8 | Admin and participant tools |
| 10 | Integration and testing | 7 | 5 days | 9 | Tested release candidate |
| 11 | Deployment and launch | 8 | 3 days | 10 | Live website |
| 12 | Handover and closure | 8 | 2 days | 11 | Manuals and approval |

### 1. Project initiation — Week 1

- [ ] **1.1** Define festival objectives, website purpose, success criteria and scope.
- [ ] **1.2** Identify faculty, fest committee, event leads, participants and developers.
- [ ] **1.3** Assign team roles, establish communication channels and meeting schedule.
- [ ] **1.4** Estimate resources, hosting budget, deadlines and constraints.
- [ ] **1.5** Create GitHub project board, risk register and milestone baseline.

### 2. Requirements analysis — Week 1

- [ ] **2.1** Interview organizers; collect event names, rules, eligibility, venues and schedules.
- [ ] **2.2** Define public pages, participant journeys and admin permissions.
- [ ] **2.3** Confirm team sizes, registration windows, cancellation rules and capacity policies.
- [ ] **2.4** Define security, accessibility, performance and availability targets.
- [ ] **2.5** Write SRS, user stories and acceptance criteria; obtain approval.

### 3. UI/UX and system design — Week 2

- [ ] **3.1** Choose brand palette, typography, logo and visual guidelines.
- [ ] **3.2** Create sitemap and mobile/desktop wireframes for key screens.
- [ ] **3.3** Design reusable cards, forms, navigation, alerts and loading/error states.
- [ ] **3.4** Prepare use-case, data-flow, architecture and registration sequence diagrams.
- [ ] **3.5** Finalize API contracts and review designs with stakeholders.

### 4. Development environment and database — Week 2

- [ ] **4.1** Initialize Git repository, frontend/backend scaffold and `.gitignore`.
- [ ] **4.2** Configure environment examples, linting, formatting and CI checks.
- [ ] **4.3** Define entities, primary/foreign keys, relationships and indexes.
- [ ] **4.4** Implement migrations and fictional development seed data.
- [ ] **4.5** Test constraints, database connection, backup and restoration.

### 5. Public frontend — Weeks 3–4

- [ ] **5.1** Build responsive home, about, navigation and footer.
- [ ] **5.2** Build event list, category filters, event details and registration CTA.
- [ ] **5.3** Build schedule, venue information and countdown.
- [ ] **5.4** Build gallery, sponsors, FAQ, contact and announcements pages.
- [ ] **5.5** Implement accessibility, responsive layouts, loading and empty states.

### 6. Authentication and backend foundation — Week 3

- [ ] **6.1** Configure Express, database pool, validation and centralized error handling.
- [ ] **6.2** Implement registration, login, logout and password reset.
- [ ] **6.3** Hash passwords, store sessions securely, add rate limits and CSRF protection.
- [ ] **6.4** Implement role-based and resource-level authorization.
- [ ] **6.5** Test duplicate accounts, invalid input, expired sessions and access restrictions.

### 7. Event and schedule management — Week 4

- [ ] **7.1** Implement categories, venues, event CRUD and organizer assignment.
- [ ] **7.2** Validate rules, capacity, team size, dates and registration windows.
- [ ] **7.3** Implement schedule sessions and prevent overlapping bookings at a venue.
- [ ] **7.4** Implement draft/published/cancelled event states and public filtering.
- [ ] **7.5** Connect event and schedule frontend to APIs; verify content accuracy.

### 8. Team and registration system — Week 5

- [ ] **8.1** Build team creation, invitations, acceptance and membership management.
- [ ] **8.2** Implement individual and team registrations with eligibility checks.
- [ ] **8.3** Prevent duplicates and overbooking using transactions and database constraints.
- [ ] **8.4** Add confirmation, cancellation and registration status tracking.
- [ ] **8.5** Test simultaneous registrations, closed deadlines and invalid team sizes.

### 9. Dashboards and festival operations — Week 6

- [ ] **9.1** Build participant dashboard showing teams, registrations and status.
- [ ] **9.2** Build organizer dashboard restricted to assigned events.
- [ ] **9.3** Build admin user, event, content and registration management screens.
- [ ] **9.4** Add attendance check-in, CSV exports and audit logs.
- [ ] **9.5** Implement result drafting, approval/publication and participant feedback.

### 10. Integration and testing — Week 7

- [ ] **10.1** Integrate all UI, API and database modules in staging.
- [ ] **10.2** Run unit, integration, functional and end-to-end tests.
- [ ] **10.3** Test mobile layouts, keyboard access and cross-browser compatibility.
- [ ] **10.4** Test authentication, authorization, injection defenses and concurrent bookings.
- [ ] **10.5** Run user acceptance testing, resolve defects and repeat regression tests.

### 11. Deployment and launch — Week 8

- [ ] **11.1** Configure hosting, domain, HTTPS, production database and secrets.
- [ ] **11.2** Back up database, execute migrations and deploy approved build.
- [ ] **11.3** Verify production login, public pages, registration and admin access.
- [ ] **11.4** Configure monitoring, error alerts, rollback and support procedures.
- [ ] **11.5** Obtain launch approval and publish the website link.

### 12. Handover and closure — Week 8

- [ ] **12.1** Prepare user guide, admin manual, API docs and database documentation.
- [ ] **12.2** Demonstrate website and train event organizers.
- [ ] **12.3** Review planned versus actual effort, cost and scope; archive deliverables.
- [ ] **12.4** Assign maintenance ownership and festival-day support responsibilities.
- [ ] **12.5** Obtain sign-off; schedule post-fest results, feedback and data retention review.

### Milestones and project control

| Milestone | Target | Completion evidence |
| --- | --- | --- |
| M1 Requirements approved | Week 1 | Signed-off SRS |
| M2 Design and data model approved | Week 2 | Wireframes, ERD and migration review |
| M3 Public site and API ready | Week 4 | Working staging demo |
| M4 Registration operational | Week 5 | Successful end-to-end registration |
| M5 Feature complete | Week 6 | Dashboard and operations demo |
| M6 Release candidate | Week 7 | UAT sign-off, critical bugs closed |
| M7 Launch and handover | Week 8 | Production smoke test and manuals |

For Microsoft Project, use the WBS phases as summary tasks and the numbered checklist items as subtasks. Set milestone durations to zero, use finish-to-start dependencies by default, and allow parallel frontend/backend tasks where dependencies permit. Assign actual resource names, working calendar and rates before baselining. Review planned vs actual work weekly; do not mark tasks complete until acceptance evidence exists.

## Repository structure

```text
college-techfest-website/
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   └── pull_request_template.md
├── frontend/
│   ├── public/                  # Static images and favicon
│   ├── src/
│   │   ├── assets/              # Branding and styles
│   │   ├── components/          # Navbar, cards, forms, dialogs
│   │   ├── layouts/             # Public and dashboard layouts
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Events.jsx
│   │   │   ├── EventDetails.jsx
│   │   │   ├── Schedule.jsx
│   │   │   ├── About.jsx
│   │   │   ├── Gallery.jsx
│   │   │   ├── Sponsors.jsx
│   │   │   ├── Contact.jsx
│   │   │   ├── FAQ.jsx
│   │   │   ├── Announcements.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── participant/
│   │   │   ├── organizer/
│   │   │   └── admin/
│   │   ├── hooks/
│   │   ├── context/
│   │   ├── services/api.js
│   │   ├── routes/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   └── package.json
├── backend/
│   ├── src/
│   │   ├── config/db.js
│   │   ├── routes/              # Auth, events, teams, registrations, admin
│   │   ├── controllers/         # HTTP request handling
│   │   ├── services/            # Business logic and transactions
│   │   ├── repositories/        # Parameterized SQL queries
│   │   ├── middleware/          # Auth, roles, validation, errors
│   │   ├── validators/
│   │   ├── jobs/                # Optional reminders and maintenance
│   │   ├── utils/
│   │   ├── app.js
│   │   └── server.js
│   ├── tests/
│   ├── .env.example
│   └── package.json
├── database/
│   ├── schema.sql
│   ├── migrations/
│   ├── seeds/dev.sql
│   └── README.md
├── docs/
│   ├── srs.md
│   ├── project-plan.md
│   ├── architecture.md
│   ├── api.md
│   ├── erd.md
│   ├── risk-register.md
│   ├── test-plan.md
│   ├── deployment.md
│   └── user-manual.md
├── tests/e2e/
├── .gitignore
└── README.md
```

This is the proposed target structure. Create only the files needed for each milestone; do not commit real credentials, database dumps containing personal data, or `node_modules`.

## Database schema

Use MySQL with InnoDB, `utf8mb4`, UTC timestamps, foreign keys and transactional writes. The following is the proposed logical schema to translate into `database/schema.sql` and migrations. `PK` = primary key, `FK` = foreign key, `UQ` = unique constraint. IDs are `BIGINT UNSIGNED`; timestamps are `DATETIME` in UTC; required fields are non-null unless indicated. Use `DECIMAL` for scores, not floating point.

| Table | Columns and constraints | Purpose |
| --- | --- | --- |
| `users` | `id` PK, `name` VARCHAR(120), `email` VARCHAR(254) UQ, `password_hash` VARCHAR(255), `college` VARCHAR(150) nullable, `role` ENUM(participant,organizer,admin), `is_active` BOOLEAN, `created_at` | Identity and roles |
| `sessions` | `id` VARCHAR(128) PK (opaque session identifier), `user_id` FK, `expires_at`, `created_at` | Login sessions |
| `password_reset_tokens` | `id` PK, `user_id` FK, `token_hash` CHAR(64) UQ, `expires_at`, `used_at` nullable | Single-use password recovery |
| `categories` | `id` PK, `name` VARCHAR(100) UQ, `slug` VARCHAR(120) UQ | Event categories |
| `venues` | `id` PK, `name` VARCHAR(120), `location` VARCHAR(255), `capacity` INT positive | Venue information |
| `events` | `id` PK, `category_id` FK, `title` VARCHAR(150), `slug` VARCHAR(160) UQ, `description` TEXT, `rules` TEXT, `eligibility` TEXT, `mode` ENUM(individual,team), `min_team_size` INT, `max_team_size` INT, `capacity` INT, `registration_opens_at`, `registration_closes_at`, `status` ENUM(draft,published,cancelled,completed), `created_by` FK users, `created_at` | Event configuration; capacity measured in participants |
| `event_organizers` | `event_id` FK, `user_id` FK, composite PK (`event_id`,`user_id`) | Assigned organizers |
| `event_sessions` | `id` PK, `event_id` FK, `venue_id` FK, `starts_at`, `ends_at`, `title` VARCHAR(150) | Event timetable |
| `teams` | `id` PK, `event_id` FK, `leader_id` FK users, `name` VARCHAR(100), `created_at`, UQ (`event_id`,`name`), UQ (`id`,`event_id`) | Event-specific teams |
| `team_members` | `team_id` FK, `user_id` FK, `joined_at`, composite PK (`team_id`,`user_id`) | Accepted team members |
| `team_invitations` | `id` PK, `team_id` FK, `invited_user_id` FK, `status` ENUM(pending,accepted,declined,expired), `expires_at`, UQ (`team_id`,`invited_user_id`) | Invitations |
| `registrations` | `id` PK, `event_id` FK, `registered_by` FK users, `team_id` nullable, composite FK (`team_id`,`event_id`) to teams, `status` ENUM(confirmed,cancelled), `reference` VARCHAR(64) UQ, `registered_at`, `cancelled_at` nullable, UQ (`event_id`,`team_id`), UQ (`id`,`event_id`) | Individual or team registration |
| `registration_members` | `registration_id`, `event_id`, `user_id` FK, composite FK (`registration_id`,`event_id`) to registrations, PK (`registration_id`,`user_id`), UQ (`event_id`,`user_id`) | Active seat allocation and duplicate prevention |
| `attendance` | `registration_id`, `user_id`, composite FK to registration_members, `checked_in_at`, `checked_in_by` FK users, PK (`registration_id`,`user_id`) | Individual check-in |
| `results` | `id` PK, `registration_id` FK UQ, `score` DECIMAL(10,2), `rank` INT nullable, `status` ENUM(draft,published), `published_at` nullable | Event results |
| `announcements` | `id` PK, `event_id` FK nullable, `title` VARCHAR(150), `body` TEXT, `author_id` FK users, `published_at` nullable | Global or event notices |
| `sponsors` | `id` PK, `name` VARCHAR(150), `tier` VARCHAR(50), `logo_url` VARCHAR(500), `website_url` VARCHAR(500) nullable | Sponsor information |
| `gallery` | `id` PK, `event_id` FK nullable, `image_url` VARCHAR(500), `alt_text` VARCHAR(255), `created_at` | Accessible gallery |
| `faqs` | `id` PK, `question` VARCHAR(255), `answer` TEXT, `display_order` INT | FAQ content |
| `contact_messages` | `id` PK, `name` VARCHAR(120), `email` VARCHAR(254), `message` TEXT, `status` ENUM(new,resolved), `created_at` | Enquiries |
| `feedback` | `id` PK, `event_id` FK, `user_id` FK, `rating` TINYINT (1–5), `comment` TEXT nullable, UQ (`event_id`,`user_id`) | Post-event feedback |
| `audit_logs` | `id` PK, `actor_id` FK users nullable, `action` VARCHAR(100), `entity_type` VARCHAR(80), `entity_id` BIGINT nullable, `created_at` | Administrative activity trail |

### Entity relationship diagram

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : owns
    USERS ||--o{ PASSWORD_RESET_TOKENS : requests
    CATEGORIES ||--o{ EVENTS : classifies
    USERS ||--o{ EVENTS : creates
    EVENTS ||--o{ EVENT_ORGANIZERS : assigns
    USERS ||--o{ EVENT_ORGANIZERS : organizes
    EVENTS ||--o{ EVENT_SESSIONS : schedules
    VENUES ||--o{ EVENT_SESSIONS : hosts
    EVENTS ||--o{ TEAMS : contains
    USERS ||--o{ TEAMS : leads
    TEAMS ||--o{ TEAM_MEMBERS : includes
    USERS ||--o{ TEAM_MEMBERS : joins
    TEAMS ||--o{ TEAM_INVITATIONS : sends
    USERS ||--o{ TEAM_INVITATIONS : receives
    EVENTS ||--o{ REGISTRATIONS : accepts
    USERS ||--o{ REGISTRATIONS : initiates
    TEAMS o|--o{ REGISTRATIONS : enters
    REGISTRATIONS ||--o{ REGISTRATION_MEMBERS : allocates
    USERS ||--o{ REGISTRATION_MEMBERS : participates
    REGISTRATION_MEMBERS ||--o| ATTENDANCE : checks_in
    REGISTRATIONS ||--o| RESULTS : earns
    EVENTS o|--o{ ANNOUNCEMENTS : concerns
    EVENTS o|--o{ GALLERY : illustrates
    EVENTS ||--o{ FEEDBACK : receives
    USERS ||--o{ FEEDBACK : writes
    USERS o|--o{ AUDIT_LOGS : triggers
```

### Integrity and indexing rules

- Lock the relevant event row with `SELECT ... FOR UPDATE` during registration, cancellation, and capacity changes. Count active `registration_members` rows before allocating seats.
- A single participant may hold only one active seat per event, whether individually or as a team. Use the unique event/user constraint to enforce this rule.
- Individual registrations have no team; team registrations must reference a team for the same event. Validate event mode, team leader, accepted membership and size in the service transaction.
- Freeze registered team membership; cancel and re-register (if permitted) for changes. Reuse a cancelled team registration row when reactivating it and issue a new reference if needed. For individual registrations, a new row is acceptable after cancellation.
- Cancellation removes active seat rows in the same transaction and preserves the registration history. Do not cancel after check-in or result creation; archive necessary historical membership information in a separate restricted audit record if required.
- Check `starts_at < ends_at`, registration open before close, positive capacity, valid team sizes and rating between 1 and 5. Enforce same-venue time conflict checks transactionally by locking the venue row.
- Restrict destructive deletes of events or users with historical data; use status changes instead. Use explicit foreign key deletion policies in migrations.
- Index `events(status, registration_closes_at)`, `event_sessions(venue_id, starts_at)`, `registrations(event_id,status)`, `registration_members(user_id)`, `announcements(published_at)` and session expiry. Avoid redundant indexes already covered by unique keys.
- Store no plaintext passwords or reset tokens. Restrict personal data access and define a retention policy.

## API design

Base path: `/api/v1`. JSON responses; secure cookie authentication and CSRF protection for state-changing operations. Return 400 for invalid input, 401 for missing authentication, 403 for forbidden access, 404 for unavailable resources, and 409 for conflicts (duplicate registrations, capacity or schedule clashes).

| Method | Endpoint | Access / action |
| --- | --- | --- |
| GET | `/events`, `/events/:slug`, `/schedule` | Public published information |
| GET | `/announcements`, `/sponsors`, `/gallery`, `/faqs` | Public content |
| POST | `/contact` | Public enquiry, rate-limited |
| POST | `/auth/register`, `/auth/login` | Public authentication |
| POST | `/auth/forgot-password`, `/auth/reset-password` | Public password recovery |
| POST | `/auth/logout` | Authenticated logout |
| GET | `/me`, `/me/registrations`, `/me/teams` | Current user data |
| POST | `/events/:id/teams` | Participant creates team |
| POST | `/teams/:id/invitations` | Team leader invites user |
| PATCH | `/invitations/:id` | Invitee accepts or declines |
| POST | `/events/:id/registrations` | Eligible participant/leader registers |
| POST | `/registrations/:id/cancel` | Owner cancels before deadline |
| POST | `/admin/events` | Administrator creates event |
| PATCH | `/admin/events/:id` | Admin or assigned organizer updates permitted fields |
| POST | `/admin/events/:id/sessions` | Authorized scheduler creates session |
| GET | `/admin/events/:id/registrations` | Authorized organizer/admin reviews entries |
| POST | `/admin/registrations/:id/check-in` | Assigned organizer/admin checks in member |
| PUT | `/admin/registrations/:id/result` | Assigned organizer drafts result |
| POST | `/admin/registrations/:id/result/publish` | Administrator approves result |
| GET | `/events/:id/results` | Published results only, with approved display names |
| POST | `/events/:id/feedback` | Eligible participant submits feedback |
| GET/PATCH | `/admin/users/:id` | Admin reviews user and updates role/status |
| GET/POST/PATCH | `/admin/content/:type` or `/admin/content/:type/:id` | Admin manages approved content types |

Document pagination, request bodies, response examples and authorization rules in `docs/api.md` before implementation.

## Application workflows

### Participant registration

```mermaid
flowchart TD
    A[Browse published events] --> B[Read rules and eligibility]
    B --> C[Sign in or register account]
    C --> D{Team event?}
    D -->|Yes| E[Create team and accept invitations]
    D -->|No| F[Individual registration]
    E --> G[Submit registration]
    F --> G
    G --> H{Eligible, within deadline and seats available?}
    H -->|No| I[Explain rejection or conflict]
    H -->|Yes| J[Commit registration and seat allocation]
    J --> K[Show confirmation reference]
    K --> L[Participant dashboard]
    L --> M[Festival check-in and published results]
```

### Organizer workflow

1. Admin creates an event, assigns organizers and verifies schedule and capacity.
2. Organizer maintains permitted details; admin publishes the event.
3. Participants register; organizer reviews roster and exports required data.
4. Organizer validates references and checks in individual participants at the venue.
5. Organizer drafts results; admin approves publication. Participants may submit feedback.

## Local development

> These commands describe the intended setup after the scaffold and scripts are implemented. The repository URL, dependencies and scripts must be confirmed by the team.

Prerequisites: a supported Node.js LTS release, npm, Git and MySQL 8.x.

```bash
# Replace YOUR-ORG with the actual GitHub owner
 git clone https://github.com/YOUR-ORG/college-techfest-website.git
 cd college-techfest-website
```

Create a local database and a restricted application database user. Apply the initial schema (or migrations, not both if they duplicate schema creation):

```bash
mysql -u root -p -e "CREATE DATABASE techfest CHARACTER SET utf8mb4;"
mysql -u root -p techfest < database/schema.sql
```

Copy each `.env.example` to `.env` and set local credentials. Proposed backend variables:

```dotenv
PORT=5000
NODE_ENV=development
DB_HOST=localhost
DB_PORT=3306
DB_NAME=techfest
DB_USER=techfest_app
DB_PASSWORD=replace_with_local_password
SESSION_SECRET=replace_with_long_random_secret
FRONTEND_ORIGIN=http://localhost:5173
```

Frontend `.env`:

```dotenv
VITE_API_BASE_URL=http://localhost:5000/api/v1
```

Run frontend and backend in separate terminals once their package scripts exist:

```bash
# Terminal 1
cd backend
npm install
npm run dev
```

```bash
# Terminal 2 (from repository root)
cd frontend
npm install
npm run dev
```

Expected local frontend: `http://localhost:5173`; API: `http://localhost:5000/api/v1`. Never place backend secrets in `VITE_` variables, since those values are public in the client bundle.

## Testing and acceptance

| Test ID | Scenario | Expected outcome |
| --- | --- | --- |
| T01 | Valid and duplicate account registration | Valid account created; duplicate rejected |
| T02 | Participant requests admin API | Access denied |
| T03 | Filter published events | Correct matching events; drafts hidden |
| T04 | Register before/after deadline | Allowed inside window only |
| T05 | Two users compete for final seat | Only eligible capacity is allocated |
| T06 | Register individually and via team | Duplicate membership rejected |
| T07 | Team size outside permitted range | Registration rejected |
| T08 | Cancel before deadline | Active seats released atomically |
| T09 | Overlapping venue bookings | Conflicting schedule rejected |
| T10 | Unauthorized organizer reads roster | Access denied |
| T11 | Repeat check-in | No duplicate attendance record |
| T12 | Draft result accessed publicly | Hidden until approval |
| T13 | Keyboard/mobile navigation | Forms and navigation remain usable |
| T14 | Malformed or malicious input | Validated safely; no injection |
| T15 | Backup and restore rehearsal | Data restored and smoke tests pass |

Testing layers: unit tests for business rules; integration tests for API and SQL transactions; Playwright end-to-end tests for critical user journeys; manual accessibility and cross-browser testing; load tests using fictional participants; UAT with the fest committee.

Suggested release criteria (confirm with stakeholders): all critical journeys pass, no unresolved critical/high security defects, no capacity violations under concurrency, responsive layouts on common mobile/desktop sizes, and successful backup/restore. Target WCAG 2.2 AA accessibility and agree a load target based on expected registrations; do not claim compliance until verified.

## Team collaboration

| Proposed role | Ownership |
| --- | --- |
| Project lead | Planning, stakeholder communication, WBS, schedule, risk and approvals |
| UI/UX and content lead | Wireframes, brand, accessibility, content collection |
| Frontend developer(s) | React pages, components, forms and API integration |
| Backend developer(s) | API, authentication, registration logic and permissions |
| Database / DevOps lead | Schema, migrations, CI/CD, backups and deployment |
| QA lead | Test cases, defect tracking, regression, UAT and release checks |

One member may hold multiple roles. Assign actual names and estimated hours in GitHub Projects or MS Project.

### Git workflow

```bash
git switch main
git pull origin main
git switch -c feature/event-catalog
# Implement and test changes
git add .
git commit -m "feat: add event catalog"
git push -u origin feature/event-catalog
```

Open a pull request against `main`; require at least one reviewer and passing CI. Use `feature/`, `fix/`, `docs/` branches; do not push directly to protected `main`.

Project board: **Backlog → Ready → In progress → Review → Testing → Done**. Each issue should include WBS ID, description, owner, estimate, dependencies, acceptance criteria and target milestone. Use labels such as `frontend`, `backend`, `database`, `design`, `testing`, `documentation`, `bug`, `priority-high`.

Weekly meeting: review progress, blockers, risks, upcoming milestones, actual effort and change requests. Record decisions in `docs/project-plan.md`. Changes to scope, budget or launch date require approval and updated baseline.

## Risks and deployment

| Risk | Impact | Mitigation / owner |
| --- | --- | --- |
| Late event details | High | Content deadline and approval checklist / content lead |
| Registration overload | High | Transactional capacity controls and load tests / backend |
| Schedule conflicts | High | Venue locking and organizer review / backend + committee |
| Data breach | High | Least privilege, secure cookies, hashing, validation, HTTPS / backend |
| Team delays | Medium | Small issues, weekly reviews, reallocation / project lead |
| Hosting outage | High | Monitoring, backup, rollback and offline roster / DevOps |
| Incorrect results | High | Draft/approval workflow and audit trail / organizers |
| Unlicensed media | Medium | Permission checks and attribution / content lead |

### Release checklist

- [ ] Verify production environment variables, least-privilege DB user and HTTPS.
- [ ] Run CI, approved migrations and database backup; confirm restore process.
- [ ] Deploy tested release and run smoke tests with fictional data.
- [ ] Configure alerts, rate limiting, logs without sensitive data, and incident contacts.
- [ ] Confirm content, venue details, registration deadlines and privacy notice.
- [ ] Publish website; maintain a documented rollback release and migration recovery procedure.
- [ ] During festival: monitor registrations, check-in and outages; communicate changes.
- [ ] After festival: publish approved results, collect feedback, close registrations and review retention/deletion obligations.

### Definition of done

A task is complete when its acceptance criteria pass, relevant tests are added and passing, code is reviewed, documentation is updated, no secrets are committed, and the issue is linked to the merged pull request. Release completion additionally requires stakeholder approval and production smoke tests.

---

## 🤝 Contributors & license

Add team member names and responsibilities after the project team is finalized. Choose a license with the college/team before distributing the code; third-party media and college branding require appropriate permission.

**Built by students, for the tech fest community.**
