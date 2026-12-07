# OmniShizuku-ADB-Magisk

Automated mirror & index of Root (`root-modules`) and Non-Root / ADB (`non-root-modules`) modules from `https://www.magiskmodule.com` for [OmniShizuku](https://github.com/krishna3163/OmniShizuku).

- `root-modules.json` — Root / Magisk / KernelSU / LSPosed modules catalog.
- `non-root-modules.json` — Non-root ADB / Shizuku modules catalog.
- `modules.json` — Combined deduplicated catalog.
- `sync_meta.json` — Timestamp, counts, and rate-limit status of the last daily scan.
- `.github/workflows/daily-scan.yml` — Daily automated scanner with HTTP 429/5xx exponential backoff and cooldown retries.
