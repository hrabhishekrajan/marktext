<p align="center"><img src="docs/assets/logo-small.png" alt="Inkwell" width="100" height="100"></p>

<h1 align="center">Inkwell</h1>

<div align="center">
  <strong>A simple and elegant open-source markdown editor focused on speed and usability.</strong><br>
  <sub>Available for Linux, macOS and Windows.</sub>
</div>

<br>

Inkwell is a fork of [MarkText](https://github.com/marktext/marktext), a WYSIWYG markdown editor. It supports CommonMark, GitHub Flavored Markdown, math (KaTeX), Mermaid diagrams, PlantUML, and multiple editing modes (focus, typewriter, source-code).

## Features

- Real-time preview (WYSIWYG) and clean source-code mode
- Markdown extensions: math (KaTeX), emoji, Mermaid, PlantUML, front matter
- Multiple editing modes: focus, typewriter, source code
- Paragraph and inline style shortcuts
- Export to HTML, PDF, and images
- Themes and dark mode
- Cross-platform: Linux, macOS, Windows

## Download and Installation

Builds are not yet published. To run from source, see [Development](#development).

## Development

Requirements: Node.js >= 22.12.0 and pnpm >= 10.

```bash
# Install dependencies (also patches native modules and downloads Electron)
pnpm install

# Run in development mode (renderer hot-reloads)
pnpm run dev

# Build and preview the application
pnpm run start

# Lint, typecheck and test
pnpm run lint
pnpm run typecheck
pnpm run test
```

### CI/CD and releases

- PRs run lint, typecheck, unit tests, E2E, and platform builds (Linux/macOS/Windows, x64 + arm64) via `.github/workflows/`.
- Releases are cut by pushing a version tag — `git tag vX.Y.Z && git push origin vX.Y.Z` — which triggers `release.yml` to build installers for all platforms and publish a GitHub Release.
- `upstream-sync.yml` crawls [marktext/marktext](https://github.com/marktext/marktext) hourly; when upstream `develop` moves ahead, it opens a merge PR that auto-merges once checks pass (merge conflicts are reported in a tracked issue instead).

See [AGENTS.md](AGENTS.md) for the full developer guide, directory layout, and build commands per platform.

## Contribution

- PRs should target the **`develop`** branch.
- Run `pnpm run lint` and `pnpm run test` before submitting.
- See [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md).

## License

[MIT](LICENSE).

Inkwell carries forward the work of the MarkText contributors — original MarkText is copyright [Luo Ran](https://github.com/Jocs) and the MarkText contributors.
