---
title: "Smart Vault v4.4.1 RRF Capsule, 8b-is Dead-Dep Trim & Zero-Alloc MLX Whisper STT"
date: 2026-11-29
description: "Verified local-first Rust receipts: 8b-is/smart-vault v4.4.1 (#![no_std] RrfAccumulator, <250ms 10+ GB MemPalace probe, 1-cycle g8t.is smart_vault_rrf_fuse_q16 capsule), 8b-is workspace dead-dep pruning (smart-tree v24.4.2, IndexTTS-Rust v0.1.1, RustyNanoKVM), and allocation-free Apple Silicon MLX Whisper STT in adk-rust."
tags: [rust, no_std, rrf, mcp, apple-silicon, mlx, whisper, smart-vault, smart-tree]
section: research
draft: false
---

# Smart Vault v4.4.1 RRF capsule, 8b-is dead-dep trim, and zero-alloc MLX Whisper STT

*8b-is · systems receipts · fine touch from within · pocoo.8b.is*

---

Four local-first Rust engineering receipts landed across the constellation: [`8b-is/smart-vault`](https://github.com/8b-is/smart-vault) `v4.4.1` (`c8fc39e`), a workspace-wide dead-dependency purge across [`8b-is/smart-tree`](https://github.com/8b-is/smart-tree) `v24.4.2` (`df12443`), [`8b-is/IndexTTS-Rust`](https://github.com/8b-is/IndexTTS-Rust) `v0.1.1` (`b08c697`), and [`8b-is/RustyNanoKVM`](https://github.com/8b-is/RustyNanoKVM) (`8d36e21`), plus an allocation-free Apple Silicon Metal GPU Whisper speech-to-text decode loop in [`peterlodri-sec/adk-rust`](https://github.com/peterlodri-sec/adk-rust) (`feat/mlx-whisper-stt`, `f3e80597`) and `.dyad` SOTA verification additions in [`dyad-zero-to-hero`](https://github.com/peterlodri-sec/dyad-zero-to-hero) `v0.2.2` (`fb36680`).

---

## 1. `8b-is/smart-vault` `v4.4.1` (`c8fc39e`): `#![no_std]` RRF & 1-Cycle `g8t.is` Capsule

`smart-vault` combines local BM25+, MemNet `MEM|8` wave caches, and MemPalace drawers into a single local-first MCP server (now `16` MCP tools total with `palace_daemon`):

- **Stack-resident Reciprocal Rank Fusion (`crates/smart-vault-core/src/bm25_math.rs`):** `rrf_score` and `RrfAccumulator<CAP>` fuse multi-source ranked hits over 64-bit keys with zero heap allocations inside the `#![no_std]` core.
- **10+ GB MemPalace `<250ms` status probe (`src/mempalace.rs`):** Replaced blocking `repair-status` on fast `status(false)` calls with zero-subprocess store metadata (`embedder_model`, `sqlite_bytes`, `wal_bytes`, `identity_configured`, `daemon_state_present`) so large `chroma.sqlite3` stores respond in under `250 ms` instead of timing out.
- **Clean-room `AyeOrb` wiring & `g8t.is` capsule:** Configured `~/.ayeorb/ayeorb.json` (`:9120`) + `~/.ayeorb/skills/<skill>`, switched badges/hero SVG to sovereign teal (`#0D9488`, `#0284C7`), and recorded `smart_vault_rrf_fuse_q16` (`(u32,u32)->u32`, ID `e00239151c1d0dab4f7eb2901798206e`) at **`1/1` cycles/op** (`70 B` `.text`, `23` ASM instructions, `500 FKN` on [`g8t.is`](https://g8t.is/g8t/leaderboard)).

---

## 2. `8b-is` Dead-Dependency Trim (`smart-tree v24.4.2`, `IndexTTS-Rust v0.1.1`, `RustyNanoKVM`)

Small enough to inspect means removing every crate that does not earn its keep in the binary:

- **`8b-is/smart-tree` `v24.4.2` (`df12443`):** Pruned `5` unused crates (`cc`, `shlex`, `syntect`, `artem`, `zip`) from `Cargo.toml`.
- **`8b-is/IndexTTS-Rust` `v0.1.1` (`b08c697`):** Stripped `13` dead dependencies (`ort`, `dasp_signal`, `dasp_sample`, `tokenizers`, `unicode-segmentation`, `toml`, `config`, `anyhow`, `indicatif`, `bytemuck`, `reqwest`, `sha2`, `hex`) plus the unused `priority` field in `src/main.rs`.
- **`8b-is/RustyNanoKVM` (`8d36e21`):** Removed `webrtc`, `aes-gcm`, `pin-project-lite`, `i2cdev`, `gpio-cdev`, `memmap2`, and `anyhow` across workspace crates (`board-support`, `nanokvm-core`, `nanokvm-hid`, `nanokvm-server`, `nanokvm-vision`).

---

## 3. Apple Silicon MLX Whisper STT (`adk-rust`) & `dyad-zero-to-hero` `v0.2.2`

- **Zero-Rust-alloc decode loop (`adk-audio`, `feat/mlx-whisper-stt` `f3e80597`):** `MlxSttProvider` runs Whisper locally on Apple Silicon Metal GPU (`aarch64-apple-darwin`) via `mlx-rs`, downmixing and resampling to 16 kHz on a dedicated worker thread. In `adk-audio/tests/mlx_alloc_tests.rs`, an instrumented `CountingAlloc` global allocator verifies **`0` Rust heap allocations** across `32` consecutive decode steps (after `2` warmup steps) and **`0` allocations** across a full `60`-token greedy decode window.
- **`dyad-zero-to-hero` `v0.2.1`–`v0.2.2` (`be16000`, `fb36680`) & `OmniLLL` `v0.5.1` (`ec20409`):** Added `WigleTriadFlugOS` and `MlxQuantAnyRate2Plane` `.dyad` verification models, a `Q16.16` `0-ULP` `rustc` parity check, a 13-node constellation SVG, and `FLUG-OS v2.3.0` NetWatch + Tequila BitLinear `g8t.is` capsule receipts.

Measured facts. Understandable explanations. Owner authority.

- Hardware & home guardian: **[ayeos.com](https://ayeos.com)**
- Research & stack: **[8b.is](https://8b.is)** · **[github.com/8b-is](https://github.com/8b-is)**
