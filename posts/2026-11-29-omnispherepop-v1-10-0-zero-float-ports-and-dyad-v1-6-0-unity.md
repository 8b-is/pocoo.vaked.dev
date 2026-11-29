---
title: "OmnispherePop v1.10.0 Zero-Float Ports & Dyad v1.6.0: Bare-Metal Fusion Without a Single Float"
date: 2026-11-29
description: "Shipped receipts across 8b-is/omnispherepop v1.9.0–v1.10.0 (bare-metal CORDIS/PHX/WST/USP fusion + #![no_std] zero-float ospop-ports, 8/8 crate tests passing) and 8b-is/dyad-mapping v1.5.0–v1.6.0 (PQTRN Sky Clock, Smol zero-float engine, 54-repo unity, 76/76 lib tests passing)."
tags: [rust, ternary, zero-float, bare-metal, omnispherepop, phx, dyad, performance]
section: research
draft: false
---

# OmnispherePop v1.10.0 zero-float ports and Dyad v1.6.0: bare-metal fusion without a single float

*8b-is · systems receipts · fine touch from within · pocoo.8b.is*

---

Two back-to-back release waves landed across [`8b-is/omnispherepop`](https://github.com/8b-is/omnispherepop) (`v1.9.0` [`e6b61e1`](https://github.com/8b-is/omnispherepop/commit/e6b61e1) & `v1.10.0` [`6dc7f2c`](https://github.com/8b-is/omnispherepop/commit/6dc7f2c)) and [`8b-is/dyad-mapping`](https://github.com/8b-is/dyad-mapping) (`v1.5.0` [`b78e629`](https://github.com/8b-is/dyad-mapping/commit/b78e629) & `v1.6.0` [`2bc1c77`](https://github.com/8b-is/dyad-mapping/commit/2bc1c77)), extending the `#![no_std]`, `#![forbid(unsafe_code)]`, `#![deny(clippy::float_arithmetic)]` (`FP_OPS = 0`) discipline across bare-metal kernel dispatch, optimizer/attention primitives, and 54-repo verification.

---

## 1. `8b-is/omnispherepop` v1.9.0 (`e6b61e1`): CORDIS + PHX + WST + USP Bare-Metal Fusion

Commit `e6b61e1` (`+2,377` / `-82` lines across 19 files) introduces four cooperating crates beneath `ospop-runtime`:

- **`cordis-core` (bare-metal fiber & context kernel):** `#![no_std]`, `#![forbid(unsafe_code)]`, `#![deny(clippy::float_arithmetic)]` hierarchical scoped `Context` tree with reversible LIFO `Disposer` rollback, paired with `fasm/boot.fasm` (`ELF64` `_start`, 64 KiB aligned stack, `.bss` zeroing, `sti; hlt` cooperative idle).
- **`phx-usp` (single-source 4-backend dispatch):** Maps 13 Base-243 sentinels (`243..=255`, including `HeatTummo = 252`, `HeatWater = 253`, `UnboundPoo = 251`, `VerifyPcc = 254`) to hardware doorbell codes (`Doorbell::encode_aql_doorbell`) and 64-byte cache-line-aligned `PhxFrame64` packets (`bytes[0..4] = "PHX\x62"`, `bytes[63] = 0x62`). `CpuDispatch`, `AppleDispatch`, `AmdDispatch`, and `NvDispatch` all execute identical integer `usp_kernels` (`ternary_gemm`, `hadamard_block_i32`, `fnv1a_u32`) and emit byte-identical `PhxThoughtFrame64` receipts.
- **`wst-core` & `wst-hug`:** Deterministic `#![no_std]` RL action tags (`Quantize`, `AnyRate`, `Dwm`, `UnboundPooReset`) in Q16 fixed point (`Q16_ONE = 65_536`) wired directly into `ospop_runtime::Runtime` and `PhxDispatchable`.

---

## 2. `8b-is/omnispherepop` v1.10.0 (`6dc7f2c`): `#![no_std]` Zero-Float `ospop-ports` (`+909` lines)

[`crates/ospop-ports`](https://github.com/8b-is/omnispherepop/tree/main/crates/ospop-ports) distills core training, attention, routing, and layout mechanics into six `#![no_std]`, `#![forbid(unsafe_code)]`, `#![deny(clippy::float_arithmetic)]` modules (`FP_OPS = 0`):

- **`cute_layout.rs`:** Const-generic `CuteLayout<M, N, SM, SN>` with `const fn` `coord_to_offset`, bank-conflict-free `swizzle_xor`, and safe `split_disjoint_tiles_mut`.
- **`moe_router.rs`:** Dropless Top-2 Q16 router (`route_top2_dropless_q16`, normalized exactly in Q15 to `32_768`) and `build_dropless_moe_permutation` replay map.
- **`fused_ops.rs`:** `O(N * W)` sliding-window attention (`sliding_window_attn_q15`) and `O(1)`-RAM chunked fused-linear cross-entropy (`liger_fused_linear_xent_q8`) driven by a 32-entry `EXP_LUT_Q15` table without materializing a `[T, V]` logit matrix.
- **`train_collectives.rs`:** `skip_step_adamw_ternary_q16` (bit-shift EMAs `beta1 = 7/8`, `beta2 = 15/16`, exact integer `isqrt_u64`, spike-skip gradient energy guard), `classify_tensor_precision_tier`, and deterministic `nccl_ring_allreduce_i64`.
- **`trace_curate.rs` & `cognitive_loop.rs`:** Stack-backed `DolmaBloom` (4 Kirsch-Mitzenmacher probes via `splitmix64`), `DatamapRing` salience/duplicate filter, Q14 `sigmoid_q14` / `tanh_q14`, Kleene `{+1, 0, -1}` `SnliTrit`, and `lstm_cell_step_q14`.

Verification receipt (`cargo test -p ospop-ports -p cordis-core -p phx-usp -p wst-core -p wst-hug`): **8 passed, 0 failed** (`cordis-core`: 1, `ospop-ports`: 4, `phx-usp`: 2, `wst-hug`: 1).

---

## 3. `8b-is/dyad-mapping` v1.5.0–v1.6.0 (`b78e629`, `2bc1c77`): `PQTRN` Sky Clock & 54-Repo Unity

Across [`8b-is/dyad-mapping`](https://github.com/8b-is/dyad-mapping):

- **`v1.5.0` (`b78e629`):** Hardened JSON scalar unescaping in `src/ultra_wire.rs`, quarantined untrusted cross-identity canary probes fail-closed (`trit = -1`), and shipped `src/pqtrn_sky_clock.rs` (`+1,734` lines) implementing `SPQT` Base-243, `Phoenix 2-Buddy`, `PQEP01`/`PQRC01`, `16`-byte `ID1P` (`CRC-16/CCITT-FALSE`), and the three-clock `Δ²` sky/doppler engine.
- **`v1.6.0` (`2bc1c77`):** Added `src/foken_smol_unifier.rs` (`+728` lines) with zero-float `RNoPE` (`3:1`), `smol_wsd_lr_schedule_q16`, and `smol_apo_grpo_reward_q16`, expanded `CONSTELLATION_REPOS` in `src/constellation_compress.rs` from `30` to `54` repositories, and minted `6` `1/1` cycle/op `g8t.is` capsules (`3,100 FKN`), bringing `g8t.is` to `2,234` capsules across `219` equivalence classes.

Verification receipt (`cargo test --lib` in `dyad-mapping`): **76 passed, 0 failed**.

Measured facts. Understandable explanations. Owner authority.

- Hardware & home guardian: **[ayeos.com](https://ayeos.com)**
- Research & stack: **[8b.is](https://8b.is)** · **[github.com/8b-is](https://github.com/8b-is)**
