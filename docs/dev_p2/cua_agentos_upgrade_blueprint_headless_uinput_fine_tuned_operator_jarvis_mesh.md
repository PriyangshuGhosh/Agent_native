# CUA-AgentOS Architecture & Implementation Spec

> **Target Repository:** `priyangshughosh/agent_native` (`CUA-AgentOS`)  
> **Usage:** Feed this specification directly to Claude Code (`claude`) or Antigravity CLI (`agy`) as an architectural context and milestone plan alongside `CLAUDE.md`, `CUA-AgentOS_goal.md`, and `PROJECT_STATE.md`.

---

## 1. Current Baseline (Verified through Gate 08)

`CUA-AgentOS` is a custom Debian-based Computer-Using Agent Operating System governed by a Rust control plane (`agentd`):

* **Boot & Init:** `agent-init/agent-init.c`, `build-initramfs-02.sh`, `build-debian-img.sh`, `build-iso-07.sh`, `build-pi5-img.sh`.
* **Core Daemon (`agentd`):**
  * `agentd/src/main.rs`: Central daemon lifecycle and IPC.
  * `agentd/src/route.rs`: Capability and command routing.
  * `agentd/src/apps.rs`: Application session lifecycle bound to `agentd-apps@.service` and `user-runtime-dir@agentd-apps.conf`.
  * `agentd/src/txn.rs`: Recoverable multi-step state mutations (`test-txn-recovery.sh`).
* **Privilege & Approval Separation:** `agentd-broker.rs`, `agentd-approve.socket`, `agentd-apps-approve@.socket`, `agentd-broker-recover.service`, and Polkit rules (`50-agentos-wifi.rules`).
* **Signed Capabilities (`agentd/caps/`):** Currently relies on app-specific semantic bridges (`blender.json` / `blender_bridge.py`, `libreoffice.json` / `libreoffice_lo.py` / `libreoffice_odf.py`) and package validation (`agentd/tier1/tier1.c`, `agentd-pkg@.service`).

### Architectural Bottleneck to Solve
Per-app Python/UNO/RPC bridges in `agentd/caps/` do not scale to arbitrary Linux desktop software. The next evolution replaces bespoke bridges (as the sole mechanism) with **universal headless GUI control via `/dev/uinput`**, **specialized fine-tuned OS-operator models**, and **multi-node "Jarvis" network federation**.

---

## 2. Pillar 1: Universal Headless GUI Control (`/dev/uinput` Backend)

### Goal
Allow `agentd/src/apps.rs` to launch any unmodified Linux GUI application inside an isolated headless Wayland session, inspect its UI state, and drive pixel-accurate mouse/keyboard/touch events through `/dev/uinput` without hijacking any active host desktop session.

### Architectural Design

1. **Isolated Per-Instance Wayland Session (`agentd-apps@.service`):**
   * Spawn a private headless wlroots compositor (`WLR_BACKENDS=headless sway` or `labwc`) inside `dbus-run-session` per systemd template instance (`%i`), exposing `WAYLAND_DISPLAY=wayland-agent-%i` inside `/run/user/...`.
   * Ensure `agentd/caps/` remains a **fast-path tier** in `route.rs`: if a registered semantic bridge exists (e.g., `blender.json`, `libreoffice.json`), route there first; otherwise fall back to the universal headless GUI driver.

2. **Kernel `/dev/uinput` Isolation & Pixel-Accurate Grounding:**
   * **Prevent Host Cursor Hijacking:** Register each virtual `uinput` device with a unique `phys` tag tied to the systemd instance (`phys="agentos-app-%i"`). Bridge *only* that filtered `/dev/input/eventX` device into the target headless Wayland compositor (using `wlr-virtual-pointer` / `virtual-keyboard` or an `evbridge`-style `phys` filter) so host `libinput` never grabs it.
   * **Eliminate Pointer Acceleration Drift:** Register the virtual pointer as an **absolute coordinate device** (`EV_ABS` with `ABS_X` and `ABS_Y` bounded to `[0, width]` and `[0, height]` of the headless output) plus `BTN_TOUCH` / `BTN_LEFT` / `BTN_RIGHT` and `EV_KEY` keyboard codes.

3. **Dual-Layer UI Perception (AT-SPI2 First, Vision Fallback):**
   * **Fast Path (AT-SPI2):** Query the session-private D-Bus accessibility tree (`pyatspi` / Rust `atspi`) to extract interactive widgets, labels, states, and exact bounding boxes in `<5 ms`.
   * **Fallback Path (Headless Framebuffer):** Capture PNG frames via `grim` / `wlr-screencopy` only when interacting with custom OpenGL/Vulkan viewports (e.g., Blender 3D canvas) or non-accessible applications.

4. **Transactional & Broker Safety Hooks (`txn.rs` + `agentd-apps-approve@.socket`):**
   * Snapshot app workspace state in `txn.rs` before executing multi-step GUI workflows.
   * Gate high-risk UI actions (file overwrites, privilege prompts, network submissions) through `agentd-apps-approve@.socket` before emitting the final `BTN_LEFT` or `KEY_ENTER` `uinput` event.

---

## 3. Pillar 2: Specialized Fine-Tuned OS-Operator Models

### Goal
Replace monolithic general-purpose LLM calls for routine OS control with a **3-tier routing architecture** where fast execution layers are fine-tuned specifically on `CUA-AgentOS` schemas and GUI grounding trajectories.

### Tier Split

| Tier | Responsibility | Input / Output Contract | Fine-Tuning Strategy |
| :--- | :--- | :--- | :--- |
| **Tier 0: OS Router & Intent Parser** | Maps user goals + live system state into structured `route.rs` capability invocations, shell commands, `txn.rs` risk tags, or escalation flags. | `(intent, installed_caps, system_state) -> JSON(capability, args, risk_level)` | LoRA SFT on 5K–10K synthetic `route.rs` + `caps/*.json` tool-call pairs, including negative/rejection examples (`escalate_to_tier2` or `require_broker_approval`). |
| **Tier 1: GUI Grounder** | Resolves natural-language UI targets into normalized `(x, y)` coordinates for `uinput` execution. | `(screenshot, atspi_summary, target_description) -> JSON(action, x_norm, y_norm, text)` | QLoRA SFT (vision encoder frozen, projector + LLM trained) on desktop grounding datasets (OS-Atlas / ScreenSpot) + recorded `agentd-apps` trajectories. |
| **Tier 2: Strategic Planner** | Decomposes ambiguous multi-app/multi-node goals and handles error recovery when Tier 0/1 stalls. | `(goal, failure_trace, mesh_capabilities) -> DAG(steps)` | Frontier planner (not fine-tuned). Every successful Tier 2 recovery trace is logged as a training sample for Tier 0/1 distillation. |

---

## 4. Pillar 3: Distributed "Jarvis" Network Mesh

### Goal
Transform `CUA-AgentOS` from a single-machine agent into a federated, ambient OS ("Jarvis") capable of discovering and orchestrating capabilities across multiple networked nodes (edge sensory nodes, GPU workstations, storage servers, and cloud workers) under unified security and rollback guarantees.

### Mesh Architecture

1. **Encrypted Overlay Transport:**
   * Connect all `agentd` instances over a private overlay network (`WireGuard` / `Tailscale`) with mutual TLS (`mTLS`) authentication so inter-node control traffic never traverses unencrypted LAN/WAN interfaces.

2. **Protocol Separation (`A2A` Inter-Node, `MCP` Intra-Node):**
   * **Inter-Node Federation (A2A):** Each `agentd` peer serves an `Agent Card` (`/.well-known/agent-card.json`) advertising its hardware capabilities (e.g., `hailo-npu`, `cuda-gpu`, `headless-uinput`, `bulk-storage`), installed `caps/`, load metrics, and trust tier.
   * **Intra-Node Execution (MCP):** Keep Model Context Protocol (`MCP`) servers strictly local within each node for low-latency tool, `uinput`, and hardware access.

3. **Distributed DAG Scheduler in `agentd/src/route.rs`:**
   * Upgrade `route.rs` from a local capability router into a **constraint-aware DAG scheduler** that matches task requirements against peer `Agent Cards` (e.g., dispatching audio transcription to an NPU node, headless Blender/GUI execution to a GPU node, and artifact persistence to a storage node).

4. **Federated Broker & Cross-Node Transactions (`agentd-broker` + `txn.rs`):**
   * **Zero Raw Remote Shell:** Remote peers never execute arbitrary shell commands; they invoke signed, scope-limited capability tokens verified by the target node's `agentd-broker` (backed by Polkit).
   * **Distributed Saga Rollback (`txn.rs`):** Extend `txn.rs` with cross-node saga tracking and compensating actions so a failure on Node B cleanly rolls back state mutations committed on Node A.

5. **Ambient Event-Driven Loop (`agentd-console.service`):**
   * Extend `agentd` beyond interactive prompts to subscribe to continuous event streams—voice wake-word/ASR, systemd journal anomalies, webhooks, and hardware telemetry—triggering pre-approved autonomous playbooks with broker gating for high-impact actions.

---

## 5. Phased Implementation Roadmap (Gate 09 – Gate 12)

Follow the existing repository convention (`tests/gate-XX.sh` + `tests/regress.sh` + `docs/` logs):

### Phase 1 (`Gate 09`): Headless Wayland + Isolated `uinput` Driver
* **Deliverables:**
  * Headless compositor launcher integrated into `agentd/src/apps.rs` and `agentd/debian/agentd-apps@.service`.
  * Rust `evdev`/`uinput` module creating `EV_ABS` virtual pointer + virtual keyboard tagged with `phys="agentos-app-%i"` and bridged exclusively to the instance's headless compositor.
  * AT-SPI2 tree dumper + `grim` screenshot capture primitive exposed via internal IPC / MCP.
  * `tests/gate-09.sh`: Launch an unmodified GUI app headlessly, locate a button via AT-SPI2, click it via `uinput`, verify state change, and confirm zero input leakage to host `/dev/input`.

### Phase 2 (`Gate 10`): `route.rs` Fast/Slow Path & Broker/Txn Integration
* **Deliverables:**
  * Update `agentd/src/route.rs` to prefer `caps/*.json` semantic bridges and fall back to the headless `uinput` driver.
  * Wire `agentd-apps-approve@.socket` and `txn.rs` snapshots into GUI action commits.
  * Trajectory logger recording `(screenshot, atspi_json, action, outcome)` in structured JSONL format for Tier 0/1 fine-tuning.
  * `tests/gate-10.sh`: Verify fallback routing, approval blocking on guarded UI actions, and `txn.rs` rollback on simulated mid-workflow crash.

### Phase 3 (`Gate 11`): Synthetic Dataset Pipeline & Tier 0/1 Inference Adapter
* **Deliverables:**
  * Dataset generator script turning `agentd/caps/*.json`, `route.rs` schemas, and Gate 10 GUI trajectories into SFT training splits (including rejection/escalation samples).
  * Pluggable inference client in `agentd` supporting Tier 0 (router), Tier 1 (GUI grounder), and Tier 2 (planner escalation) behind a unified OpenAI/MCP tool-calling interface.
  * `tests/gate-11.sh`: Validate deterministic JSON schema adherence, latency budgets, and Tier 0 -> Tier 2 escalation fallback.

### Phase 4 (`Gate 12`): Multi-Node "Jarvis" Federation & Distributed `txn.rs`
* **Deliverables:**
  * `Agent Card` (`/.well-known/agent-card.json`) advertisement and peer discovery over mTLS/overlay transport.
  * Remote capability dispatch in `route.rs` with short-lived capability tokens verified by remote `agentd-broker`.
  * Cross-node saga compensation in `txn.rs` and ambient event-trigger daemon hooks.
  * `tests/gate-12.sh`: Two-VM/node integration test executing a split workflow across Peer A and Peer B with simulated Peer B failure and verified rollback on Peer A.

---

## 6. Instructions for Coding Agent (`claude` / `agy`)

1. **Inspect Before Editing:** Read `CLAUDE.md`, `PROJECT_STATE.md`, `agentd/src/main.rs`, `agentd/src/apps.rs`, `agentd/src/route.rs`, and `agentd/src/txn.rs` to match existing Rust error handling, systemd unit conventions, and IPC wire formats.
2. **Preserve Gate Discipline:** Every milestone must ship with a standalone `tests/gate-XX.sh` verification script and pass `tests/regress.sh` without breaking Gates 01–08.
3. **Start with Gate 09:** Propose the exact Rust module layout inside `agentd/src/` and systemd unit updates inside `agentd/debian/` for isolated headless `uinput` execution before writing implementation code.