# Release notes

[简体中文](CHANGELOG.zh-CN.md) · [Project overview](README.md)

## 1.9.7 — 2026-12-29

[Download V1.9.7](https://github.com/Harryyu24/MAM-Platform/releases/tag/v1.9.7) · Valid through 30 June 2027 inclusive

- 08 Inquiry I — Spatial Modeling retains nine default tasks across S, S+ and H and supports custom banks and report export.
- 09 Inquiry II — Programmable Geometry supports load-bearing and deformation investigations, simulations, project import and report export.
- The Teacher Portal supports batch imports, local group statistics and individual action histories. A failed geometry startup no longer blocks teacher sign-in.
- Individual reports and online hints have separate model and data mode settings.

Group statistics run locally. Individual AI feedback and online student hints are optional and may incur OpenAI API charges. Check school authorization and privacy requirements before use. Store plaintext JSON reports in a restricted folder because they may include student details.

The maintainer confirmed successful use in SketchUp, a valid signature and permission to distribute the assets. The package contains 17 encrypted Ruby implementation files. The loader, interface and images remain readable. To preserve the signature, the installer retains its DEV label and pre-signing notes. Check the signature in SketchUp Extension Manager. Specific OS and SketchUp versions were not reported.

[MAM_Platform_V1.9.7.rbz](https://github.com/Harryyu24/MAM-Platform/releases/download/v1.9.7/MAM_Platform_V1.9.7.rbz) · [SHA256SUMS.txt](https://github.com/Harryyu24/MAM-Platform/releases/download/v1.9.7/SHA256SUMS.txt) · 735,362 bytes

SHA-256 `c44da61052ab2123fbbd1eba5b60dba9811829db6e0b03ce642e860e3da3c82d`

## 1.8.1 — 2026-12-25

[Download V1.8.1](https://github.com/Harryyu24/MAM-Platform/releases/tag/v1.8.1). **Time-limited release, valid through 30 June 2027 (inclusive).** The extension uses the computer’s local date. A reminder appears on 24 June. Modules 01–08 stop working on 1 July 2027. Existing models are preserved.

- Clearer edges and transparent faces in 01–03. Explore horizontal sections, wave height maps and radial profiles in 04. Both wave models use a consistent cycle count.
- Module 05 adds extrusion and cube-stack projection tasks. Module 08 introduces three levels of Spatial Training 1 with a 60-second timer per question. H gives immediate results and supports extra challenges after the grade target is met.
- The 13 internal Ruby files are encrypted. Frontend assets remain readable. The maintainer confirmed hands-on testing in SketchUp, a valid signature and permission to distribute the included assets. Exact OS and SketchUp versions were not supplied. Test on a copy before classroom use. The installer retains the earlier DEV and unsigned-build wording.

[MAM_Platform_V1.8.1.rbz](https://github.com/Harryyu24/MAM-Platform/releases/download/v1.8.1/MAM_Platform_V1.8.1.rbz) · 554330 bytes · [SHA256SUMS.txt](https://github.com/Harryyu24/MAM-Platform/releases/download/v1.8.1/SHA256SUMS.txt)

```text
170befac6ce6b12b9aeff22406b2b708db60f1a84e5cdd26df3dff8be1ac889e
```

## 1.4.0 — 2026-12-12

[Download V1.4.0](https://github.com/Harryyu24/MAM-Platform/releases/tag/v1.4.0). The maintainer authorized this release and reports completed SketchUp hands-on validation on a local MacBook, with a valid signature.

### Added and improved

- Lightweight geometry previews for modules 01–05, with representative examples, read-only input snapshots and actual result snapshots where applicable.
- Six parametric models: wave surface, regular prism, conical frustum, surface of revolution, twisted prism and radial ripple surface.
- Editable, locally composed English prompts for Meshy and Veras, with saved-round comparisons and guidance for evaluating design constraints.
- Existing module numbering, shared workspace and A–F storage slots retained.

### Fixed

- Translation preview now moves every vertex by the same requested vector, preserving the shape and matching the intended operation.

### Validation and limitations

- Source-level syntax, mathematical mesh, input-validation, prompt-state and packaging checks have passed in the development environment.
- The maintainer confirmed hands-on SketchUp validation and signature validity on a local MacBook on 12 December 2026. Exact SketchUp/macOS versions and a detailed case-by-case test record were not supplied. This does not establish compatibility across other systems or versions.
- Motion and Boolean results are computed by SketchUp after execution; representative previews are not arbitrary-input geometric solvers.
- Canvas previews use approximate depth sorting without exact hidden-line classification. Curved geometry is discretized.
- AI prompt history is session-only. External AI outputs may not satisfy geometric constraints.

### Installer integrity

- Download: `MAM_Platform_V1.4.0.rbz`, 489610 bytes; 13 encrypted internal Ruby files and a signature file. Frontend resources remain readable.
- SHA-256: `db828a4a0b60464f69cfc7bff990316e54221a88d4cdd33b73269910a2154101`.
- The maintainer-supplied signed archive is unchanged; only the download filename has been standardized. The bundled historical README still contains DEV/unsigned wording from before signing. These release notes record the current publication and maintainer-confirmed signature status.

## Public repository — 2026-12-12

- Established English and Chinese project overviews, user guides, release notes and feedback forms.
- The initial documentation setup preceded the V1.4.0 software release listed above.
