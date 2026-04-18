# SmartEvent Kotlin + Flask Architecture and Build Timeline

## Revised From the Original Plan

This document is a revised version of the earlier **SmartEvent Flutter + Flask Architecture and Build Timeline**, now updated to use a **native Android mobile app built with Kotlin** instead of Flutter, while preserving the same product flows, user journeys, wireframe order, backend direction, and overall build logic from the original plan.

## Recommended Repository Name

`smartevent-kotlin-flask`

## Working Monorepo Blueprint

```text
smartevent-kotlin-flask/
├── mobile_android/
├── backend_api/
├── docs/
├── .gitignore
├── README.md
└── docker-compose.yml
```

## Planning Note

This blueprint assumes the project will be implemented with:

- **Kotlin** for the native Android mobile application
- **Jetpack Compose** for Android UI
- **Flask** for the backend REST API
- **PostgreSQL** for persistence
- **JWT authentication** for secure session handling

This revision removes Flutter completely from the implementation plan.

If your proposal or earlier draft still mentions **Flutter**, update that wording so the final report, repository structure, screenshots, and implementation stack remain fully consistent.

---

# 1. Product Architecture Overview

## 1.1 Architecture Style

Use a **mobile-first client-server architecture**:

- **Native Android client** built with **Kotlin + Jetpack Compose**
- **Flask REST API** for authentication, events, bookings, organiser actions, notifications, and profile management
- **PostgreSQL** for structured persistent storage
- **JWT authentication** for mobile session security

## 1.2 Why Kotlin + Flask Fits SmartEvent

This stack is favorable for SmartEvent because:

- the project is strongly driven by mobile user flows
- you already know Android device testing and ADB better on native Android
- Kotlin gives you direct access to Android capabilities without cross-platform tooling overhead
- Jetpack Compose allows faster UI implementation while still staying fully native
- Flask keeps the backend simple, modular, and realistic for a student project

## 1.3 Role-Based Experience

SmartEvent has two major user roles.

### Attendee
- browse events
- search and filter events
- open event details
- RSVP / book seat
- manage own bookings
- receive event updates

### Organiser
- create events
- edit events
- publish events
- review event metrics
- notify attendees
- manage profile and settings

---

# 2. Primary Implementation Languages and Technologies

## Mobile App
- **Kotlin** — main Android application language
- **Jetpack Compose** — UI toolkit for Android screens
- **Kotlin Coroutines** — asynchronous work
- **StateFlow / ViewModel** — presentation state handling
- **Retrofit + OkHttp** — API networking
- **Moshi or Gson** — JSON serialization
- **DataStore** — token/session persistence
- **Hilt** — dependency injection
- **Material 3** — Android design system

## Backend
- **Python** — backend implementation language
- **Flask** — REST API framework
- **SQLAlchemy** — ORM
- **Marshmallow** — request/response validation
- **PostgreSQL** — relational database

## Dev and Build Support
- **Gradle Kotlin DSL** (`.kts`) — Android build configuration
- **Docker Compose** — local service orchestration if needed
- **Pytest** — backend testing
- **JUnit / Android test libraries** — Android tests

---

# 3. Wireframe-to-Feature Map

The original wireframes still map cleanly to the same feature groups.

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

# 4. Screens List

## Core Screens
1. Splash Screen
2. Login Screen
3. Sign Up Screen
4. Forgot Password Screen
5. Home / Events Feed Screen
6. Search Results / Filtered Events Screen
7. Event Detail Screen
8. Booking Confirmation State / Dialog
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

# 5. Recommended Folder Structure

## 5.1 Android Frontend Structure

```text
mobile_android/
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/smartevent/mobile/
│       │   │   ├── SmartEventApp.kt
│       │   │   ├── MainActivity.kt
│       │   │   ├── navigation/
│       │   │   │   ├── AppNavGraph.kt
│       │   │   │   ├── Routes.kt
│       │   │   │   └── BottomNavItem.kt
│       │   │   ├── core/
│       │   │   │   ├── constants/
│       │   │   │   ├── network/
│       │   │   │   ├── datastore/
│       │   │   │   ├── di/
│       │   │   │   ├── common/
│       │   │   │   └── utils/
│       │   │   ├── data/
│       │   │   │   ├── remote/
│       │   │   │   ├── local/
│       │   │   │   └── repository/
│       │   │   ├── domain/
│       │   │   │   ├── model/
│       │   │   │   ├── repository/
│       │   │   │   └── usecase/
│       │   │   ├── ui/
│       │   │   │   └── theme/
│       │   │   └── features/
│       │   │       ├── splash/
│       │   │       ├── auth/
│       │   │       ├── events/
│       │   │       ├── bookings/
│       │   │       ├── organiser/
│       │   │       ├── notifications/
│       │   │       └── profile/
│       │   └── res/
│       │       ├── drawable/
│       │       ├── mipmap/
│       │       ├── values/
│       │       └── xml/
│       ├── test/
│       └── androidTest/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── local.properties
```

## 5.2 Flask Backend Structure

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

# 6. Database Schema

## 6.1 users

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

## 6.2 events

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

## 6.3 bookings

```text
id                UUID / Integer PK
user_id           FK -> users.id
event_id          FK -> events.id
booking_status    VARCHAR(20) NOT NULL   -- booked / cancelled / attended
booked_at         TIMESTAMP
updated_at        TIMESTAMP
```

## 6.4 notifications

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

## 6.5 password_resets

```text
id                UUID / Integer PK
user_id           FK -> users.id
token             TEXT NOT NULL
expires_at        TIMESTAMP NOT NULL
used_at           TIMESTAMP NULL
created_at        TIMESTAMP
```

## 6.6 Useful Constraints
- one attendee should not book the same event twice unless the previous booking was cancelled
- capacity validation should block booking when seats are full
- only organisers should create or edit events
- users should only edit their own profile

---

# 7. API Endpoints Blueprint

## 7.1 Authentication

```text
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/forgot-password
POST   /api/v1/auth/logout
GET    /api/v1/auth/me
```

## 7.2 Events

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

## 7.3 Bookings / RSVP

```text
POST   /api/v1/bookings
GET    /api/v1/bookings/my
PATCH  /api/v1/bookings/<booking_id>/cancel
GET    /api/v1/events/<event_id>/attendees
```

## 7.4 Organiser Dashboard

```text
GET    /api/v1/organiser/dashboard
GET    /api/v1/organiser/events
GET    /api/v1/organiser/events/<event_id>/metrics
POST   /api/v1/organiser/events/<event_id>/notify
```

## 7.5 Notifications

```text
GET    /api/v1/notifications
PATCH  /api/v1/notifications/<notification_id>/read
PATCH  /api/v1/notifications/read-all
```

## 7.6 Profile

```text
GET    /api/v1/profile
PUT    /api/v1/profile
PATCH  /api/v1/profile/change-password
```

---

# 8. Build Timeline

## Timeline Summary

| Phase | Title | Duration |
|---|---|---:|
| 1 | Project Foundation and Workspace Setup | 3 days |
| 2 | Android App Shell, Theme, Navigation, and Shared UI | 4 days |
| 3 | Authentication and Role Entry Flows | 5 days |
| 4 | Event Discovery, Search, Filter, and Details | 5 days |
| 5 | RSVP, Booking, and My Bookings | 4 days |
| 6 | Organiser Event Creation and Management | 6 days |
| 7 | Notifications, Profile, and Settings | 4 days |
| 8 | Testing, Seed Data, Documentation, and Deployment | 5 days |

Total recommended first implementation cycle: **36 days**

---

# 9. Phase-by-Phase File Population Plan

> Important rule for execution: each phase below lists the files to populate for that phase only. If a later phase needs to modify an older file, that file is listed under **Files to update in this phase** so work stays controlled and traceable.

## Phase 1 — Project Foundation and Workspace Setup

### Objectives
- create the repository and monorepo structure
- initialize Kotlin Android and Flask projects
- configure Android Gradle setup and environment baselines
- prepare backend bootstrap and database configuration
- define README and run instructions

### Files to create and populate in this phase

#### Repository root
- `README.md`
- `.gitignore`
- `docker-compose.yml`

#### Android frontend
- `mobile_android/settings.gradle.kts`
- `mobile_android/build.gradle.kts`
- `mobile_android/gradle.properties`
- `mobile_android/app/build.gradle.kts`
- `mobile_android/app/src/main/AndroidManifest.xml`
- `mobile_android/app/src/main/java/com/smartevent/mobile/SmartEventApp.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/MainActivity.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/ui/theme/Color.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/ui/theme/Theme.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/ui/theme/Type.kt`
- `mobile_android/app/src/main/res/values/strings.xml`
- `mobile_android/app/src/main/res/values/themes.xml`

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
- Android project opens successfully in Android Studio
- app builds and launches a placeholder screen on a physical Android device
- Flask app starts successfully
- PostgreSQL connection configuration is in place

---

## Phase 2 — Android App Shell, Theme, Navigation, and Shared UI

### Objectives
- implement the SmartEvent Android design system
- create reusable Compose components
- set up role-aware navigation structure
- prepare route constants and guarded navigation helpers

### Files to create and populate in this phase

#### Navigation and app shell
- `mobile_android/app/src/main/java/com/smartevent/mobile/navigation/Routes.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/navigation/BottomNavItem.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/navigation/AppNavGraph.kt`

#### Core constants and utils
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/constants/AppConstants.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/constants/AppStrings.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/utils/Validators.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/utils/DateFormatter.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/utils/RoleGuard.kt`

#### Shared UI components
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/common/AppButton.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/common/AppTextField.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/common/EmptyState.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/common/LoadingIndicator.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/common/EventCard.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/common/AppSnackbar.kt`

#### Splash feature
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/splash/SplashScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/splash/SplashViewModel.kt`

### Files to update in this phase
- `mobile_android/app/src/main/java/com/smartevent/mobile/MainActivity.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/ui/theme/Theme.kt`

### Exit criteria
- app launches with theme applied
- navigation graph works
- splash screen displays correctly
- shared components are reusable and clean

---

## Phase 3 — Authentication and Role Entry Flows

### Objectives
- implement registration, login, forgot password, logout, and current-user session handling
- support role-based entry into attendee or organiser app shells
- connect Android auth screens to Flask auth endpoints

### Files to create and populate in this phase

#### Android data layer
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/api/AuthApiService.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/dto/LoginRequestDto.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/dto/RegisterRequestDto.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/dto/AuthUserDto.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/repository/AuthRepositoryImpl.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/datastore/SessionPreferences.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/network/ApiConstants.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/network/NetworkModule.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/di/AppModule.kt`

#### Android domain layer
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/model/AuthUser.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/repository/AuthRepository.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/LoginUserUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/RegisterUserUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/GetCurrentUserUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/LogoutUserUseCase.kt`

#### Android presentation layer
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/auth/LoginScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/auth/SignupScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/auth/ForgotPasswordScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/auth/AuthViewModel.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/auth/RoleSelector.kt`

#### Backend files
- `backend_api/app/models/user.py`
- `backend_api/app/schemas/auth_schema.py`
- `backend_api/app/services/auth_service.py`
- `backend_api/app/routes/auth.py`
- `backend_api/tests/test_auth.py`

### Files to update in this phase
- `mobile_android/app/src/main/java/com/smartevent/mobile/navigation/AppNavGraph.kt`
- `backend_api/app/__init__.py`
- `backend_api/app/extensions.py`

### Exit criteria
- new user can register
- returning user can log in
- role determines the correct landing flow
- JWT session works
- forgot-password request endpoint responds successfully

---

## Phase 4 — Event Discovery, Search, Filter, and Details

### Objectives
- implement the attendee browsing experience
- display the event feed as cards
- support keyword search and filtering
- provide event details matching the wireframe blueprint

### Files to create and populate in this phase

#### Android data layer
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/api/EventsApiService.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/dto/EventDto.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/dto/EventFilterDto.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/repository/EventsRepositoryImpl.kt`

#### Android domain layer
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/model/Event.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/repository/EventsRepository.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/GetEventsUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/SearchEventsUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/GetEventDetailUseCase.kt`

#### Android presentation layer
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/events/EventsFeedScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/events/EventDetailScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/events/EventsViewModel.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/events/SearchBarWidget.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/events/FilterBottomSheet.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/events/CategoryChipList.kt`

#### Backend files
- `backend_api/app/models/event.py`
- `backend_api/app/schemas/event_schema.py`
- `backend_api/app/services/event_service.py`
- `backend_api/app/routes/events.py`
- `backend_api/tests/test_events.py`

### Files to update in this phase
- `mobile_android/app/src/main/java/com/smartevent/mobile/navigation/AppNavGraph.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/core/common/EventCard.kt`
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

#### Android data layer
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/api/BookingsApiService.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/dto/BookingDto.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/repository/BookingsRepositoryImpl.kt`

#### Android domain layer
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/model/Booking.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/repository/BookingsRepository.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/CreateBookingUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/GetMyBookingsUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/CancelBookingUseCase.kt`

#### Android presentation layer
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/bookings/MyBookingsScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/bookings/BookingsViewModel.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/bookings/BookingTile.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/bookings/BookingStatusBadge.kt`

#### Backend files
- `backend_api/app/models/booking.py`
- `backend_api/app/schemas/booking_schema.py`
- `backend_api/app/services/booking_service.py`
- `backend_api/app/routes/bookings.py`
- `backend_api/tests/test_bookings.py`

### Files to update in this phase
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/events/EventDetailScreen.kt`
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

#### Android data layer
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/api/OrganiserApiService.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/dto/OrganiserDashboardDto.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/repository/OrganiserRepositoryImpl.kt`

#### Android domain layer
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/model/OrganiserDashboard.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/repository/OrganiserRepository.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/CreateEventUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/UpdateEventUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/GetMyEventsUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/GetDashboardSummaryUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/NotifyAttendeesUseCase.kt`

#### Android presentation layer
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/organiser/CreateEventScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/organiser/EditEventScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/organiser/MyEventsScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/organiser/OrganiserDashboardScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/organiser/OrganiserViewModel.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/organiser/EventForm.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/organiser/DashboardMetricCard.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/organiser/MyEventTile.kt`

#### Backend files
- `backend_api/app/services/organiser_service.py`
- `backend_api/app/routes/organiser.py`

### Files to update in this phase
- `backend_api/app/routes/events.py`
- `backend_api/app/services/event_service.py`
- `backend_api/app/models/event.py`
- `mobile_android/app/src/main/java/com/smartevent/mobile/navigation/AppNavGraph.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/dto/EventDto.kt`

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

#### Android notifications
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/api/NotificationsApiService.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/dto/NotificationDto.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/repository/NotificationsRepositoryImpl.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/model/AppNotification.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/repository/NotificationsRepository.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/GetNotificationsUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/MarkNotificationReadUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/notifications/NotificationsScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/notifications/NotificationsViewModel.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/notifications/NotificationTile.kt`

#### Android profile
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/api/ProfileApiService.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/remote/dto/ProfileDto.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/data/repository/ProfileRepositoryImpl.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/model/Profile.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/repository/ProfileRepository.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/GetProfileUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/UpdateProfileUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/domain/usecase/ChangePasswordUseCase.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/profile/ProfileScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/profile/SettingsScreen.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/profile/ProfileViewModel.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/profile/ProfileHeader.kt`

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
- `mobile_android/app/src/main/java/com/smartevent/mobile/navigation/AppNavGraph.kt`
- `mobile_android/app/src/main/java/com/smartevent/mobile/features/auth/AuthViewModel.kt`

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

#### Android tests and config
- `mobile_android/app/src/test/java/com/smartevent/mobile/AuthViewModelTest.kt`
- `mobile_android/app/src/test/java/com/smartevent/mobile/EventsViewModelTest.kt`
- `mobile_android/app/src/androidTest/java/com/smartevent/mobile/LoginScreenTest.kt`
- `mobile_android/app/src/androidTest/java/com/smartevent/mobile/EventsFeedScreenTest.kt`
- `mobile_android/app/proguard-rules.pro`

#### Documentation
- `docs/setup_guide.md`
- `docs/android_structure.md`
- `docs/backend_structure.md`
- `docs/testing_checklist.md`
- `docs/postman_collection.md`
- `docs/deployment_guide.md`

#### DevOps / deployment
- `backend_api/Dockerfile`
- `.github/workflows/backend_ci.yml`
- `.github/workflows/android_ci.yml`

### Files to update in this phase
- `README.md`
- `backend_api/requirements.txt`
- `backend_api/run.py`
- `docker-compose.yml`
- `mobile_android/app/build.gradle.kts`

### Exit criteria
- all major flows are tested
- seed data is available for demo
- backend can be deployed
- Android app builds successfully as a debug and release candidate build
- README explains full project setup and execution

---

# 10. Recommended Build Order of Screens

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

# 11. Recommended Build Order of Backend Features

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

# 12. Recommended Android Libraries and Backend Packages

## Android
- `androidx.navigation:navigation-compose`
- `androidx.lifecycle:lifecycle-viewmodel-compose`
- `androidx.lifecycle:lifecycle-runtime-ktx`
- `org.jetbrains.kotlinx:kotlinx-coroutines-android`
- `com.squareup.retrofit2:retrofit`
- `com.squareup.okhttp3:okhttp`
- `com.squareup.okhttp3:logging-interceptor`
- `androidx.datastore:datastore-preferences`
- `com.google.dagger:hilt-android`
- `androidx.hilt:hilt-navigation-compose`
- `androidx.compose.material3:material3`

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

# 13. Final Recommendation

The best practical path for this SmartEvent project is to keep the same wireframe blueprint and user journeys, but implement them using:

- **Kotlin** for the Android mobile application
- **Jetpack Compose** for the UI
- **Flask** for the API
- **PostgreSQL** for persistence
- **JWT** for authentication

This direction removes the Flutter setup friction, aligns with a native Android workflow, fits your current device-testing comfort better, and still gives you a professional student-project architecture with clear phase boundaries and controlled file population.
