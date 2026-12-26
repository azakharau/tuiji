# AGENTS.md

## Purpose

This repository is the Rust codebase for `tuiji`, a terminal-first Jira workflow client.

Use this file as the repo-local operating guide for agents working in this worktree:
- understand the module layout
- preserve architectural boundaries
- use the standard build/test commands

## Project Structure

Main runtime areas:

- `src/main.rs`
  - terminal bootstrap and app startup
- `src/app`
  - event loop, command routing, state transitions, worker orchestration
- `src/ui`
  - screens, components, rendering, interaction contracts
- `src/data`
  - repository abstractions, SQLite cache, sync/conflict logic
- `src/client`
  - Jira HTTP client abstractions
- `src/config`
  - config model, env overrides, user settings

Important architectural contracts:

- UI interaction contracts: `src/ui/interaction.rs`
- Layout primitives: `src/ui/layout.rs`
- Shared contracts: `src/contracts`
- Repository hub / traits: `src/data/repository`

## Architectural Rules

1. Keep input/routing/state orchestration in `src/app`.
2. Keep rendering and screen composition in `src/ui`.
3. Keep transport-specific Jira logic in `src/client`.
4. Keep persistence and cache/sync behavior in `src/data`.
5. Keep config- and keybinding-driven behavior in config modules rather than hardcoded shortcuts.

Prefer preserving existing explicit contracts over introducing implicit coupling.

## Standard Commands

Prefer the standard Rust commands:

- `cargo check`
- `cargo test`
- `cargo run`
- `cargo fmt`
- `cargo clippy -- -D warnings`

Before finishing non-trivial code changes, prefer running:

1. `cargo fmt`
2. `cargo check`
3. the narrowest relevant tests, or `cargo test` if practical

If you could not run checks, say so explicitly.

## Implementation Guidance

When working in this repo:

1. Inspect the affected module boundary before editing.
2. Prefer config-driven key/action behavior over hardcoded values.
3. Preserve local-cache compatibility unless intentionally changing sync semantics.
4. Avoid blocking operations on Tokio runtime threads.
5. Keep screen-specific behavior inside screen/UI modules unless it is truly cross-cutting.
6. Prefer explicit typed contracts for routing, notifications, sync, and errors.

## Testing Guidance

- Prefer deterministic tests.
- Stub Jira/network interactions in tests; do not depend on live network behavior.
- For debugging failures, `cargo test -- --nocapture` is acceptable.
