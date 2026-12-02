---
name: image-aspect-ratio-grouper
description: >-
  Use for all development, maintenance, reviews, tests, bug fixes, UI, CLI, packaging and documentation in Image Aspect Ratio Grouper: VB.NET net48 WinForms, shared Core, console application, aspect ratio classification, image dimensions, SkiaSharp, safe file moves, concurrent grouping, settings, controls and xUnit v3. Usar al modificar, revisar, probar o mantener este repositorio.
---

# Image Aspect Ratio Grouper

## Mandatory workflow
1. Inspect the current supplied checkout, git status, relevant sources, projects, tests and changelog. Do not reset to a historical revision. Respect explicit scope and static-only instructions. Read [coding standards](references/coding-standards.md) in full before writing code or tests, plus [repository baseline](references/repository-and-standards.md) and [historical lessons](references/lessons-and-regressions.md).
2. Load relevant references below before making changes; inspect affected callers in Core, GUI and CLI. Distinguish current behavior from historical bugs and proposed changes. Do not import another project's settings, algorithm or old rejected implementation.
3. Protect original image bytes and destination identity; no overwrites, arbitrary deletes, full pixel decoding or reprocessing during enumeration. Keep GUI responsive and preserve native editing, shared height/appearance, preferences and CLI contract.
4. Add targeted regression tests; preserve existing tests and Windows-only requirements. Verify actual target/configuration with [testing and verification](references/testing-and-verification.md) when allowed. No false build/test/visual claims.
5. Follow [delivery and release](references/delivery-and-release.md); use exact paths, report changes and limitations. No remote writes unless authorized.

## Reference map
- [Aspect ratio and dimensions](references/aspect-ratio-and-dimensions.md): classification, defaults, folder tokens, supported formats, native SkiaSharp.
- [Filesystem and grouping](references/filesystem-and-grouping.md): traversal, per-directory output, collision policy, cancellation, safety.
- [CLI and startup](references/cli-and-startup.md): real console, parsing, help, output, exit codes, GUI arguments.
- [UI progress and preferences](references/ui-progress-and-preferences.md): layout, queues, settings, progress, close lifecycle.
- [Controls, theming and log](references/controls-theming-and-log.md): shared input height, DPI, toggle captions, DWM, RTF/scrolling.
- [Testing and verification](references/testing-and-verification.md): xUnit, fixtures, Windows/STA, CI and manual regression matrix.
- [Historical lessons](references/lessons-and-regressions.md): confirmed decisions and separately labeled audit candidates.
- [Delivery and release](references/delivery-and-release.md): version, changelog, packaging and git.

## Definition of done
The requested behavior is preserved or deliberately changed, all affected consumers and target APIs checked, no unrelated edits or data loss, regression tests cover the change, actual verification and blocked checks reported, documentation and version consistent where applicable, technical skill copies synchronized. If an instruction conflicts with a more specific current user requirement or real project contract, follow that requirement and explain the exception.
