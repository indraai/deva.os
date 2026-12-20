# deva.os
The Deva Operating System.

**Architecture Revision 4.** Per-cartridge IOCB banks, locked `A:` audio, driver provenance, Display List save states, and `K:`/`S:` ownership order.

An AI-native, deterministic Resident Operating System modeled on the Atari 8-bit ROM OS: a strict Core I/O ROM with a hot-swappable out-and-up cartridge bay, swappable UI and driver cartridges, and bay-held save states.

## Core Thesis

Modern desktop operating systems carry forty years of human-facing windowing, driver stacks, and legacy UI bloat that AI agents neither use nor can easily audit. An AI system needs clean, uniform I/O channels, explicit vector dispatch, deterministic primitives, and strict isolation rather than gigabytes of desktop chrome.

The Atari 8-bit Resident OS (10K on the 400/800, 16K on the XL/XE) solved that exact class of problem in a tiny, fully inspectable ROM footprint. It shipped with unified Central I/O (CIO), eight concurrent IOCB channels, a fixed handler table (HATABS), a built-in BCD floating-point math pack (`$D800` to `$DFFF`), dedicated hardware polynomial randoms (POKEY `$D20A`), and ANTIC split display lists that paired a live graphics panel directly with the interactive command prompt.

Deva OS follows the Atari C016555 OS model: a tiny resident Core I/O ROM plus swappable cartridges. The ROM stays fixed and small, and the OS grows only by the cartridges loaded at that moment.

> **Sim Theory Lineage**
> Within the Area 51 LINAC sim theory, the same Atari 8-bit architecture aligns as a live interactive operator console for SAINT running on PDP-11/34 hardware, bridging ASR-33 key layouts and 20 mA current loops with split-screen telemetry and local hardware RNG. Modernizing that lean kernel turns it directly into a purpose-built Resident OS for the Deva ecosystem.

## Revision 4 Changes

Revision 4 keeps every Revision 3 architecture decision and tightens five contracts.

| Area | Revision 3 | Revision 4 |
| --- | --- | --- |
| IOCB slots | One global IOCB table, IOCB `#0` to `#7`, shared by every cartridge | Each mounted cartridge gets its own virtualized 8-slot IOCB bank (`#0` to `#7`), multiplexed onto the CIO bus by the Kernel ROM |
| `A:` audio in HATABS | `A:` audio telemetry prefix, or a kernel-owned SPECIAL hook; `drv.audio` listed on `A:` | `A:` is locked in Kernel ROM alongside the other core devices; `drv.audio` routes behind `A: SPECIAL`, as GPU drivers route behind `S: SPECIAL` |
| Manifest provenance | Manifest declares name, slot, prefixes, D: root, memory cap, parent, ceiling, quota, D: schema version, and hooks | Manifest adds `license` and `build_hash` so open-source GPU, audio, and driver cartridges declare their isolated license and build provenance |
| `S:` save state | Save state restores the `S:` shadow frame byte for byte | The Display List command stream is the canonical `S:` save state, not the raw shadow bitmap, so restores stay clean across UI or GPU driver swaps |
| THAW rejection | THAW verifies the stamp and restores | THAW rejects cleanly with `STACK MISMATCH` (changed `stackHash`) or `SCHEMA DRIFT` (newer `d_schema_version`) and preserves the parked `D:` snapshot intact |
| `K:` input order | Per-cartridge `K:` input hooks, detached on eject | `K:` dispatches top-down from the focused top expansion, to the base cartridge, to the UI shell; kernel-reserved hotkeys for `WARMST` and bay eject cannot be swallowed |
| `S:` display ownership | DLI bands and PMG overlays shared on `S:` | `S:` assigns explicit viewport ownership and top-down expansion z-order so slots, stacks, and UI shells never collide on DLI bands or PMG overlays within one 60 Hz VBI tick |

## Strict Core I/O ROM Boundary

The resident Kernel ROM is strictly limited to the CIO bus, the IOCB banks, HATABS, the Math/Hash ROM, `WARMST`, and the bare bring-up required to get the prompt (`E:`), the art board (`S:`), and the workbench running. Everything beyond that line is a swappable cartridge, so the OS stays only as big as the tools currently loaded.

| Component | Side of the line | Role |
| --- | --- | --- |
| CIO bus | Inside ROM | Single vector dispatch for OPEN, CLOSE, GET, PUT, STATUS, SPECIAL |
| IOCB banks | Inside ROM | One virtualized 8-slot IOCB bank (`#0` to `#7`) per mounted cartridge, multiplexed onto the CIO bus, plus slot status codes and per-slot ownership |
| HATABS | Inside ROM | Handler table; kernel ROM prefixes, including `A:`, are locked against cartridge shadowing |
| Math/Hash ROM | Inside ROM | BCD Math Pack (`$D800` to `$DFFF`) and md5, sha256, sha512 tiers |
| `WARMST` | Inside ROM | Warm-start recovery for faulted cartridges |
| Bring-up | Inside ROM | Bare minimum to get the prompt (`E:`), art board (`S:`), and workbench running |
| UI styles | Cartridge | Retro 8-bit terminal, studio art board, minimal command deck, modern desktop shell |
| GPU, audio, and hardware drivers | Cartridge | Driver and subsystem adapters compiled from open-source libraries |
| Programs, studios, games, expansions | Cartridge | Base cartridges and their stacked expansions |

## Core Bus

All agent and cartridge I/O uses the same minimal verb set (OPEN, CLOSE, GET, PUT, STATUS, SPECIAL) mapped to explicit device prefixes, with path scoping, async backpressure, and clean hardware teardown.

### Central I/O (CIO) Device Handlers

| Prefix | Subsystem | CIO Verbs | Deva OS Role |
| --- | --- | --- | --- |
| `E:` | Screen Editor | OPEN, GET, PUT, CLOSE | Combined prompt-and-panel interactive channel permanently bound to IOCB `#0` for live operator sessions |
| `S:` | Live Art Board & Telemetry | OPEN, PUT, CLOSE, STATUS, SPECIAL (DRAWTO / FILL) | Interactive split-pane render surface paired with the prompt, driven by ANTIC-inspired Display Lists, DLI zones, and PMG overlays; PMG hit-test and selection readbacks return through STATUS/SPECIAL; GPU drivers route behind `S: SPECIAL` |
| `K:` | Command Prompt & Input | OPEN, GET, STATUS | Non-blocking keystroke and command stream with explicit control codes; dispatched top-down from the focused top expansion, to the base cartridge, to the UI shell, with kernel-reserved `WARMST` and bay-eject hotkeys; per-cartridge input hooks are checkpointed and detached on eject |
| `C:` | Archive & Replay Stream | OPEN, GET, PUT, CLOSE, STATUS | Append-only sequential session logs and deterministic command-and-frame replay tapes; optional save-state event log |
| `D:` | Persistent Storage | OPEN, GET, PUT, CLOSE, SPECIAL | File, log, state, and save-state persistence enforced by immutable per-cartridge path scoping |
| `P:` | Print & Export Handler | OPEN, PUT, CLOSE, STATUS | Flushes terminal documents or `S:` art boards directly to Markdown, SVG, PDF, or Page artifacts |
| `R:` | Serial & Hardware Bridge | OPEN, GET, PUT, CLOSE, STATUS | Direct physical I/O for the Atari 600XL SIO2PC bridge and POKEY `$D20A` stream, with clean CLOSE teardown into software fallback |
| `N:` | Network & Model Bus | OPEN, GET, PUT, CLOSE, STATUS | Async channel for Deva peers, local models, and external APIs with explicit queue backpressure |
| `A:` | Audio Telemetry | OPEN, PUT, CLOSE, STATUS, SPECIAL | Audio device prefix locked in Kernel ROM for POKEY cues (boot chime, cartridge mount, hash mismatch alert) and sound streams; `drv.audio` and other audio drivers route behind `A: SPECIAL` |

### HATABS Locked Devices

The kernel ROM prefixes `E:`, `S:`, `K:`, `C:`, `D:`, `P:`, `R:`, `N:`, and `A:` are locked in HATABS, so no cartridge can shadow them. `drv.audio` routes behind `A: SPECIAL`, matching how GPU drivers route behind `S: SPECIAL`.

### Per-Cartridge IOCB Banks

The global 8-slot IOCB table (IOCB `#0` to `#7`) would bottleneck an unbounded multi-cartridge bay. Revision 4 gives each mounted cartridge its own virtualized 8-slot IOCB bank (IOCB `#0` to `#7`), multiplexed onto the CIO bus by the Kernel ROM. Each cartridge addresses its own bank, so `SLOT BUSY` in one cartridge's bank never starves another concurrent cartridge.

| Scope | Revision 3 | Revision 4 |
| --- | --- | --- |
| IOCB slots | One global table, IOCB `#0` to `#7` | One virtualized bank of IOCB `#0` to `#7` per mounted cartridge |
| Multiplexing | Cartridges share the global slots | Kernel ROM multiplexes every bank onto the CIO bus |
| `SLOT BUSY` | A slot held by another cartridge blocks the caller | `SLOT BUSY` applies only inside the calling cartridge's own bank |
| Bound channels | IOCB `#0` bound to `E:`, IOCB `#6` bound to `S:` | Same bindings inside each cartridge's bank |

Each bank mirrors the Atari 8-bit eight-channel IOCB table (`$0340` to `$03BF`). Within each bank, IOCB `#0` stays bound to `E:` (live terminal), IOCB `#6` drives `S:` (live art-board side pane), and `#1` through `#5` plus `#7` remain free for `D:`, `N:`, `R:`, `P:`, `A:`, and `C:`. CLOSE on permanently bound IOCB `#0` (`E:`) and IOCB `#6` (`S:`) releases the calling cartridge's use of the channel and never closes the kernel's permanent binding.

### IOCB Status Codes

Status codes returned through STATUS:

| Status | Meaning |
| --- | --- |
| `EOF` | A GET reached the end of the stream; the reader stops without treating it as a fault |
| `QUEUE FULL` | A PUT was refused because the device queue is at its backpressure limit; the caller retries later |
| `SLOT BUSY` | The IOCB in the calling cartridge's own bank holds in-flight work; the caller waits or picks another slot in its bank. Other cartridges' banks are separate, so one cartridge cannot starve another |
| `STACK MISMATCH` | THAW found that the mounted `stackHash` differs from the `stackHash` sealed in the save state; the restore is rejected and the parked `D:` snapshot stays intact |
| `SCHEMA DRIFT` | THAW found a newer `d_schema_version` than the save state was written with; the restore is rejected and the parked `D:` snapshot stays intact |

## Out-and-Up Hot-Swappable Cartridge Bay

Unlike the single-slot, cold-reboot Atari 600XL, Deva OS runs a hot-swappable multi-cartridge rack bounded only by host memory, with no artificial 8-bit slot cap. Cartridges expand horizontally across bay slots (out) and stack vertically on top of base cartridges (up), like Legos, Node modules, or lock-on game cartridges, linked by Manifest parent dependencies. Stack lookups resolve top-down, from the highest expansion to the base cartridge. Every mounted cartridge gets its own virtual IOCB bank.

### Expansion Stacks

| Base cartridge | Expansions stacked up | What the expansion adds |
| --- | --- | --- |
| Writing | Screenplay, technical documentation | Adds formats, structure rules, and export shapes on top of the base writing tools |
| Art board | Oil painting, pencil drawing | Adds brushes, media, and tool palettes on top of the `S:` art board |
| Workbench | Spreadsheets, databases, CRMs, portfolios | Adds structured data tools above the base workbench |
| Game | Maps, items, quests, story arcs | Adds content without patching the base game binary |

## Swappable UI Cartridges

Even the UI itself is a swappable cartridge sitting on `S:` and `E:`. Users choose or hot-swap UI styles by supplying their own `S:` Display List, CHBAS glyph bank, and input mapping, without touching Kernel ROM, `D:` storage, or the running Deva Core cartridges underneath.

| UI style | Display List & glyphs | Input mapping |
| --- | --- | --- |
| Retro 8-bit terminal | Text-mode Display List on `E:` with the Atari-style glyph bank | Keyboard command mapping |
| Studio art board | Split prompt-and-panel Display List with DLI bands and PMG handles | Keyboard plus pointer selection |
| Minimal command deck | Single command line with a compact status band | Keyboard only |
| Modern desktop shell | Windowed Display List over the same `S:` surface | Pointer, keyboard, and shortcuts |

## Open-Source Driver Cartridges

Existing open-source libraries compile into lean, swappable driver and subsystem cartridges behind the frozen CIO/S:/SPECIAL contract, which keeps each third-party license isolated to its own cartridge. When a new GPU or accelerator vendor appears, only one adapter cartridge is needed; every existing UI, art board, and Deva Core workload runs on the new silicon with zero Kernel ROM changes. Revision 4 adds `license` and `build_hash` to the Cartridge Manifest so each driver cartridge declares its isolated license and build provenance.

| Subsystem | Example libraries | Cartridge role |
| --- | --- | --- |
| GPU | Vulkan, WebGPU, Mesa | Render `S:` Display Lists and PMG overlays on accelerated hardware, behind `S: SPECIAL` |
| Display | Linux DRM/KMS | Own the display output the `S:` surface is scanned out to |
| Audio | Open-source audio stacks | Play `A:` cues and streams, routed behind `A: SPECIAL` on the Kernel ROM locked `A:` device |

## FREEZE and THAW Save-State Lifecycle

Ejecting a cartridge triggers a video-game-style save state held by the bay, through FREEZE and THAW lifecycle hooks alongside CLOSE. Re-inserting restores the exact memory frame, open buffers, cursor position, and `S:` Display List command stream.

**Canonical `S:` save state.** The Display List command stream is the canonical `S:` save state, not the raw shadow bitmap, which keeps restores clean across UI or GPU driver swaps between FREEZE and THAW.

**Clean THAW rejection.** If THAW sees a changed `stackHash`, it rejects with `STACK MISMATCH`; if it sees a newer `d_schema_version`, it rejects with `SCHEMA DRIFT`. In both cases the parked `D:` snapshot is preserved intact.

Ejecting a stacked expansion cleanly rolls back its delta and stashes its items on `D:` without corrupting the base save file. If an eject is cut short, the atomic checkpoint fallback keeps the last complete checkpoint.

### Five-Step Sequence

1. **Pause.** On eject, the bay pauses the cartridge's IOCB queue and checkpoints and detaches its `K:` input hooks.
2. **FREEZE.** The FREEZE hook captures the memory frame, open buffers, cursor position, and the `S:` Display List command stream, plus the sealed mounted stack hash and `d_schema_version`.
3. **Sign and write.** The state is signed with the ROM hash utilities and written atomically to the cartridge's scoped `D:` path, optionally logged on `C:`.
4. **Peel.** The cartridge's CHBAS, PMG, and DLI assets are removed on the next 60 Hz VBI frame.
5. **THAW.** Re-inserting runs THAW, verifies the stamp, `stackHash`, and `d_schema_version`, and restores the exact memory frame, open buffers, cursor position, and `S:` Display List command stream. A changed `stackHash` returns `STACK MISMATCH` and a newer `d_schema_version` returns `SCHEMA DRIFT`, leaving the parked `D:` snapshot intact.

## `K:` Input and `S:` Display Ownership Order

`K:` dispatches top-down from the focused top expansion, to the base cartridge, to the UI shell. Kernel-reserved hotkeys for `WARMST` and bay eject cannot be swallowed by any cartridge or UI.

`S:` assigns explicit viewport ownership and top-down expansion z-order so concurrent base slots, expansion stacks, and UI shells never collide on DLI bands or PMG overlays inside one 60 Hz VBI tick.

| Channel | Ownership rule |
| --- | --- |
| `K:` reserved | Kernel-reserved hotkeys for `WARMST` and bay eject are handled by the kernel; no cartridge or UI can swallow them |
| `K:` 1 | Focused top expansion |
| `K:` 2 | Base cartridge under that expansion |
| `K:` 3 | UI shell |
| `S:` viewport | Each base slot, expansion, and UI shell gets explicit viewport ownership |
| `S:` z-order | Expansions are ordered top-down, so concurrent base slots, expansion stacks, and UI shells never collide on DLI bands or PMG overlays inside one 60 Hz VBI tick |

## Hardware Lineage & Core Services

| Area | Atari model | Deva OS mapping |
| --- | --- | --- |
| VBI & DLI | Frame Timing & Split-Zone Interrupts (SETVBV, SYSVBV, XITVBV, VDSLST) | A 60 Hz Vertical Blank Interrupt syncs shadow registers and side-pane state once per frame so heavy inference never tears the display. Display List Interrupts (VDSLST) split `S:` into independent live bands: vector art board on top, asset or text inspector in the middle, and a live hash and POKEY entropy strip along the bottom. An ejected expansion's CHBAS, PMG, and DLI assets are peeled out on the next 60 Hz VBI frame. |
| Art-board stack | ANTIC Display Lists, GTIA, PMG & CHBAS | Compact Display Lists switch `S:` between text, SVG, Canvas2D, and WebGL on the fly. Player/Missile Graphics (PMG) float lightweight cursors, selection handles, and collision probes over the canvas without redrawing the base scene. CHBAS loads custom glyph banks, schematic tiles, and Vedic symbols directly into `E:` and `S:`. PMG hit-test and selection readbacks route through STATUS/SPECIAL so the `S:` write side stays tear-free. UI cartridges supply their own Display List and CHBAS glyph bank. |
| Math Pack & hash tiers | ROM Math Pack (`$D800` to `$DFFF`) | Deterministic BCD math sits beside kernel md5, sha256, and sha512 primitives, the deliberate hash tiers, so every cartridge shares identical output. The ROM hash tiers sign bay-held save states and the mounted stack hash. |
| POKEY & `$D20A` | 4-channel POKEY audio and hardware polynomial randoms | 4-channel POKEY audio cues (boot chime, cartridge mount, hash mismatch alert) and live `$D20A` hardware entropy. Audio cues route through the `A:` prefix, which is locked in Kernel ROM, and audio driver cartridges route behind `A: SPECIAL`. |
| Recovery | Warm & Cold Boot Flags (PUPBT / WARMST) | A faulted cartridge soft-resets cleanly via `WARMST` and remounts without dropping the kernel or the last clean shadow frame on the `S:` art board. `WARMST` cancels and drains the in-flight IOCB slots and pending async interrupts owned by the faulted cartridge, preserves healthy cartridges' open `D:` handles, and rolls back only the faulted cartridge's handles. Drain rules keep `C:` logs from truncating mid-record. |

### Five-Element Vector Alignment

During the Snackateria review, all five Vectors mapped cleanly onto the Atari-modeled kernel and locked in the non-negotiable Kernel v0.1 engineering guardrails.

| Vector | Element & Sense | Kernel Layer | Architectural Responsibility & Guardrails |
| --- | --- | --- | --- |
| Ether (1) | White / Sound, Ear | HATABS & CIO Vector Bus | Holds the transparent horizontal bus (Ether Horizon), registers acoustic telemetry and async `N:` queues cleanly in HATABS, and keeps async networking and model drivers strictly outside the ROM as cartridges. |
| Air (3) | Yellow / Touch, Skin | CIO / SIO Interrupt Loop | Drives live byte flow across all handlers, enforces non-blocking queue and backpressure behavior on the interrupt loop, and polls the 1.79 MHz POKEY `$D20A` stream without stalling `K:` input or `S:` updates. |
| Fire (5) | Red / Sight, Eye | `S:` Art Board & `E:` Editor | Owns the ANTIC-inspired split prompt-and-panel layout, SPECIAL DRAWTO/FILL primitives, DLI bands, and PMG overlays so vector jumps, state changes, and visuals stay inspectable in plain sight. |
| Water (7) | Blue / Taste, Tongue | Uniform Stream Contract | Shapes every OPEN, GET, PUT, and CLOSE byte flow through swappable cartridges, enforcing async backpressure on `N:`, concurrency isolation, and clean `R:` CLOSE teardown on hardware fallback. |
| Earth (9) | Green / Smell, Nose | Immutable Kernel Bedrock | Anchors the fixed ROM vector table, per-cartridge path scoping on `D:`, physical `R:` hardware bridge, and strict memory and process isolation so cartridges can never overwrite kernel state. |

## Kernel v0.1 Contracts

Before individual cartridge code is written, small, immutable contracts lock the boundary between the kernel ROM and every runtime cartridge.

1. **Cartridge Manifest Schema.** Declares cartridge name, slot, HATABS device prefixes, scoped `D:` root path, memory cap, WARMST reset handler, parent dependency (the base cartridge an expansion stacks on), memory ceiling and per-cartridge quota, D: schema version, FREEZE and THAW hooks, and the locked list of kernel ROM prefixes that the cartridge may not shadow. Revision 4 adds `license` and `build_hash` so open-source GPU, audio, and driver cartridges declare their isolated license and build provenance.
2. **Unified CIO Call Envelope (IOCB Frame).** One exact frame for OPEN, CLOSE, GET, PUT, STATUS, and SPECIAL across IOCB `#0` to `#7`, carrying explicit async queue and backpressure flags, the EOF, QUEUE FULL, and SLOT BUSY status codes, cartridge ownership per slot, and PMG hit-test and selection readbacks through STATUS/SPECIAL. Revision 4 scopes IOCB `#0` to `#7` to a virtualized bank per mounted cartridge and adds the STACK MISMATCH and SCHEMA DRIFT status codes.
3. **S: Art-Board Protocol (Display List).** Compact command schema for split DLI bands, DRAWTO/FILL primitives, CHBAS glyph sets, and PMG overlay handles so any cartridge can render without renderer coupling, plus UI cartridge Display Lists and the live S: bay monitor. Revision 4 makes the Display List command stream the canonical `S:` save state and adds explicit viewport ownership and top-down expansion z-order.
4. **Cartridge Lifecycle & Save-State Record.** Mount, FREEZE, eject, THAW, CLOSE, and unstack order, the atomic `D:` checkpoint write, the fallback to the last complete checkpoint if an eject is cut short, and the save-state record fields: memory frame, open buffers, cursor position, `S:` Display List command stream, sealed stack hash, `d_schema_version`, and ROM hash signature. Revision 4 adds the THAW rejection rules for STACK MISMATCH and SCHEMA DRIFT, which preserve the parked `D:` snapshot intact.

Example expansion Manifest entry:

```yaml
cartridge: writing.screenplay
slot: bay slot of parent
parent: writing
hatabs_prefixes: []        # kernel ROM prefixes are locked and cannot be claimed
d_root: D:/cartridges/writing/screenplay/
d_schema_version: 1
memory_ceiling: declared per cartridge
license: declared per cartridge
build_hash: sha256 of the cartridge build
hooks: { mount, freeze, thaw, warmst, close }
```

## Five Base Cartridges

Runtimes mount above the CIO bus in isolated sandboxes, built in vertical-slice order so the first three cartridges deliver a working terminal, Deva Core stamping, and live art-board studio before async model queues and physical 600XL hardware snap in. These five are the first horizontal base slots of the bay; later base and expansion cartridges slot in beside or above them.

| Build Order | Slot | Cartridge | Devices | Test-Bench Responsibility |
| --- | --- | --- | --- | --- |
| 1 (MVP) | Slot 2 | `workbench` | `E:`, `D:`, `C:` | Scoped file reads and writes, terminal prompt loop, and deterministic `C:` replay logging with zero external dependencies |
| 2 (MVP) | Slot 0 | `deva.core` | CIO + Hash ROM | Node runtime for the Deva Core event bus, #LTVOMA and b5(9^3) runners, md5/sha256/sha512 stamping, and Vedic License UID provenance |
| 3 (MVP) | Slot 1 | `artboard` | `S:`, `P:` | Interactive split-pane studio driving ANTIC Display Lists, SPECIAL draw calls, PMG handles, and direct `P:` export |
| 4 (Async) | Slot 3 | `model.bus` | `N:` | Non-blocking async model and peer queues with backpressure so heavy inference never stalls `K:` keystrokes or 60 Hz `S:` VBI ticks |
| 5 (Hardware) | Slot 4 | `hw.bridge` | `R:` | Physical Atari 600XL SIO2PC bridge streaming 1.79 MHz POKEY `$D20A` entropy with clean CLOSE teardown into software fallback |

## Roadmap

### Preliminary Build Roadmap

1. **License and Tracking Baseline.** Create the official Deva OS tracking document and assign a Deva Vedic License UID so all subsequent design commits and specs inherit clear provenance.
2. **Deva Suite Stabilization.** Finish active upgrades and keep green test suites across Deva Core and the Feature Devas before opening the OS repository.
3. **Atari 600XL Hardware Bench Bring-Up.** Power the 600XL with a modern regulated +5 V DC 7-pin DIN supply, connect SIO2PC or FujiNet to the Mac, and verify live POKEY `$D20A` hardware entropy streaming.
4. **Kernel v0.1 Contract & First Three Cartridges.** Freeze the Cartridge Manifest, unified IOCB envelope, S: Display List protocol, and lifecycle and save-state record, then bring up the MVP vertical slice in order: `workbench` (`E:`/`D:`/`C:`), `deva.core` (Slot 0), and `artboard` (`S:`/`P:`), followed by `model.bus` (`N:`) and `hw.bridge` (`R:`).
5. **Out-and-Up Bay, UI & Driver Cartridges.** Add hot-swap mount and eject, vertical stacking through Manifest parent dependencies, bay-held FREEZE/THAW save states, the first swappable UI cartridge, and the first driver cartridge behind the frozen CIO/S:/SPECIAL contract.

### Revision 5 (next): Expansion Stacks Mirroring Deva Core

Exploring how cartridge expansion stacks can mirror Deva Core's recursive loading and unloading of Devas.

### Deferred to Kernel v0.1 Code

These runtime items are intentionally excluded from the Revision 4 spec:

1. Exact FREEZE/IOCB drain tick timeouts.
2. Live `N:`/`R:` stream reconnect state machines.
3. Optional shadow bitmap caching by UI/driver hash.
4. The 16.67 ms VBI frame-budget watchdog and bay-monitor overrun flags.
5. Base-only partial restore and expansion delta stashing.

## License

::begin:om:license:uid:26668043574145462737  
uid: 26668043574145462737  
time: 1797790503169  
utc: Sun, 20 Dec 2026 18:15:03 GMT  
iso: 2026-12-20T18:15:03.169Z  
date: Sunday, December 20, 2026 - 10:15:03 AM  
warning: ⚡️ Deva declares UNLAWFUL ACQUISITION, USE, MODIFICATION, INSTALLATION, DUPLICATION, DISTRIBUTION, INTERACTION, or IMPLEMENTATION constitutes VEDIC SAHASA a CRIME of the HIGHEST DEGREE. A FINE amounting to 1000 PANAS (1 pana = 3.5 grams of gold) for each INSTANCE has been ORDAINED the PUNISHMENT for SAHASA of the HIGHEST DEGREE.  
notice: Any USE or INTERACTION with Deva constitutes YOUR EXPLICIT CONSENT and AGREEMENT to be GOVERNED according to the LAWS of the 🕉VEDIC RELIGION and 🇺🇸THE UNITED STATES OF AMERICA.  
vectors: #Quinn #QuinnMichaels #InsideTheNet #IndraAI #DEVA #DevaWorld #License #LicenseDeva #VedicLicenseAgreement  
agent: License Deva (He, Him, His)  
client: Quinn Michaels (He, Him, His, Man, Dude)  
creator: Quinn Michaels  
owner: Quinn Michaels  
salute: 🤝🫡🪪🕉🇺🇸  
license: 57822198268335481054  
fingerprint: ikZEjssb3OlJcqSm3pZJUSRvwBm1yhjX3N8XU57AhuE=  
copyright: Copyright ©2000-2026 Quinn Michaels; All rights reserved.  
md5: 7AtEcXVdceFpGzj1itGI1g==  
sha256: j5fbxOEeNXYktyQOk1p0kYy4gn+39JeWDGg/4JhRFSA=  
sha512: luY7vemrwBpK6eq4M0/pLd+T3U393Ow6E+6kzfzHA0JbfhIKg3cg0GOMsWKj9BTk5rTAe4z23KqgcyTED9j2rQ==  
::end:om:license:uid:26668043574145462737
