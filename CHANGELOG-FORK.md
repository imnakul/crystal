# Fork changelog

What this fork changes compared with [crystal-inc/crystal](https://github.com/crystal-inc/crystal), newest first.
Upstream's own changes are not listed. Mark each entry **Upstreamable** (could be offered to
upstream) or **Fork only**.

## 2026-12-30

- **Fork only** · The Windows build removes the `apps/server` link to Crystal's private server before
  installing dependencies, because `pnpm` rejects the text file Windows checks out in its place.

## 2026-12-29

- **Upstreamable** · `scripts/windows-native.ps1` no longer fails when Node or Git is on `PATH` more than
  once; it uses the first Node, and the first Git that ships `bash.exe`.
- **Fork only** · Added a GitHub Actions workflow that builds an unsigned Windows x64 installer
  from the `windows` branch (`.github/workflows/fork-windows-build.yml`).
- **Fork only** · Added this changelog, and the fork rules in `.oneagent/instructions.md`
  (which `AGENTS.md` points to).
