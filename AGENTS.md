# AI Calls — agent instructions

- MVP: GSM only, without Shizuku, S22+ / Android 16. [Status](docs/PROJECT.md) · [QA](docs/operations/DEVELOPMENT.md).
- Modules: app (UI), conversation-core (JVM state), conversation-tools (contracts), audio-bridge (PCM), privileged-helper (system), realtime-client (transport). Core/tools stay Android-free.
- GitHub + Mac Local Agent only; no Codex, Work, Actions or schedulers. main = code; agent-control = tasks/reports. [Agent](docs/operations/LOCAL_AGENT.md).
- Check HEAD, worktree and agent result; preserve existing changes. QA: preflight → JVM/Lab → S22+ → SHA-pinned report.
- GSM: exact Call/SIM, IDLE before install/host start, STOP/takeover, END_CALL after TTS, rollback. Real calls require consent.
- No personal data, WAV or keys in Git/logs; no FLAG_SECURE or unverified PASS.
- Reuse checkout and caches; no full QA archives or per-test clones. Retain SHA, outcome and necessary diagnostics; see [QA policy](docs/operations/LOCAL_AGENT.md).
