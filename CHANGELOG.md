# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-01-14

### Added

- Initial release of External Rules plugin for Claude Code
- Support for importing rules from Cursor (`.cursor/rules/*.mdc`)
- Support for importing rules from Windsurf (`.windsurfrules`)
- Support for importing rules from GitHub Copilot (`.github/copilot-instructions.md`)
- Support for importing rules from Aider (`CONVENTIONS.md`)
- `/external-rules` command for configuration
- `/external-rules:status` command for viewing current settings
- Automatic rule injection via UserPromptSubmit hook
- YAML frontmatter parsing for rule files
- Recursive directory scanning for Cursor rules
- Per-source enable/disable configuration
- Local settings storage in `.claude/external-rules.local.md`
