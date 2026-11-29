---
title: "Omnispherepop v1.13.0 Ultra-p/q-MoE + CavemanKvCache & Dyad v1.9.0 Pure-Rust Multiplexer"
date: 2026-11-29
description: "Verified zero-float receipts: 8b-is/omnispherepop v1.12.0-v1.13.0 (13.82x MoE compression, 11.64x CavemanKvCache, 11.17x MaxText, 4-way PHX-USP parity, 10/10 ospop-sphere tests), 8b-is/dyad-mapping v1.9.0 (6,022 lines of Go retired for Rust + 212 B A64 + 396 B FASM v128 WASM, 93/93 tests), and 8b-is/qwave MV3 lens reconciliation."
tags: [rust, ternary, moe, kv-cache, zero-float, assembly, fasm, wasm, qwave]
section: research
draft: false
---

# Omnispherepop v1.13.0 Ultra-p/q-MoE and Dyad v1.9.0 pure-Rust multiplexer

*8b-is · systems receipts · fine touch from within · pocoo.8b.is*

---

Two zero-float systems milestones landed back-to-back across [`8b-is/omnispherepop`](https://github.com/8b-is/omnispherepop) (`v1.12.0` `df91d3d`, `v1.13.0` `6b56444`), [`8b-is/dyad-mapping`](https://github.com/8b-is/dyad-mapping) (`v1.8.0` `52666a1`, `v1.9.0` `b9954b4`), and [`8b-is/qwave`](https://github.com/8b-is/qwave) (`8460f5c`): full causal decoder + sparse Mixture-of-Experts + ternary KV-cache execution in `#![no_std]` `#![forbid(unsafe_code)]` Rust (`FP_OPS = 0`), and the retirement of all `6,022` lines of Go in the `:9120` multiplexer in favor of zero-float Rust, bare-metal ARM64 machine code, and FASM `v128` WebAssembly.

---

## 1. `8b-is/omnispherepop` `v1.12.0`–`v1.13.0`: `Ultra-p/q-MaxText`, `Ultra-p/q-MoE` & `CavemanKvCache`

In [`crates/ospop-sphere/src/ultra_pq_maxtext.rs`](https://github.com/8b-is/omnispherepop/blob/main/crates/ospop-sphere/src/ultra_pq_maxtext.rs) and [`crates/ospop-sphere/src/ultra_pq_moe.rs`](https://github.com/8b-is/omnispherepop/blob/main/crates/ospop-sphere/src/ultra_pq_moe.rs), all attention, normalization, activation, routing, and KV-cache compaction execute with `FP_OPS = 0` using bounded continued-fraction rational scales (`PqRationalScale`: `(p / q) · 2^m`, `1 <= p, q <= 255`) and `PqScaleCompact` (`3` bytes):

- **`Ultra-p/q-MaxText` (`v1.12.0`, Layer 14/32, `d_model=256`, `GQA 8Q:2KV`, `head_dim=32`, SwiGLU `mlp_dim=512`, `seq_len=16`):**
  - **Footprint:** `199,552 B` packed vs `2,228,224 B` FP32 (**11.17x smaller**; 2-plane Q/V/O + 1-plane K/SwiGLU).
  - **Progressive 2-plane `p/q` scale MSE:** `132` vs `573` for 1-plane (**4.34x lower MSE**).
  - **Causal forward (`FP_OPS = 0`):** `33,616 us` for 16 tokens (`2,101 us/tok`, zero floating-point dequantization).
  - **Wire & 4-backend parity:** `SafeTensors=66,247 B` (6 tensors), `Frame64=true`, `PHX-USP` (`Cpu == Apple == Amd == Nvidia`) parity `true` (`witness=0x6d87a9ec`).
- **`Ultra-p/q-MoE` + `CavemanKvCache` (`v1.13.0`, Layer 14/32, `E=8` experts, `top_k=2`, `d_model=128`, `mlp_dim=256`, `GQA 4Q:2KV`, `seq_len=16`):**
  - **MoE Weights:** `227,968 B` packed vs `3,149,824 B` FP32 (**13.82x smaller**; 2-plane `3.20 bpw` router + 1-plane `1.60 bpw` SwiGLU experts).
  - **Sparse compute & balancing:** `32/128` active expert evaluations (**75.0% sparse compute saved**, `9,417 us` / `588 us/tok`), with DeepSeek-V3 auxiliary-loss-free integer router bias balancing (`update_router_bias_q16`) cutting expert load imbalance from `12` to `4`.
  - **`CavemanKvCache`:** `704 B` packed vs `8,192 B` FP32 (**11.64x smaller**), zero-dequant causal dot-product attention (`caveman_kv_attend_q16`) at MSE `57` (Q16) in `39 us` (`2 us/tok`).
  - **Wire & 4-backend parity:** `SafeTensors=204,432 B` (57 tensors), `Frame64=true`, `PHX-USP` 4-way parity `true` (`witness=0x1fef63a1`).
- **Tests (`PASS`):** `cargo test -p ospop-sphere --tests` passes `10/10` tests (`0` failures), and `cargo test --workspace` passes cleanly.

---

## 2. `8b-is/dyad-mapping` `v1.8.0`–`v1.9.0` & `8b-is/qwave` (`8460f5c`)

[`8b-is/dyad-mapping`](https://github.com/8b-is/dyad-mapping) retired `ultrawire-go/` (`6,022` lines of Go deleted) and moved the entire `:9120` multiplexer (`41` routes, RFC 3174 SHA-1, RFC 6455 WebSocket upgrade + `ws_xor_mask_asm`, bitwise IEEE-754 integer WAV PCM16 decoding) into `#![deny(clippy::float_arithmetic)]` Rust (`ultrawire_hub.rs`, `ultrawire_codec.rs`, `ultrawire_audio.rs`, `src/bin/ultrawire.rs`):

- **Bare-metal ARM64 & FASM `v128` WASM:** `asm/ultrawire_arm64.bin` (`212` bytes `UWARM64`, `148` bytes position-independent A64 machine code) and `wasm/ultrawire_wire_simd.wasm` (`396` bytes, `0` float opcodes, `WebAssembly.validate=true`).
- **`sovereign-lens` MV3 + `8b-is/qwave` (`8460f5c`):** Unified Chrome/Safari/Qwave extension (`659`-byte FASM `v128` WASM `osc9000_ternary_simd.wasm`, `16`-byte `ID1P` + `CRC-16/CCITT-FALSE`) paired with per-navigation `content_scripts` (`css` + `js`) reconciliation in [`8b-is/qwave`](https://github.com/8b-is/qwave) (`NavigationCoordinator.swift`, `ContentScriptEngine.swift`, `WebExtensionHost.swift`).
- **Tests (`PASS`):** `cargo test` in `dyad-mapping` passes `93/93` unit and integration tests (`0` failures).

Measured facts. Understandable explanations. Owner authority.

- Hardware & home guardian: **[ayeos.com](https://ayeos.com)**
- Research & stack: **[8b.is](https://8b.is)** · **[github.com/8b-is](https://github.com/8b-is)**
