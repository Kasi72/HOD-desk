# Psychiatry HOD Desk

[![Android](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)](https://www.android.com/)
[![Kotlin](https://img.shields.io/badge/language-Kotlin-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Version](https://img.shields.io/badge/version-3.0.0-blue)](CHANGELOG.md)

**Psychiatry HOD Desk** is an Android workspace for organizing the administrative work of a psychiatry department head. It brings incoming documents, messages, images, and audio into an evidence-linked workflow for reviewing actions, managing tasks, and planning schedules.

The app is designed around local processing and human review. Extracted information is presented for approval; it does not silently become a task or calendar event. This project is an administrative assistant, **not a clinical decision-making system**.

> **Deployment notice:** This project handles potentially sensitive information. A successful build does not constitute approval for clinical or government use. Complete institutional privacy, security, legal, ethics, model-license, and device reviews before any production deployment.

## Contents

- [Highlights](#highlights)
- [Workflow](#workflow)
- [Privacy and safety](#privacy-and-safety)
- [Technology](#technology)
- [Requirements](#requirements)
- [Build and test](#build-and-test)
- [Install on a connected device](#install-on-a-connected-device)
- [Project layout](#project-layout)
- [Models](#models)
- [Versioning and releases](#versioning-and-releases)
- [Contributing](#contributing)
- [License](#license)

## Highlights

- **Evidence-first review:** inspect source material and extracted details before approving an action.
- **Multiple input types:** image and screenshot OCR, audio transcription, PDFs, Word and text documents, and WhatsApp exports. Android shares can be used to bring supported material into the app.
- **Offline-oriented processing:** core capture, transcription, indexing, and task-review flows are designed to work on device, subject to the required models and device capabilities.
- **Tamil and English retrieval:** hybrid semantic and lexical search supports Tamil/English material, including OCR-tolerant matching and normalized Tanglish-friendly tokens.
- **Task and schedule management:** organize work by status and due date, review proposed time blocks, and check calendar conflicts before confirming a write.
- **Local AI assistance:** optional on-device embedding and instruction-model components help retrieve and structure evidence; outputs remain subject to validation and human review.

## Workflow

```text
Capture or import a source
        ↓
Extract text or transcription on device
        ↓
Identify candidate actions and supporting evidence
        ↓
Retrieve related material and validate extracted fields
        ↓
Review, edit, approve, delegate, or reject
        ↓
Create a task; propose calendar changes separately
```

Sources remain associated with their evidence. Semantic retrieval and model output are aids to review, not authorization to create official actions. Calendar changes require explicit confirmation.

## Privacy and safety

The application includes privacy-oriented controls such as consent settings, redaction of phone numbers and email addresses, sensitivity classification, encrypted database access using Android Keystore-backed key handling, configurable retention, and audit entries for important workflow transitions. Sensitive clinical or special-category material is excluded from ordinary semantic search according to the app's privacy rules.

These controls do not replace a security assessment. Before using real sensitive data, review the implementation and deployment configuration, validate behavior on the intended device fleet, and establish institution-approved access, retention, backup, key recovery, and incident-response procedures. Do not commit credentials, private model files, user data, or database keys.

The app must not be used as an autonomous clinical decision-maker. A qualified human must review official actions, schedules, and any information that could affect patient care.

## Technology

- Kotlin and Android Gradle Plugin
- Jetpack Compose and Material 3
- Room, SQLCipher, and Android Keystore-backed key handling
- On-device OCR and document extraction
- Vosk and Whisper-based audio transcription dependencies
- LiteRT-LM and EmbeddingGemma-based local model integration

The Android application module is `app`; the application ID is `com.hoddesk.app`. The current Android configuration uses `minSdk 26`, `targetSdk 35`, and `compileSdk 35`. See the Gradle files for the exact plugin and dependency versions.

## Requirements

- Android Studio or a compatible Gradle environment
- JDK 17
- Android SDK platform 35 and platform tools
- Android device or emulator (a physical target device is recommended for validating local models, audio, and calendar behavior)
- Gradle wrapper included in the repository

## Build and test

From the repository root, run the unit tests and assemble the debug APK:

```bash
./gradlew :app:testDebugUnitTest :app:packageDebug
```

On Windows PowerShell, use the wrapper batch file:

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:packageDebug
```

To run only unit tests:

```bash
./gradlew :app:testDebugUnitTest
```

The debug APK is written to:

```text
app/build/outputs/apk/debug/app-debug.apk
```

If dependency artifacts are already cached and an offline build is needed, append `--offline` to the Gradle command. Builds may otherwise require network access to resolve dependencies. Instrumentation and real-device validation should be run separately where relevant; a successful unit build alone does not verify device behavior.

## Install on a connected device

After building, enable USB debugging, authorize the connected device, and install the debug APK with Android Debug Bridge:

```bash
adb devices
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Use a non-production device and non-sensitive test data unless the deployment has been formally approved.

## Project layout

```text
app/src/main/java/com/hoddesk/app/
├── calendar/       Calendar provider scheduling and conflict checks
├── data/           Room entities, DAOs, migrations, and encrypted database
├── evaluation/     Evaluation metrics and helpers
├── imports/        OCR, documents, WhatsApp, and audio adapters
├── privacy/        Consent, redaction, sensitivity, and key handling
├── reasoning/      Local instruction-model prompts and grounding
├── repository/     Workflow persistence and action consolidation
├── scheduling/     Time-block proposals
├── semantic/       Embeddings, integrity checks, and retrieval
├── triage/         Relevance and urgency scoring
├── viewmodel/      Compose-facing state and operations
└── workflow/       Workflow state transitions

docs/               Design notes, implementation plans, and workflows
tools/              Development and device-validation utilities
```

## Models

Large model files are provisioned separately from the APK where possible. Model URLs, approved checksums, and Gradle property overrides are documented in the app build configuration and `gradle.properties`. Verify the origin, revision, checksum, license, and deployment approval of every model artifact before use. Model files must not be committed unless their licenses and repository policy explicitly permit it.

## Versioning and releases

The project follows [Semantic Versioning 2.0.0](https://semver.org/):

- **MAJOR** (`X.0.0`): incompatible changes to workflows, data, or deployment behavior.
- **MINOR** (`3.X.0`): backward-compatible features and workflow improvements.
- **PATCH** (`3.0.X`): backward-compatible fixes and refinements.

The release version is set in `app/build.gradle.kts` using `versionName` and Android's integer `versionCode`. Keep them synchronized for every release. This project encodes the version as `MAJOR × 1,000,000 + MINOR × 1,000 + PATCH`; for example, `3.0.0` maps to `3000000`. Increment `versionCode` for every published Android build, including prereleases, and never reuse a published code.

Record user-visible changes under an `[Unreleased]` heading in [`CHANGELOG.md`](CHANGELOG.md). When releasing, move those entries into a dated version section, update both Gradle version fields, and publish a Git tag in the form `vMAJOR.MINOR.PATCH` (for example, `v3.0.0`). Release notes should summarize notable changes, fixes, and any migration or deployment requirements. The current documented baseline is **3.0.0**; see the changelog for its documented feature set.

## Contributing

Contributions should include a clear description of the problem and change, focused tests where practical, and documentation updates for user-visible behavior. Before submitting a change, run the relevant Gradle tests and review privacy, evidence-grounding, and human-confirmation behavior if the change affects imports, model output, task creation, or calendar writes.

## License

No license is currently declared in this repository. Unless the project owner adds a license, all rights are reserved and reuse, redistribution, and modification are not granted by default. Third-party dependencies and model assets remain subject to their own licenses.

## Repository

[https://github.com/Kasi72/HOD-desk](https://github.com/Kasi72/HOD-desk)
