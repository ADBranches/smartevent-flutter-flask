# SmartEvent Flutter + Flask Architecture and Build Timeline

## Recommended Repository Name

`smartevent-flutter-flask`

## Working Monorepo Blueprint

```text
smartevent-flutter-flask/
├── mobile_app/
├── backend_api/
├── docs/
├── .gitignore
├── README.md
└── docker-compose.yml
```

## Planning Note

This blueprint assumes the project will be implemented with **Flutter for the mobile app** and **Flask for the backend API**, while still preserving the same user journeys, screen order, and interaction blueprint shown in the SmartEvent proposal and wireframe flows.

If your supervisor or rubric requires strict consistency with the original proposal wording, update the proposal section that currently mentions a native Android/Kotlin implementation so the final documentation and codebase agree.

---

# 1. Product Architecture Overview

## 1.1 Architecture Style

Use a **mobile-first client-server architecture**:

- **Flutter mobile client** for UI, navigation, state handling, and local session storage
- **Flask REST API** for authentication, event management, bookings, notifications, and organiser actions
- **PostgreSQL** for persistent structured data
- **JWT authentication** for secure login sessions

## 1.2 Why This Stack Fits SmartEvent

This stack is favorable because the project is highly driven by structured user flows:

- registration and login
- browse and search events
- open event details
- RSVP / booking
- manage bookings
- organiser event creation and editing
- notifications and profile management

Flutter will help you reproduce the wireframe flows faster, while Flask keeps the backend simple and modular enough for a student project.

## 1.3 Role-Based Experience

SmartEvent has two major user roles:

### Attendee
- browse events
- search and filter events
- open event details
- RSVP / book seat
- manage own bookings
- receive updates

### Organiser
- create events
- edit events
- publish events
- review event metrics
- notify attendees
- manage profile and settings

---

# 2. Wireframe-to-Feature Map

The attached wireframes naturally group into these modules.

## Module A — Access
- UF01 New User Registration Flow
- UF02 User Login Flow
- UF03 Forgot Password Flow

## Module B — Attendee Discovery
- UF04 Browse & Search Events Flow
- UF05 Filter & Sort Events Flow
- UF06 RSVP / Booking Flow
- UF07 My Bookings Management Flow

## Module C — Organiser Operations
- UF08 Create Event Flow
- UF09 Edit Event & Notify Attendees Flow
- UF11 Organiser Dashboard Review Flow

## Module D — Shared Support Features
- UF10 Notifications & Event Updates Flow
- UF12 Profile & Logout Flow

---

# 3. Screens List

## Core Screens
1. Splash Screen
2. Login Screen
3. Sign Up Screen
4. Forgot Password Screen
5. Home / Events Feed Screen
6. Search Results / Filtered Events Screen
7. Event Detail Screen
8. Booking Confirmation State / Sheet
9. My Bookings Screen
10. Create Event Screen
11. Edit Event Screen
12. My Events Screen
13. Organiser Dashboard Screen
14. Notifications Screen
15. Profile Screen
16. Settings Screen
17. Logout Confirmation Dialog

## Suggested Navigation Blueprint

### Entry Flow
- Splash
- Login
- Sign Up
- Forgot Password

### Attendee App Shell
Bottom navigation:
- Home
- My Bookings
- Notifications
- Profile

### Organiser App Shell
Bottom navigation:
- Dashboard
- My Events
- Create Event
- Notifications
- Profile

---

# 4. Recommended Folder Structure

## 4.1 Flutter Frontend Structure

```text
mobile_app/
├── android/
├── ios/
├── lib/
│   ├── app/
│   │   ├── app.dart
│   │   └── router/
│   │       ├── app_router.dart
│   │       └── route_names.dart
│   ├── core/
│   │   ├── config/
│   │   │   ├── app_env.dart
│   │   │   └── api_constants.dart
│   │   ├── constants/
│   │   │   ├── app_colors.dart
│   │   │   ├── app_strings.dart
│   │   │   └── app_spacing.dart
│   │   ├── theme/
│   │   │   ├── app_theme.dart
│   │   │   ├── app_text_styles.dart
│   │   │   └── input_decoration_theme.dart
│   │   ├── services/
│   │   │   ├── dio_client.dart
│   │   │   ├── token_storage_service.dart
│   │   │   └── local_notification_service.dart
│   │   ├── widgets/
│   │   │   ├── app_button.dart
│   │   │   ├── app_text_field.dart
│   │   │   ├── empty_state.dart
│   │   │   ├── loading_indicator.dart
│   │   │   ├── event_card.dart
│   │   │   └── app_snackbar.dart
│   │   └── utils/
│   │       ├── validators.dart
│   │       ├── date_formatter.dart
│   │       └── role_guard.dart
│   ├── features/
│   │   ├── splash/
│   │   ├── auth/
│   │   ├── events/
│   │   ├── bookings/
│   │   ├── organiser/
│   │   ├── notifications/
│   │   └── profile/
│   └── main.dart
├── pubspec.yaml
└── analysis_options.yaml
```

## 4.2 Flask Backend Structure

```text
backend_api/
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── extensions.py
│   ├── models/
│   │   ├── user.py
│   │   ├── event.py
│   │   ├── booking.py
│   │   └── notification.py
│   ├── schemas/
│   │   ├── auth_schema.py
│   │   ├── event_schema.py
│   │   ├── booking_schema.py
│   │   └── profile_schema.py
│   ├── routes/
│   │   ├── auth.py
│   │   ├── events.py
│   │   ├── bookings.py
│   │   ├── organiser.py
│   │   ├── notifications.py
│   │   └── profile.py
│   ├── services/
│   │   ├── auth_service.py
│   │   ├── event_service.py
│   │   ├── booking_service.py
│   │   ├── notification_service.py
│   │   └── organiser_service.py
│   └── utils/
│       ├── responses.py
│       ├── decorators.py
│       └── pagination.py
├── migrations/
├── tests/
│   ├── test_auth.py
│   ├── test_events.py
│   ├── test_bookings.py
│   └── test_profile.py
├── run.py
├── requirements.txt
└── .env.example
```

---

# 5. Database Schema

## 5.1 users

```text
id                UUID / Integer PK
full_name         VARCHAR(120) NOT NULL
email             VARCHAR(120) UNIQUE NOT NULL
password_hash     TEXT NOT NULL
role              VARCHAR(20) NOT NULL   -- attendee / organiser
phone_number      VARCHAR(20) NULL
profile_image     TEXT NULL
is_active         BOOLEAN DEFAULT TRUE
created_at        TIMESTAMP
updated_at        TIMESTAMP
```

## 5.2 events

```text
id                UUID / Integer PK
organiser_id      FK -> users.id
title             VARCHAR(150) NOT NULL
category          VARCHAR(80) NOT NULL
description       TEXT NOT NULL
venue             VARCHAR(180) NOT NULL
event_date        DATE NOT NULL
start_time        TIME NOT NULL
end_time          TIME NULL
capacity          INTEGER NULL
banner_image      TEXT NULL
status            VARCHAR(20) NOT NULL   -- draft / published / archived
is_public         BOOLEAN DEFAULT TRUE
created_at        TIMESTAMP
updated_at        TIMESTAMP
```

## 5.3 bookings

```text
id                UUID / Integer PK
user_id           FK -> users.id
event_id          FK -> events.id
booking_status    VARCHAR(20) NOT NULL   -- booked / cancelled / attended
booked_at         TIMESTAMP
updated_at        TIMESTAMP
```

## 5.4 notifications

```text
id                UUID / Integer PK
user_id           FK -> users.id
title             VARCHAR(150) NOT NULL
message           TEXT NOT NULL
type              VARCHAR(40) NOT NULL   -- booking / update / system
related_event_id  FK -> events.id NULL
is_read           BOOLEAN DEFAULT FALSE
created_at        TIMESTAMP
```

## 5.5 password_resets

```text
id                UUID / Integer PK
user_id           FK -> users.id
token             TEXT NOT NULL
expires_at        TIMESTAMP NOT NULL
used_at           TIMESTAMP NULL
created_at        TIMESTAMP
```

## 5.6 Useful Constraints
- one attendee should not book the same event twice unless previous booking was cancelled
- capacity validation should block booking when seats are full
- only organisers should create or edit events
- users should only edit their own profile

---

# 6. API Endpoints Blueprint

## 6.1 Authentication

```text
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/forgot-password
POST   /api/v1/auth/logout
GET    /api/v1/auth/me
```

## 6.2 Events

```text
GET    /api/v1/events
GET    /api/v1/events/<event_id>
GET    /api/v1/events/search
GET    /api/v1/events/categories
POST   /api/v1/events
PUT    /api/v1/events/<event_id>
PATCH  /api/v1/events/<event_id>/publish
PATCH  /api/v1/events/<event_id>/archive
DELETE /api/v1/events/<event_id>
```

## 6.3 Bookings / RSVP

```text
POST   /api/v1/bookings
GET    /api/v1/bookings/my
PATCH  /api/v1/bookings/<booking_id>/cancel
GET    /api/v1/events/<event_id>/attendees
```

## 6.4 Organiser Dashboard

```text
GET    /api/v1/organiser/dashboard
GET    /api/v1/organiser/events
GET    /api/v1/organiser/events/<event_id>/metrics
POST   /api/v1/organiser/events/<event_id>/notify
```

## 6.5 Notifications

```text
GET    /api/v1/notifications
PATCH  /api/v1/notifications/<notification_id>/read
PATCH  /api/v1/notifications/read-all
```

## 6.6 Profile

```text
GET    /api/v1/profile
PUT    /api/v1/profile
PATCH  /api/v1/profile/change-password
```

---

# 7. Build Timeline

## Timeline Summary

| Phase | Title | Duration |
|---|---|---:|
| 1 | Project Foundation and Workspace Setup | 3 days |
| 2 | App Shell, Theme, Routing, and Shared UI | 4 days |
| 3 | Authentication and Role Entry Flows | 5 days |
| 4 | Event Discovery, Search, Filter, and Details | 5 days |
| 5 | RSVP, Booking, and My Bookings | 4 days |
| 6 | Organiser Event Creation and Management | 6 days |
| 7 | Notifications, Profile, and Settings | 4 days |
| 8 | Testing, Seed Data, Documentation, and Deployment | 5 days |

Total recommended first implementation cycle: **36 days**

---

# 8. Phase-by-Phase File Population Plan

> Important rule for execution: each phase below lists the files to populate for that phase only. If a later phase needs to modify an older file, that file is listed under **Files to update in this phase** so work remains controlled and traceable.

## Phase 1 — Project Foundation and Workspace Setup

### Objectives
- create the repository and monorepo structure
- initialize Flutter and Flask projects
- configure environment files and dependency baselines
- prepare database, extensions, and application bootstrap
- define README and base run instructions

### Files to create and populate in this phase

#### Repository root
- `README.md`
- `.gitignore`
- `docker-compose.yml`

#### Frontend
- `mobile_app/pubspec.yaml`
- `mobile_app/analysis_options.yaml`
- `mobile_app/lib/main.dart`
- `mobile_app/lib/app/app.dart`
- `mobile_app/lib/core/config/app_env.dart`
- `mobile_app/lib/core/config/api_constants.dart`

#### Backend
- `backend_api/requirements.txt`
- `backend_api/run.py`
- `backend_api/.env.example`
- `backend_api/app/__init__.py`
- `backend_api/app/config.py`
- `backend_api/app/extensions.py`

#### Documentation
- `docs/architecture_overview.md`
- `docs/api_contract_draft.md`
- `docs/database_schema.md`

### Exit criteria
- both projects start successfully
- Flutter app runs to a placeholder screen
- Flask app exposes a working base route or health route
- PostgreSQL connection configuration is in place

---

## Phase 2 — App Shell, Theme, Routing, and Shared UI

### Objectives
- implement the SmartEvent design system
- create reusable widgets for forms, buttons, event cards, and feedback
- set up role-aware navigation structure
- prepare route names and guarded routing

### Files to create and populate in this phase

#### Frontend routing and shell
- `mobile_app/lib/app/router/app_router.dart`
- `mobile_app/lib/app/router/route_names.dart`

#### Frontend theme and constants
- `mobile_app/lib/core/constants/app_colors.dart`
- `mobile_app/lib/core/constants/app_strings.dart`
- `mobile_app/lib/core/constants/app_spacing.dart`
- `mobile_app/lib/core/theme/app_theme.dart`
- `mobile_app/lib/core/theme/app_text_styles.dart`
- `mobile_app/lib/core/theme/input_decoration_theme.dart`

#### Shared widgets and utilities
- `mobile_app/lib/core/widgets/app_button.dart`
- `mobile_app/lib/core/widgets/app_text_field.dart`
- `mobile_app/lib/core/widgets/empty_state.dart`
- `mobile_app/lib/core/widgets/loading_indicator.dart`
- `mobile_app/lib/core/widgets/event_card.dart`
- `mobile_app/lib/core/widgets/app_snackbar.dart`
- `mobile_app/lib/core/utils/validators.dart`
- `mobile_app/lib/core/utils/date_formatter.dart`
- `mobile_app/lib/core/utils/role_guard.dart`

#### Splash feature
- `mobile_app/lib/features/splash/presentation/pages/splash_screen.dart`

### Files to update in this phase
- `mobile_app/lib/app/app.dart`
- `mobile_app/lib/main.dart`

### Exit criteria
- app launches with theme applied
- router works
- splash screen displays correctly
- shared widgets are reusable and clean

---

## Phase 3 — Authentication and Role Entry Flows

### Objectives
- implement registration, login, forgot password, logout, and current-user session handling
- support role-based entry into attendee or organiser app shells
- connect Flutter auth screens to Flask auth endpoints

### Files to create and populate in this phase

#### Frontend auth data layer
- `mobile_app/lib/features/auth/data/models/auth_user_model.dart`
- `mobile_app/lib/features/auth/data/models/login_request_model.dart`
- `mobile_app/lib/features/auth/data/models/register_request_model.dart`
- `mobile_app/lib/features/auth/data/datasources/auth_remote_data_source.dart`
- `mobile_app/lib/features/auth/data/repositories/auth_repository_impl.dart`

#### Frontend auth domain layer
- `mobile_app/lib/features/auth/domain/entities/auth_user.dart`
- `mobile_app/lib/features/auth/domain/repositories/auth_repository.dart`
- `mobile_app/lib/features/auth/domain/usecases/login_user.dart`
- `mobile_app/lib/features/auth/domain/usecases/register_user.dart`
- `mobile_app/lib/features/auth/domain/usecases/get_current_user.dart`
- `mobile_app/lib/features/auth/domain/usecases/logout_user.dart`

#### Frontend auth presentation layer
- `mobile_app/lib/features/auth/presentation/providers/auth_provider.dart`
- `mobile_app/lib/features/auth/presentation/pages/login_screen.dart`
- `mobile_app/lib/features/auth/presentation/pages/signup_screen.dart`
- `mobile_app/lib/features/auth/presentation/pages/forgot_password_screen.dart`
- `mobile_app/lib/features/auth/presentation/widgets/role_selector.dart`

#### Frontend session service
- `mobile_app/lib/core/services/token_storage_service.dart`
- `mobile_app/lib/core/services/dio_client.dart`

#### Backend models and schemas
- `backend_api/app/models/user.py`
- `backend_api/app/schemas/auth_schema.py`
- `backend_api/app/services/auth_service.py`
- `backend_api/app/routes/auth.py`
- `backend_api/tests/test_auth.py`

### Files to update in this phase
- `backend_api/app/__init__.py`
- `backend_api/app/extensions.py`
- `mobile_app/lib/app/router/app_router.dart`

### Exit criteria
- new user can register
- returning user can log in
- role determines correct landing flow
- JWT session works
- forgot-password request endpoint responds successfully

---

## Phase 4 — Event Discovery, Search, Filter, and Details

### Objectives
- implement the attendee browsing experience
- display event feed as cards
- support keyword search and filtering
- provide event details matching the wireframe blueprint

### Files to create and populate in this phase

#### Frontend events data layer
- `mobile_app/lib/features/events/data/models/event_model.dart`
- `mobile_app/lib/features/events/data/models/event_filter_model.dart`
- `mobile_app/lib/features/events/data/datasources/events_remote_data_source.dart`
- `mobile_app/lib/features/events/data/repositories/events_repository_impl.dart`

#### Frontend events domain layer
- `mobile_app/lib/features/events/domain/entities/event.dart`
- `mobile_app/lib/features/events/domain/repositories/events_repository.dart`
- `mobile_app/lib/features/events/domain/usecases/get_events.dart`
- `mobile_app/lib/features/events/domain/usecases/search_events.dart`
- `mobile_app/lib/features/events/domain/usecases/get_event_detail.dart`

#### Frontend events presentation layer
- `mobile_app/lib/features/events/presentation/providers/events_provider.dart`
- `mobile_app/lib/features/events/presentation/pages/events_feed_screen.dart`
- `mobile_app/lib/features/events/presentation/pages/event_detail_screen.dart`
- `mobile_app/lib/features/events/presentation/widgets/search_bar_widget.dart`
- `mobile_app/lib/features/events/presentation/widgets/filter_bottom_sheet.dart`
- `mobile_app/lib/features/events/presentation/widgets/category_chip_list.dart`

#### Backend event files
- `backend_api/app/models/event.py`
- `backend_api/app/schemas/event_schema.py`
- `backend_api/app/services/event_service.py`
- `backend_api/app/routes/events.py`
- `backend_api/tests/test_events.py`

### Files to update in this phase
- `mobile_app/lib/app/router/app_router.dart`
- `mobile_app/lib/core/widgets/event_card.dart`
- `backend_api/app/__init__.py`

### Exit criteria
- attendee can browse all published events
- search returns filtered results
- filter by category or date works
- event detail opens with complete information

---

## Phase 5 — RSVP, Booking, and My Bookings

### Objectives
- implement booking actions and confirmation flows
- separate upcoming and past bookings
- support booking cancellation
- enforce capacity rules on the backend

### Files to create and populate in this phase

#### Frontend bookings data layer
- `mobile_app/lib/features/bookings/data/models/booking_model.dart`
- `mobile_app/lib/features/bookings/data/datasources/bookings_remote_data_source.dart`
- `mobile_app/lib/features/bookings/data/repositories/bookings_repository_impl.dart`

#### Frontend bookings domain layer
- `mobile_app/lib/features/bookings/domain/entities/booking.dart`
- `mobile_app/lib/features/bookings/domain/repositories/bookings_repository.dart`
- `mobile_app/lib/features/bookings/domain/usecases/create_booking.dart`
- `mobile_app/lib/features/bookings/domain/usecases/get_my_bookings.dart`
- `mobile_app/lib/features/bookings/domain/usecases/cancel_booking.dart`

#### Frontend bookings presentation layer
- `mobile_app/lib/features/bookings/presentation/providers/bookings_provider.dart`
- `mobile_app/lib/features/bookings/presentation/pages/my_bookings_screen.dart`
- `mobile_app/lib/features/bookings/presentation/widgets/booking_tile.dart`
- `mobile_app/lib/features/bookings/presentation/widgets/booking_status_badge.dart`

#### Backend booking files
- `backend_api/app/models/booking.py`
- `backend_api/app/schemas/booking_schema.py`
- `backend_api/app/services/booking_service.py`
- `backend_api/app/routes/bookings.py`
- `backend_api/tests/test_bookings.py`

### Files to update in this phase
- `mobile_app/lib/features/events/presentation/pages/event_detail_screen.dart`
- `backend_api/app/models/event.py`
- `backend_api/app/__init__.py`

### Exit criteria
- user can book an event
- duplicate bookings are blocked
- full events reject new bookings
- My Bookings displays upcoming and past sections
- cancel booking works correctly

---

## Phase 6 — Organiser Event Creation and Management

### Objectives
- implement organiser-only event creation and editing
- support draft and published event states
- allow attendee notifications after edits
- surface organiser metrics and management shortcuts

### Files to create and populate in this phase

#### Frontend organiser data layer
- `mobile_app/lib/features/organiser/data/models/organiser_dashboard_model.dart`
- `mobile_app/lib/features/organiser/data/datasources/organiser_remote_data_source.dart`
- `mobile_app/lib/features/organiser/data/repositories/organiser_repository_impl.dart`

#### Frontend organiser domain layer
- `mobile_app/lib/features/organiser/domain/entities/organiser_dashboard.dart`
- `mobile_app/lib/features/organiser/domain/repositories/organiser_repository.dart`
- `mobile_app/lib/features/organiser/domain/usecases/create_event.dart`
- `mobile_app/lib/features/organiser/domain/usecases/update_event.dart`
- `mobile_app/lib/features/organiser/domain/usecases/get_my_events.dart`
- `mobile_app/lib/features/organiser/domain/usecases/get_dashboard_summary.dart`
- `mobile_app/lib/features/organiser/domain/usecases/notify_attendees.dart`

#### Frontend organiser presentation layer
- `mobile_app/lib/features/organiser/presentation/providers/organiser_provider.dart`
- `mobile_app/lib/features/organiser/presentation/pages/create_event_screen.dart`
- `mobile_app/lib/features/organiser/presentation/pages/edit_event_screen.dart`
- `mobile_app/lib/features/organiser/presentation/pages/my_events_screen.dart`
- `mobile_app/lib/features/organiser/presentation/pages/organiser_dashboard_screen.dart`
- `mobile_app/lib/features/organiser/presentation/widgets/event_form.dart`
- `mobile_app/lib/features/organiser/presentation/widgets/dashboard_metric_card.dart`
- `mobile_app/lib/features/organiser/presentation/widgets/my_event_tile.dart`

#### Backend organiser files
- `backend_api/app/services/organiser_service.py`
- `backend_api/app/routes/organiser.py`

### Files to update in this phase
- `backend_api/app/routes/events.py`
- `backend_api/app/services/event_service.py`
- `backend_api/app/models/event.py`
- `mobile_app/lib/app/router/app_router.dart`
- `mobile_app/lib/features/events/data/models/event_model.dart`

### Exit criteria
- organiser can create draft and published events
- organiser can edit existing events
- organiser can view own events
- organiser dashboard shows summary metrics
- attendee update notification trigger works

---

## Phase 7 — Notifications, Profile, and Settings

### Objectives
- implement in-app notifications
- provide profile editing and settings management
- support logout and session cleanup

### Files to create and populate in this phase

#### Frontend notifications
- `mobile_app/lib/features/notifications/data/models/notification_model.dart`
- `mobile_app/lib/features/notifications/data/datasources/notifications_remote_data_source.dart`
- `mobile_app/lib/features/notifications/data/repositories/notifications_repository_impl.dart`
- `mobile_app/lib/features/notifications/domain/entities/app_notification.dart`
- `mobile_app/lib/features/notifications/domain/repositories/notifications_repository.dart`
- `mobile_app/lib/features/notifications/domain/usecases/get_notifications.dart`
- `mobile_app/lib/features/notifications/domain/usecases/mark_notification_read.dart`
- `mobile_app/lib/features/notifications/presentation/providers/notifications_provider.dart`
- `mobile_app/lib/features/notifications/presentation/pages/notifications_screen.dart`
- `mobile_app/lib/features/notifications/presentation/widgets/notification_tile.dart`

#### Frontend profile
- `mobile_app/lib/features/profile/data/models/profile_model.dart`
- `mobile_app/lib/features/profile/data/datasources/profile_remote_data_source.dart`
- `mobile_app/lib/features/profile/data/repositories/profile_repository_impl.dart`
- `mobile_app/lib/features/profile/domain/entities/profile.dart`
- `mobile_app/lib/features/profile/domain/repositories/profile_repository.dart`
- `mobile_app/lib/features/profile/domain/usecases/get_profile.dart`
- `mobile_app/lib/features/profile/domain/usecases/update_profile.dart`
- `mobile_app/lib/features/profile/domain/usecases/change_password.dart`
- `mobile_app/lib/features/profile/presentation/providers/profile_provider.dart`
- `mobile_app/lib/features/profile/presentation/pages/profile_screen.dart`
- `mobile_app/lib/features/profile/presentation/pages/settings_screen.dart`
- `mobile_app/lib/features/profile/presentation/widgets/profile_header.dart`

#### Frontend services
- `mobile_app/lib/core/services/local_notification_service.dart`

#### Backend files
- `backend_api/app/models/notification.py`
- `backend_api/app/schemas/profile_schema.py`
- `backend_api/app/services/notification_service.py`
- `backend_api/app/routes/notifications.py`
- `backend_api/app/routes/profile.py`
- `backend_api/tests/test_profile.py`

### Files to update in this phase
- `backend_api/app/models/user.py`
- `backend_api/app/__init__.py`
- `mobile_app/lib/app/router/app_router.dart`
- `mobile_app/lib/features/auth/presentation/providers/auth_provider.dart`

### Exit criteria
- notifications list loads successfully
- user can mark notifications as read
- profile updates are saved
- password change works
- logout clears session and returns to login

---

## Phase 8 — Testing, Seed Data, Documentation, and Deployment

### Objectives
- finalize test coverage for critical flows
- seed realistic demo data
- document setup, API usage, and architecture
- prepare APK and deploy backend

### Files to create and populate in this phase

#### Backend tests and utilities
- `backend_api/tests/conftest.py`
- `backend_api/tests/test_notifications.py`
- `backend_api/tests/test_organiser.py`
- `backend_api/app/utils/responses.py`
- `backend_api/app/utils/decorators.py`
- `backend_api/app/utils/pagination.py`

#### Documentation
- `docs/setup_guide.md`
- `docs/frontend_structure.md`
- `docs/backend_structure.md`
- `docs/testing_checklist.md`
- `docs/postman_collection.md`
- `docs/deployment_guide.md`

#### DevOps / deployment
- `backend_api/Dockerfile`
- `mobile_app/.env.example`
- `.github/workflows/backend_ci.yml`
- `.github/workflows/flutter_ci.yml`

### Files to update in this phase
- `README.md`
- `backend_api/requirements.txt`
- `backend_api/run.py`
- `docker-compose.yml`

### Exit criteria
- all major flows tested
- seed data available for demo
- backend can be deployed
- mobile app builds successfully
- README explains full project setup and execution

---

# 9. Recommended Build Order of Screens

Implement screens in this exact order so dependencies stay simple:

1. Splash Screen
2. Login Screen
3. Sign Up Screen
4. Forgot Password Screen
5. Events Feed Screen
6. Event Detail Screen
7. My Bookings Screen
8. Create Event Screen
9. My Events Screen
10. Edit Event Screen
11. Organiser Dashboard Screen
12. Notifications Screen
13. Profile Screen
14. Settings Screen

---

# 10. Recommended Build Order of Backend Features

1. app bootstrap and config
2. auth and JWT
3. user model and roles
4. events CRUD
5. bookings / RSVP
6. organiser dashboard endpoints
7. notifications
8. profile and settings
9. tests and deployment

---

# 11. Recommended Packages

## Flutter
- `flutter_riverpod`
- `go_router`
- `dio`
- `equatable`
- `shared_preferences`
- `intl`
- `flutter_local_notifications`

## Flask
- `Flask`
- `Flask-SQLAlchemy`
- `Flask-Migrate`
- `Flask-JWT-Extended`
- `Flask-CORS`
- `marshmallow`
- `psycopg2-binary`
- `python-dotenv`
- `pytest`

---

# 12. Final Recommendation

The best practical path is to keep the blueprint exactly as the wireframes show, but implement it in a cleaner and more scalable way using:

- **Flutter** for the mobile interface
- **Flask** for the API
- **PostgreSQL** for persistence
- **JWT** for authentication

This gives you a professional student project structure, clear phase boundaries, controlled file population, and a build path that is realistic to complete without overengineering the first version.
