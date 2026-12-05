# AI Calls 0.2.3 — first MVP release

GSM on Samsung S22+ (SM-S906B), Android 16. Main APK: Wireless ADB and GSM audio; separate .s8lab developer APK.

## Changes in 0.2.3

- Pair Wireless ADB by notification code and start GSM audio from the app.
- Guided Phone role, permissions, GSM audio, SIM, model download and compatibility checks.
- English (default) or Polish UI and new conversations.
- [Changes since 0.2.2](https://github.com/MichalMatu/ai-calls/compare/v0.2.2...main).

## Verified builds

- f438d52a: host gate; S22+ bilingual UI, both Gemma 4 E2B checks, GSM host restart in IDLE.
- 1a4bec72: fresh S22+ install, Phone role, notification pairing, host start and SIM.
- v0.2.1: Polish incoming GSM, encrypted notes and WAV segments.
- PRs #78–#86: host tests and nine safe S22+ UI navigation/settings tests. [Screen map](architecture/UI_SCREEN_MAP.md).

## First MVP release and QA scope

[APK](https://github.com/MichalMatu/ai-calls/releases/download/v0.2.3/ai-calls-v0.2.3.apk) · [SHA-256](https://github.com/MichalMatu/ai-calls/releases/download/v0.2.3/SHA256SUMS.txt) · [Release notes](https://github.com/MichalMatu/ai-calls/releases/tag/v0.2.3). Regular MVP release, not prerelease.

Host tests, packaging and signing cover 0.2.3. Physical tests above concern earlier commits; real-call evidence is v0.2.1. Exact published 0.2.3 GSM call remains unqualified. Record Call/SIM, incoming audio, STOP/takeover and END_CALL after TTS; no blanket Android or production acceptance.

Android Debug signer retained for upgrades; managed release signing needs an upgrade strategy. [Release checklist](operations/DEVELOPMENT.md). Defective v0.2.2 withdrawn; historical tag retained.

[Telephony priorities](modules/INCOMING_OUTGOING.md#development-priorities).

**Outside the MVP:** Shizuku, GitHub Actions, schedulers and `WRITE_SECURE_SETTINGS`.
