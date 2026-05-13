# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

*   **Build:** `cargo build`
*   **Run:** `cargo run`
*   **Test:** `cargo test`
*   **Lint:** `cargo clippy`
*   **Format:** `cargo fmt`

## Architecture

This is a Rust application using `ratatui` for terminal UI and `sysinfo` for system monitoring. It appears to be a `top`-like system monitor utility (`wtop`).

*   **UI Framework:** `ratatui` with `crossterm` backend.
*   **System Data:** `sysinfo` crate.

Currently, the project is a stub, containing only a default `main.rs`. Future development will likely involve setting up a ratatui application loop and querying system information to display.
## Skill routing

When the user's request matches an available skill, invoke it via the Skill tool. When in doubt, invoke the skill.

Key routing rules:
- Product ideas/brainstorming → invoke /office-hours
- Strategy/scope → invoke /plan-ceo-review
- Architecture → invoke /plan-eng-review
- Design system/plan review → invoke /design-consultation or /plan-design-review
- Full review pipeline → invoke /autoplan
- Bugs/errors → invoke /investigate
- QA/testing site behavior → invoke /qa or /qa-only
- Code review/diff check → invoke /review
- Visual polish → invoke /design-review
- Ship/deploy/PR → invoke /ship or /land-and-deploy
- Save progress → invoke /context-save
- Resume context → invoke /context-restore

## Test Plan
See `C:\Users\huangqingxin\.gstack\projects\wtop\huangqingxin-master-eng-review-test-plan-20260513-141300.md` for specific test scenarios to check manually during development.
