# RISKALA Lite

An early-stage Flutter UI prototype for the **RISKALA Lite** application concept.

## Current Scope

The repository currently focuses on the initial mobile interface, including:

- Welcome screen
- RISKALA Lite branding
- NIP input
- Password input with visibility toggle
- Login loading state
- Flutter Material UI styling

## Tech Stack

- Flutter
- Dart
- Material UI

## Project Structure

```text
lib/
  main.dart
  pages/
    welcome_page.dart
    login_page.dart
```

## Run Locally

```bash
flutter pub get
flutter run
```

## Current Status

**Prototype / work in progress.**

Authentication is not yet connected to a backend and the current login handler only demonstrates UI/loading behaviour. This repository is kept as a learning and interface-prototyping project.

## Planned Next Steps

- Connect authentication to a real backend or API
- Add form validation and error states
- Implement post-login navigation
- Add tests for the login flow
- Expand the application beyond the initial welcome/login screens
