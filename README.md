
# Aethelix Security OS

**Creator:** Staryi (`Maxx-Security`)


> **A bare-metal, air-gapped 64-bit operating system built from scratch — zero bloated frameworks, zero shortcuts, Ring 0 control.**

---

## 🧠 Why Aethelix Security Exists

Modern operating systems are massive, opaque, and layered with millions of lines of legacy abstraction. You rarely know what is actually running beneath the surface, what hardware is being touched, or where trust boundaries break.

**Aethelix Security OS** is built to strip everything back to first principles:
* **Total Visibility:** Every byte from the boot sector to the kernel screen is hand-written and understood.
* **Air-Gapped Security Philosophy:** Designed around minimal attack surface, offline operation, and direct hardware control.
* **From-Scratch Engineering:** No pre-built bootloader chains (GRUB/Limine), no bloated C standard libraries, no hidden black boxes.

---

## ⚙️ How It Is Being Built

Aethelix is structured as a **flat binary, multi-stage bare-metal build** compiled directly into a bootable disk image (`aethelix_v1.img`) targeting legacy MBR/BIOS boot into 64-bit Long Mode.

### Architecture & Execution Model
* **Privilege Level:** **Ring 0 Only (Current Stage)** — There is no Ring 3 user space yet. The kernel runs directly in supervisor/kernel mode with direct access to CPU registers, memory, I/O ports, and VGA text memory.
* **Boot Flow:** `Stage 1 (MBR Bootloader)` → `Stage 2 / 3A (Mode Switch & Setup)` → `64-Bit Long Mode Kernel Handoff`
* **Primary Workspace:** Consolidated into a clean single-source baseline (`aethelix_v1.asm`), with legacy experiments archived out of the active build tree.
* **Planned Future Layers:** Custom terminal/shell, graphical interface, custom `"Blood of Death"` kernel fault screen, and isolated execution environments.

---

## 🛠️ Languages, Tools & Environment

| Component | Details |
| :--- | :--- |
| **Core Language** | x86 / x86-64 Assembly (bare-metal, flat binary layout) |
| **Planned Systems Language** | Go (for higher-level OS subsystems once core kernel primitives stabilize) |
| **Boot Target** | MBR / BIOS → 64-bit Long Mode |
| **Primary Development File** | `aethelix_v1.asm` *(source kept private)* |
| **Output Artifact** | `aethelix_v1.img` *(not published)* |
| **Visual / Asset Tools** | Inkscape, GIMP, Krita (logo & system graphics) |
| **Development Philosophy** | Solo, bare-metal, hardware-first debugging |

---

## 📊 Current Project Stage (Verified Status)

* **Boot Chain (S1–S3A):** ✅ Verified and stable
* **64-Bit Long Mode Handoff:** ✅ Kernel enters 64-bit mode cleanly
* **Interrupts & Timer Hardware (PIT / IRQ0):** ✅ Confirmed active and incrementing (verified via direct row-6 VGA memory debug probe)
* **On-Screen Tick Display (`ETICKS`):** 🔧 **In Debug** — Hardware timer fires properly, but the `ETICKS` display readout remains zeroed. Isolated to a formatting/register/address-space readout bug in `render_tick_status` / `print_hex64` rather than a PIT or IRQ failure.
* **User Space (Ring 3):** ⏳ Not started — intentionally deferred until core Ring 0 stability and timer readout are complete.

---

## 🎯 Active Milestone

* **Target:** **December 24, 2026**
* **Goal:** Finalize and verify the `timer_ticks` (`ETICKS`) readout cleanly on screen inside Ring 0 before expanding into further kernel subsystems.

---

# Aethelix Security OS

Creator: Staryi (Maxx-Security)

> Bare-metal, air-gapped 64-bit operating system built from scratch — zero bloated frameworks, zero shortcuts, Ring 0 control.

## Aethelix Security Overview
Aethelix Security is built around deterministic hardware control, minimal attack surface, and offline operation. Instead of relying on pre-built boot chains, heavy runtimes, or opaque abstractions, the system prioritizes direct visibility into state transitions and strict fail-stop boundaries at every handoff.

## Execution Modes (16-bit -> 32-bit -> 64-bit)
- **16-Bit Mode (Real / Boot Entry):** Initial CPU wake state and firmware handoff where early hardware checks, memory discovery, and initial disk reads occur.
- **32-Bit Mode (Protected Transition):** Flat-addressing bridge with descriptor/segment enforcement used to stage the move out of legacy real-mode limits.
- **64-Bit Mode (Long Mode):** Active target architecture for wide registers, paged memory windows, and supervisor-level kernel execution.

## Working & Graph Methods
- **Serial Trust Chain (Gate Graph):** `Power/Reset -> 16-bit -> 32-bit -> 64-bit -> Kernel Handoff`
- **Integrity & Abort Graph:** Every handoff acts as a binary gate (`PASS` continues the chain; `FAIL` immediately aborts into the fault/BOD state instead of propagating corrupted state).
- **Observability Path:** Hardware timer pulses feed a live status display while keeping source internals and binary artifacts private.

## Shell & Ring 0
- **Ring 0 Execution:** All current kernel logic, interrupt handling, and display routines run directly in supervisor privilege with no Ring 3 user space yet.
- **`Aeth` Shell Layer:** Planned interactive command interface sitting directly on top of the Ring 0 baseline for hardware checks, diagnostics (`Megatron`), and package-stub workflows (`Aethera`).

## Current State
- **Boot Chain (S1-S3A):** Verified and stable.
- **64-Bit Long Mode Handoff:** Clean entry confirmed.
- **Timer Hardware (PIT / IRQ0):** Active and incrementing.
- **On-Screen Tick Display (`ETICKS`):** Resolved and displaying live ticks.
- **Ring 3 User Space:** Deferred until Ring 0 core primitives are locked.

## Pending / Next Up
- Wire `IRQ1` keyboard input and unmask the controller path.
- Bring up the `Aeth` command loop inside Ring 0.
- Add initial `Megatron` diagnostics and `Aethera` stub commands.
- Complete multi-environment stress verification before any broader release notes.


## 🔒 Repository Policy

**This repository is a public status log only.**  
No `.asm` source files, `.bin` payloads, or bootable `.img` binaries are published here. All core implementation remains private during active development.

follows KISS - Keep it simple stupid 
