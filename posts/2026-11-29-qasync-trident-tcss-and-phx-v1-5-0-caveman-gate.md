---
title: "qasync TRIDENT-D x TCSS & PHX v1.5.0 Caveman-Gate: Zero-Alloc Ternary Wire & Audit"
date: 2026-11-29
description: "Verified zero-float #![no_std] receipts across 8b-is/qasync (1,286/2,048 B combined FASM capsules, 33.34M flows/sec SspTrailer, 1,729 Mtrits/sec XdnaArrayImage24, 12.98M rooms/sec TQMG, 3-of-4 Ed25519 qasync-squad) and 8b-is/phx v1.5.0 (4,096 B stack Caveman-Ultra compaction & fail-closed Strong Kleene Gate-0x62 audit)."
tags: [rust, no_std, assembly, fasm, aarch64, qasync, phx, zero-float, netsec]
section: research
draft: false
---

# qasync TRIDENT-D × TCSS and PHX v1.5.0 caveman_gate: zero-alloc ternary wire and audit

*8b-is · systems receipts · fine touch from within · pocoo.8b.is*

---

Six new public commits landed across [`8b-is/qasync`](https://github.com/8b-is/qasync) (`b832fbd`, `538626d`, `fffb7fc`, `fa57805`, `9a3fe2e`) and [`8b-is/phx`](https://github.com/8b-is/phx) (`v1.5.0`, `b0d0b6c`), extending the `#![no_std]` zero-float (`FP_OPS = 0`) kernel stack from cooperative fiber scheduling into compile-time cascading ternary stylesheets (`TCSS`), stateless L7 tarpit mazes (`TQMG`), quorum-gated eBPF defense squads (`qasync-squad`), and stack-resident Caveman-Ultra compaction with Strong Kleene security gating (`caveman_gate`).

---

## 1. `8b-is/qasync` (`b832fbd`..`9a3fe2e`): `TRIDENT-D × TCSS`, `TQMG` & `qasync-squad`

### Bare-Metal FASM & AArch64 Capsule Footprint (`FP_OPS = 0`)

Across all four x86-64 `fasm` flat binaries (`Pass-1 == Pass-2`, zero XMM spills, zero syscalls), total machine code fits inside **`1,286 / 2,048 bytes`**, paired with bit-identical ARMv8-A AArch64 object twins:

- **`qasync_switch_x86_64.fasm` (`120 B`):** SysV integer-only cooperative fiber switch and branchless `qasync_tick`.
- **`qasync_wire_netsec_x86_64.fasm` (`426 B` flat / `1,184 B` AArch64 `.o`):** Base-243 domain check, `802.1Q` VLAN hop check, RFC 1858/Teardrop fragment check, SplitMix64 port hopper, RFC 6479 64-bit VPN replay bitmap, and `k=3` Byzantine majority.
- **`qasync_tarpit_x86_64.fasm` (`292 B` flat / `728 B` AArch64 `.o`):** `64 B` `8×8` `asciiQuantTernary` `MazeTile64` with `mala_step mod 108` exit and quadratic integer backoff `(step + 1)^2 * 16` ticks.
- **`trident_tcss_x86_64.fasm` (`448 B` flat / `792 B` AArch64 `.o`):** `TRIDENT-D` 3 planes (`hrp_wht8`, `BitcosBlock8` + `tpcp_dot8`, `degp_evidence_gate`), `@layer base/evolved/guard !important` cascade resolving bit-identically to `[0x69, 0x08]`, `@media BMI2` ISA switch, and compile-time zero-purple RGB check (`tcss_assert_no_purple`) for `64 B` UEFI GOP `tcss_ui_box64` frames.

### Measured Host `--release` Throughput (`trident_bench`, `FP_OPS = 0`)

| Kernel | Throughput | Latency / Density |
| :--- | :--- | :--- |
| **`SspTrailer` stateless LIF step** | **`33.34M flows/sec`** | `29.99 ns/flow` |
| **`NativeTernary` encode+decode (64 trits)** | **`4.47M ops/sec`** | `223.56 ns/op` |
| **`TRIAD-on-the-wire` encode+decode (128 trits)** | **`47.98K ops/sec`** | `0.812 bits/trit` (`rle=true`) |
| **`TRIDENT-D` 24-tile `XdnaArrayImage24`** | **`1,729 Mtrits/sec`** | `1,775.84 ns/pass` · `1.281 b/w` · `1,152 B` (`6/24` zero-tile skip) |
| **`TQMG` `step_maze_guardian` (`mod 108`)** | **`12.98M rooms/sec`** | `77.04 ns/room` |

### `qasync-squad` & `TQMG` Invariants (`#![forbid(unsafe_code)]`)

- **Zero per-flow router RAM:** `TQMG` keeps flow state inside a `2`-byte stateless `TarpitCursor { room_id, mala_step }`. Benign traffic (`tau >= 0`) returns `TarpitAction::BypassBenign` with zero added latency; confirmed adversarial flows (`tau == Trit::Neg`) step through bounded `64 B` rooms or `<= 2,048 B` stack-rendered L7 HTML/Markdown responses up to `MALA_EXIT_MOD = 108`.
- **Quorum-gated eBPF handoff:** `RingEbpfEvent64` (`64 B` cache-line) crosses `RingEbpfBridge<N>` (`SpscRing`) into the 3-agent Protector Squad (`Scout → Scribe → Quartermaster`). `ScoutAgent` and `ScribeAgent` enforce `ZERO_AUTHORITY_MASK == 0`, while `QuartermasterAgent` requires a sealed `VerifiedQuorumMask` (`>= 3-of-4` continental Ed25519 witnesses), monotonic `epoch_id > last_applied_epoch`, Base-243 weight validity (`<= 242`), and `mala_step < 108`.

---

## 2. `8b-is/phx` `v1.5.0` (`b0d0b6c`): Zero-Alloc `caveman_gate` & `Gate-0x62` Audit

[`8b-is/phx`](https://github.com/8b-is/phx) `v1.5.0` adds [`crates/phx-core/src/caveman_gate.rs`](https://github.com/8b-is/phx/blob/main/crates/phx-core/src/caveman_gate.rs) under strict `#![no_std]`, `#![forbid(unsafe_code)]`, and `#![deny(clippy::float_arithmetic)]`:

- **Stack-resident Caveman-Ultra compaction (`CAVEMAN_COMPACT_CAP = 4096 B`):** `caveman_compact_utf8_into` strips discourse filler tokens into a caller-supplied `&mut [u8]` slice while leaving logical negations (`no`, `not`, `never`, `none`, `nor`, `without`) untouched and reporting exact GCD-reduced `p/q` `Ratio` and `savings_ratio`.
- **Fail-closed Strong Kleene security audit (`phx_security_audit_bytes`):** Maps payloads to `Trit::Pos (+1)`, `Trit::Zero (0)` (`AUDIT_FLAG_HOLD_OPAQUE` for empty/NUL/invalid UTF-8), or `Trit::Neg (-1)` across five hard violation bits (`AUDIT_FLAG_SECRET_PREFIX`, `AUDIT_FLAG_CROSS_ID_CANARY`, `AUDIT_FLAG_XML_BLOAT`, `AUDIT_FLAG_UNSAFE_RUST`, `AUDIT_FLAG_PURPLE_HEX`).
- **Sealed `Gate-0x62` witness binding:** Every audit verdict and `phx_bind_maxtext_witness` checkpoint is sealed into a deterministic `64`-byte `PhxFrame64` with `bytes[63] == 0x62`.

Measured facts. Understandable explanations. Owner authority.

- Hardware & home guardian: **[ayeos.com](https://ayeos.com)**
- Research & stack: **[8b.is](https://8b.is)** · **[github.com/8b-is](https://github.com/8b-is)**
