# Image Aspect Ratio Grouper

## Mandatory project skill
Use `image-aspect-ratio-grouper` for all work on this repository: implementation, review, bug fixes, refactoring, tests, documentation, build and release preparation.
Select exactly one local copy, using native skill discovery where available:
- OpenAI Codex and compatible agents: `.agents/skills/image-aspect-ratio-grouper/SKILL.md`.
- Claude Code: `.claude/skills/image-aspect-ratio-grouper/SKILL.md`.
- Other agents: prefer their supported discovery mechanism; otherwise use the `.agents/skills/` copy.
If the preferred copy is unavailable, the identical alternative may be used. Do not combine copies. Resolve references relative to the selected skill directory. If no copy is accessible, report this limitation rather than inventing instructions.

## Non-negotiable requirements
- Read the complete coding standards, repository baseline, historical lessons and task-relevant references. Use the actual checkout and current user requirements, not stale transcripts. Keep project-specific rules isolated.
- Preserve .NET Framework 4.8 compatibility, separate real CLI/GUI and shared Core, xUnit v3, actual package versions and the existing Visual Studio designer. No dependency migration merely for sandbox convenience.
- Group original images by downwards crop-height classification without editing pixels or overwriting files. Preserve safe per-directory moves, cancellation and honest partial outcomes. Tests use isolated temporary files only.
- Keep GUI responsive with buffered progress; protect shared input height, actual font inheritance, log selection/scrolling, light/dark behavior and settings. Do not sacrifice functionality for a superficial fix.
- Respect explicit static-only instructions, preserve uncommitted changes, never commit, push, publish or release without explicit authorization. Report actual static checks/builds/tests, including skips and blocked checks. Never claim unexecuted tests passed.
- Keep both technical skill copies byte-identical whenever updating either one. Private NOTES.md is local only: do not read as technical instructions, copy to shared skills, stage, publish or include in public delivery. Do not modify .gitignore to enforce this.
