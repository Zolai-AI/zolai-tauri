# Project Setup — zolai-tauri

## Stack
- Tauri 2, Rust, frontend web stack

## Setup
- Install Rust toolchain and Tauri prerequisites.
- `bun install` or `npm install` as documented in repo.

## Development
- `cargo tauri dev` (from repo as documented).

## Validation
- `cargo test` in `src-tauri` where applicable; `bun run build` for frontend.

## Notes
- Read `zolai-tauri/AGENTS.md` before editing.
- Keep secrets in env vars/secret stores; never commit `.env`.
- Use Conventional Commits and verify changes before handoff.
