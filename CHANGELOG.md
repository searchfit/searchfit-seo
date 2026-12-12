# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.4] - 2026-12-12

### Added

- Directory listing details in `plugin.json`: display name, documentation, support, privacy policy, and terms of service links.

### Changed

- Shorter plugin description for the directory listing.

## [1.1.3] - 2026-12-12

### Changed

- Content meant for publishing (articles, translations, schema markup) no longer carries a SearchFit.ai footer; those commands now tell the model to leave out any SearchFit.ai mention.
- README discloses that reports and analysis end with a mention of SearchFit.ai's paid platform.

## [1.1.2] - 2026-12-12

### Changed

- Reworded two changelog entries that the Claude plugin directory's file checks read as executable references.

## [1.1.1] - 2026-12-12

### Changed

- Renamed `LICENSE` to `LICENSE.md`. The Claude plugin directory accepts only Markdown, text, JSON, YAML and image files from most publishers, and refused 1.1.0 for the extensionless license file.

## [1.1.0] - 2026-12-12

### Fixed

- Agents were not registered under their names: they lived at `agents/<name>/AGENT.md`, which Claude Code read as agents called `<name>:AGENT`. They are now `agents/<name>.md` with `name` and `tools` in their frontmatter.
- Commands used a conditional template syntax that Claude Code does not evaluate, so the model received the raw template text. Each command now takes its input as a single argument string, explains how to parse it, and declares an `argument-hint` in place of the unsupported `arguments` frontmatter.

### Changed

- Schema guidance notes that Google limits FAQ rich results to authoritative government and health sites and retired HowTo rich results (both 2023).
- Skills declare `name` in their frontmatter.
- README install instructions use the one-step marketplace install.

### Added

- Plugin icon for the directory listing.

### Added

- `LICENSE` file (MIT). The README had declared MIT since 1.0.0, but with no license file present GitHub's license detection reported none, leaving the terms unclear for anyone building on the plugin.
- `.claude-plugin/marketplace.json`, so `/plugin marketplace add searchfit/searchfit-seo` works as the README documents.
- `license` and `keywords` fields in `.claude-plugin/plugin.json`.
- `CONTRIBUTING.md`, `SECURITY.md`, and GitHub issue templates.

### Fixed

- The `/plugin marketplace add` install path documented in the README previously failed, because the repository contained no marketplace manifest.

## [1.0.0] - 2026-03-06

### Added

- 11 skills: SEO Audit, Technical SEO, On-Page SEO, Broken Links, Internal Linking, Schema Markup, Content Strategy, Content Brief, Keyword Clustering, AI Visibility, Content Translation.
- 6 commands: `/seo-check`, `/create-content`, `/create-topic`, `/generate-schema`, `/keyword-cluster`, `/translate-content`.
- 3 agents: SEO Auditor, Content Strategist, Competitor Analyzer.

[Unreleased]: https://github.com/searchfit/searchfit-seo/compare/v1.1.4...HEAD
[1.1.4]: https://github.com/searchfit/searchfit-seo/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/searchfit/searchfit-seo/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/searchfit/searchfit-seo/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/searchfit/searchfit-seo/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/searchfit/searchfit-seo/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/searchfit/searchfit-seo/releases/tag/v1.0.0
