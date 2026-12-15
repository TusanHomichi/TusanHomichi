# Peter Permenter

**AI-agent systems and infrastructure engineering · Rust, Linux, NixOS · Game reconstruction**

I'm Peter. I build Linux infrastructure, agent-run systems, self-hosted public-safety software, and native game reconstructions—by directing AI coding agents. Agents write the code; my work is the architecture, specs, workspace rules (`AGENTS.md`), verification gates, and undoable infrastructure that keep it honest. I care about software you can inspect, recover, and keep running without a permanent vendor relationship.

My infrastructure, agent tooling and public-safety work lives at **[Fieldmouse Works](https://github.com/FieldmouseWorks)**. My personal repositories cover native game reconstruction and persistent worlds.

**Looking for remote AI-native systems, infrastructure, or platform engineering roles (US or Europe).** I live in the Pacific Northwest and would like to move to Europe. I work with coding agents daily and look for teams where agents are part of the engineering workflow and interview process. I work best in writing: clear contracts, design documents, reviewable changes, and evidence from real machines.

[Fieldmouse Works](https://github.com/FieldmouseWorks) · [Current work](#current-work) · [Other projects](#other-projects) · [How I work](#how-i-work) · [Contact](#contact)

## Current work

### [Consolebook](https://github.com/FieldmouseWorks/consolebook)
**Training records for 911 centers · Rust / Axum / SQLite / SvelteKit**

I've been a 911 dispatcher for nearly 20 years, in two states. Every new dispatcher spends months in a training program, and every shift produces a daily observation report that decides whether they're released to work alone and can resurface years later in a grievance or a lawsuit. Consolebook keeps those records the way they need to be kept: versioned training programs, daily reports that trainers draft and review together, weekly summaries, task signoffs, and each trainee's complete file. A finalized record never changes; a correction is an amendment that seals a new version, and every export verifies from the file alone.

One executable, an embedded web interface, and one SQLite data directory per center, installed and upgraded with one command. `npm run demo` serves a throwaway installation full of invented records.

<img src="https://raw.githubusercontent.com/FieldmouseWorks/consolebook/main/docs/screenshots/daily-report.png" alt="A trainer writing a daily observation report in Consolebook" width="720">

**Stage:** pre-alpha, [v0.3.0](https://github.com/FieldmouseWorks/consolebook/releases/latest). Usable for development and evaluation; no production or personnel data. Remaining work is tracked in the [roadmap](https://github.com/FieldmouseWorks/consolebook/blob/main/docs/roadmap.md).

### [wend](https://github.com/FieldmouseWorks/wend)
**Proven upgrade routes for old Linux machines · Python / Rust**

Upgrades an old Linux server to a current release one hop at a time, carrying its services and data along (web server, PHP, database, DNS) and checking they still answer before the next hop. Each route uses small, reviewed fixes for the places where a plain release upgrade breaks, and it counts only after a replay from scratch on test machines keeps every health check green. The native package manager stays in charge. Agents help find the fixes; a static Rust client (in progress) walks a route with no model, snapshotting before each hop and rolling back if a health check fails.

Routes with passing replays: Debian 4.0 etch (2007) to Debian 13, Ubuntu 14.04 to 26.04, and CentOS 4, 5, 7, and 8 to AlmaLinux 10.

**Stage:** early. CI proves each route's userland in a chroot. Kernels, bootloaders, and real reboots are tested separately in maintainer-run VMs, where every route except the newest, CentOS 4, has passed on real installs with a reboot after every hop. See the [README](https://github.com/FieldmouseWorks/wend#readme) and [spec](https://github.com/FieldmouseWorks/wend/blob/main/SPEC.md).

### [burrow](https://github.com/FieldmouseWorks/burrow)
**NixOS modules for a machine run with coding agents · Nix / Python / Rust / Shell**

The server I develop on is run with coding agents, from a phone as often as a desk. burrow is the generic half of that setup. Agents work without permission prompts because nearly everything they can do undoes itself: ZFS snapshots before anything deletes files, a dead man's switch that reverts a system change unless it's confirmed within 10 minutes, and trial boots that fall back from a kernel that hangs. The few one-way doors (wiping disks, flashing firmware, deleting remote data, force-pushing main) still ask.

It also keeps the machine current unattended (flake inputs and agent tooling built, VM-tested, health-checked and reverted on failure; Renovate across every repository; new CVEs turned into agent jobs the same hour), runs every pull request through an automated review-and-merge pipeline backed by Conary's ledger, hands project work to headless queued sessions, and isolates modular engine plugins in per-engine QEMU microVMs on ZFS clones with filtered egress proxies and explicit capability grants.

**Stage:** in daily use on one machine; options may still move. VM tests boot the sandboxes under nested KVM. MIT. See the [README](https://github.com/FieldmouseWorks/burrow#readme).

### [Conary](https://github.com/FieldmouseWorks/Conary)
**The ledger and landing engine for code that agents write · Rust**

Conary keeps the record of code that agents write, on top of git and GitHub: every pull request on the machine with its intent, who made it down to the agent session, its revisions, the checks and reviews that proved it, and where it landed. `cn why FILE:LINE` names the change that brought a line onto trunk, from the ledger or from git notes in any clone, and `conary-mcp` offers the same ledger to agents as MCP tools. The log is anchored at a ref on GitHub, so one that loses history is refused.

**Stage:** early development. `conaryd` records every PR, decides each change's class (`cn class` / `cn policy`), asks for reviews, runs proofs and the merge train (testing ready changes together in one gate run), lands what the evidence allows, and opens undos (by PR, by agent session, or since a point in time, always as a new change). Also runs standalone on standard Linux without Nix via `conary-plugin v5`, with `cn flow pause`/`resume` to halt and resume landings. MIT. See the [README](https://github.com/FieldmouseWorks/Conary#readme) and [Canon](https://github.com/FieldmouseWorks/burrow/blob/main/docs/CANON.md).

### [PSIV](https://github.com/TusanHomichi/PSIV)
**Native game reconstruction · Rust / Godot / Python**

A native reimplementation of *Phantasy Star IV*, built to be easy to mod. Rust reproduces the game rules frame by frame, and Godot handles presentation and input. No emulator runs while you play. Development verifies native behavior against the original cartridge.

An automated playthrough runs from New Game to the ending in 84 chapters, and the native game replays all 84 with every chapter save matching byte for byte. Every player technique and skill, and all 83 distinct regular enemy abilities through the final boss, are implemented from the cartridge's code. Supports shareable mod folders and `psiv-pack mod` ([modding guide](https://github.com/TusanHomichi/PSIV/blob/main/docs/MODDING.md)).

**Stage:** [v1.1.1](https://github.com/TusanHomichi/PSIV/releases/latest), playable start-to-finish on Linux, Steam Deck, Windows, and macOS. Requires a user-supplied ROM; no ROM or extracted game assets are distributed. See the [README](https://github.com/TusanHomichi/PSIV#readme).

### [Pendulum](https://github.com/TusanHomichi/pendulum)
**Native game reconstruction · Rust / Bevy**

An unofficial clean-room Rust + Bevy engine reimplementation for *Chrono Trigger* (US SNES v1.0), built to be modded top to bottom. A pure-Rust importer (`pendulum-import`) verifies and extracts a locally supplied ROM into open, layered content packs, with core simulation behavior cross-checked in CI via synthetic ROM fixtures against a dev-only 65c816 oracle. Ships an original MIT `sandbox` demo pack so the engine runs out of the box.

**Stage:** [v0.2.0](https://github.com/TusanHomichi/pendulum/releases/latest), native builds for Linux, macOS, and Windows. Requires a user-supplied US SNES v1.0 ROM; no ROM or extracted game assets are distributed. MIT; unaffiliated with Square Enix. See the [README](https://github.com/TusanHomichi/pendulum#readme).

## Other projects

### [The Mortal Estate](https://github.com/TusanHomichi/the-mortal-estate)
**Online game · Rust**

An original game about a family line, a land where death stopped working, and a world that remembers. You play a lineage across lives: the dead cross to the land as it was and keep playing there, and ancestors stay part of the world. Anyone can host their own world.

**Stage:** building the [first playable slice](https://github.com/TusanHomichi/the-mortal-estate/blob/main/docs/DESIGN.md#the-first-playable-slice). The rules and the world are tested headless on one small map, a server hosts a world by invite and keeps it through a restart, and a client plays it. Code and original game content are both [AGPL-3.0](https://github.com/TusanHomichi/the-mortal-estate#licensing).

## How I work

I prefer explicit state and typed contracts over hidden assumptions. Recovery, portability, and failure behavior belong in the design from the start. Documentation and reproducible tests should make it possible for someone else to understand the system and verify the difficult parts.

Because AI coding agents write the code under my direction, most of my engineering goes into what keeps that honest: specs and contracts the agent works against, evidence a change has to produce before it lands (route replays, cartridge comparisons, VM boots), and machines where a mistake is cheap to undo instead of expensive to prevent.

Every pull request in my repositories goes through the same loop. An AI reviewer reads the change, a coding agent fixes or answers each finding and each failed check, and the landing pipeline merges only the exact change that was reviewed, once CI has passed on the commit it merges. A change to a one-way path, like secrets or CODEOWNERS, gets judged first, and waits for me only if it can't be undone or the call is mine. Each repository's AGENTS.md says what its reviewers must flag, and one shared set of rules is kept in sync across all of them.

I tune the loop from measurements, not impressions. When reviews were slow, I timed each stage and found most of the wait was a 15-minute poll, so every step now starts from a GitHub event, and reviews arrive about 3 minutes after a push. When I ran two reviewers side by side, I scored their findings and cost and dropped the one that didn't pay for itself. When fixes kept taking extra review rounds, the cause was new findings on code the last fix wrote, so each finding now spells out everything a complete fix has to cover.

The machinery is open source in [burrow](https://github.com/FieldmouseWorks/burrow), and [Conary](https://github.com/FieldmouseWorks/Conary) keeps the record of every change it lands.

The repositories distinguish implemented behavior from design targets. Their READMEs and linked status documents are the source of truth as the work evolves.

## Contact

For remote AI-native systems, infrastructure, or platform engineering roles (US or Europe), or collaboration:

[peter@fieldmouseworks.com](mailto:peter@fieldmouseworks.com) · [fieldmouseworks.com](https://fieldmouseworks.com)
