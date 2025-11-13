# GP Doctor App

GP Doctor App is the doctor-facing companion to the GP Sub system. It helps physicians review their clinic reservations, track patient records, push medical instructions, read curated news, and respond to patient questions from a single Flutter experience that runs on Android, iOS, web, macOS, Linux, and Windows.

https://github.com/MahmoudElywa/GP_DoctorApp/assets/87887334/b5ab5941-f3a0-4a13-9c76-e0c28e3dfd51

## Table of contents
- [Architecture overview](#architecture-overview)
- [Features](#features)
- [AI prediction experiences](#ai-prediction-experiences)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Running and debugging](#running-and-debugging)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Conventions](#conventions)

## Architecture overview
The app uses an opinionated but lightweight architecture:

| Layer | Description |
| --- | --- |
| **Presentation** | Composable widgets (e.g., `HomeView`, `LoginView`, `PatientRecordView`) build responsive UI with `flutter_screenutil` to target phones and tablets in both portrait and landscape. |
| **State management** | `flutter_bloc` powers predictable state, including the `NavagationbarCubit` that syncs the bottom navigation bar with each feature tab, and a `Logincubit` that encapsulates authentication logic. |
| **Services** | `Core/services` contains infrastructure helpers such as `Sharedhelper` for persisting authentication state (`boolkey`) between launches and `MyHttpOverrides` for allowing self-signed certificates during development. |
| **Networking** | `Core/networking` centralizes HTTP overrides to work with clinic backends that expose development certificates. Higher-level data sources can build on top of this to call REST endpoints (for news, reservations, etc.). |
| **Utilities** | The `Core/utilts` folder holds constants, theming helpers, and other cross-cutting concerns shared across features. |

This separation keeps UI widgets declarative while isolating stateful or platform-specific logic into testable units.

## Features
- **Doctor authentication** – RTL-aware login flow (Arabic first) powered by `Logincubit`, guarding the entire app behind credentialed access.
- **Home dashboard** – The `HomeView` aggregates shortcuts to the most important doctor workflows (clinic reservations, patient records, instructions, electronic services, and current news).
- **Clinic reservation management** – `Features/YourClinicc` provides quick access to the reservation schedule so doctors can confirm, reschedule, or inspect appointments.
- **Patient records** – `Features/patients_record` surfaces patient history, notes, and files with the ability to navigate directly from the dashboard.
- **Instructions publishing** – `Features/instructions` lets clinicians share preparation steps or medication plans that sync to patients.
- **News and medical updates** – The `CustomNewsContainer` widget pulls curated items so doctors never miss announcements, studies, or in-app notifications.
- **Medication info & electronic services** – Dedicated cards highlight drug interactions, contraindications, diagnostics, AI-powered predictions, and capsule reminders.
- **Questions & answers** – `Features/questionandanswer` is the messaging space where doctors reply to patient inquiries without leaving the app.
- **Profile and settings** – `Features/profile_page` centralizes account details, specialty, clinic contact data, and logout.
- **Cross-platform assets** – Shared SVG/bitmap assets live under `assets/images` and `assets/images/specialty` so visuals stay consistent across platforms.

## AI prediction experiences
AI-driven diagnostics and forecasting are first-class citizens in the doctor journey:

- **Dedicated home cards.** The electronic services row rendered via `CustomServiceRowCustomBodyContinerListView` exposes "تشخيص" (diagnostics), "تنبؤات" (predictions), and "تعارضات ادوية" (drug interactions) shortcuts (`lib/Features/Home/Ui/home_body_view.dart`). Each card is wired to a widget slot so teams can swap in real-time inference views without rewriting navigation scaffolding.
- **Prediction-friendly UI scaffolding.** `CustomBodyContainer` standardizes iconography, Arabic typography, and tap behavior, ensuring that every new predictive workflow feels consistent when you hook it up to AI-backed endpoints.
- **Medical encyclopedia hooks.** `CustomMedicalInfoListView` + `MedicalInformation.data` (`lib/Features/Home/Ui/widgets/custom_medication_info_list_view.dart` & `lib/Features/Home/Data/medical_info_data.dart`) surface the drugs/diseases/surgeries most likely to benefit from AI-generated insights. Replace the static dataset with REST/GraphQL responses from your model-serving API to stream live predictions into the carousel.
- **Backend flexibility.** Because networking helpers reside in `lib/Core/networking`, you can point both deterministic APIs and ML scoring services at the same HTTP override stack—making it trivial to secure AI prediction requests, attach auth headers, or toggle staging/prod environments.

Together, these pieces let you highlight AI outputs (risk scores, contraindication alerts, prognostic forecasts) in the UI today, while keeping the wiring minimal when your models evolve tomorrow.

## Project structure
```
lib/
├─ Core/
│  ├─ cubits/                 # Bottom navigation + shared BLoCs
│  ├─ networking/             # HTTP overrides and REST helpers
│  ├─ services/               # SharedPreferences, storage, integrations
│  └─ utilts/                 # Constants, theming, helpers
├─ Features/
│  ├─ Home/                   # Dashboard, navigation, news, quick links
│  ├─ Login/                  # Authentication UI + logic
│  ├─ YourClinicc/            # Reservation management
│  ├─ patients_record/        # Medical records views
│  ├─ instructions/           # Doctor-to-patient instructions
│  ├─ news/                   # News feed widgets
│  ├─ profile_page/           # Account/profile management
│  └─ questionandanswer/      # Messaging + Q&A flow
└─ main.dart                  # Entry point and root providers
```
Each feature keeps its `Ui`, `Logic`, and `widgets` subfolders so UI code, cubits, and shared components evolve independently.

## Getting started
1. **Install prerequisites**
   - Flutter SDK >= 3.3.0
   - Dart >= 3.3.0 (bundled with Flutter)
   - Platform-specific tooling (Xcode for iOS, Android Studio or cmdline tools for Android, Chrome for web, etc.)
2. **Clone & install dependencies**
   ```bash
   git clone https://github.com/MahmoudElywa/GP_DoctorApp.git
   cd GP_DoctorApp
   flutter pub get
   ```
3. **Configure assets/keys**
   - Place clinic-specific logos or specialty icons under `assets/images/` as needed.
   - Update constants in `lib/Core/utilts/constans.dart` (e.g., API base URLs, SharedPreferences keys) to match your backend.
4. **Run the app**
   ```bash
   flutter run -d chrome        # Web
   flutter run -d android       # Android emulator/device
   flutter run -d ios           # iOS simulator/device
   ```

## Running and debugging
- The app bootstraps `Sharedhelper.sharedPreferencesinit()` inside `main()` before rendering widgets. Verify this completes before hitting authenticated endpoints.
- `MyHttpOverrides` trusts self-signed certificates. Remove or tighten this override for production builds to avoid man-in-the-middle vulnerabilities.
- Use `flutter run --dart-define=LOG_LEVEL=debug` (paired with custom logging) to surface verbose logs without hardcoding values.
- `NavagationbarCubit` exposes `currentIndex` and `bottomnavigationbarviews`. When adding tabs, update both lists and the `CustomBottomNavBar` widget.

## Testing
The project ships with Flutter's default testing stack. Add widget or bloc tests under `test/` and run:
```bash
flutter test
```
Consider covering:
- Cubit state transitions (e.g., login success/failure, navigation changes)
- Widget golden tests for RTL layouts, especially for dashboard cards
- Integration tests for reservation workflows (using `integration_test` package)

## Troubleshooting
| Symptom | Fix |
| --- | --- |
| **White screen on launch** | Ensure `Sharedhelper.sharedPreferencesinit()` finishes and `boolkey` exists. Delete the app to reset cached preferences. |
| **Network calls fail with certificate errors** | Keep `MyHttpOverrides` enabled for development. For production, install a valid SSL cert on the backend. |
| **Assets missing** | Run `flutter clean && flutter pub get` after adding files to `assets/images/` and confirm they are listed in `pubspec.yaml`. |
| **Layout issues on tablets** | Adjust `ScreenUtilInit.designSize` in `main.dart` or wrap widgets with `LayoutBuilder` to provide tablet-specific breakpoints. |

## Conventions
- Prefer BLoC/Cubit for shared mutable state.
- Keep RTL language support by wrapping new screens with `Directionality(textDirection: TextDirection.rtl, child: ...)` when content is Arabic-first.
- Reuse shared widgets (cards, list tiles) by placing them under `Features/<feature>/Ui/widgets` or `Core/widgets` if multiple features depend on them.
- Avoid introducing new networking clients; extend the helpers in `Core/networking` so SSL behavior stays consistent.

Happy coding! 🩺📱
