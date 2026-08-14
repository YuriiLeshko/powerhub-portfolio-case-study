<div align="center">

# Learning Journey Hub (PowerHUB)

**The Learning Journey Platform for Powercoders Bootcamp Participants**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Django](https://img.shields.io/badge/Django-5.2-092E20?style=flat-square&logo=django&logoColor=white)](https://djangoproject.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docker.com)
[![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)](https://docs.celeryq.dev)
[![License](https://img.shields.io/badge/License-Case%20Study-B23149?style=flat-square)](#-source-code-availability)

<br/>

> A Django web application built for [Powercoders](https://powercoders.org) —
> a coding bootcamp for refugees and people with a migrant background in Switzerland.

<br/>

[Overview](#-overview) · [Features](#-features) · [Tech Stack](#️-tech-stack) · [Architecture](#️-architecture) · [Team](#-team--my-contributions) · [Screenshots](#-screenshots)

</div>

---

## About this repository

> **Documentation-only portfolio case study.**  
> This public repository does **not** contain application source code, deployment configs, or run instructions.  
> It presents the product, architecture, and team contributions for hiring review.  
> The full private repository remains under the original project maintainer (see [Original project](#-original-project)).

---

## 📖 Overview

**PowerHUB** brings together every tool Powercoders students and teachers need into a single, privacy-first platform. It replaces fragmented tooling (Notion, Slack, Google Docs) with one cohesive learning journey application.

Students document their progress, teachers monitor and give feedback, and admins manage the platform lifecycle. Everyone connects through a real-time Group Space with resource sharing and achievement snapshots.

### Three roles. One platform.

| Role | Experience |
|---|---|
| 🎓 **Student** | Journal · Goals · Tasks · Reflections · Habits · Workflows · Group chat · Resources |
| 👩‍🏫 **Teacher** | Dashboard · Reflection alerts · Student progress · Structured feedback · Workflow creation |
| ⚙️ **Admin** | Full platform control — cohorts, users, CSV import, audit log, analytics |

Home at `/` is a **role-based dashboard**. Contextual help lives in the page content (not the global navbar).

---

## ✨ Features

### For Students

| Module | What it does |
|---|---|
| 📓 **Learning Journal** | Daily entries with mood and tags; private or shared with teacher; teacher feedback |
| 🎯 **Goals** | Hard / soft / language goals with milestones; staff-assigned goals |
| ✅ **Tasks** | Personal and teacher-assigned tasks (`Task` + `TaskEnrollment`) with per-student subtask status; scheduled publish for drafts |
| 🔄 **Reflections** | Structured weekly check-ins with well-being fields |
| 💪 **Habits** | Weekly targets, streaks; share snapshots to group chat |
| 👥 **Group Space** | Group feed — posts, comments, pins, files, **share panel** (goals, tasks, journal, habits); custom project spaces; achievement sharing |
| 📁 **Resources** | Group resource board; thematic containers linkable to workflows, tasks, and goals |
| 🔀 **Workflows** | Teacher-defined step paths; scheduled publish for drafts |

### For Teachers & Admins

| Feature | Description |
|---|---|
| 📊 **Dashboard** | Onboarding checklist · teacher management cards · missing-reflection context |
| 💬 **Structured Feedback** | On journal, reflections, goals, habits, tasks (generic `FeedbackEntry`) |
| 📋 **Student Progress** | Progress views for admin / teacher roles |
| 🗂️ **Cohort Management** | Cohorts, groups, and teacher–group assignments (`GroupTeacher`) |
| 📥 **Bulk User Import** | CSV import for students and teachers |
| 🔍 **Audit Log** | Security-sensitive actions |
| 📈 **Platform Analytics** | Weekly engagement charts, reflection submission rate, goal completion, cohort comparison, at-risk student table (7-day inactivity) |
| 🔔 **Notification Admin** | Configure deadline reminders, reflection digest schedule, and Celery Beat tasks |
| 💬 **Slack Admin** | OAuth credentials, staff webhook, bot token — secrets encrypted in DB |
| 🏛️ **Group Space Admin** | Custom project spaces with isolated chat and Slack channel mapping |

### Platform-wide

| Capability | Details |
|---|---|
| 🔐 **Two-Factor Auth** | TOTP for staff; branded setup and login flow |
| 🛡️ **Security** | Brute-force protection, CSP, Redis sessions, secure cookies in production |
| 🔔 **Notifications** | In-app centre with unread badge; per-channel matrix (in-app, email, Slack); quiet hours; digests and deadline reminders |
| 📧 **Email delivery** | SMTP via SendGrid or Postmark (console fallback in development) |
| 🐛 **Error monitoring** | Sentry — real-time production errors with stack traces |
| 💬 **Slack** | Personal OAuth DMs, staff channel webhook, bi-directional Group Space ↔ Slack sync |
| 📤 **Data Export** | JSON, CSV, Markdown — full data portability |
| ❌ **Account Deletion** | GDPR right-to-erasure flow |
| ♿ **Accessible** | Skip link, ARIA on nav, keyboard-friendly dropdowns |
| 📱 **Progressive Web App** | Installable on mobile; service worker with offline fallback; Web App Manifest |
| 🌙 **Dark mode** | System preference auto-detected; user toggle persisted to `localStorage`; full coverage including auth and 2FA |

**Navbar (English):** Learning ▾ · Wellbeing ▾ · Group Space · Resources · Administration ▾ (admin) · notifications · profile.

---

## 🛠️ Tech Stack

| Layer | Technology | Notes |
|---|---|---|
| Language | Python | 3.12 |
| Framework | Django | 5.2 |
| Database | PostgreSQL | 17 |
| Cache & queue | Redis | 7 |
| Tasks | Celery + django-celery-beat | DB-backed scheduler |
| Frontend CSS | Tailwind CSS | v4, class-based dark mode |
| Frontend JS | HTMX · Alpine.js | Progressive enhancement, self-hosted |
| Charts | Chart.js | Analytics dashboard |
| PWA | Web App Manifest + Service Worker | Network-first nav, cache-first static assets |
| Auth | django-two-factor-auth · django-axes | TOTP 2FA + brute-force protection |
| CSP | django-csp | Content Security Policy |
| Email | Django SMTP backend | SendGrid / Postmark in production |
| Error monitoring | Sentry (sentry-sdk) | Production error tracking |
| Production server | Gunicorn + WhiteNoise | Native Python runtime |
| Local development | Docker Compose | Multi-service stack (web, worker, beat, db, redis) |
| CI | GitHub Actions | Per-app tests on push |
| Hosting | Render | Web + Celery worker + Beat + PostgreSQL + Redis |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Browser Client                       │
│           Tailwind CSS · HTMX · Alpine.js                │
└────────────────────────┬────────────────────────────────┘
                         │ HTTP
┌────────────────────────▼────────────────────────────────┐
│                   Django 5.2 Application                 │
│                                                           │
│  accounts · cohorts · dashboard · tasks · goals · journal│
│  reflections · habits · workflows · group_space          │
│  resources · feedback · info · api                       │
│                                                           │
│  cohorts.permissions  ←  role and group checks           │
│  config/nav.py        ←  NavGroup + admin menu           │
│  feedback.FeedbackEntry (ContentTypes / GenericFK)       │
└──────────────┬───────────────────────┬──────────────────┘
               │                       │
┌──────────────▼──────┐   ┌────────────▼───────────────┐
│  PostgreSQL 17       │   │  Redis 7                    │
│                      │   │  Sessions · Celery broker   │
└─────────────────────┘   └─────────────┬───────────────┘
                                        │
                           ┌────────────▼──────────────┐
                           │  Celery Worker + Beat (DB)  │
                           │  · Email notifications      │
                           │  · Slack alerts             │
                           │  · Weekly reminders         │
                           └───────────────────────────┘
```

### Key design decisions

- **`Group → GroupSpace → Post`** — chat history decoupled from the group entity; flexible for future features.
- **Enrollment-based tasks** — `Task` + `TaskEnrollment` gives per-student progress on shared assignments.
- **Generic feedback** — one `FeedbackEntry` via Django ContentTypes; works for Goals, Tasks, Journal, Reflections, Habits.
- **`cohorts.permissions`** — single module for role checks and teacher group scoping.
- **DB-based Celery schedules** — periodic tasks registered via `django-celery-beat` (not hard-coded).
- **JSON snapshots** — Group Space achievement cards store structured `snapshot_meta` (JSON), not raw HTML.

### Code organization

| Concern | Where it lives |
|---|---|
| Access control | `<app>/permissions.py` — pure functions |
| Business logic | `<app>/services.py` — no HTTP context |
| HTTP handling | `<app>/views.py` — calls permissions + services |
| Form validation | `<app>/forms.py` |
| URL patterns | `<app>/urls.py` with `app_name` namespace |
| Templates | Tailwind utility classes; HTMX partials; Alpine for state |
| Tests | Shared factories — never raw DB setup in individual tests |

---

## 📁 Project Structure

```
Powercoders-Learning-Journey-Hub/
├── backend/
│   ├── accounts/          # Users, 2FA, notifications, management UI, onboarding
│   ├── api/               # REST health API
│   ├── cohorts/           # Cohort + Group models, permissions, GroupTeacher
│   ├── config/            # settings, urls, celery, navigation
│   ├── dashboard/         # Role-based dashboard views
│   ├── feedback/          # Generic FeedbackEntry (ContentTypes)
│   ├── goals/             # Goal + Milestone
│   ├── google_drive/      # Google Drive integration
│   ├── group_space/       # GroupSpace · Post · Comment · snapshots · share panel
│   ├── habits/            # Habit + HabitLog
│   ├── info/              # Contextual help pages
│   ├── journal/           # JournalEntry + comments
│   ├── reflections/       # Weekly reflections
│   ├── resources/         # ResourceContainer + ResourceItem
│   ├── tasks/             # Task · TaskEnrollment · Subtask · TaskUpdate
│   ├── workflows/         # Workflow · WorkflowStep · WorkflowEnrollment
│   ├── test_utils/        # Shared test factories
│   └── tests/             # Cross-app integration tests
├── frontend/
│   ├── templates/         # base layout, app templates, partials
│   └── static/            # CSS, JS, images, favicon
├── docs/                  # Internal setup, testing, deploy, ops docs (private repo)
├── scripts/               # Production start helpers (private repo)
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

---

## 🔒 Security & Compliance (highlights)

| Mechanism | Implementation |
|---|---|
| Two-Factor Auth | TOTP — enforced for Teacher and Admin |
| Brute-force protection | Failed-attempt lockout |
| Session security | Redis-backed sessions; secure cookies in production |
| Content Security Policy | Restricts inline scripts and external origins |
| HTTPS | Enforced in production (HSTS + SSL redirect) |
| Audit Logging | Logins, role changes, and sensitive actions |
| GDPR | Data export (JSON / CSV / Markdown) + account deletion |

---

## 👥 Team & My Contributions

Developed as a **team project** with **2 developers** and **1 tester**.

| Role | Person | Focus (in brief) |
|------|--------|------------------|
| Developer | [Yurii Leshko](https://github.com/YuriiLeshko) | Core product features across apps, notifications & Slack, Group Space, integrations, UI shell, tests/CI |
| Developer | [Ali Sulaiman](https://github.com/alitech19) | Platform ops & production on Render, PWA, dark mode & UI polish, analytics, email/Sentry, performance |
| Tester / QA | [Pema Tsering](https://github.com/lotushub) | Quality assurance, usability validation, and workflow documentation |

### My role
 
**Role:** Full-stack Developer

Within the team delivery, my work focused on:

- **Core learning modules** — implementing and iterating hub features across goals, tasks, workflows, resources, journal, reflections, habits, and cohort/admin management UI
- **Group Space** — custom project spaces, share panel / achievement snapshots, member management, and chat-related features (including Slack channel mirroring)
- **Notifications & Slack** — in-app notification centre, channel matrix and digests, personal Slack OAuth / DMs, and admin configuration moved into the app
- **Integrations** — Google Drive / Docs creation from chat, bug-report inbox, and related admin tooling
- **UI / UX shell** — Powercoders branding, grouped navigation, contextual help, list patterns, and dark-mode coverage for auth and hub pages
- **Engineering foundation** — Docker/Celery/CI setup, broad automated test suite and factories, and internal setup / deploy documentation

Platform hosting, analytics dashboard, PWA, and much of the production hardening were led by Ali; QA and usability validation by Pema.

---

## 🖼️ Screenshots

### Teacher dashboard

![Teacher dashboard](assets/dashboard.png)

*Teacher home — quick actions, missing-reflection alert, cohort stats, and a per-student progress table across workflows, goals, tasks, habits, and wellbeing.*

### Workflows

![Workflow detail](assets/workflows.png)

*Teacher-defined workflow with step progress (e.g. BeatBot team project), linked materials, and editable step management.*

### Goals & milestones

![Goal detail](assets/goals.png)

*Goal detail with enrollment overview, milestone checklist, linked materials, and structured teacher feedback.*

### Tasks

![Student tasks](assets/tasks.png)

*Staff view of student tasks — filters by student / type / status, individual and cohort assignments with priority and due dates.*

### Habits

![Habit tracking](assets/habits.png)

*Habit detail with weekly target, streak, day-by-day completion grid, and a teacher feedback form.*

### Reflections

![Weekly reflection](assets/reflection.png)

*Structured weekly reflection — expectations, final notes, emoji wellbeing check-in, and teacher feedback.*

### Group Space

![Group Space chat](assets/group_space.png)

*Group chat feed with shared task snapshots and Google Drive / resource cards alongside regular messages.*

### Resources

![Resources themes](assets/resources.png)

*Curated resource themes — personal, group, and themed material collections linked to workflows and goals.*

### Profile

![My Profile](assets/profile.png)

*Profile settings — display name and photo, role badge, security (password / 2FA), data export, and shortcuts to notifications.*

### Notification settings

![Notification settings](assets/notification-settings.png)

*Per-channel notification matrix (in-app, email, Slack), Slack connection status, and digest frequency controls.*

---

## 📦 Original project

| | |
|---|---|
| **Product** | Learning Journey Hub (PowerHUB) |
| **Organization** | [Powercoders](https://powercoders.org) |
| **Contact / Product Owner** | [Anu Ylänen](https://www.linkedin.com/in/anujohanna/) — [anu.ylanen@powercoders.org](mailto:anu.ylanen@powercoders.org) |

The original application repository is **private**. This repository is a **documentation-only portfolio case study** — it does not contain source code.

---

## Disclaimer

- Built for **Powercoders** as an educational / organizational platform.
- Delivered as a **team effort** (2 developers + 1 tester).
- This repository **does not claim sole ownership** of the entire application.
- All **team contributions** must be respected.
- Intended for **portfolio and hiring review** only.

---

<div align="center">

Built with ❤️ for **Powercoders** —
a coding bootcamp for **refugees and people with a migrant background** in Switzerland.

**{POWER.CODERS}**

</div>
