# Release notes

[简体中文](CHANGELOG.zh-CN.md) · [Project overview](README.md)

## 1.4.0 — Unreleased

No public installer is available yet. The following describes the current implementation under validation; it is not a claim of completed SketchUp testing.

### Added and improved

- Lightweight geometry previews for modules 01–05, with representative examples, read-only input snapshots and actual result snapshots where applicable.
- Six parametric models: wave surface, regular prism, conical frustum, surface of revolution, twisted prism and radial ripple surface.
- Editable, locally composed English prompts for Meshy and Veras, with saved-round comparisons and guidance for evaluating design constraints.
- Existing module numbering, shared workspace and A–F storage slots retained.

### Fixed

- Translation preview now moves every vertex by the same requested vector, preserving the shape and matching the intended operation.

### Validation and limitations

- Source-level syntax, mathematical mesh, input-validation, prompt-state and packaging checks have passed in the development environment.
- SketchUp installation, signature validation, native operations, undo/redo, persistence and supported system/version combinations still require hands-on testing.
- Motion and Boolean results are computed by SketchUp after execution; representative previews are not arbitrary-input geometric solvers.
- Canvas previews use approximate depth sorting without exact hidden-line classification. Curved geometry is discretized.
- AI prompt history is session-only. External AI outputs may not satisfy geometric constraints.

## Public repository — 2026-12-12

- Established English and Chinese project overviews, user guides, release notes and feedback forms.
- No installer or public software Release published in this documentation update.
