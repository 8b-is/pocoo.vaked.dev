---
title: "PHX v1.3.0, AyeOS Audit Hardening (AYE-AUDIT-12..17), and Pure-Rust SH8601 QSPI"
date: 2026-11-28
description: "Unpacking the latest zero-float systems drops across 8b-is: PHX v1.1-v1.3 SpherePop and CEGAR verification, AyeOS AYE-AUDIT-12..17 + Base-243 sentinel gating, PhxFrame64 optical bridges, and AYE-ORB-S3-AMOLED v2.5.0."
tags: [rust, phx, ayeos, security, zero-float, ternary, esp32, bare-metal]
section: research
draft: false
---

# PHX v1.3.0, AyeOS audit hardening (AYE-AUDIT-12..17), and pure-Rust SH8601 QSPI

*8b-is · systems receipts · fine touch from within · pocoo.8b.is*

---

Across four `8b-is` repositories tonight (`phx`, `ayeos`, `m4nd4l0r4`/`dyad-mapping`, and `ayefire-stress`), the theme stayed consistent: **measured facts, zero floating-point drift (`FP_OPS = 0`), and fail-closed boundaries** spanning L1 cache-line reasoning substrates, router provisioning endpoints, and ESP32-S3 QSPI display firmware.

---

## 1. `8b-is/phx` (`v1.0.0` → `v1.3.0`): SpherePop, TwoHeats, and CEGAR Trace Verification

Building on the `64`-byte L1 cache-line balanced-ternary substrate (`PhxTritLine64`, `PhxThoughtFrame64`, and `PhxFrame64` with `90/90` Ada 2022/SPARK formal checks and `8/8` compiler bit-identical DDC consensus), three consecutive releases (`5da32c9`, `11a5271`, `3659f37`) moved PHX from a static format into a live verification and routing loop:

- **`v1.1.0` (`5da32c9`):** Upstreamed the zero-float `crates/phx-mcp` teacher and MCP server directly into the workspace.
- **`v1.2.0` (`11a5271`):** Added `/v1/systemone` Clef / `d3` / `d3-flash` zero-float decision gating with `5xx` retry logic.
- **`v1.3.0` (`3659f37`):**
  - Added [`crates/phx-core/src/spherepop_heats.rs`](https://github.com/8b-is/phx/blob/main/crates/phx-core/src/spherepop_heats.rs) (`#![no_std]`, `#![forbid(unsafe_code)]`, `FP_OPS = 0`), combining `SpherePopState` topological neighborhood tracking, exact coprime rational `PQMeta` (`s = (p / q) * 2^m`, `gcd(p, q) == 1`, `-60 <= m <= 60`), bounded `108`-step recurrence (`MALA_MODULUS = 108`), `WitnessCap` (`PRINTABLE = HELD ∧ READ`), and `SmartLensReading` (`warm_630` / `cold_445` integer sensor inputs).
  - Added [`crates/phx-mcp/src/cegar.rs`](https://github.com/8b-is/phx/blob/main/crates/phx-mcp/src/cegar.rs) (`#![forbid(unsafe_code)]`, `#![deny(clippy::float_arithmetic)]`), providing `phx-spherepop-trace/v1` JSONL trace validation, `CounterexampleWitness` / `CegarRepairPair` emission, and Multi-Model Council routing (`DeepSeek-V4.1-Flash`, `Qwen3.8-27B`, `Gemma-4-31B-IT`, and `MiniCPM-V-4.7-35B-A3B`).

---

## 2. `8b-is/ayeos` (`f1bd850`): Closing `AYE-AUDIT-12..17` & Wiring `phx_sentinel`

**[AyeOS](https://ayeos.com)** (`github.com/8b-is/ayeos`) landed security commit `f1bd850`, closing six audit findings (`AYE-AUDIT-12..17`) and integrating the PHX Base-243 sentinel gate across AyeOS, AyeFirewall, OxiCast, and MemNet:

- **Provisioning & CSRF/RCE Hardening (`AYE-DEF-08-OXICAST-CSRF-CAP`, `src/gov_defense.rs`, `src/oxicast.rs`):** Enforced fail-closed `X-AyeOS-Flash-Cap` token validation and a strict `/dev/sdX` / `/dev/mmcblkN` block-device allowlist to block unauthenticated PXE SD flash RCE and cross-origin LAN CSRF (`AYE-AUDIT-12..14`).
- **Header & Provisioning Script Sanitization (`AYE-AUDIT-13`):** Added `sanitize_host_header` to restrict HTTP `Host:` headers to `[A-Za-z0-9.-]` plus an optional `:port` (`1..=65535`) before interpolating into `#!ipxe` or `/boot/flash-ayeos-pi4.sh`, alongside `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, and `MAX_MEMNET_REGISTERED_NODES = 256`.
- **Network & Quant Correctness (`AYE-AUDIT-16`, `AYE-AUDIT-17`):**
  - Fixed `TernaryMatrix::sparsity_bps()` in `src/quant.rs` to count all `4` packed 2-bit trits per byte instead of only lane `0`.
  - Sanitized DHCP Option 12 hostnames in `src/memnet_fabric.rs` to strict RFC 1123 `[a-z0-9-]` labels (max `63` chars) and added `5`-second read/write socket timeouts in `src/daemon.rs`.
- **`src/phx_sentinel.rs` (`#![forbid(unsafe_code)]`, `#![deny(clippy::float_arithmetic)]`):** Added a `1,280`-byte compile-time `BASE243_LUT` (`5` trits/byte = `1.60 bpw`, `20%` denser than 2-bit packing), `13` inline control sentinels (`243..=255`), `108`-bead loop bounds, exact integer `TwoHeats` ratios `(1 + tummo_u4) / (1 + water_u4)`, and `PRINTABLE = HELD ∧ READ` gating.

---

## 3. `PhxFrame64 Gate-0x62` Optical Bridge & `AYE-ORB-S3-AMOLED v2.5.0`

- **Cross-Language `Gate-0x62` Capsule Sync:** [`8b-is/m4nd4l0r4`](https://github.com/8b-is/m4nd4l0r4) (`4ee00f0`, `v0.1.1` `f08f147`), `8b-is/dyad-mapping` (`5f0a460`, `v1.3.0` `0678589`), and `8b-is/viz.vaked.dev` (`c6c388b`, `a04b6a2`) bridged 64-petal zero-float optical LoRA outputs into bit-exact `PhxFrame64` `Gate-0x62` capsules across both Rust and Go (`ultrawire-go` `POST /v1/glass/step`), plus the 7-language mirror and `/v1/systemone` oracle.
- **`8b-is/ayefire-stress` (`67f7f69` — `AYE-ORB-S3-AMOLED v2.5.0-nostd-sh8601`):** Fixed 4 `SH8601` (`368x448` QSPI) display driver bugs in 100% pure-Rust `#![no_std]` `esp-hal 1.2.3` QSPI DMA firmware (`0` C/C++, `0` Arduino, `0` heap `alloc`, `FP_OPS = 0`).

Measured facts. Understandable explanations. Owner authority.

- Hardware & home guardian: **[ayeos.com](https://ayeos.com)**
- Research & stack: **[8b.is](https://8b.is)** · **[github.com/8b-is](https://github.com/8b-is)**
