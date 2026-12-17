# Peter Permenter

**AI-agent systems, provenance & verification engineering · Rust, Linux, NixOS**

I'm Peter. I build signed provenance and reversibility infrastructure for AI coding agents, undoable NixOS systems, deterministic golden-reference hardware verification in Rust, and self-hosted open-source tools—by directing AI coding agents. Agents write the code; my work is the architecture, typed contracts, workspace rules (`AGENTS.md`), oracle and VM verification gates, and undoable infrastructure that keep it honest. I care about software you can inspect, recover, and keep running without a permanent vendor relationship.

My agent infrastructure, Linux modernization, and public-safety work lives at **[Fieldmouse Works](https://github.com/FieldmouseWorks)**. My personal repositories cover clean-room hardware audio emulation, shared verification tooling, and native game reconstructions.

**Looking for remote AI-native systems, infrastructure, or platform engineering roles (US or Europe).** I live in the Pacific Northwest and would like to move to Europe. I work with coding agents daily and look for teams where agents are part of the engineering workflow and interview process. I work best in writing: clear contracts, design documents, reviewable changes, and evidence from real machines.

[Fieldmouse Works](https://github.com/FieldmouseWorks) · [Current work](#current-work) · [Other projects](#other-projects) · [How I work](#how-i-work) · [Contact](#contact)

## Current work

### [Conary](https://github.com/FieldmouseWorks/Conary)
**Signed provenance ledger for code agents write · Rust**

Code review, approvals, and release freezes assume writing a change is slow and undoing one is expensive. With coding agents, safety becomes a record and reversibility problem. Conary layers an append-only, signed provenance ledger on top of plain git and GitHub—not a new VCS and not a CI runner. Every pull request carries its intent, its authoring session, every pushed head, the attested evidence produced outside the authoring session, and where it landed.

- **`why` from anywhere:** `cn why FILE:LINE` names the change, task, session, and evidence behind any line, from the ledger or from `refs/notes/conary` git notes in any fresh clone.
- **Reversible by default:** `cn undo` reverts one PR, every change an agent session landed across repositories, or everything since a point in time—always as a new change.
- **Anchored & agent-legible:** The op log is anchored at a ref on GitHub so a log that loses history is refused (`cn verify`). `conaryd` serves the ledger read-only over a Unix socket, `conary-mcp` exposes it to agents as MCP tools, and `gate-reuse` serves verified CI check lookups.

**Stage:** active development. Recording, `cn why`, `cn search`, `cn class`, `cn policy`, `cn undo`, `cn attest`, `conaryd`, `conary-mcp`, `gate-reuse`, and standalone Linux setup work today. MIT. See the [README](https://github.com/FieldmouseWorks/Conary#readme) and [Canon](https://github.com/FieldmouseWorks/burrow/blob/main/docs/CANON.md).

### [burrow](https://github.com/FieldmouseWorks/burrow)
**NixOS modules and shared tooling for an undoable dev host · Nix / Rust**

Reusable NixOS modules pairing an interactive developer host with a layered safety net and shared CI infrastructure, so coding agents can work without constant permission prompts because mistakes are cheap to undo:

- **Reversibility & health:** ZFS `@pre-*` snapshot delegation and pruning (`burrow.undo`), a dead man's switch (`HOST-switch` / `HOST-confirm`) that reverts unconfirmed system changes, GRUB kernel trial boot (`HOST-boot`), encrypted off-site ZFS-snapshot backups via restic + rclone with daily verification and restore drills, hardware watchdog and `systemd-oomd`, and external Healthchecks.io pings.
- **Shared build & GitHub infrastructure:** An OIDC-attested Nix binary cache (`burrow.builds`), per-App GitHub installation-token broker over Unix sockets (`burrow.github`), socket-activated webhook receiver (`burrow.events`), chrooted per-user `sccache`, CPU/memory admission control (`heavy` slots and `burrow-eval-reserve`), on-demand signed-in Chromium via Playwright MCP and noVNC, and Conary ledger integration (`burrow.ledger`).

**Stage:** in daily use on one host; options may still move. MIT. See the [README](https://github.com/FieldmouseWorks/burrow#readme) and [Canon](https://github.com/FieldmouseWorks/burrow/blob/main/docs/CANON.md).

### Clean-room hardware verification & `#![no_std]` audio chip emulators
**Deterministic golden-reference hardware models & shared engine kit · Rust**

Clean-room, zero-dependency, `#![no_std]` Rust hardware chip emulators (`#![forbid(unsafe_code)]`, MIT, published on crates.io) paired with a shared verification and content-pack library suite:

- **[reborn-kit](https://github.com/TusanHomichi/reborn-kit):** Shared MIT Rust suite for clean-room retro engines—`kit-oracle` (lockstep input replay across independent clocks, exact RGB24 region comparisons, and SHA-256 frame receipts), `kit-pack` (spanned patch engine with tested diff/apply laws, provenance, Draft 2020-12 schemas, load-order resolver, and save isolation), `kit-settings`, `kit-diag`, plus a desktop workspace with `kit-bevy-host` (single-step Bevy harness with offscreen software-Vulkan pixel readback) and `kit-audio`.
- **[opn2](https://github.com/TusanHomichi/opn2) (`v0.2.0`)** & **[sn76489](https://github.com/TusanHomichi/sn76489) (`v0.2.0`):** Clean-room Yamaha YM2612 / YM3438 FM synthesizer and TI SN76489 / Sega VDP & Game Gear PSG crates with register/bus-level control, stereo output, resampling, and save states.
- **[s-apu](https://github.com/TusanHomichi/s-apu) (`v0.2.0`):** Clean-room SNES Sony S-SMP (SPC700 CPU, timers, 64 KiB ARAM, clean-room IPL) and S-DSP (8-voice BRR ADPCM, Gaussian interpolation, echo) audio subsystem.
- **[rp2a03](https://github.com/TusanHomichi/rp2a03) (`v0.1.1`):** Clean-room NES/Famicom Ricoh RP2A03/RP2A07 APU, BCD-less 6502 `.nsf`/`.nsfe` player, and all 6 Famicom expansion audio chips (VRC6, VRC7, FDS, MMC5, Namco 163, Sunsoft 5B).

### Native game reconstructions
**Clean-room Rust engines verified against retail cartridge behavior · Rust / Bevy / Godot**

- **[PSIV](https://github.com/TusanHomichi/PSIV) (`v1.1.1`):** Native reimplementation of *Phantasy Star IV* (US Sega Genesis/Mega Drive), playable start-to-finish on Linux, Steam Deck, Windows, and macOS. An automated 84-chapter playthrough replays end-to-end with every chapter save matching the original cartridge byte for byte, using `opn2`, `sn76489`, and `reborn-kit` with shareable mod folders and `psiv-pack mod` ([modding guide](https://github.com/TusanHomichi/PSIV/blob/main/docs/MODDING.md)). Requires a user-supplied ROM; no ROM or extracted game assets are distributed.
- **[Pendulum](https://github.com/TusanHomichi/pendulum) (`v0.2.0`):** Unofficial, MIT-licensed, 100% Rust + Bevy 0.20 clean-room engine reimplementation for *Chrono Trigger* (US SNES v1.0, unaffiliated with Square Enix). Extracts a user-supplied ROM into editable "Vanilla as Mod #0" content packs (`JSON` schemas, `PNG` sprites, decompiled `.script` events, Tiled `.tmj` round-tripping), cross-checks core simulation in CI against a dev-only 65c816 oracle, and ships an original MIT `sandbox` demo pack. Requires a user-supplied ROM; no ROM or extracted assets are distributed.
- **[Audible](https://github.com/TusanHomichi/audible):** Unofficial, MIT-licensed, clean-room Rust + Bevy engine reimplementation compatible with *Tecmo Super Bowl* (US NES, unaffiliated with Koei Tecmo, the NFL, or the NFLPA), built on `reborn-kit` from day one with lockstep `kit-oracle` checks and offscreen software-Vulkan readback tests. Early development; requires a user-supplied ROM, with zero ROM bytes or assets distributed.

### [wend](https://github.com/FieldmouseWorks/wend)
**Proven upgrade routes for old Linux machines · Python / Rust**

Upgrades an old Linux server to a current release one hop at a time, carrying its services and data along (web server, PHP, database, DNS) and checking they still answer before the next hop. Each route uses small, reviewed fixes pinned into release-to-release paths, proved by replays from scratch on test machines with every health check green. The native package manager stays in charge; a static Rust client (in progress) walks a pinned route with no model, snapshotting before each hop and rolling back if a health check fails.

Routes with passing replays: Debian 4.0 etch (2007) to Debian 13, Ubuntu 14.04 to 26.04, and CentOS 4, 5, 7, and 8 to AlmaLinux 10.

**Stage:** early. CI proves each route's userland in a chroot; kernels, bootloaders, and real reboots are tested separately in maintainer-run VMs, where every route except CentOS 4 has passed on real installs with a reboot after every hop. MIT OR Apache-2.0. See the [README](https://github.com/FieldmouseWorks/wend#readme) and [spec](https://github.com/FieldmouseWorks/wend/blob/main/SPEC.md).

## Other projects

### [Consolebook](https://github.com/FieldmouseWorks/consolebook)
**Self-hosted training records for 911 centers · Rust / Axum / SQLite / SvelteKit**

Built from nearly 20 years as a 911 dispatcher in two states. Keeps versioned training programs, Daily Observation Reports, weekly summaries, task signoffs, and each trainee's complete file in one self-hosted executable and SQLite data directory. Finalized records are immutable (corrections create sealed amendments), every export verifies from the file alone, upgrades take a validated backup first, and `npm run demo` serves a throwaway installation full of invented records.

**Stage:** pre-alpha, [v0.3.0](https://github.com/FieldmouseWorks/consolebook/releases/latest), usable for development and evaluation only (never production or personnel data). AGPL-3.0-only. See the [README](https://github.com/FieldmouseWorks/consolebook#readme) and [roadmap](https://github.com/FieldmouseWorks/consolebook/blob/main/docs/roadmap.md).

### [Callcraft](https://github.com/FieldmouseWorks/callcraft)
**Open 911 dispatcher training simulator format & runner · Rust**

A free, MIT-licensed alternative to closed 911 dispatcher training simulators where the open scenario and rubric format is the product. Includes a schema validator, deterministic checklist scorer, text-mode runner, authoring UI, and swappable local voice/model adapters so agencies keep ownership of their training content. See the [README](https://github.com/FieldmouseWorks/callcraft#readme) and [roadmap](https://github.com/FieldmouseWorks/callcraft/blob/main/docs/ROADMAP.md).

### [The Mortal Estate](https://github.com/TusanHomichi/the-mortal-estate)
**Original persistent-world online game · Rust**

An original game about a family line, a land where death stopped working, and a world that remembers. You play a lineage across lives: the dead cross to the land as it was and keep playing there, and ancestors stay part of the world. Anyone can host their own world.

**Stage:** building the [first playable slice](https://github.com/TusanHomichi/the-mortal-estate/blob/main/docs/DESIGN.md#the-first-playable-slice). Code and original game content are [AGPL-3.0](https://github.com/TusanHomichi/the-mortal-estate#licensing).

## How I work

I prefer explicit state, typed contracts, and mechanical verification over hidden assumptions and prompt prose. Recovery, portability, and failure behavior belong in the design from the start, and claims stay tied to reproducible evidence.

Because AI coding agents write the code under my direction, most of my engineering goes into the durable layer *around* the agent:

- **Specs, schemas, and lean workspace rules:** Every repository keeps a concise `AGENTS.md` and enforces structural invariants in types, linters, and tests rather than repeating rules in prompts.
- **Independent, deterministic verification:** Changes prove themselves against real gates outside the authoring session—golden-reference cartridge/oracle replays (`PSIV`, `pendulum`, `kit-oracle`), offscreen software-Vulkan pixel readback, NixOS VM boots and install rehearsals, and fresh Linux upgrade replays (`wend`).
- **Provenance and reversibility:** [Conary](https://github.com/FieldmouseWorks/Conary) records why each change exists, what checked it, and how to undo it cleanly by PR, session, or time; [burrow](https://github.com/FieldmouseWorks/burrow) keeps the development host itself undoable via ZFS snapshots, dead-man's-switch system switches, and verified off-site backups.

The repositories separate implemented behavior from design targets; their READMEs and linked status documents are the source of truth as the work evolves.

## Contact

For remote AI-native systems, infrastructure, or platform engineering roles (US or Europe), or collaboration:

[peter@fieldmouseworks.com](mailto:peter@fieldmouseworks.com) · [fieldmouseworks.com](https://fieldmouseworks.com)
