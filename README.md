# DAWINI – Medical services mobile app

A Flutter + Firebase mobile app, built as my final-year (graduation) project, that connects patients with doctors, nurses, laboratories and emergency services: appointments, electronic medical records and nearby medical services.

## Features

- **Role-based access**: Patient, Healthcare professional (doctor, nurse, laboratory, physiotherapist, emergency service), Administrator, and a "Just Try" visitor mode
- **Authentication** with Firebase Authentication (sign-up / login per role)
- **Appointments**: search a doctor, book with a calendar (`table_calendar`), appointment history; doctors confirm or cancel
- **In-app notifications** showing the status of appointments (confirmed / pending / cancelled), read from Firestore
- **Electronic medical record**: personal information, consultations, laboratory reports, scanner images (upload with `image_picker` / `file_picker` to Firebase Storage)
- **QR code** generated for the patient record and a QR scanner for professionals
- **Map** of medical services and doctor locations (`flutter_map` + `geolocator`, `geocoding`)
- **Payment screen** (card / PayPal / e-Dinars form, saved to Firestore – a simulated flow, no real payment provider)
- **Admin**: lists of professionals and patients, claims (réclamations), statistics charts (`fl_chart`)

## Tech stack

- Flutter / Dart (SDK >=3.2.2)
- Firebase: Authentication, Cloud Firestore, Storage
- Packages: `table_calendar`, `flutter_map`, `latlong2`, `geolocator`, `qr_flutter`, `qr_code_scanner`, `fl_chart`, `image_picker`, `file_picker`, `url_launcher`, `shared_preferences`

## Project structure

```
lib/
├── main.dart                  # Firebase initialisation, entry point
├── pageAcceuil.dart           # welcome screen
├── connexionPage.dart         # role selection
├── *Auth*/ *login* pages      # sign-up / login per role
├── DossierMedicalPage.dart …  # medical record screens
├── apointment.dart, calendrier.dart, HistoryAppoPage.dart
├── pagePaiement.dart, StatisticsPage.dart, pageAdministrateur.dart
assets/images/                 # icons and illustrations
android/ ios/ web/ …           # Flutter platform folders
```

All screens are in a flat `lib/` folder (about 80 Dart files).

## Getting started

### Prerequisites

- Flutter SDK (Dart 3.2+)
- A Firebase project with Authentication (email/password), Firestore and Storage enabled
- An Android emulator or device

### Configuration

The Firebase options are currently written in `lib/main.dart` and in `android/app/src/debug/google-services.json`. To use your own Firebase project, replace them (for example with `flutterfire configure`, which generates `firebase_options.dart`).

### Run

```bash
flutter pub get
flutter run
```

## What I'd improve

- Security: move admin access to Firebase Authentication with role-based custom claims, delegate payments to a dedicated payment provider, and version the Firestore security rules in the repo.
- Configuration: move the Firebase options out of `main.dart` into a generated `firebase_options.dart` and keep environment-specific files out of Git.
- Code structure: group the ~80 files by feature, remove overlapping or unused packages (two map libraries, two QR scanner libraries, the unused and unmaintained `flutter_datetime_picker`) and add real widget tests.

---

*Author: Takoua Khedhri*
