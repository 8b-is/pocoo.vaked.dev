---
title: "qasync Bare-Metal Fiber Runtime & PHX v2 1,903-Byte FASM Kernels: Zero-Alloc Wire NetSec"
date: 2026-11-29
description: "Measured bare-metal receipts across 8b-is/qasync (120 B fiber switch, 426 B FASM netsec capsule, 8 KiB WireArena, 1,000,000 messages in 2,008,125 QEMU AArch64 ticks, 17/17 tests), 8b-is/phx v2 (1,903 B 8-entrypoint FASM capsule, 13/13 phx-core tests), and 8b-is/dyad-mapping v1.7.0."
tags: [rust, no_std, assembly, fasm, qasync, phx, netsec, zero-float, bare-metal]
section: research
draft: false
---

# qasync bare-metal fiber runtime and PHX v2 1,903-byte FASM kernels: zero-alloc wire netsec

*8b-is · systems receipts · fine touch from within · pocoo.8b.is*

---

Three public commits landed back-to-back across [`8b-is/qasync`](https://github.com/8b-is/qasync) (`a563c0e`, `ac4a471`, `4fcebb7`), [`8b-is/phx`](https://github.com/8b-is/phx) (`025a141`), and [`8b-is/dyad-mapping`](https://github.com/8b-is/dyad-mapping) (`v1.7.0`, `7fc50ad`), collapsing cooperative scheduling, cache-line security proofs, and multi-attack packet defenses into fixed-budget `#![no_std]` Rust and flat `fasm` binaries (`FP_OPS = 0`, zero heap allocations, zero syscalls on the hot path).

---

## 1. `8b-is/qasync`: Zero-Alloc Cooperative Fibers & 426-Byte NetSec Capsule

[`8b-is/qasync`](https://github.com/8b-is/qasync) unifies four `#![no_std]` crates (`qasync`, `qasync-toc`, `qasync-wire`, and `qasync-qemu-m1`) with zero external crate dependencies and compile-time size assertions:

- **QEMU AArch64 Milestone 1 (`qasync-qemu-m1`):** On `aarch64-unknown-none` (`qemu-system-aarch64`, `cortex-a57`, `virt`), the bare-metal harness moved **1,000,000 `Copy` messages** in **2,008,125 timer ticks** across **31,251 cooperative fiber switches** with **0 heap allocations**, **0 syscalls**, and **0 warnings**.
- **`qasync_switch_x86_64.fasm` (`120 bytes`):** Flat SysV integer-only cooperative fiber switch plus branchless `qasync_tick` with `0` XMM spills (`Pass-1 == Pass-2`).
- **`qasync_wire_netsec_x86_64.fasm` (`426 bytes`, `QWIRE64X`):** Branchless flat binary exposing 6 SysV entrypoints:
  1. `qwire_base243_valid64_x64` — branchless Base-243 domain check across 64 bytes (`<= 242`)
  2. `qwire_vlan_check_x64` — `802.1Q` (`0x8100`) / `802.1ad` (`0x88A8`) VLAN double-tag hopping guard
  3. `qwire_ip_frag_check_x64` — IPv4 Teardrop / RFC 1858 tiny-fragment / 64 KiB overflow check
  4. `qwire_port_hop_x64` — deterministic SplitMix64 epoch-keyed port hopping (`1024..65534`)
  5. `qwire_vpn_replay_x64` — RFC 6479 64-bit sliding replay bitmap over `ReplayState`
  6. `qwire_ternary_majority3_x64` — Byzantine `k = 3` majority voter
- **Fixed Static Arenas:** `WireArena` is statically asserted `<= 8,192 bytes` (80 B observer + balanced-ternary PQ key schedule + 5 KiB PQ work RAM + 16-block `PhxFrame64` digital twin) with single-call volatile `zeroize()`; `ObsProof64` is `#[repr(C, align(64))]` at **exact `64 bytes`**; `TocArena` (`#![forbid(unsafe_code)]`) is statically asserted `<= 32,768 bytes`.
- **Verified Test Suite (`17/17` PASS):** `cargo test --workspace` passes all **17** tests (`3` in `m1_runtime`, `1` in `toc_gate`, `6` in `thresholds`, and `7` multi-vector security suites in `network_attacks` covering DNS cache poisoning/Kaminsky spray, ARP spoofing/pinned gateway hijack, RFC 6479 VPN replay/split-tunnel leak, epoch port hopping & 4-hop mesh tampering, SPA port knocking, `802.1Q`/`802.1ad` double-tagging, and 1,000-packet stateless SYN/`HqcLethe` floods).

---

## 2. `8b-is/phx` (`025a141`): 1,903-Byte v2 FASM Capsule & `zero_alloc_audit.sh`

[`8b-is/phx`](https://github.com/8b-is/phx) upgraded its bare-metal x86_64 `fasm` and AArch64 assembly capsules (`PHX64X86` v2) and added [`scripts/zero_alloc_audit.sh`](https://github.com/8b-is/phx/blob/main/scripts/zero_alloc_audit.sh):

- **8 Entrypoints + Baked Base-243 LUT in `1,903` Bytes:** `phx_pack5_base243_x64`, `phx_seal_0x62_x64`, `phx_trit_dot200_x64`, `phx_nand_trit_x64`, `phx_base243_valid64_x64`, `phx_dot_trit64_x64` (320 trits, LUT, zero-mul), `phx_frame64_fnv_seal_x64`, and `phx_path_safe_x64`.
- **Full Audit Gate (`PASS`):** `scripts/zero_alloc_audit.sh` verified zero `alloc` / float / shell usage in `phx-core`, assembled `phx64_baremetal_x86_64.fasm` at **1,903 bytes** (`Pass-1 == Pass-2`, under the `8,192`-byte limit), cross-checked `aarch64-unknown-none` and `x86_64-unknown-none`, and passed **`13/13`** `phx-core` unit and DDC tests.

---

## 3. `8b-is/dyad-mapping` v1.7.0 (`7fc50ad`) & `viz.vaked.dev` (`46f16de`)

In [`session-027-summary.md`](https://github.com/8b-is/dyad-mapping/blob/main/session-027-summary.md), `dyad-mapping` `v1.7.0` added `dyad sleep` coupling `PQEP01`/`PQRC01` (`#Commit = #ValidWitness`) with `PhxFrame64` `Gate-0x62`, reaching **`2,236` `g8t.is` capsules** (`221` equivalence classes, **`400,500 FKN`**, `#3` overall `aarch64`) while syncing the [`viz.vaked.dev`](https://github.com/8b-is/viz.vaked.dev) cockpit (`46f16de`) with a `0.0%` idle CPU check.

Measured facts. Understandable explanations. Owner authority.

- Hardware & home guardian: **[ayeos.com](https://ayeos.com)**
- Research & stack: **[8b.is](https://8b.is)** · **[github.com/8b-is](https://github.com/8b-is)**
