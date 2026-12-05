# Build and release

Gradle wrapper, JDK 21, Android SDK Platform 37, ANDROID_HOME. Run scripts/bin/test-profile.sh preflight and full; build with ./gradlew :app:assembleRelease. Debug suffix: .s8lab.

## Current MVP release

See [published APK, checksums and scope](../PROJECT.md). v0.2.2 withdrawn (Wireless ADB/GSM bootstrap defect); tag only, no old APK links. v0.2.3 retains the Debug signer. Exact-release real GSM qualification is still needed.

## Subsequent release checklist

1. Decide license; review redistribution terms and notices, pin model catalog revisions. [Licensing](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository).
2. Select managed signing key, compare certificate with previous APK; plan upgrade or document fresh install. Keep keys/backups outside Git. [Android signing](https://developer.android.com/studio/publish/app-signing).
3. Build clean main; record SHA, version, increasing versionCode, APK SHA-256 and signer. On S22+ in IDLE keep rollback APK; verify clean install, Phone role, Wireless ADB, host start, SIM, model, English/Polish UI, prompts and speech.
4. With consent, verify incoming call, two-way audio, STOP/takeover and END_CALL after TTS on exact APK. Record SHA and unverified language/outgoing scope; exclude private audio/identifiers.
5. After approval tag verified commit, publish regular release (prerelease only when required) with signed APK, SHA256SUMS.txt, tested scope and upgrade notes. Assets immutable; verify README links.

Review git log --first-parent --oneline v0.2.2..main. Summarize user-facing changes and link prior-tag comparison. [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases).
