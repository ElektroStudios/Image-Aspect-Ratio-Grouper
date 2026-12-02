# Tests and verification

## Existing infrastructure
- `Source/Image Aspect Ratio Grouper.Tests/` targets net48, xUnit v3 4.0.3, runner.visualstudio 4.0.1, Microsoft.NET.Test.Sdk 18.12.0. Keep current test framework; SDK implicit includes and InternalsVisibleTo. 138 Fact and 22 Theory attribute occurrences in supplied VB source are not actual executed case counts. Recount when needed. Use existing namespaces/categories/styles, typed VB and complete XML docs; avoid brittle sleeps and changing assertions just to obtain a pass.
- Core tests: AspectRatioTests, AspectRatioCalculatorTests, ImageGroupingModelTests, ImageGroupingServiceTests, ImageDimensionReaderTests, DirectoryPathResolverTests. Cover 14 ratios, 64:27, tolerance/minimum equality, odd/even crop, too wide/small, invalid input, non-recursive and per-directory recursive grouping, exact suffix, empty and missing roots, corrupted/locked images, duplicate names, rerun with unchanged options, cancellation, counter consistency and junction skip. Compare contents/hash before and after moves. Add extreme dimensions/overflow, link containment and mid-operation cancellation tests for affected changes.
- `TestImageFactory` produces synthetic fixtures; GDI+ classic formats, Skia WebP/ICO (including 512px icon with zero encoded dimension byte). Existing AVIF coverage includes corrupt file; no valid AVIF encode fixture available in historical test factory. Do not claim verified AVIF decoding from a corrupt-only test; add a small lawful known-good fixture if needed. Test PNG content with WebP extension, mixed case extension, .jpg2 and destination collision. Ensure native dependencies actually loaded, not skipped by testing only PNG.
- CommandLineParserTests, CommandLineApplicationTests, CommandLineOutputTests, CommandLineProcessTests: alias duplicates, malformed path/switch, help precedence and generated examples, independent settings, actual UTF-8 output, header, progress/summary, exit code/stderr. Test real CLI binary in separate process with redirected stdout/stderr and bounded timeout; copy artifacts to unique temp directory for missing DLL test, never delete DLL in real build output. Capture both streams concurrently and terminate/dispose only the spawned process on timeout.
- ControlTests, MainFormTests, BufferedProgressTests, StartupArgumentsTests, UserPreferencesTests, ThemeManagerTests, ThemePaletteTests: preserve layout/height/forwarding/selection/caret/scroll and preference snapshot coverage. Use StaThreadRunner; isolate tests using SharedStateCollection (DisableParallelization=True), SettingsSnapshot and temporary directories. Do not mutate user's persistent settings or real files. Restore StartupArguments.Current and theme/settings after tests. Windows-only tests use existing `TestEnvironment.IsWindowsDesktopFramework`, Fact Skip/SkipUnless/SkipType mechanism. No elevation for junction fixtures; remove the link itself before recursive cleanup and verify ownership. Don't broaden platform skips to hide product defects.
- Historical Mono runs and compilation against reference assemblies are not Windows verification. Transcript final reported 254 passed of 266, 12 Windows-only skipped; these are historical, not current results. GDI+, DWM, native child metrics, title bar, real DPI/text scale and x86/x64 deployment must be verified on Windows.

## Actual build and test workflow
Run only if requested/permitted and relevant; static-only means no restore/build/run. Locate Visual Studio MSBuild with .slnx support and installed net48 targeting pack/SDK; use actual configuration. Do not install tooling without permission, clear shared NuGet caches unnecessarily, rewrite target frameworks or manufacture a temporary stub solution and call it a real build. Existing AppVeyor uses Visual Studio 2026, nuget restore, MSBuild Release for solution and explicit test project -restore, then runs the xUnit v3 test executable directly (not MSTest). Sonar uses JDK17 and MSBuild with GenerateResourceUsePreserializedResources=false.

Example PowerShell 5.1 from repository root (adjust paths only after inspecting actual output; tools must be available):

```powershell
$solution = 'Source\Image Aspect Ratio Grouper.slnx'
$testProject = 'Source\Image Aspect Ratio Grouper.Tests\Image Aspect Ratio Grouper.Tests.vbproj'
nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
msbuild $solution /p:Configuration=Release /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Solution build failed.' }
msbuild $testProject /p:Configuration=Release -restore
if ($LASTEXITCODE -ne 0) { throw 'Test project build failed.' }
$runner = 'Source\Image Aspect Ratio Grouper.Tests\bin\Release\net48\win-x64\Image Aspect Ratio Grouper.Tests.exe'
if (-not (Test-Path -LiteralPath $runner -PathType Leaf)) { throw 'Test executable not found.' }
& $runner
$testExitCode = $LASTEXITCODE
if ($testExitCode -ne 0) { throw "Test runner failed: $testExitCode" }
```

This mirrors actual CI; if using Sonar's resource property for local verification, disclose the changed configuration. Inspect runner summary: nonzero tests executed, total/passed/failed/skipped separately; no green claim for zero tests or skipped coverage. Record exact commands, target, tool versions, exit codes and test counts. Use existing runner-supported result export when useful, check available switches with runner help rather than guessing. Do not use `--no-build` against stale outputs. A failed build blocks meaningful full test claims. Build with zero new errors/warnings; don't suppress real diagnostics. Manual Windows matrix: GUI first-run and persisted settings, light/dark switch both directions, 100%/110% text scaling and 125%/150% DPI, inherited font/controls, keyboard/selection, log scroll and selected text, thousands of files with responsive UI, cancel and close, both executables with native components present/missing, safe temp fixture directories only.
