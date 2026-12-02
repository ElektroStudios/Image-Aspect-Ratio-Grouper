# Repository and engineering baseline

## Observed revision
- Repository: ElektroStudios/Image-Aspect-Ratio-Grouper, main, `1e23945c11ecd3cb5d8a9f7af1a34a10c64deda9` (installer update). The supplied snapshot matches the 17 inspected Git blobs after CRLF-to-LF normalization. This is a historical baseline, not a requirement to reset the user's current worktree.
- Product version 1.1.0.0, changelog v1.1.0. The earlier Sorter / 16:9-only names are obsolete. Preserve the final product name and namespace `ImageAspectRatioGrouper`.
- `Source/Image Aspect Ratio Grouper.slnx` contains four projects targeting .NET Framework 4.8 (not net481 or net10):
  - `Source/Image Aspect Ratio Grouper/Image Aspect Ratio Grouper.vbproj`: classic VB WinExe, `My.MyApplication`, `MyType=WindowsForms`; GUI orchestration, forms, settings, controls, theming, Win32 interop.
  - `Source/Image Aspect Ratio Grouper.Core/Image Aspect Ratio Grouper.Core.vbproj`: SDK-style shared DLL; Core, shared CommandLine syntax/help/exit codes, Infrastructure/UtilApplication. No dependency on GUI or CLI.
  - `Source/Image Aspect Ratio Grouper.CLI/Image Aspect Ratio Grouper.CLI.vbproj`: SDK-style console Exe, `ImageAspectRatioGrouper.CommandLine.Program`; references Core, never launches GUI.
  - `Source/Image Aspect Ratio Grouper.Tests/Image Aspect Ratio Grouper.Tests.vbproj`: SDK-style xUnit v3 executable; references all three, `RuntimeIdentifier=win-x64`, `TestingPlatformDotnetTestSupport=true`.
- AnyCPU, executables Prefer32Bit=False. All four use strict VB options. At baseline all 90 VB files have UTF-8 BOM and CRLF. Follow nearby region structure and explicit types; apply the full [coding standards](coding-standards.md), without mass reformatting.
- GUI uses explicit Compile/EmbeddedResource/None items. Register newly introduced files correctly; SDK projects use implicit includes. Preserve Resources/Settings/Application generated files and Visual Studio designer compatibility.
- PackageReference, no packages.config in the supplied tree. GUI: Ookii.Dialogs.WinForms 4.0.0, SkiaSharp 4.156.1, **System.Resources.Extensions 11.0.0**. Core, CLI and Tests also reference SkiaSharp 4.156.1; direct references in executables deliberately copy native libraries. Tests: xunit.v3 4.0.3, xunit.runner.visualstudio 4.0.1, Microsoft.NET.Test.Sdk 18.12.0. Re-check actual versions and target frameworks before every change.
- Sonar builds with `GenerateResourceUsePreserializedResources=false`; this is not evidence that the resource package is obsolete. Do not remove it, add a resolver, change generated resource format or convert the GUI to SDK-style merely to obtain a sandbox build.
- Preserve existing assembly metadata, documented public contracts, `InternalsVisibleTo` and test access. Use real project references rather than duplicate shared classes. Do not copy another image organizer's algorithm or settings into this project.

## Source of truth and conflict policy
Explicit current user requirements take precedence, then actual checkout and project-specific contracts, then general standards. Historical conversations explain decisions; they do not prove that a proposed patch was applied or works. Re-check current files, commit bodies and tests. Label confirmed implementation, historical results and prospective improvements separately. Keep work scoped to the requested feature; no opportunistic rewrites.
