# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Semantic Versioning](https://semver.org/).

---

## \[1.4.1] - Unreleased

### Added 

- CLI: added CJK text encoding auto-detect to subcommand `covert` on input file.

---

## \[1.4.0] - 2026-11-09

### CLI synchronization with OpenccJava v1.5.0

- Added the public `TextConverter` callback and shared native-backed CLI pipeline:
  compatibility normalization (extended takes precedence), OpenCC/punctuation conversion, then DeTofu.
- Added `-n` / `--norm-compat`, `-E` / `--norm-compat-extended`, and `--detofu` to text, Office,
  and PDF conversion, including stable level aliases and extract-only ignored-option reporting.
- Replaced temporary-directory Office extraction with streaming ZIP reconstruction, in-memory byte-array
  processing, validated transactional file publication, EPUB mimetype ordering, and safe entry checks.
  Retained existing OpenCC overloads and the public ZIP utility through one package pipeline.
- Synchronized help/completion, text config validation, encoding behavior, PDF progress, and error exits.
  Commands return exit codes so the instance-owned JNI wrapper closes before the main process exits.
- Added Windows CLI and Office regression coverage. Native loading and packaging remain unchanged.
- Intentionally omitted `dictgen`, `--detofu-file`, and pure-Java engine/mapping code; these are not
  supplied by the current native wrapper. macOS/Linux validation awaits updated JNI bridges.

### Added

- Added immutable custom dictionaries to the Java API through `CustomDictSpec`, `CustomDictMode`, `DictSlot`, and the
  new `OpenCC` custom-dictionary constructors.
- Added low-level in-memory custom dictionary construction to `OpenccWrapper`.
- Added repeatable `-D` / `--custom-dict=<slot:append|override:path>` support to the `openccjni-cli convert` command.

### Changed

- Configured `OpenCC` objects now own one native wrapper, implement `AutoCloseable`, load custom dictionary files once
  during construction, and support concurrent conversion while their configuration remains unchanged.
- Expanded Java 8-compatible Javadocs and README examples for custom dictionaries and resource ownership.

---

## \[1.3.0] - 2026-07-22

### Added

- Added Hong Kong phrase conversion configs: `s2hkp`, `hk2sp`, `t2hkp`, and `hk2tp`.
- Added Java bytecode-version metadata to generated JAR manifests.

### Changed

- Updated `opencc-fmmseg-capi` and the bundled dictionary data to v0.11.5.
- Improved CJK PDF paragraph reflow, including dialog, list-item, punctuation, and bracket-boundary handling.
- Allowed text extraction from protected PDFs when accessibility extraction is permitted.
- Improved the `openccjni-cli office` subcommand.
- Improved Windows and Bash launchers, including Java 8 Unicode-path handling and Git Bash/MSYS classpath compatibility.
- Restored native loading to `OpenccWrapper` and clarified thread-safety and custom-native guidance.
- Improved package Javadoc and corrected Java API `@since` metadata.

### Fixed

- Made `OfficeHelper.OFFICE_FORMATS` immutable and enforced conversion-result invariants.
- Propagated ZIP-entry failures instead of silently producing incomplete archives.

---

## \[1.2.2] - 2026-04-25

### Fixed

- `OfficeHelper.convert(File, File, ...)` now rejects `null` output targets instead of returning a misleading success
  result during Office document conversion.
- Cleared stale Java/native last-error state when `OpenCC` config construction or `setConfig(...)` succeeds after an
  earlier invalid config.
- Aligned JNI last-error handling with `opencc-fmmseg-capi` by exposing `opencc_clear_last_error()` and normalizing the
  native `"No error"` sentinel to the empty string in Java.

### Changed

- Improved documentation: aligned `README.md` public API and sample code with the actual `openccjni` package surface.
- Clarified `OpenCC.convert(...)` JavaDoc to document when `lastError` is cleared or set for `null`, empty, and
  invalid-configuration inputs.

- Reduced `OpenccConfig` lookup initialization overhead by removing redundant lowercase key insertion.
- Revalidated Java/JNI error handling against updated `opencc-fmmseg-capi` v0.9.2 headers and added regression tests for
  invalid-config recovery and native no-error sentinel normalization.
- Update `opencc-fmmseg-capi` native to `v0.9.2`

---

## \[1.2.1] - 2026-03-24

### Changed

- Updated `opencc-fmmseg-capi` native library to v0.9.1
- Linux binaries are now built with manylinux2014 compatibility (glibc ≤ 2.17)

---

## \[1.2.0] - 2026-02-21

### Added

- Added PDF file type supported as input in `openccjni-cli` subcommand `pdf`
- Set `OpenccConfig` as single source of truth for OpenccJNI configuration.

### Changed

- Refactored `OfficeHelper` to include a core `byte[]`-based `convert()` API for in-memory document processing.
- Updated conversion result handling: introduced unified abstract `Result` base class with concrete `FileResult` and
  `MemoryResult` subtypes.
- Ensured backward compatibility: legacy `Result` return type remains valid and unchanged for existing users.
- Updated `opencc-fmmseg-capi` to v0.9.0

---

## \[1.0.3] - 2025-10-23

### Changed

- Update natives to `opencc-fmmseg` v0.8.3

---

## \[1.0.2] - 2025-10-04

### Added

- Added `isParallel()` and `setParallel(...)`

### Changed

- Update natives to `opencc-fmmseg` v0.8.2

### CLI

- **Java 25 compatibility**: start scripts now pass  
  `--enable-native-access=ALL-UNNAMED` by default (via `applicationDefaultJvmArgs`).  
  This silences restricted-native warnings on JDK 25+ and future-proofs JNI usage.
- **Runnable JAR**: still supported; when launching the JAR directly on JDK 25+ you must pass the flag yourself:

```bash
java --enable-native-access=ALL-UNNAMED -jar openccjava-cli-1.0.3.jar convert -c s2t -p
```

## \[1.0.0] - 2025-08-31

### 📝 Changelog

- Initial stable release.
- Published to Maven Central.
- Bundled native libraries for Windows, Linux, and macOS.
- Added Javadoc and source jars.
- 


