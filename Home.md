# School Management System

A web app for running a school: admissions, attendance, timetables, exams, fees and announcements in one place. Each school runs its own copy on its own server, so its data stays separate from every other school's.

> **Status:** early development. The frontend and backend are scaffolds so far. This page describes the v1 design, not features you can use today.

## Who uses it

| Role | Access |
| --- | --- |
| Admin | Everything: school setup, users, invites, fees, reports |
| Teacher | Own classes: attendance, marks, timetable, class announcements |
| Parent | Own children: attendance, report cards, invoices, announcements |
| Student | Own records, read only |

Everyone signs in with Google. Admins invite people by email, and the app stores no passwords.

## Features

| Module | What it covers |
| --- | --- |
| Auth and users | Google sign-in, email invites, roles, active sessions, sign out everywhere |
| School setup | Academic years, terms, classes, sections, subjects |
| Students and guardians | Admission, profiles, guardian links, yearly enrolment, CSV import |
| Staff | Teacher profiles, subject and section assignments |
| Attendance | Daily attendance by section, bulk marking, absence emails to guardians |
| Timetable | Periods by section, teacher clash check |
| Exams and grades | Exams by term, marks entry, grade scales, PDF report cards |
| Fees | Fee structures, invoices, manual payment recording, receipts, overdue reminders |
| Announcements | To the school, a class or a section, in the app and by email |
| Audit | Who changed what, and when |

**Not in v1:** online payments, SMS, mobile apps, library, transport, and multiple schools in one install.

## High-level design

The app is a modular monolith: one Spring Boot application contains every module and also runs the background workers.

```mermaid
flowchart LR
    user([Browser])
    google[Google sign-in]
    smtp[SMTP provider]

    subgraph install["One school's server (Docker Compose)"]
        caddy["Caddy<br/>HTTPS, reverse proxy"]
        subgraph app["App container"]
            spa["Angular app<br/>static files"]
            api["Spring Boot API"]
            worker["Queue workers"]
        end
        db[("PostgreSQL")]
        mq[["RabbitMQ"]]
        backup["Nightly backup"]
    end

    user -->|HTTPS| caddy
    caddy --> spa
    caddy -->|/api| api
    api <-->|OpenID Connect| google
    api --> db
    api -->|events| mq
    mq --> worker
    worker --> db
    worker -->|email| smtp
    backup -->|pg_dump| db
```

- **One school per install:** there is no shared database between schools.
- **One origin:** the UI and API share a domain, so no CORS setup is needed and the refresh cookie can be `SameSite=Strict`.
- **Stateless app:** all shared state lives in PostgreSQL and RabbitMQ, so the app container can be replaced or run more than once.
- **Scalable workers:** a small install runs the API and workers in one container. A larger one adds a second container from the same image that runs only the workers.
- **Strict module boundaries:** a module calls another through its public API or events, never through its database tables. An automated test enforces this.

### Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Angular 22, PoppyUI |
| Backend | Java 25, Spring Boot 4.2, Spring Security, Spring Data JPA, Spring Modulith |
| Database | PostgreSQL, with Flyway migrations |
| Messaging | RabbitMQ |
| Email | SMTP, with Thymeleaf templates |
| Hosting | Docker Compose, with Caddy for HTTPS |
| CI | GitHub Actions |

### Sign-in and security

Google confirms who the user is. The API then issues its own tokens, and Google's tokens never reach the browser.

```mermaid
sequenceDiagram
    actor U as User
    participant W as Angular app
    participant A as API
    participant G as Google

    U->>W: Sign in
    W->>A: GET /oauth2/authorization/google
    A->>G: Authorization code flow with PKCE
    G-->>A: Verified identity
    A->>A: Match email to a user or pending invite
    A-->>W: Redirect with refresh token cookie
    W->>A: POST /api/auth/refresh
    A-->>W: Access token and new refresh cookie
```

| Token | Lifetime | Where it is kept |
| --- | --- | --- |
| Access (signed JWT) | 15 minutes | Browser memory only |
| Refresh (random value) | 30 days, replaced on every use | `HttpOnly` cookie; only its hash is in the database |

- Someone with no account or invite is refused. The first admin is the address set in `ADMIN_EMAIL`.
- Reusing an old refresh token signs the user out everywhere, because it may have been stolen.
- Every endpoint checks the user's role. Ownership checks then limit parents to their linked children and teachers to their own classes.

### Background work and email

Emails, PDFs and imports run in the background, so a mail server outage does not fail a user's request.

```mermaid
flowchart LR
    tx["Business change + event<br/>one database transaction"] -->|after commit| ex{{"school.events"}}
    ex --> q1[email.send]
    ex --> q2[notify.fanout]
    ex --> q3[report.generate]
    ex --> q4[import.process]
    q1 & q2 & q3 & q4 --> c[Workers]
    c -->|still failing after 3 retries| dlq["Dead-letter queues"]
```

| Event | Raised when | Result |
| --- | --- | --- |
| `user.invited` | An admin invites a user | Invite email |
| `attendance.absent` | A student is marked absent | Email to guardians |
| `announcement.published` | An announcement is posted | In-app notification and email to each recipient |
| `invoice.issued` | An invoice is created | Invoice email |
| `invoice.overdue` | The nightly check finds an unpaid invoice | Reminder email |
| `reportcard.requested` | A teacher publishes term results | PDF report cards |
| `students.import.requested` | An admin uploads a CSV | Students imported, with a summary by email |

- **No lost events:** each event is saved with the change that caused it, then sent to RabbitMQ after the commit (the outbox pattern).
- **No duplicate processing:** workers record the event ids they have handled, so a redelivered message does not send a second email.
- **Recoverable failures:** admins can view dead-lettered messages and requeue them.

### Data model

Each module owns its tables and refers to other modules only by id or event.

| Module | Main tables |
| --- | --- |
| Auth | `app_user`, `invite`, `refresh_token` |
| School | `academic_year`, `term`, `grade_class`, `section`, `subject` |
| Students | `student`, `guardian`, `student_guardian`, `enrolment` |
| Staff | `teacher`, `teaching_assignment` |
| Attendance | `attendance_record` |
| Timetable | `period`, `timetable_slot` |
| Exams | `exam`, `mark`, `grade_scale`, `report_card` |
| Fees | `fee_structure`, `invoice`, `invoice_line`, `payment` |
| Notifications | `announcement`, `notification`, `email_log` |
| Platform | `audit_log`, `event_publication`, `processed_event`, `school_setting` |

### Deployment

A school installs the system with one `compose.yaml` and one `.env` file, with no code changes. Deploying or hosting the app needs written permission from the copyright holder (see the [license](https://github.com/skota-projects/school-management-system/blob/main/LICENSE)).

| Service | Purpose |
| --- | --- |
| `app` | Angular UI, API and workers in one image |
| `db` | PostgreSQL |
| `mq` | RabbitMQ |
| `caddy` | Automatic HTTPS and reverse proxy |
| `backup` | Nightly database dump, kept for 7 days |

The design targets 2 GB of RAM for the whole stack, on `linux/amd64` or `linux/arm64`. The `.env` file holds the domain, first admin's email, Google OAuth client, SMTP settings, and database and broker passwords.

## Links

- [Source code](https://github.com/skota-projects/school-management-system)
- [Changelog](https://github.com/skota-projects/school-management-system/blob/main/CHANGELOG.md)
- [Report an issue](https://github.com/skota-projects/school-management-system/issues)
- [License: All Rights Reserved](https://github.com/skota-projects/school-management-system/blob/main/LICENSE)
