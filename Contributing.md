Bug reports, suggestions and code contributions are all welcome.

## Report a problem

Open an issue in [Issues](https://github.com/leemysw/yovoice/issues) and include as much of this as you can:

- OS: macOS / Windows 10 / Windows 11, and the version number
- Installer: dmg / setup / cuda12.4 / cuda13.3 / self-built, and the yovoice version
- On Windows: GPU and driver
- On Windows: install location — system drive / other drive (this affects where data and logs live)
- The model and precision you used
- Steps to reproduce, actual result and expected result
- Logs: Settings › General › Diagnostics › “Open log folder”. Before posting, check for paths or other details you don't want to make public
- From the next release, you can simply click “Export diagnostics” in Settings › Logs and attach that one file.

## Help especially wanted: testing on real Windows machines

The maintainer has no Windows device, so the Windows build relies only on CI compilation and automated checks ([#54](https://github.com/leemysw/yovoice/issues/54)). If you have a Windows 10/11 PC, simply testing and reporting problems helps a lot. If you use AI coding tools such as Claude Code, Codex or Cursor, you're also welcome to fix issues directly and send a PR.

## Contribute code

1. Fork the repository and create a branch from `main`.
2. Read [AGENTS.md](https://github.com/leemysw/yovoice/blob/main/AGENTS.md) in the repository root and the [development guide](https://github.com/leemysw/yovoice/blob/main/docs/development.md): they describe the project layout, dependency direction and conventions, and AI coding tools read them automatically.
3. Install the toolchain listed under “Requirements” in the development guide: Node 22+, pnpm, Go, Python; on Windows you also need the .NET SDK, among others.
4. Develop and preview:

   ```sh
   make install
   make app-run
   ```

   On Windows without GNU Make, use `scripts/desktop/build-windows.ps1`.
5. Before committing, run `make check`. It runs the frontend lint, build and browser tests, plus Go formatting checks, static analysis and race tests. Before the first run, install the test browser with `pnpm --dir web exec playwright install chromium`.
6. Record user-visible changes under `Unreleased` in `CHANGELOG.md`.
7. Open a pull request against `main` of `leemysw/yovoice`. CI on the PR checks and packages the app on macOS and Windows.

## Help translate

UI strings live in [`web/src/shared/i18n/catalogs/`](https://github.com/leemysw/yovoice/tree/main/web/src/shared/i18n/catalogs), one JSON file per language. English (`en.json`) is the source language; strings missing in other languages fall back to English.

- If a translation reads unnaturally, just edit the corresponding file and send a PR. Don't translate placeholders in curly braces such as `{name}`.
- Native menus and dialogs (the macOS and Windows window apps) currently exist only in Chinese and English and are not in these files.
- To add a new interface language, besides adding a JSON file you need to register it in the code as described in the development guide. Please open an issue to discuss first.

Improvements to the user docs (English `*.md` and Chinese `*_zh.md` under `docs/`) are welcome too.

## Improve this wiki

The wiki explains how to use yovoice. Reference material that is tightly tied to the code version (model parameters, CLI, API, score format) lives in the repository's `docs/`; the wiki only links to it, so the two never drift apart.
