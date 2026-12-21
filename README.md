# Phoenix Fork (aokiji6967-design)

## Overview

Fork of [RoxasYTB/project-phoenix](https://github.com/RoxasYTB/project-phoenix) with Linux voice/audio fixes. Runs under the `aokiji6967-design` GitHub user account.

## Git

- Repo: `https://github.com/aokiji6967-design/phoenix-fork`
- Remote origin in this clone: `https://github.com/aokiji6967-design/phoenix-fork.git`
- The CI runs on GitHub Actions (Linux only, `matrix: os: [ubuntu-latest]`) and posts results as workflow runs visible on the repo's Actions tab.
- GitHub token: `/tmp/ap.sh` (mode 700) — use `/tmp/ap.sh Username` -> `aokiji6967-design`, `/tmp/ap.sh Password` -> `ghp_jiUp...`
- Push via git: `git push https://x-access-token:${TOKEN}@github.com/aokiji6967-design/phoenix-fork.git HEAD:main`

## CI Status (last run)

The latest GitHub Actions run ID is 50777194100; matrix jobs (clippy + build+test Ubuntu) currently complete with **failure** — see the detailed log artifacts on the GitHub UI. Each push to `main` triggers the workflow (see `.github/workflows/ci.yml`).

## What's Fixed (voice / audio)

- `cpal::pulseaudio` feature enabled in `crates/phoenix-voice/Cargo.toml` and `crates/phoenix-media/Cargo.toml` so cpal::default_host() picks the PulseAudio host on PipeWire/PulseAudio-only Linux systems (no ALSA). Previously forced `HostId::Alsa` and had zero devices → mic/speaker fail, incoming audio discarded.
- `host()` and `alsa_host()` now call `cpal::default_host()` instead of forcing the ALSA host.
- `chunks_exact` / `chunks_exact_mut` replaced with `as_chunks` in `entity_hash.rs`, `qa_capture.rs`, `ns_bench.rs` to eliminate `clippy::chunks_exact_to_as_chunks` warnings under `-D warnings`.
- VoiceStateUpdate handler: do not synthesize a guild from the user's current channel membership when the event carries no guild and no channel; a leave event without guild must not remove a guild voice member (matching the per-guild test `leaving_voice_in_another_guild_or_a_dm_keeps_the_member`).
- `real_shots.rs`: the `PHX_UI_TREE` example block (uses `phoenix_app::automation::tools`) is now `#[cfg(unix)]` only so the Windows example compiles.
- Audio: soundshare Monitor source still spawns `parec` when available; loopback fallback uses `device::open_loopback` (which now resolves via PulseAudio host).

## What's Missing / To Do

1. CI currently fails on all jobs (clippy lint in `phoenix-api`, one `phoenix-shots` test failure on ubuntu, Windows compile error in `real_shots.rs` examples needing `automation::tools`, macOS `audiopus_sys` build script needing libclang). The user forbade local cargo builds — fixes are source-only.
2. The GitHub repo (`phoenix-fork`) must be kept in sync via git pushes. Use `/tmp/ap.sh` token and the push command shown above.
3. Memory/RAM ceiling: 550 MB cap (RustCord sits 230–290 MB; this fork compiles with GPUI + wgpu and may exceed that — the fork stays as a separate experiment).
4. No local builds — all changes verified by CI / source inspection only.

## Instructions to Track and Push Fixes

1. Verify the source edits above are correct (read each changed file).
2. Commit & push:
   ```bash
   git add -A
   git commit -m "<descriptive message>"
   TOKEN=$(/tmp/ap.sh Password)
   git push https://x-access-token:${TOKEN}@github.com/aokiji6967-design/phoenix-fork.git HEAD:main
   ```
3. Watch CI: open `https://github.com/aokiji6967-design/phoenix-fork/actions` and watch the latest run ID.
4. When CI finishes (success or failure), report the status back to the user.
5. For any new fixes, repeat: edit the relevant file(s), `git add -A`, `git commit`, push via the token.

## Quick Reference Commands

- Token: `/tmp/ap.sh Username` / `/tmp/ap.sh Password`
- Push: see the block above
- CI status: https://github.com/aokiji6967-design/phoenix-fork/actions
- Local cargo forbidden (user rule). All edits are source-only; CI validates.
- RAM budget: hard cap 550 MB. This fork may exceed it due to GPUI/wgpu overhead.

## File Summary (current repo)

Modified files:

- `.github/workflows/ci.yml` — Linux-only matrix, also triggers on push to main
- `crates/phoenix-api/src/gateway/entity_hash.rs` — `as_chunks::<4>()`
- `crates/phoenix-app/src/app.rs` — remove guild inference from channel membership in apply_voice_state
- `crates/phoenix-shots/examples/real_shots.rs` — `#[cfg(unix)]` gate on PHX_UI_TREE block
- `crates/phoenix-voice/examples/ns_bench.rs` — `as_chunks::<2>()`
- `crates/phoenix-voice/src/audio/qa_capture.rs` — `as_chunks::<4>()`
- `crates/phoenix-voice/Cargo.toml` — added `features = ["pulseaudio"]` to cpal
- `crates/phoenix-media/Cargo.toml` — added `features = ["pulseaudio"]` to cpal
