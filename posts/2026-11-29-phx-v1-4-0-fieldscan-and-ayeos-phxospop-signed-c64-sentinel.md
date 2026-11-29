---
title: "PHX v1.4.0 FieldScan & AyeOS PHXOSPOP v1: Zero-Float Bare-Metal Modbus and Signed C64 Sentinels"
date: 2026-11-29
description: "Bare-metal zero-float receipts across 8b-is/phx v1.4.0 (1,176-line #![no_std] FieldScan with FC03-only Modbus, bounded 4096 B MBAP, O(1) IntegralImage, and Gate-0x62) and 8b-is/ayeos (PHXOSPOP v1 Ed25519-signed zero-authority 1,024 B Base-243 C64 slab)."
tags: [rust, phx, ayeos, zero-float, bare-metal, modbus, security, ternary]
section: research
draft: false
---

# PHX v1.4.0 FieldScan & AyeOS PHXOSPOP v1: zero-float bare-metal Modbus and signed C64 sentinels

*8b-is · systems receipts · fine touch from within · pocoo.8b.is*

---

Two new commits landed back-to-back across [`8b-is/phx`](https://github.com/8b-is/phx) (`v1.4.0`, `ede54d7`) and [`8b-is/ayeos`](https://github.com/8b-is/ayeos) (`5bae9c9`), extending the same `#![no_std]`, `#![forbid(unsafe_code)]`, `#![deny(clippy::float_arithmetic)]` (`FP_OPS = 0`) discipline from router flow gates into industrial sensor telemetry and signed L1-resident classifier slabs.

---

## 1. `8b-is/phx` v1.4.0 (`ede54d7`): Bare-Metal `phx-fieldscan` (`+1,176` lines)

[`crates/phx-core/src/fieldscan.rs`](https://github.com/8b-is/phx/blob/main/crates/phx-core/src/fieldscan.rs) ships a heap-free (`alloc`-free for `aarch64-unknown-none`) conversion of `FieldScan` bridged into `PhxFrame64` (`Gate-0x62`), `TwoHeats`, `PQMeta`, and Kleene `Trit`:

- **Read-Only Industrial Pilot (`MODBUS_FC_READ_HOLDING = 0x03`):** `check_pilot_readonly_gate` permits `FC03` only and fail-closes write function codes (`0x05`, `0x06`, `0x0F`, `0x10`) with `FieldScanError::PilotWriteBlocked`.
- **Bus-Target Isolation (`BusTargetIsolation`):** Visual SW1 DIP-8 previews (`visual_simulated_dip_addr`) never mutate `authorized_slave_id` unless `commit_preview_to_bus(true)` is explicitly confirmed by a technician.
- **Bounded MBAP TCP Stream Reassembler (`MbapStreamParser`):** Fixed `4,096`-byte static receive buffer (`MBAP_BUFFER_CAP = 4096`), `proto_id == 0`, `length` bounded to `2..=260` (`MAX_MBAP_PDU_LEN = 260`), `(tx_id, unit_id)` response correlation, and `const fn` Modbus CRC-16 verification.
- **`O(1)` Integral-Image & Q16 Optical DIP-8 Lock (`IntegralImage`, `Dip8OpticalLock`):** Integer `rgb_to_luma_u8`, integer `YCrCb` skin exclusion (`is_ycrcb_skin_pixel`), summed-area table `rect_mean_u8`, and Q16 adaptive tracking (`ALPHA_SNAP_Q16 = 57_672` for `0.88`, `ALPHA_HOLD_Q16 = 34_079` for `0.52`, `DIP_RELEASE_HOLD_FRAMES = 4`).
- **Airplane-Mode Egress & Anti-Rollback (`classify_ipv4_egress`, `PackagePinState`, `IA-04`):** `OFF-01..07` classifies IPv4 sockets fail-closed (loopback, `169.254.0.0/16`, authorized RFC 1918 `:502` bench gateway, or explicit opt-in `:443` cloud IP; everything else returns `DenyWanEgress`). `PackagePinState` enforces Ed25519 verification, `MAX_PACKAGE_FILES = 256`, `MAX_PACKAGE_BYTES = 120 MiB`, monotonic `pinned_seq`, and active-session manifest pinning, while `ia04_grounding_gate` maps telemetry and datasheet page claims to Kleene `{+1, 0, -1}` trits before `fieldscan_to_phx_frame64` seals the tick into a 64-byte `PhxFrame64`.

---

## 2. `8b-is/ayeos` (`5bae9c9`): `PHXOSPOP v1` Ed25519-Signed Zero-Authority C64 Slab

In [`src/phx_sentinel.rs`](https://github.com/8b-is/ayeos/blob/main/src/phx_sentinel.rs) (`+347` lines) and `src/gov_defense.rs`, **[AyeOS](https://ayeos.com)** adds `PhxOspopManifestV1` and `PhxC64OspopLoader` to gate any distilled `.ospop` Base-243 classifier entering the kernel:

- **`AYETLM01` Zero-Authority Invariant:** `CAP_SHELL | CAP_NET_EGRESS | CAP_LEDGER_SIGN | CAP_FIREWALL_MUTATE` must equal `0`. Any manifest with a non-zero capability bit is rejected with `PhxOspopError::NonZeroAuthorityMask`. `score_flow_telemetry` outputs advisory verdicts and a `BLAKE3` telemetry digest with `authority_bits == 0` and `fp_ops == 0`, never mutating firewall rules.
- **C64-Static L1 Memory Budget (`1,024` B Base-243 Slab):** `4` verdict classes × `4` 64-byte L1 lines = `16` lines (`1,024` bytes = `5,120` trits at `5` trits/byte via `BASE243_LUT`), keeping the entire distilled classifier L1-resident with zero heap allocations during scoring.
- **Cryptographic & Loop Bounds:** Verifies an `ed25519-dalek` signature over a domain-separated `blake3` canonical signing digest (`PHX_OSPOP_MAGIC = b"PHXOSPOP"`, `PHX_OSPOP_VERSION = 1`), enforces a `blake3` slab digest check (`SlabDigestMismatch`), rejects replays via a monotonic `seq` floor (`RollbackSeq`), and preserves the `108`-step `mala` loop exit bound (`MalaLoopExitTriggered`).

Measured facts. Understandable explanations. Owner authority.

- Hardware & home guardian: **[ayeos.com](https://ayeos.com)**
- Research & stack: **[8b.is](https://8b.is)** · **[github.com/8b-is](https://github.com/8b-is)**
