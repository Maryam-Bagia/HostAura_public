<div align="center">

<img src="assets/images/hostAura_logo.png" alt="HostAura Logo" width="128" height="128" style="border-radius: 24px;" />

# HostAura

### *Managing more, Stressing less.*

**A full-stack, role-based Hostel Management Platform built for the Girls' Hostel at Government Polytechnic for Girls, Surat.**

<br/>

[![Flutter](https://img.shields.io/badge/Flutter-Cross--Platform-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%5E3.13.2-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Supabase](https://img.shields.io/badge/Supabase-Auth%20%C2%B7%20RLS%20%C2%B7%20Edge-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Relational%20DB-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Firebase](https://img.shields.io/badge/Firebase-FCM%20Push-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)

![Platform](https://img.shields.io/badge/Platforms-Android%20%C2%B7%20Web%20%C2%B7%20iOS-1B365D?style=flat-square)
![Institution](https://img.shields.io/badge/Built%20For-GPG%20Surat%20Hostel-5C768D?style=flat-square)
![Capacity](https://img.shields.io/badge/Scale-5%20Floors%20%C2%B7%2060%20Rooms%20%C2%B7%20180%20Beds-87A987?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.0.0%2B1-172B42?style=flat-square)

<br/>

[Overview](#-overview) · [Core Modules](#-core-modules) · [Screenshots](#-visual-walkthrough) · [Architecture](#%EF%B8%8F-system-architecture) · [Database & Security](#-database-schema--security) · [Getting Started](#%EF%B8%8F-getting-started) · [Team](#-team--institution)

</div>

---

## 📖 Overview

Running a college hostel involves daily coordination across room occupancy, evening roll calls, out-pass verification, maintenance tickets, staff incumbency, and campus notices. Traditional paper registers—movement logbooks, Form 1801 home leave slips, and manual attendance sheets—create delays, fragmented records, and avoidable administrative overhead.

**HostAura** digitizes these workflows into one centralized, responsive **Flutter + Supabase** application tailored to the real operational rules of the **Girls' Hostel at Government Polytechnic for Girls (GPG), Surat** (5 floors · 12 rooms per floor · 3 beds per room · 180-bed capacity).

> **One unified codebase — three strictly isolated portals:**
> **Administrators** govern occupancy, audits, and official warden appointments from a desktop-ready workspace; **Wardens** manage daily roll calls, student onboarding, leave approvals, and maintenance progress on mobile; and **Students** check in, apply for structured leave, report room issues, and receive real-time floor-targeted alerts.

---

## ✨ Why HostAura?

| Pillar | What HostAura Delivers |
|---|---|
| 🏛️ **Built for Real Campus Operations** | Modeled directly on GPG Surat hostel protocols—including 5:00 PM & 7:00 PM evening sessions, Form 1801 home leave undertakings, 15–20 minute short-leave logbooks, and annual warden appointment orders. |
| 🔐 **Defense-in-Depth Security** | Enforces PostgreSQL **Row Level Security (RLS)**, server-side student provisioning via Supabase Edge Functions, appointment-order verification for warden signup, and IST server-time guards against future-dated attendance. |
| 📱 **Responsive Cross-Platform UI** | Adaptive layouts engineered for both **Android mobile** (Warden & Student workflows) and **Web / Desktop** (Admin operations console) from a single Flutter codebase. |
| 🔔 **Real-Time Alerts + FCM Push** | Persistent in-app notifications backed by `public.notifications` + Supabase Realtime, paired with webhook-driven **Firebase Cloud Messaging (FCM v1)** push delivery. |
| 🧭 **Clean Role Separation** | Every authenticated session passes through `SessionGate`, routing strictly to `AdminShell`, `WardenShell`, or `StudentShell` based on verified `profiles.role`. |

---

## 🚀 Core Modules

### ⚙️ 1. Admin Portal (`AdminShell`) — *Governance, Occupancy & Audit*
Designed with a persistent desktop sidebar and responsive mobile drawer for hostel administrators and institutional leadership:

- **Executive KPI Dashboard:** Real-time metrics for *Total Students*, *Total Rooms (60 across 5 floors)*, *Occupied Rooms*, *Available Rooms*, and *Overall Bed Occupancy % (of 180 beds)*.
- **5-Floor & 3-Bed Slot Explorer:** Drill down from Floor 1–5 into all 12 rooms per floor (`101–112` through `501–512`) and inspect individual 3-bed occupancy slots (`Available`, `Partially Occupied`, `Full`) linked directly to resident profiles.
- **Student Directory & Detailed Records:** Search and filter by name, enrollment/admission number, department, semester, or guardian; inspect personal, academic (SPI, backlog count, class coordinator), hostel allocation, and guardian details.
- **Strictly Read-Only Attendance Audit:** Inspect daily attendance records across *Evening 1 (5:00 PM)* and *Evening 2 (7:00 PM)* filtered by date, floor, and status (`Present`, `Absent`, `Excused`)—while preserving separation of duties so only wardens modify attendance.
- **Warden Management & Annual Incumbency Chart:** Issue official **Warden Appointment Order Numbers** (e.g., `GPG/HOSTEL/2026/22`) for up to 2 warden slots per academic year, track `Awaiting Signup` vs. `Active Warden` status, and maintain historical incumbency records.
- **Targeted Notice Board & Notifications:** Publish notices scoped to *Everyone*, *Students Only*, *Hostel Staff Only*, or *Floor 1–5 Students*, with an *Important* highlight flag.
- **Profile & Preferences:** Avatar upload, password management, notification toggles, and secure sign-out.

### 🛡️ 2. Warden Portal (`WardenShell`) — *Daily Operations & Student Care*
Built for rapid on-the-ground execution on mobile and tablet devices:

- **Operations Dashboard:** Live greeting header, resident counts, pending leave counter, active maintenance counter, and progress bars for today's *Evening 1 (5:00 PM)* and *Evening 2 (7:00 PM)* roll calls.
- **6-Step Student Registration Wizard:** Guided onboarding across **Personal → Academic → Hostel → Family → Documents → Review**, invoking the `provision-student` Edge Function to securely hash initial credentials and provision Auth + Profile + Student records atomically.
- **Active & Previous Student Directory:** Search residents, filter allocated rooms, view full student forms, edit details, or archive departing students.
- **Structured Leave Review:** Filter by status (`Pending`, `Approved`, `Rejected`, `All`) and category (*Permanent Hostel Leave*, *Home Leave (Few Days)*, *Student Movement Logbook*), inspect complete submitted forms, and approve or reject with mandatory/recorded review comments.
- **5-Stage Maintenance Tracker:** Track room repair issues across operational stages—**Pending → Watched → Informed → Received by Staff → Completed**—categorized by priority (`Low`, `Normal`, `High`, `Urgent`).
- **Roll-Call Attendance Marking:** Mark `Present`, `Absent`, or `Excused` per resident or via *Mark all present* for Evening 1 & Evening 2, protected by an IST database trigger preventing future-dated entries.
- **Notice Board & Real-Time Alerts:** Publish floor-specific announcements and receive instant alerts when students submit leave or maintenance requests.

### 🎓 3. Student Portal (`StudentShell`) — *Self-Service Resident Workspace*
Designed to give hostel residents transparent, stress-free access to essential services:

- **Resident Stay Card & Dashboard:** Displays allocated floor/room status, daily evening roll-call check-in cards, recent request snippets, and filtered campus notices.
- **Self-Service Evening Attendance Check-In:** Submit check-in status for *Evening 1 (5:00 PM)* and *Evening 2 (7:00 PM)* directly from the dashboard and review historical attendance logs.
- **Three Specialized Leave Workflows (`StudentLeaveScreen`):**
  1. **Home Leave (Few Days / Form 1801):** Pre-filled guardian info, travel mode, departure/return schedule, undertaking acceptance, and guardian consent verification.
  2. **Student Movement Logbook:** Auto-generated entry ID (`LOG-YYYY-XXXXX`) supporting **Regular Short Leave (15–20 Minutes)** and **Sunday Outing Leave (Up to 2 Hours)**.
  3. **Permanent Hostel Leave:** Formal exit clearance checklist (dues cleared, belongings collected, exit approval, guardian consent).
- **Maintenance Reporting:** Submit room-linked complaints (Electrical, Plumbing/Water, Carpentry, Cleaning, etc.) and follow live progress bars from submission to completion.
- **Floor-Scoped Notice Board & Notifications:** Automatically surfaces hostel-wide announcements plus notices targeted specifically to the student's floor, paired with real-time push alerts on leave/maintenance decisions.

---

## 📸 Visual Walkthrough

### 🌐 Unified Role Portal (Desktop Web & Mobile)

The entry screen adapts cleanly across wide desktop browsers and mobile handsets over the **Government Polytechnic for Girls, Surat** campus backdrop, offering immediate role selection for **Admin**, **Warden**, and **Student**.

<div align="center">

| Desktop Web Portal | Mobile Portal |
|:---:|:---:|
| <img src="screenshots/portal/landing-desktop.png" alt="HostAura Desktop Portal" width="520" /> | <img src="screenshots/portal/landing-mobile.jpeg" alt="HostAura Mobile Portal" width="210" /> |

</div>

---

### ⚙️ Admin Workspace (Web / Desktop)

<div align="center">

| Executive Dashboard | Floors & Rooms Occupancy |
|:---:|:---:|
| <img src="screenshots/admin/admin-dashboard.png" alt="Admin Dashboard" width="460" /> | <img src="screenshots/admin/admin-floors-overview.png" alt="Floors Overview" width="460" /> |

| Floor Room Grid (12 Rooms/Floor) | 3-Bed Slot Inspection Modal |
|:---:|:---:|
| <img src="screenshots/admin/admin-floor-rooms.png" alt="Floor 1 Room Grid" width="460" /> | <img src="screenshots/admin/admin-room-slots.png" alt="Room 108 Bed Slots" width="460" /> |

| Read-Only Attendance Audit | Warden Incumbency & Order Management |
|:---:|:---:|
| <img src="screenshots/admin/admin-attendance-audit.png" alt="Attendance Audit" width="460" /> | <img src="screenshots/admin/admin-warden-management.png" alt="Warden Management" width="460" /> |

</div>

<details>
<summary><b>📂 View More Admin Screens (Login, Password Recovery, Student Records, Notice Board, Order Issuance, Profile & Settings)</b></summary>
<br/>

<div align="center">

| Admin Login | Password Recovery |
|:---:|:---:|
| <img src="screenshots/admin/admin-login.png" alt="Admin Login" width="440" /> | <img src="screenshots/admin/admin-password-recovery.png" alt="Admin Password Recovery" width="440" /> |

| Students Directory | Student Profile & Academic Details |
|:---:|:---:|
| <img src="screenshots/admin/admin-students-directory.png" alt="Students Directory" width="440" /> | <img src="screenshots/admin/admin-student-details.png" alt="Student Details" width="440" /> |

| Notice Board | Publish Notice Modal |
|:---:|:---:|
| <img src="screenshots/admin/admin-notice-board.png" alt="Admin Notice Board" width="440" /> | <img src="screenshots/admin/admin-publish-notice.png" alt="Publish Notice" width="440" /> |

| Issue Warden Appointment Order | Admin Profile & Settings |
|:---:|:---:|
| <img src="screenshots/admin/admin-issue-warden-order.png" alt="Issue Warden Order" width="440" /> | <img src="screenshots/admin/admin-profile.png" alt="Admin Profile" width="440" /> |

| Admin Settings |
|:---:|
| <img src="screenshots/admin/admin-settings.png" alt="Admin Settings" width="440" /> |

</div>

</details>

---

### 🛡️ Warden Workspace (Android Mobile)

<div align="center">

| Warden Dashboard | Student Directory | 6-Step Registration Wizard |
|:---:|:---:|:---:|
| <img src="screenshots/warden/warden-dashboard.jpeg" alt="Warden Dashboard" width="250" /> | <img src="screenshots/warden/warden-students-directory.jpeg" alt="Warden Students Directory" width="250" /> | <img src="screenshots/warden/warden-register-student.jpeg" alt="6-Step Student Registration" width="250" /> |

| Leave Request Review | Evening Roll-Call Attendance | Notice Board & Alerts |
|:---:|:---:|:---:|
| <img src="screenshots/warden/warden-leave-requests.jpeg" alt="Warden Leave Requests" width="250" /> | <img src="screenshots/warden/warden-attendance.jpeg" alt="Warden Attendance Marking" width="250" /> | <img src="screenshots/warden/warden-notice-board.jpeg" alt="Warden Notice Board" width="250" /> |

</div>

<details>
<summary><b>📂 View More Warden Screens (Login, Drawer, Leave Categories, Maintenance, Publish Notice, Notifications & Profile)</b></summary>
<br/>

<div align="center">

| Warden Login | Navigation Drawer | Leave Category Filter |
|:---:|:---:|:---:|
| <img src="screenshots/warden/warden-login.jpeg" alt="Warden Login" width="250" /> | <img src="screenshots/warden/warden-drawer.jpeg" alt="Warden Navigation Drawer" width="250" /> | <img src="screenshots/warden/warden-leave-categories.jpeg" alt="Leave Categories" width="250" /> |

| Maintenance Tracker | Floor-Targeted Notice Modal | Real-Time Notifications |
|:---:|:---:|:---:|
| <img src="screenshots/warden/warden-maintenance.jpeg" alt="Maintenance Tracker" width="250" /> | <img src="screenshots/warden/warden-publish-notice.jpeg" alt="Publish Notice" width="250" /> | <img src="screenshots/warden/warden-notifications.jpeg" alt="Notifications" width="250" /> |

| Warden Profile |
|:---:|
| <img src="screenshots/warden/warden-profile.jpeg" alt="Warden Profile" width="250" /> |

</div>

</details>

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Client["Flutter Cross-Platform App (Android · Web · iOS)"]
        SG["SessionGate (Auth Stream + Role Router)"]
        AS["AdminShell (Web/Desktop Console)"]
        WS["WardenShell (Mobile Operations)"]
        SS["StudentShell (Resident Self-Service)"]
        PR["Provider State (AuthProvider · NotificationProvider)"]
        SV["Domain Services (Auth, Admin, Student, Warden, Leave, Maintenance, Attendance, Push)"]
        SG --> AS & WS & SS
        AS & WS & SS --> PR --> SV
    end

    subgraph Supabase["Supabase Backend Platform"]
        AUTH["Supabase Auth (Email + Deep-Link Recovery)"]
        REST["PostgREST API + Row Level Security (RLS)"]
        RT["Supabase Realtime (Live Notifications)"]
        STR["Supabase Storage (Profile Avatars)"]
        EF1["Edge Function: provision-student"]
        EF2["Edge Function: dispatch-notification-push"]
        PG[("PostgreSQL Database + Triggers & RPCs")]
        AUTH & REST & RT & STR --> PG
        EF1 --> AUTH & PG
        PG -- "INSERT Webhook (public.notifications)" --> EF2
    end

    subgraph Push["Push Delivery"]
        FCM["Firebase  Cloud Messaging (FCM v1)"]
        LN["flutter_local_notifications"]
    end

    SV --> AUTH & REST & RT & STR & EF1
    EF2 --> FCM --> LN
```

### 🎨 Visual Design System (`lib/core/theme/app_theme.dart`)

| Token | Hex | Role in Interface |
|---|---|---|
| **Deep Navy** | `#1B365D` | Primary brand identity, headers, active buttons, sidebar badges |
| **Navy Dark** | `#0C2846` | Hero card gradients and dark portal backdrops |
| **Slate Blue** | `#5C768D` | Secondary labels, metadata, and subtle structural accents |
| **Sage Green** | `#87A987` | Warden accents, progress indicators, positive status highlights |
| **Sage Dark** | `#2E6930` | Approved / present / available status text & icons |
| **Canvas** | `#F9FAFB` | Clean light workspace background (`#FFFFFF` elevated surfaces) |

---

## 🗄️ Database Schema & Security

The backend schema is managed via **16 ordered SQL migrations** under `supabase/migrations/` alongside production Edge Functions under `supabase/functions/`.

### Core PostgreSQL Tables

| Table | Purpose |
|---|---|
| `profiles` | User identity, `full_name`, `phone`, avatar URL, and verified `role` (`admin`, `warden`, `student`) |
| `students` | Enrollment/admission number, department, semester, division, SPI, backlogs, guardian details, room number, movement permission, document checklist |
| `rooms` & `beds` | 5-floor room inventory (12 rooms/floor, 3 beds/room) with trigger-enforced bed capacity limits |
| `room_allocations` | Active and historical bed assignments with trigger validation against over-allocation |
| `attendance_sessions` & `attendance_records` | Daily *Evening 1* & *Evening 2* sessions and per-student statuses (`present`, `absent`, `excused`), guarded by `trg_attendance_session_not_future_ist` |
| `leave_requests` | Unified storage for `permanent_leave`, `home_leave` (Form 1801), and `logbook_leave` (`regular_short_leave` / `sunday_outing`) with JSONB `form_data` and review audit fields |
| `maintenance_requests` | Room-linked complaints with priority, 5-stage operational progress, assignment, and resolution notes |
| `notices` | Announcements with audience targeting (`all`, `students`, `staff`, `floor_1`..`floor_5`) and importance flags |
| `warden_orders` | Official annual Appointment Order Numbers issued by Admins and claimed by Wardens during account activation |
| `notifications` & `device_push_tokens` | Persistent per-user notification feed (RLS-scoped) and active FCM device tokens |

### Security Highlights

- **Strict Row Level Security (RLS):** Every table enforces role-aware policies—students only read/create their own records and floor-eligible notices; wardens manage student/request operations; admins retain global visibility and governance while attendance remains warden-authored.
- **Zero Plaintext Credential Storage:** `provision-student` invokes `supabase.auth.admin.createUser` on the server so initial student passwords are hashed by Supabase Auth and never written to Postgres tables or logs.
- **Authenticated Webhook Verification:** `dispatch-notification-push` validates `x-webhook-secret` against `NOTIFICATION_WEBHOOK_SECRET` before fetching `device_push_tokens` and sending FCM v1 messages; stale tokens (`404`/`410`) are automatically deactivated.
- **Password Recovery Deep Links:** Configured for `io.supabase.hostaura://login-callback` across Android, iOS, and Web (`ResetPasswordScreen`).

---

## 🧰 Technology Stack

| Layer | Technology |
|---|---|
| **Frontend Framework** | Flutter (Material 3, `uses-material-design: true`) |
| **Language** | Dart (`^3.13.2`) |
| **State Management** | `provider` (`^6.1.1`) + Service layer |
| **Backend & Database** | Supabase (`supabase_flutter: ^2.17.2`), PostgreSQL, RLS, Realtime, Storage |
| **Serverless Compute** | Supabase Edge Functions (Deno / TypeScript) |
| **Push Notifications** | `firebase_core` (`^3.8.1`), `firebase_messaging` (`^15.1.6`), `flutter_local_notifications` (`^18.0.1`) |
| **Media & Documents** | `file_picker` (`^10.3.6`) |
| **App Icon Generation** | `flutter_launcher_icons` (`^0.14.4`) |

---

## ⚙️ Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (compatible with Dart `^3.13.2`)
- [Android Studio](https://developer.android.com/studio) / VS Code with Android SDK or Chrome (for Web)
- [Supabase CLI](https://supabase.com/docs/guides/cli) & a Supabase project
- [Firebase Project](https://console.firebase.google.com/) *(optional—required only for mobile FCM push notifications; in-app Realtime notifications work out of the box)*

### 1. Clone the Repository & Install Packages

```bash
git clone https://github.com/Maryam-Bagia/HostAura.git
cd HostAura
flutter pub get
```

### 2. Provision the Supabase Backend

1. Create a Supabase project (Mumbai `ap-south-1` or Singapore `ap-southeast-1` recommended) and ensure **Email** auth is enabled (disable anonymous sign-in).
2. Apply all SQL migrations in `supabase/migrations/` in chronological filename order via **SQL Editor**, or link and push via CLI:
   ```bash
   supabase link --project-ref <YOUR_PROJECT_REF>
   supabase db push
   ```
3. Add `io.supabase.hostaura://login-callback` under **Authentication → URL Configuration → Additional Redirect URLs** for password recovery deep links.
4. Promote your initial administrator account in SQL Editor after creating the user:
   ```sql
   update public.profiles
   set role = 'admin'
   where id = '<ADMIN-USER-UUID>';
   ```

> 📖 Detailed backend and Firebase guides are available in [docs/supabase_setup.md](docs/supabase_setup.md) and [docs/notifications_firebase_setup.md](docs/notifications_firebase_setup.md).

### 3. Deploy Edge Functions & Configure Push Webhooks

```bash
supabase functions deploy provision-student
supabase functions deploy dispatch-notification-push

supabase secrets set NOTIFICATION_WEBHOOK_SECRET=<long-random-secret>
supabase secrets set FCM_SERVICE_ACCOUNT_JSON='<complete-firebase-service-account-json>'
```

Then configure a **Database Webhook** in Supabase on `public.notifications` (`INSERT`) pointing to:
```text
https://<YOUR_PROJECT_REF>.functions.supabase.co/dispatch-notification-push
```
with header `x-webhook-secret: <long-random-secret>`.

### 4. Configure Firebase (Optional for Device Push)

- **Android:** Place your Firebase `google-services.json` at `android/app/google-services.json`.
- **iOS:** Place your Firebase `GoogleService-Info.plist` at `ios/Runner/GoogleService-Info.plist`.

### 5. Run the Application

Pass your Supabase URL and publishable key at compile time via `--dart-define`:

```bash
# Run on connected Android device / emulator
flutter run \
  --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co \
  --dart-define=SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY

# Run Admin / Web workspace in Chrome
flutter run -d chrome \
  --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co \
  --dart-define=SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
```

### 6. Build Production Artifacts

```bash
# Android Release APK -> build/app/outputs/flutter-apk/app-release.apk
flutter build apk --release \
  --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co \
  --dart-define=SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY

# Web Production Bundle -> build/web/
flutter build web --release \
  --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co \
  --dart-define=SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
```

### 7. Run Automated Tests & Static Analysis

```bash
flutter analyze
flutter test
```

The `test/` suite includes widget, navigation, leave-management, warden-management, and regression tests (`controlled_bug_fixes_test.dart`, `hostaura_enhancements_test.dart`, `leave_management_system_test.dart`, `navigation_test.dart`, `notice_and_leave_regression_test.dart`, `student_module_standardization_test.dart`, `warden_management_test.dart`, `widget_test.dart`).

---

## 🗂️ Project Structure

```text
HostAura/
├── assets/
│   └── images/
│       ├── hostAura_logo.png               # App & launcher logo
│       └── college_entrance.png            # GPG Surat portal backdrop
├── docs/
│   ├── supabase_setup.md                   # Supabase provisioning guide
│   └── notifications_firebase_setup.md     # Edge Functions, FCM & deep-link setup
├── lib/
│   ├── main.dart                           # App entry point & Supabase initialization
│   ├── app.dart                            # Root MaterialApp & password recovery listener
│   ├── core/
│   │   ├── constants/app_config.dart       # --dart-define environment bindings
│   │   └── theme/                          # Color tokens, Material 3 theme & typography
│   ├── features/
│   │   ├── portal/                         # Unified landing role selector
│   │   ├── auth/                           # SessionGate & password reset screens
│   │   ├── admin/                          # AdminShell, dashboard, floors, audit, warden mgmt
│   │   ├── warden/                         # WardenShell, 6-step registration, reviews, roll call
│   │   ├── student/                        # StudentShell, leave forms, check-in, notices
│   │   └── notifications/                  # Real-time notification feed screen
│   ├── models/                             # Strongly-typed domain models
│   ├── providers/                          # AuthProvider, NotificationProvider & role state
│   ├── services/                           # Supabase RPC, REST, storage & FCM services
│   └── shared_widgets/                     # Reusable badges, notice boards, avatars, marks
├── screenshots/                            # Curated portal, admin & warden previews
├── supabase/
│   ├── migrations/                         # 16 ordered PostgreSQL + RLS migrations
│   ├── functions/
│   │   ├── provision-student/              # Server-side student onboarding Edge Function
│   │   └── dispatch-notification-push/     # Webhook-driven FCM v1 push dispatcher
│   ├── policies/seed.sql                   # Initial seed policies
│   └── repairs/                            # Schema repair utilities
├── test/                                   # Unit, widget & regression test suites
├── pubspec.yaml
└── README.md
```

---

## 👩‍💻 Team & Institution

**HostAura** is proudly designed, engineered, and deployed by **5 students of Government Polytechnic for Girls, Surat (GPG Surat)** to serve the **actual college girls' hostel**.

<div align="center">

| # | Developer | Institution |
|:---:|---|---|
| **1** | **Aarzu Ansari** | Government Polytechnic for Girls, Surat |
| **2** | **Maryam Bagia** | Government Polytechnic for Girls, Surat |
| **3** | **Mubasshira Bandwala** | Government Polytechnic for Girls, Surat |
| **4** | **Mariya Bhuriyaseth** | Government Polytechnic for Girls, Surat |
| **5** | **Foram Chauhan** | Government Polytechnic for Girls, Surat |

</div>

---

## 🔒 Security & Responsible Use

- **Never commit secrets:** Keep `SUPABASE_SERVICE_ROLE_KEY`, database passwords, `FCM_SERVICE_ACCOUNT_JSON`, `google-services.json`, and `NOTIFICATION_WEBHOOK_SECRET` strictly outside Git and client bundles.
- **Role boundaries are enforced server-side:** UI guards are backed by PostgreSQL RLS policies and Edge Function role verification.
- **Reporting vulnerabilities:** Please report any security concerns privately to the project maintainers before opening a public issue.

---

## 🤝 Contributing

1. Fork or branch from `main` using descriptive names (e.g., `feature/student-leave-export`, `fix/attendance-filter`).
2. Follow `analysis_options.yaml` lint rules and verify with `flutter analyze` and `flutter test`.
3. Open a Pull Request summarizing your changes, affected screens/migrations, and test results.

---

<div align="center">

<img src="assets/images/hostAura_logo.png" alt="HostAura" width="52" />

### **HostAura**
*Managing more, Stressing less.*

**Built with purpose by students of Government Polytechnic for Girls, Surat · Powered by Flutter & Supabase**

</div>
