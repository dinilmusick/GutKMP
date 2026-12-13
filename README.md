# GutKMP

Global Utilities (`Gut`) for **Kotlin Multiplatform** (Android / JVM & iOS) in the **ULTRST Armada** ecosystem.

## Targets
- `jvm()` (Android / JVM compatible)
- `iosArm64()`, `iosSimulatorArm64()`, `iosX64()`

## Responsibilities
- Deterministic `GutResult` error handling
- Strict HTTPS URL validation & normalization (`UrlValidator`)
- Semantic version parsing & comparison (`Semver`)
- Exponential backoff with jitter (`BackoffPolicy`)
- String utilities (`GutStrings`)

## Build & Test
```bash
gradle jvmTest --no-daemon
```
