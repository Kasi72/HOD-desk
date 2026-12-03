# Changelog

All notable changes to Psychiatry HOD Desk are documented in this file. This project uses [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- This changelog and a documented release/versioning process.

## [3.0.0] - 2026-12-03

This entry establishes the documented baseline for the existing `3.0.0` application version. It summarizes capabilities present in the repository; it is not a claim that every feature has been approved for production deployment.

### Added

- Evidence-linked capture, import, review, and task workflows for administrative work.
- On-device processing paths for images, audio, documents, and WhatsApp exports.
- Tamil/English semantic and lexical retrieval with EmbeddingGemma integration and index validation.
- Local instruction-model integration with evidence grounding and structured-output validation.
- Task organization, calendar conflict checks, and confirmation-based scheduling proposals.
- Privacy controls including consent, redaction, sensitivity handling, encrypted database access, retention settings, and audit history.
- Android application built with Kotlin and Jetpack Compose.

### Security and deployment notes

- Production or clinical use requires institution-specific legal, ethics, privacy, security, model-license, and device validation.
- The application is an administrative workflow assistant and is not an autonomous clinical decision-maker.

[Unreleased]: https://github.com/Kasi72/HOD-desk/compare/v3.0.0...HEAD
[3.0.0]: https://github.com/Kasi72/HOD-desk/releases/tag/v3.0.0
