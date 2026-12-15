# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

[Unreleased]: https://github.com/hakulab/statusline/compare/v2.0.0...HEAD

## [2.0.0] - 2026-12-15

### Breaking changes

- Rename project, binary (`statusline`), package (`packages.statusline`), Home Manager module (`programs.statusline`), default config path (`$XDG_CONFIG_HOME/statusline/config.toml`), and cache directory (`$XDG_CACHE_HOME/statusline`) from `claude-statusline`; update flake inputs, agent `statusLine.command` settings, and config paths to `hakulab/statusline` ([#11](https://github.com/hakulab/statusline/pull/11))
- _(nix)_ Rename the Home Manager flake output from `homeModules.default` to `homeManagerModules.default`; update flake imports accordingly ([#13](https://github.com/hakulab/statusline/pull/13))

### Added

- Multi-agent harness registry supporting Claude Code (`claude`) and Antigravity CLI (`agy` / `antigravity`), with stdin auto-detection, `--agent` override, payload normalization, and per-harness `block` segment visibility ([#11](https://github.com/hakulab/statusline/pull/11))
- Per-harness `ccusage` subcommands (`claude`, `antigravity`) with isolated cache and lock files and validated `--refresh ccusage[:<sub>]` / `ccusage-daily[:<sub>]` targets ([#11](https://github.com/hakulab/statusline/pull/11))
- Optional `[cost_sources.match].agents` filter to scope external cost providers to specific harnesses ([#11](https://github.com/hakulab/statusline/pull/11))

[2.0.0]: https://github.com/hakulab/statusline/compare/v1.0.0...v2.0.0

## [1.0.0] - 2026-11-27

### Added

- Modular Nushell status line renderer for Claude Code with Git status, model alias and effort display, context usage, active block tracking, and daily spend ([#1](https://github.com/hakulab/claude-statusline/pull/1))
- Configurable `[layout]` (`rows`, `separator`, and per-row `separators`) with lazy execution that skips `git`, `ccusage blocks`, and cost providers when their segments are omitted from `rows` ([#2](https://github.com/hakulab/claude-statusline/pull/2))
- Optional `mode` (`vim.mode`) and `session` (`Sess: $X.XX`) built-in segments ([#2](https://github.com/hakulab/claude-statusline/pull/2))
- _(config)_ Automatic hiding of the 5-hour `block` segment (skipping `ccusage blocks`) in non-subscription environments when `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN` is set and non-blank, `ANTHROPIC_BASE_URL` differs from `https://api.anthropic.com`, or `CLAUDE_CODE_USE_BEDROCK`, `CLAUDE_CODE_USE_VERTEX`, or `CLAUDE_CODE_USE_FOUNDRY` is enabled ([#7](https://github.com/hakulab/claude-statusline/pull/7))
- _(theme)_ Configurable `[theme]` presets (`catppuccin-mocha` default, `catppuccin-latte`, `ansi`, and `monochrome`) and per-slot `[theme.overrides]` supporting 6-digit hex, ANSI 16 named colors, 256-color indices, `reset` / `default`, and SGR modifiers (`bold`, `dim`, `italic`, `underlined`, `reversed`) ([#5](https://github.com/hakulab/claude-statusline/pull/5))
- _(theme)_ `NO_COLOR` environment variable support that disables all ANSI escape sequences when set to a non-empty value ([#5](https://github.com/hakulab/claude-statusline/pull/5))
- Shared stale-while-revalidate caching with `flock --nonblock` locking and detached background refresh ([#1](https://github.com/hakulab/claude-statusline/pull/1))
- Pluggable TOML-configured cost providers: local `ccusage`, HTTP endpoints with `bearer_file`, `header_file`, and `bearer_env` auth and template variables, and external commands ([#1](https://github.com/hakulab/claude-statusline/pull/1))
- Nix flake package, overlay (`overlays.default`), and Home Manager module (`programs.claude-statusline`) ([#1](https://github.com/hakulab/claude-statusline/pull/1))
- Configuration reference in `docs/configuration.md` ([#2](https://github.com/hakulab/claude-statusline/pull/2))

[1.0.0]: https://github.com/hakulab/claude-statusline/releases/tag/v1.0.0

## [1.0.0-rc.2] - 2026-11-27

### Added

- _(theme)_ Configurable `[theme]` presets (`catppuccin-mocha` default, `catppuccin-latte`, `ansi`, and `monochrome`) and per-slot `[theme.overrides]` supporting 6-digit hex, ANSI 16 named colors, 256-color indices, `reset` / `default`, and SGR modifiers (`bold`, `dim`, `italic`, `underlined`, `reversed`); the default palette switches from ANSI 16 to 24-bit `catppuccin-mocha` (`preset = "ansi"` restores terminal-native 16-color output) ([#5](https://github.com/hakulab/claude-statusline/pull/5))
- _(theme)_ `NO_COLOR` environment variable support that disables all ANSI escape sequences when set to a non-empty value ([#5](https://github.com/hakulab/claude-statusline/pull/5))

[1.0.0-rc.2]: https://github.com/hakulab/claude-statusline/compare/v1.0.0-rc.1...v1.0.0-rc.2

## [1.0.0-rc.1] - 2026-11-27

### Added

- Modular Nushell status line renderer for Claude Code with Git status, model alias and effort display, context usage, active block tracking, and daily spend ([#1](https://github.com/hakulab/claude-statusline/pull/1))
- Configurable `[layout]` (`rows`, `separator`, and per-row `separators`) with lazy execution that skips `git`, `ccusage blocks`, and cost providers when their segments are omitted from `rows` ([#2](https://github.com/hakulab/claude-statusline/pull/2))
- Optional `mode` (`vim.mode`) and `session` (`Sess: $X.XX`) built-in segments ([#2](https://github.com/hakulab/claude-statusline/pull/2))
- Shared stale-while-revalidate caching with `flock --nonblock` locking and detached background refresh ([#1](https://github.com/hakulab/claude-statusline/pull/1))
- Pluggable TOML-configured cost providers: local `ccusage`, HTTP endpoints with `bearer_file`, `header_file`, and `bearer_env` auth and template variables, and external commands ([#1](https://github.com/hakulab/claude-statusline/pull/1))
- Nix flake package, overlay (`overlays.default`), and Home Manager module (`programs.claude-statusline`) ([#1](https://github.com/hakulab/claude-statusline/pull/1))
- Configuration reference in `docs/configuration.md` ([#2](https://github.com/hakulab/claude-statusline/pull/2))

[1.0.0-rc.1]: https://github.com/hakulab/claude-statusline/releases/tag/v1.0.0-rc.1
