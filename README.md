# Ravona assets

Public, immutable data bundles used by the Ravona Android app. This repository contains no
application source code, credentials, user data, or signing keys.

- `catalog.json` is the signed asset manifest (ECDSA P-256 / SHA-256, DER signature in `catalog.json.sig`).
- `release_plan.json` records each upstream source URL and its SHA-256.
- Release `assets-v1` contains compressed speech language packs, the shared speech core
  (voice activity detection, paragraph formatting, spoken-language identification) and the
  requestable font packs added in later releases.

The app verifies every download against the SHA-256 from the manifest before installation and
keeps the bundled fallback catalog for offline first launch.

## Contents and licensing

- 38 speech recognition packs covering 75 languages and script variants. Upstream project:
  TinyASR, Apache-2.0. See `LICENSE-TinyASR-Apache-2.0.txt`. Model provenance and training-data
  attribution are documented in the upstream repository.
- Voice activity detection: Silero VAD, MIT. See `LICENSE-Silero-VAD-MIT.txt`.
- Spoken-language identification and paragraph formatting are part of the same upstream release.

All bundles are unmodified upstream files, renamed for stable delivery URLs. No DRM or access
control is bypassed. The model data is not secret; this repository exists to keep the installable
APK small and to version optional downloads independently of app releases.
