# Shadow AI

A Flutter-based personal AI assistant application.

## Overview

Shadow AI is a Flutter client whose dependency stack includes network requests, local persistence, Markdown rendering, file and image selection, PDF handling, sharing, and speech input/output integrations.

## Technology

- **Framework:** Flutter / Dart
- **Networking:** Dio and HTTP
- **Local data:** SQLite and shared preferences
- **Content:** Markdown, PDF and archive tooling
- **Media:** image and file pickers
- **Voice:** speech_to_text and flutter_tts

## Requirements

- Flutter SDK compatible with the constraints in `pubspec.yaml`
- Dart SDK
- Platform-specific toolchains for the target platform

## Getting started

```bash
git clone https://github.com/shado-ui/shadow-ai.git
cd shadow-ai
flutter pub get
```

Create a local `.env` file based on `.env.example` and add only the provider credentials you need. The project includes `.env` as a Flutter asset, so ensure the local file exists before building.

```bash
flutter run
```

## Validation

```bash
flutter analyze
flutter test
```

## Security

- Never commit real API keys, tokens, passwords, or production configuration.
- Keep `.env` local; commit placeholders only.
- Credentials embedded in a distributed client can be extracted. Use a trusted backend for secrets that must remain confidential.
- Review microphone, storage, and network permissions before distributing builds.

## Project status

Refer to the source code for the current feature set and supported platforms. This README documents the repository's setup and dependency architecture without claiming unverified capabilities.

## License

No license file was identified during this documentation update. Unless a license is added, standard copyright applies and reuse is not automatically permitted.
