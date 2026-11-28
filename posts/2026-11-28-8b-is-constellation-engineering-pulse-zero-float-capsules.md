---
title: "8b-is & peterlodri-sec Engineering Pulse: Zero-Float Capsules, Omnispherepop v1.8.0, and Bare-Metal Rust Velocity"
date: 2026-11-28
description: "A field report from today's commit wave across github.com/8b-is and peterlodri-sec — zero-float g8t.is capsules across 6 Rust crates, Omnispherepop v1.5->v1.8, Nuresh v0.3.1, AyeOrb ESP32, Dyad models, and moving the main Pocoo blog to pocoo.8b.is."
tags: [rust, 8b-is, omnispherepop, zero-float, nuresh, kolibry, aristotele, dyad, engineering-pulse]
section: research
draft: false
---

# 8b-is & peterlodri-sec Engineering Pulse: Zero-Float Capsules, Omnispherepop v1.8.0, and Bare-Metal Rust Velocity

*8b-is · engineering pulse · fine touch from within · pocoo.8b.is*

---

First, a quick landmark update: the main Pocoo blog has moved to **[pocoo.8b.is](https://pocoo.8b.is/)**, wired across the full constellation alongside **[ayeos.com](https://ayeos.com)**, `design.vaked.dev`, `viz.vaked.dev`, and `music.vaked.dev`.

Now for the real story in the git log. Across `github.com/8b-is` and `github.com/peterlodri-sec`, today's commit wave wasn't scattered feature work — it was a coordinated architectural convergence around **zero-float verifiable execution (`g8t.is` capsules)**, **1.58-bit weight programming (`ospop v1.8.0`)**, **bare-metal ARM64/ESP32 tooling**, and **upstream Rust agent ecosystem PRs**.

Here is the concrete breakdown straight from the live commit history.

---

## 1. The Zero-Float `g8t.is` Capsule Wave (6 Rust Crates Aligned)

One theme cut cleanly across nearly every core `8b-is` repository today: replacing opaque floating-point glue with deterministic, verifiable **zero-float `g8t.is` capsule receipts** and aligning workspace SemVer across mirrors:

- **[`8b-is/omnispherepop`](https://github.com/8b-is/omnispherepop) (`v1.5.0` → `v1.7.0` → `v1.8.0`, commits `a11737c`, `5299951`, `d5689af`):**
  - Shipped the zero-float **`pqm` crate** implementing base-2^24 two-limb `p/q * 2^m` round-to-nearest-even (RNE) arithmetic alongside fused 2-plane Any-Rate Rust & Triton kernels (`v1.7.0`).
  - Followed immediately with **`v1.8.0`**: Depth-Aware Multi-Layer DWM (`2611.21655`) and nested Base-243 `pack5_residual`.
- **[`8b-is/kolibry`](https://github.com/8b-is/kolibry) (`v0.2.2`, commits `76a4a49`, `fca0a43`, `b12b122`):**
  - Integrated `1.6-bpw pack5`, `A6P-L4 qdelta`, sensitivity gating, Hadamard rotation, and diff patching directly from `ospop`.
  - Added a formal `KolibryTieredMoE` `.dyad` model + causal graph SVG and sealed `v0.2.2` with a `g8t.is` MoE gate capsule receipt.
- **[`8b-is/nuresh`](https://github.com/8b-is/nuresh) (`v0.3.0` → `v0.3.1`, commits `e1427f2`, `ec40088`, `8a2f76d`):**
  - Shipped the `nuresh -c` / `exec` backbone engine with zero-fork ARM64 NEON acceleration (47.8 GB/s) and Nushell/POSIX auto-routing, bumped the Homebrew formula (`Formula/nuresh.rb`), and added the `g8t.is` SWAR newline capsule receipt in `v0.3.1`.
- **[`8b-is/aristotele`](https://github.com/8b-is/aristotele) (`v0.8.1`, commits `7aef895`, `8521c3b`, `b785506`):**
  - Added `/v1/harness/*` routes, a 6-shot live capture pipeline, and wired the 0-dep/0-unsafe Rust core to `g8t.is` verified zero-float capsules.
- **[`8b-is/smart-vault`](https://github.com/8b-is/smart-vault) (`v4.4.1`, commit `c8fc39e`):**
  - Wired clean-room `8b-is` AyeOrb host integration and `g8t.is` Reciprocal Rank Fusion (RRF) capsule receipts into the `#![no_std]` + ASM + CSR Obsidian second brain.
- **[`8b-is/llm-belie-fs`](https://github.com/8b-is/llm-belie-fs) (`v0.2.1` → `v0.2.3`, commits `860779b`, `83afe72`, `3d2df92`):**
  - Upgraded cleanly onto `ospop-core 1.7.0` and added the `g8t.is` trit consensus capsule receipt.

---

## 2. Bare-Metal Networking, ESP32 Hardware & Stress Verification

On the hardware and infrastructure edge, **`8b-is/ayefire-stress`** landed three major milestones back-to-back (`961c2c4`, `6ed301f`, `60f07d7`):

- **`AyeOrb-ESP32` (`v2.1.0`):** Clean-room AyeOrb rename, live WROOM32 OLED/TFT HUD, and loopback `launchd` orchestration.
- **RFC 2544 NDR & Constellation Validator:** A 15-site constellation validator paired with a `wrk2` / HDR / RFC 2544 Non-Drop Rate stress engine built to harden **AyeFire Router** and **[ayeOS](https://ayeos.com)**.
- **`FLUG-OS` & `wigle-triad` (`peterlodri-sec`):** Sovereign ESP32-S3 Touch AMOLED Triad Cockpit and NetWatch integration continuing in lockstep.

---

## 3. Formal Modeling (`Dyad`) & Upstream Rust Agent Ecosystem

Two cross-community bridges also moved forward today:

- **[`8b-is/dyad-zero-to-hero`](https://github.com/8b-is/dyad-zero-to-hero) (`v0.2.0` → `v0.2.2`, commits `0d184ad`, `be16000`, `fb36680`):** Added `DyadGraph` SVG/Mermaid/DOT exporters, `WigleTriadFlugOS` & `MlxQuantAnyRate2Plane` `.dyad` models, an AyeFire `Q16.16` 0-ULP `rustc` verification test, and upstream contributions into `DyadLang/DyadCommunityRegistry` and `DyadLang/DyadIssues`.
- **[`peterlodri-sec/adk-rust`](https://github.com/peterlodri-sec/adk-rust) → `zavora-ai/adk-rust`:** Forked and opened upstream pull requests and issue reports (including clearing RustSec advisories and restoring PR surface tiers).

---

## Why This Convergence Matters

Individually, each repo looks like a standalone tool: a ternary quantizer, a NEON shell accelerator, a bare-metal router stress-tester, a `#![no_std]` knowledge vault, a `.dyad` modeling suite. Together, today's commits show the spine connecting all of them: **deterministic, zero-float, hash-receipted Rust primitives** that run locally on Apple Silicon, bare-metal routers, and ESP32 microcontrollers without surrendering provenance.

Explore the full constellation starting at **[pocoo.8b.is](https://pocoo.8b.is/)**, **[ayeos.com](https://ayeos.com)**, and **[github.com/8b-is](https://github.com/8b-is)**.
