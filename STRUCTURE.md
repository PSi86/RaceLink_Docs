# STRUCTURE — code ↔ doc contract

The single index that ties every documentation file to the code it
covers and vice versa. Curated by hand. **Update this file as part
of every PR that adds, moves, or significantly reshapes a doc or
introduces a new code area.**

> Three tables. Three lookups.
>
> 1. **Topic → Document** — *"where do I read about X?"*
> 2. **Code change → Doc to update** — *"I changed Y, what docs need
>    a touch?"*
> 3. **Document → Backing code** — *"this doc claims something —
>    where is the implementation?"*
>
> The tables are not exhaustive — they list the typical entry
> points. The long tail is found via search.

---

## Audience & visibility

Two visibility tiers exist in this repo:

* **`docs/`** — public. Built by MkDocs, served at docs.racelink.dev,
  and visible in the GitHub repository.
* **`_meta/` and `_private/`** — strictly local. Both are gitignored
  and never reach GitHub:
  * `_meta/` — repo-internal working material kept on the
    maintainer's machine: audit history (`_meta/audit/`), contributor
    workflow notes (`_meta/contributor/`), maintainer notes
    (`_meta/maintainer/`), and component-repo configuration
    templates (`_meta/templates/`). Some files contain
    workstation-absolute paths and must not be published.
  * `_private/` — ADR drafts (`_private/adr-drafts/`) and the local
    plan archive (`_private/plans/`).

One file inside `docs/` is **on disk but excluded from the built
site** via `exclude_docs:` in [`mkdocs.yml`](mkdocs.yml):

* `docs/sources.md` — provenance ledger. Tracks per-file origin
  during the consolidation. Useful for AI tooling and maintainers
  rebuilding context; not useful to end users. Lives at a stable
  path so it can be referenced from `CLAUDE.md` across sessions,
  but never appears at a public URL.

The three tables below cover the navigable public set plus the
excluded-but-on-disk provenance ledger (flagged where it appears).

---

## Table 1 — Topic → Document

For *"I want to read about X, where is it?"*. Primary doc in the
middle column; cross-references in the right column.

| Topic | Primary doc | See also |
|---|---|---|
| **System overview** (architecture diagram, components) | [`docs/index.md`](docs/index.md) | `RaceLink_Host/README.md`, `RaceLink_Gateway/README.md`, `RaceLink_WLED/README.md` |
| **Glossary** (Preset / Effect / Group / Capability / Master pill / etc.) | [`docs/glossary.md`](docs/glossary.md) | — |
| **Multi-Network operator workflow** (create network, bind wizard, RF migration, channel scan, setup-change assistant) | [`docs/RaceLink_Host/multi-network.md`](docs/RaceLink_Host/multi-network.md) | reference/channels.md, RaceLink_Host/architecture.md §"Multi-Transport runtime" |
| **Broadcast scope** (BroadcastTarget, threaded fan-out, scene-derived sync scope, operator-pinned `scene.network_scope` with Auto / Explicit modes) | [`docs/RaceLink_Host/architecture.md`](docs/RaceLink_Host/architecture.md) §"Cross-network fan-out (BroadcastTarget)" | RaceLink_Host/multi-network.md §"Scene broadcast scope"; RaceLink_Host/scene-authoring.md §"Scene scope on multi-network setups" |
| **Move groups between networks** (per-group migration, unified Manage-groups dialog, multi-group selection, offline-mode block/skip/force) | [`docs/RaceLink_Host/multi-network.md`](docs/RaceLink_Host/multi-network.md) §"Move groups between networks" | RaceLink_Host/architecture.md §"Per-group network migration"; RaceLink_Host/device-setup.md §"Manage groups" |
| **Supported hardware** (gateway + node boards, manufacturers, per-board pin maps and their function, radio defaults, buy-time constraints) | [`docs/reference/hardware.md`](docs/reference/hardware.md) | `flashing.md` (`<env>` → asset tables); `RaceLink_WLED/pin-config.md` (runtime pin overrides); `RaceLink_Gateway/README.md`, `RaceLink_WLED/README.md` (build side) |
| **Ethernet networks** (nodes on the LAN instead of radio) | [`docs/RaceLink_Host/ethernet-networks.md`](docs/RaceLink_Host/ethernet-networks.md) | `RaceLink_Host/multi-network.md`, `reference/hardware.md` |
| **What waits until a race is over** | [`docs/RaceLink_RH_Plugin/operator-setup.md`](docs/RaceLink_RH_Plugin/operator-setup.md) §"What waits until the race has been stopped" | `reference/web-api.md` §"Routes that wait for the end of a race"; `RaceLink_Host/architecture.md` §"A race comes first" |
| **Channel table** (per-region channel slots, compliance) | [`docs/reference/channels.md`](docs/reference/channels.md) | RaceLink_Host/multi-network.md, reference/wire-protocol.md §`P_RfConfig` |
| **`P_RfConfig` / `OPC_RF_CONFIG` / `EV_RF_CHANGED`** | [`docs/reference/wire-protocol.md`](docs/reference/wire-protocol.md) §`P_RfConfig`, §"USB-signal frames" | reference/channels.md, glossary §`P_RfConfig` |
| **Multi-Transport runtime / Bind-state machine / RF migration engine** | [`docs/RaceLink_Host/architecture.md`](docs/RaceLink_Host/architecture.md) §"Multi-Transport runtime" | RaceLink_Host/reply-matching.md, RaceLink_Host/multi-network.md |
| **Opcodes** — pragmatic OPC_CONTROL/OFFSET/SYNC explanation | [`docs/reference/opcodes.md`](docs/reference/opcodes.md) | reference/wire-protocol.md, RaceLink_Host/scene-authoring.md |
| **Host WebUI structure / lifecycle / orientation** | [`docs/RaceLink_Host/webui-overview.md`](docs/RaceLink_Host/webui-overview.md) | `RaceLink_Host/ui-conventions.md`; the task pages (device-setup, firmware-updates, rl-presets, scene-authoring) |
| **First-time operator workflow** | [`docs/RaceLink_Host/webui-overview.md`](docs/RaceLink_Host/webui-overview.md) §"A healthy-start workflow" | `RaceLink_Host/device-setup.md`, `RaceLink_Gateway/operator-setup.md`, `RaceLink_WLED/operator-setup.md` |
| **Device discovery / grouping / Specials** | [`docs/RaceLink_Host/device-setup.md`](docs/RaceLink_Host/device-setup.md) | `RaceLink_Host/multi-network.md` (move groups, channel scan); `glossary.md` §"Specials" |
| **RL Presets library** | [`docs/RaceLink_Host/rl-presets.md`](docs/RaceLink_Host/rl-presets.md) | `RaceLink_Host/scene-authoring.md`; `glossary.md` §"Preset" |
| **Standalone install (Win + Linux)** | [`docs/RaceLink_Host/standalone-install.md`](docs/RaceLink_Host/standalone-install.md) | `RaceLink_Host/README.md` |
| **Initial firmware flashing** (release `.bin` files, esptool, web flashers, download mode, full-flash vs app-only, Win + Linux) | [`docs/flashing.md`](docs/flashing.md) | `RaceLink_Gateway/README.md`, `RaceLink_WLED/README.md` (build from source); `RaceLink_Host/firmware-updates.md` (OTA once flashed); `reference/wled-ota-gates.md` (release-name gate) |
| **RotorHazard plugin install** | [`docs/RaceLink_RH_Plugin/README.md`](docs/RaceLink_RH_Plugin/README.md) | `RaceLink_RH_Plugin/operator-setup.md` |
| **Gateway operator setup** | [`docs/RaceLink_Gateway/operator-setup.md`](docs/RaceLink_Gateway/operator-setup.md) | `RaceLink_Host/device-setup.md` |
| **WLED node operator setup** | [`docs/RaceLink_WLED/operator-setup.md`](docs/RaceLink_WLED/operator-setup.md) | `RaceLink_WLED/README.md` |
| **Node physical button** (gesture table, click colour cycle, master-quiet gate, triple-tap AP recovery — and why WLED's stock long-press gestures do not fire) | [`docs/RaceLink_WLED/operator-setup.md`](docs/RaceLink_WLED/operator-setup.md) §"Physical button (boot/user button)" | `reference/hardware.md` (which GPIO per board); `RaceLink_WLED/headless-mode.md` (the 5-click) |
| **Headless Mode (operator)** | [`docs/RaceLink_WLED/headless-mode.md`](docs/RaceLink_WLED/headless-mode.md) | `glossary.md` §Headless Mode; `reference/wire-protocol.md` §`P_Headless` |
| **Indicators (operator + reference)** | [`docs/RaceLink_WLED/indicators.md`](docs/RaceLink_WLED/indicators.md) | `glossary.md` §Indicator; `reference/wire-protocol.md` §`P_Indicate` |
| **Track effects (start/finish gate in the seat's colour)** | [`docs/RaceLink_RH_Plugin/operator-setup.md`](docs/RaceLink_RH_Plugin/operator-setup.md) §"The `rl_track_effects` panel" | `RaceLink_Host/architecture.md` §"Track effects" (service, lap positions); `reference/wire-protocol.md` §`P_TrackFx`; `RaceLink_WLED/operator-setup.md` §"Track effects"; `glossary.md` §"Track effect" |
| **WLED node pin configuration** | [`docs/RaceLink_WLED/pin-config.md`](docs/RaceLink_WLED/pin-config.md) | `RaceLink_WLED/README.md` §"Build profile notes" |
| **WLED radio modules (developer)** | [`docs/RaceLink_WLED/radio-modules.md`](docs/RaceLink_WLED/radio-modules.md) | `RaceLink_WLED/operator-setup.md`, `RaceLink_WLED/README.md` |
| **RotorHazard plugin operator (panels, quickbuttons)** | [`docs/RaceLink_RH_Plugin/operator-setup.md`](docs/RaceLink_RH_Plugin/operator-setup.md) | `RaceLink_Host/architecture.md` §"UI Scope Matrix" |
| **Authoring scenes (operator)** | [`docs/RaceLink_Host/scene-authoring.md`](docs/RaceLink_Host/scene-authoring.md) | `reference/scene-format.md`; `RaceLink_Host/rl-presets.md`; `RaceLink_Host/device-setup.md` (the broader workflow) |
| **Offset Mode (operator perspective)** | [`docs/RaceLink_Host/scene-authoring.md`](docs/RaceLink_Host/scene-authoring.md) §"Working with offset mode" | `reference/wire-protocol.md` §"OPC_OFFSET"; `reference/opcodes.md` |
| **Which gateway a node listens to** (MAC filter, persistence, release) | [`docs/RaceLink_WLED/master-pairing.md`](docs/RaceLink_WLED/master-pairing.md) | `RaceLink_WLED/operator-setup.md` §"Pairing with a gateway" |
| **Target picker (Broadcast / Groups / Device)** | [`docs/RaceLink_Host/scene-authoring.md`](docs/RaceLink_Host/scene-authoring.md) §"The target picker" | `reference/broadcast-ruleset.md` |
| **Scene scope on multi-network (Auto / Explicit)** | [`docs/RaceLink_Host/scene-authoring.md`](docs/RaceLink_Host/scene-authoring.md) §"Scene scope on multi-network setups" | `RaceLink_Host/multi-network.md` §"Scene broadcast scope"; `RaceLink_Host/architecture.md` §"Cross-network fan-out" |
| **Cyclic-effect phase-lock pitfall** | [`docs/reference/opcodes.md`](docs/reference/opcodes.md) §"Cyclic-effect phase-lock" | `RaceLink_WLED/operator-setup.md`, `troubleshooting.md` |
| **OTA workflow + WLED presets (operator)** | [`docs/RaceLink_Host/firmware-updates.md`](docs/RaceLink_Host/firmware-updates.md) | `RaceLink_Host/developer-guide.md` §"WLED OTA gate matrix"; `reference/wled-ota-gates.md` |
| **OTA gate matrix (developer)** | [`docs/reference/wled-ota-gates.md`](docs/reference/wled-ota-gates.md) | `RaceLink_Host/firmware-updates.md`; `RaceLink_Host/developer-guide.md` §"WLED OTA gate matrix" pointer |
| **Gateway badges / master bar / gateway lifecycle** | [`docs/RaceLink_Host/webui-overview.md`](docs/RaceLink_Host/webui-overview.md) §"The master bar — gateway badges" | `RaceLink_Host/multi-network.md` §"Per-gateway pills"; `reference/wire-protocol.md` §"Gateway state machine" |
| **Wire protocol (full reference)** | [`docs/reference/wire-protocol.md`](docs/reference/wire-protocol.md) | `RaceLink_Host/architecture.md` §"Transport Interface" |
| **Opcodes** | [`docs/reference/wire-protocol.md`](docs/reference/wire-protocol.md) §"Opcodes" | `glossary.md` §"Opcode" |
| **Which opcodes the gateway passes on** | [`docs/RaceLink_Gateway/opcode-forwarding.md`](docs/RaceLink_Gateway/opcode-forwarding.md) | `reference/wire-protocol.md` |
| **Body layouts (P_Preset, OPC_CONTROL, OPC_OFFSET, P_Sync, P_Config)** | [`docs/reference/wire-protocol.md`](docs/reference/wire-protocol.md) §"Body layouts" | `reference/scene-format.md` |
| **Flags byte** | [`docs/reference/wire-protocol.md`](docs/reference/wire-protocol.md) §"Flags byte" | `glossary.md` §"Flags byte" |
| **`OPC_OFFSET` strict acceptance gate** | [`docs/reference/wire-protocol.md`](docs/reference/wire-protocol.md) §"Acceptance gate" | `RaceLink_Host/scene-authoring.md` §"Working with offset mode" |
| **`OPC_SYNC` 4 vs 5-byte forms** | [`docs/reference/wire-protocol.md`](docs/reference/wire-protocol.md) §"OPC_SYNC variants" | — |
| **USB framing + signal frames** | [`docs/reference/wire-protocol.md`](docs/reference/wire-protocol.md) §"USB framing" / §"USB-signal frames" | `RaceLink_Gateway/README.md` §"Communication overview" |
| **`EV_TX_REJECTED` reason codes** | [`docs/reference/wire-protocol.md`](docs/reference/wire-protocol.md) §"EV_TX_REJECTED reason codes" | `RaceLink_Host/architecture.md` §"Transport Interface" |
| **Gateway state machine** | [`docs/reference/wire-protocol.md`](docs/reference/wire-protocol.md) §"Gateway state machine" | `RaceLink_Host/webui-overview.md` §"The master bar — gateway badges" |
| **Broadcast ruleset (two-stage filter)** | [`docs/reference/broadcast-ruleset.md`](docs/reference/broadcast-ruleset.md) | `reference/opcodes.md`, `reference/scene-format.md` |
| **Per-packet wire timing** | [`docs/reference/wire-timing.md`](docs/reference/wire-timing.md) | `reference/wire-protocol.md` |
| **Threading model + locks** | [`docs/RaceLink_Host/architecture.md`](docs/RaceLink_Host/architecture.md) §"Threading Model" | `contributing.md` |
| **Locking rule (never hold across RF I/O)** | [`docs/RaceLink_Host/architecture.md`](docs/RaceLink_Host/architecture.md) §"Locking Rule" | `contributing.md` |
| **Service layer table** | [`docs/RaceLink_Host/architecture.md`](docs/RaceLink_Host/architecture.md) §"Service Layer" | `RaceLink_Host/developer-guide.md` §"Adding a new service" |
| **Reply matching (PendingMatcher)** | [`docs/RaceLink_Host/reply-matching.md`](docs/RaceLink_Host/reply-matching.md) | `RaceLink_Host/architecture.md` §"Transport Interface" |
| **State-scope tokens (FULL/DEVICES/GROUPS/RL_PRESETS/WLED_PRESETS/...)** | [`docs/RaceLink_Host/architecture.md`](docs/RaceLink_Host/architecture.md) §"UI Scope Matrix" | `reference/sse-channels.md` |
| **UI Scope Matrix (RH adapter elements)** | [`docs/RaceLink_Host/architecture.md`](docs/RaceLink_Host/architecture.md) §"UI Scope Matrix" | `RaceLink_RH_Plugin/operator-setup.md` |
| **Adding a new scene-action kind** | [`docs/RaceLink_Host/developer-guide.md`](docs/RaceLink_Host/developer-guide.md) §"Adding a new scene-action kind" | `reference/scene-format.md` |
| **Adding a new wire opcode** | [`docs/RaceLink_Host/developer-guide.md`](docs/RaceLink_Host/developer-guide.md) §"Adding a new wire opcode" | `reference/wire-protocol.md` |
| **Which repository owns a shared header** | [`docs/RaceLink_Host/developer-guide.md`](docs/RaceLink_Host/developer-guide.md) §"Shared headers" | `versioning.md` |
| **Adding a new service** | [`docs/RaceLink_Host/developer-guide.md`](docs/RaceLink_Host/developer-guide.md) §"Adding a new service" | `RaceLink_Host/architecture.md` |
| **Adding a task-manager workflow** | [`docs/RaceLink_Host/developer-guide.md`](docs/RaceLink_Host/developer-guide.md) §"Adding a new task-manager-driven workflow" | `reference/sse-channels.md` |
| **WLED metadata regeneration** | [`docs/RaceLink_Host/developer-guide.md`](docs/RaceLink_Host/developer-guide.md) §"Regenerating WLED metadata" | `reference/deterministic-effects.md` |
| **Updating deterministic-effects list** | [`docs/RaceLink_Host/developer-guide.md`](docs/RaceLink_Host/developer-guide.md) §"Updating the WLED-deterministic effects list" | `reference/deterministic-effects.md` |
| **WebUI button vocabulary, toast/confirm conventions** | [`docs/RaceLink_Host/ui-conventions.md`](docs/RaceLink_Host/ui-conventions.md) | — |
| **Gateway hardware target / build flags** | [`docs/RaceLink_Gateway/README.md`](docs/RaceLink_Gateway/README.md) | — |
| **WLED build profiles** | [`docs/RaceLink_WLED/README.md`](docs/RaceLink_WLED/README.md) §"Supported hardware profiles" | — |
| **Deterministic effects audit (which effects sync)** | [`docs/reference/deterministic-effects.md`](docs/reference/deterministic-effects.md) | `RaceLink_Host/scene-authoring.md` §"Working with offset mode" |
| **Scene file format** (`rl_scenes.json`) | [`docs/reference/scene-format.md`](docs/reference/scene-format.md) | `RaceLink_Host/scene-authoring.md` |
| **Web API endpoints** | [`docs/reference/web-api.md`](docs/reference/web-api.md) | `RaceLink_Host/architecture.md` §"Service Layer" |
| **SSE channels & state scopes** | [`docs/reference/sse-channels.md`](docs/reference/sse-channels.md) | `RaceLink_Host/architecture.md` §"UI Scope Matrix" |
| **Versioning policy across components** | [`docs/versioning.md`](docs/versioning.md) | `RaceLink_Host/README.md` §"Release artifacts" |
| **Contributing rules (PR, smoke tests, conventions)** | [`docs/contributing.md`](docs/contributing.md) | `RaceLink_Host/developer-guide.md` |
| **Troubleshooting index (operator)** | [`docs/troubleshooting.md`](docs/troubleshooting.md) | `RaceLink_Host/webui-overview.md` |
| **Per-component licences** | [`docs/licenses.md`](docs/licenses.md) | — |
| **Changelog** | [`docs/changelog.md`](docs/changelog.md) | — |
| **Roadmap (forward-looking commitments)** | [`docs/roadmap.md`](docs/roadmap.md) | — |
| **RH plugin manifest dependency format (decision)** | [`docs/RaceLink_RH_Plugin/adr-0001-manifest-dependency.md`](docs/RaceLink_RH_Plugin/adr-0001-manifest-dependency.md) | `RaceLink_RH_Plugin/manifest-dependency-format.md` |
| **RH plugin release flow** | [`docs/RaceLink_RH_Plugin/release-playbook.md`](docs/RaceLink_RH_Plugin/release-playbook.md) | `versioning.md` |
| **Development workflow (this repo)** | The contract is encoded directly in this `STRUCTURE.md` (the three tables below); maintainer-side workflow notes live under `_meta/contributor/` (local only, gitignored) | — |
| **Audit history (what was consolidated, what was harvested)** | [`docs/sources.md`](docs/sources.md) — provenance ledger, **excluded from the built site** (on-disk only, for AI/maintainer context); full audit + harvest notes live under `_meta/maintainer/` (local only, gitignored) | — |

---

## Table 2 — Code change → Doc to update

For *"I just changed code in X, what docs need updating?"*. Code
paths are inside the matching component repository (e.g.
`RaceLink_Host/racelink/...`).

| If you change … | Update … |
|---|---|
| `racelink_proto.h` (owned by RaceLink_Host, copies in Gateway + WLED) | `docs/reference/wire-protocol.md` opcode table + body layout tables; `docs/glossary.md` if a new opcode/flag is named; `docs/RaceLink_Host/developer-guide.md` §"Adding a new wire opcode" if the *process* changed |
| `racelink_headless.h` (Headless-Mode scene catalog; owned by RaceLink_WLED, copy in the Gateway, not in the Host) | `docs/RaceLink_WLED/headless-mode.md` → Scenes table; `docs/RaceLink_Host/developer-guide.md` §"Adding a new Headless scene to the catalog"; `docs/glossary.md` §"Headless Mode" if semantics change |
| `racelink_indicators.h` (Indicator catalog; owned by RaceLink_WLED, copies in the Gateway and in the Host, whose `racelink/domain/indicators.py` mirrors the ids) | `docs/RaceLink_WLED/indicators.md` → Catalog table; `docs/RaceLink_Host/developer-guide.md` §"Adding a new Indicator to the catalog"; `docs/glossary.md` §"Indicator" if semantics change; `docs/reference/wire-protocol.md` §`P_Indicate` if the cancel-via-`durationSec=0` contract changes |
| `racelink_transport_core.h` / `racelink_transport_common.h` (TX pipeline / LBT / CAD, stream reassembly; owned by RaceLink_WLED, copies in the Gateway, not in the Host) | `docs/reference/wire-protocol.md` §"Host ↔ Gateway flow control" if the LBT / `scheduleSend(jitterMaxMs=0)` contract changes; `docs/RaceLink_Host/developer-guide.md` §"Time-critical TX" if the unified-bypass contract changes |
| `RaceLink_Host/racelink/protocol/{packets,codec,rules,addressing}.py` | `docs/reference/wire-protocol.md` (the rules table mirrors `rules.RULES`); cross-check that the body-builder doc matches `packets.build_*` |
| `RaceLink_Host/racelink/transport/{gateway_serial,framing}.py` | `docs/RaceLink_Host/architecture.md` §"Transport Interface" + §"Threading Model" if locks/condition variables change; `docs/reference/wire-protocol.md` §"USB framing" / §"Host ↔ Gateway flow control" |
| `RaceLink_Host/racelink/transport/gateway_events.py` | `docs/reference/wire-protocol.md` §"USB-signal frames" + the reason codes of `EV_RF_CHANGED` / `EV_TX_REJECTED` |
| `RaceLink_Host/racelink/transport/send_retry.py` | `docs/reference/wire-protocol.md` §"Host ↔ Gateway flow control" |
| `RaceLink_Host/racelink/transport/port_usage.py` | `docs/RaceLink_Host/architecture.md` §"enumerate_all boot path"; `docs/troubleshooting.md` §"A RotorHazard receiver and a gateway on the same computer" |
| `RaceLink_Host/racelink/transport/off_channel.py` | `docs/RaceLink_Host/architecture.md` §"A gateway away from its network"; `docs/RaceLink_Host/multi-network.md` §"Channel Scan" |
| `RaceLink_Host/racelink/transport/ethernet_transport.py`, `racelink/services/eth_autosync_service.py`, `RaceLink_WLED/racelink_transport_eth.h` / `racelink_w5500_udp.h` | `docs/RaceLink_Host/ethernet-networks.md` |
| `RaceLink_Host/racelink/domain/race.py`, `racelink/web/race_rules.py` (what is refused while a race runs) | `docs/RaceLink_RH_Plugin/operator-setup.md` §"What waits until the race has been stopped"; `docs/reference/web-api.md` §"Routes that wait for the end of a race"; `docs/RaceLink_Host/architecture.md` §"A race comes first" |
| `RaceLink_Host/racelink/transport/broadcast_target.py` (BroadcastTarget class — scope object for multi-network broadcasts) | `docs/RaceLink_Host/architecture.md` §"Cross-network fan-out" if factory semantics change; `docs/RaceLink_Host/multi-network.md` §"Scene broadcast scope" if operator-visible behaviour changes |
| `RaceLink_Host/racelink/transport/broadcast_fanout.py` (threaded fan-out helper + `resolve_broadcast_transports`) | `docs/RaceLink_Host/architecture.md` §"Cross-network fan-out" + §"Threading Model" if locking discipline / thread model changes |
| `RaceLink_Host/racelink/services/scene_network_scope.py` (computes scene's network set from action targets, honours explicit override) | `docs/RaceLink_Host/architecture.md` §"Cross-network fan-out" (the resolution rules table); `docs/RaceLink_Host/multi-network.md` §"Scene broadcast scope" if target-kind handling changes; `docs/RaceLink_Host/scene-authoring.md` §"Scene scope on multi-network setups" if the operator-visible scope rules change |
| `RaceLink_Host/racelink/services/scenes_service.py` `_canonical_network_scope` (structural validator) | `docs/RaceLink_Host/architecture.md` §"Cross-network fan-out" if the persisted shape or validation rules change; `docs/RaceLink_Host/multi-network.md` §"Scene broadcast scope" wire-shape table |
| `RaceLink_Host/racelink/domain/network_boundary.py` `validate_scene_scope_consistency` + `SceneScopeViolation` (repository-coupled cross-validator at the API layer) | `docs/RaceLink_Host/architecture.md` §"Cross-network fan-out" violation table; `docs/RaceLink_Host/scene-authoring.md` §"Scene scope on multi-network setups" if the rejection messages change |
| `RaceLink_Host/frontend/src/components/scenes/SceneNetworkScopeWidget.vue` (scope picker chip + dialog) | `docs/RaceLink_Host/scene-authoring.md` §"Scene scope on multi-network setups" "Scope chip" subsection; `docs/RaceLink_Host/multi-network.md` §"Scene broadcast scope" UI parts |
| `RaceLink_Host/frontend/src/components/scenes/SceneTargetPicker.vue` / `MultiGroupPickerDialog.vue` (cascading scope filter for per-action target dropdowns) | `docs/RaceLink_Host/scene-authoring.md` §"Scene scope on multi-network setups" cascading-filter subsection; `docs/RaceLink_Host/architecture.md` §"Cross-network fan-out" cascade rule |
| `RaceLink_Host/racelink/services/scenes_service.py` | `docs/reference/scene-format.md` (KIND_* enum, validator invariants); `docs/RaceLink_Host/developer-guide.md` §"Adding a new scene-action kind" if the checklist changes |
| `RaceLink_Host/racelink/services/scene_runner_service.py` | `docs/RaceLink_Host/developer-guide.md` §"Adding a new scene-action kind" (dispatch contract); if behaviour changes that an operator notices, `docs/RaceLink_Host/scene-authoring.md` §"Run a scene" / §"Working with offset mode"; `docs/RaceLink_Host/architecture.md` §"Cross-network fan-out" if scene-derived sync scope changes |
| `RaceLink_Host/racelink/services/scene_cost_estimator.py` | `docs/reference/scene-format.md` (cost contract); `docs/RaceLink_Host/scene-authoring.md` §"Measured run-time alongside estimates" |
| `RaceLink_Host/racelink/services/dispatch_planner.py` (single source of truth for "what packets does this action emit" — consumed by both runner and estimator) | `docs/reference/scene-format.md` (cost contract row); `docs/RaceLink_Host/developer-guide.md` §"Adding a new scene-action kind" if the planner contract changes |
| `RaceLink_Host/racelink/services/sync_service.py` | `docs/reference/wire-protocol.md` §"OPC_SYNC variants"; `docs/RaceLink_Host/architecture.md` §"Service Layer" |
| `RaceLink_Host/racelink/services/fade_service.py` / `dimming_watch.py`, `racelink/domain/fade.py`, `RaceLink_WLED/racelink_fade.h` (Global Fade) | `docs/reference/wire-protocol.md` §`OPC_FADE`; `docs/RaceLink_Host/scene-authoring.md` (Global Fade); `docs/reference/scene-format.md` (`fade`) |
| `RaceLink_Host/racelink/services/offset_dispatch_optimizer.py` | `docs/reference/wire-protocol.md` §"OPC_OFFSET" if wire strategy changes; `docs/RaceLink_Host/scene-authoring.md` §"Working with offset mode" if user-visible |
| `RaceLink_Host/racelink/domain/offset_formula.py` | `docs/reference/wire-protocol.md` §"OPC_OFFSET"; `docs/reference/scene-format.md` if a mode is added |
| `RaceLink_Host/racelink/services/control_service.py` | `docs/RaceLink_Host/architecture.md` §"Service Layer" row; `docs/contributing.md` §"Boolean send contract" if the contract is touched |
| `RaceLink_Host/racelink/services/track_effects_service.py` / `racelink/domain/track.py` | `docs/RaceLink_Host/architecture.md` §"Track effects" + §"Service Layer"; `docs/reference/web-api.md` `POST /api/groups/lap-positions` if the meaning of the positions changes |
| `RaceLink_Host/racelink/services/gateway_service.py` | `docs/RaceLink_Host/architecture.md` §"Service Layer" + §"Threading Model" (auto-restore executor, reconnect, pending-request registry) |
| `RaceLink_Host/racelink/services/gateway_bind_service.py` | `docs/RaceLink_Host/architecture.md` §"Multi-Transport runtime" → "Bind-state machine"; `docs/RaceLink_Host/multi-network.md` §"Conflict resolution" |
| `RaceLink_Host/racelink/services/missing_transport_tracker.py` | `docs/RaceLink_Host/multi-network.md` §"Per-network reconnect banner"; `docs/reference/sse-channels.md` (`gateway_missing`) |
| `RaceLink_Host/racelink/services/onboarding_service.py` | `docs/RaceLink_Host/multi-network.md` §"Setup-Change Assistant"; `docs/reference/web-api.md` `POST /api/onboarding/repair` |
| `RaceLink_Host/racelink/services/rf_migration_service.py` | `docs/RaceLink_Host/architecture.md` §"Multi-Transport runtime" → "RF migration engine" + §"Per-group network migration"; `docs/RaceLink_Host/multi-network.md` §"RF migration" + §"Move groups between networks" |
| `RaceLink_Host/frontend/src/components/modals/ManageGroupsDialog.vue` + `DevicesSidebar.vue` (single entry point: per-group network migration with multi-select + drag-reorder in one dialog) | `docs/RaceLink_Host/device-setup.md` §"Manage groups"; `docs/RaceLink_Host/multi-network.md` §"Move groups between networks" |
| `RaceLink_Host/racelink/services/channel_scan_service.py` | `docs/RaceLink_Host/architecture.md` §"Multi-Transport runtime" → "Channel-Scan service"; `docs/RaceLink_Host/multi-network.md` §"Channel Scan" |
| `RaceLink_Host/racelink/domain/rf_channels.py` / `rf_policy.py` | `docs/reference/channels.md`; `docs/reference/wire-protocol.md` §`P_RfConfig` if the wire fields change |
| `rf_channels.json` in `RaceLink_WLED/data/`, `RaceLink_Gateway/data/` and `RaceLink_Webflasher/data/` (copies of the host's table), `RaceLink_WLED/racelink_channel_label.h` | `docs/reference/channels.md`; `docs/flashing.md` §"The web flasher" if the choice in the flasher changes |
| `RaceLink_Host/racelink/domain/network_boundary.py` | `docs/RaceLink_Host/architecture.md` §"Network-boundary enforcement"; `docs/RaceLink_Host/multi-network.md` §"Boundary enforcement" |
| `RaceLink_Host/racelink/services/ota_service.py` / `ota_workflow_service.py` | `docs/RaceLink_Host/firmware-updates.md` §"Firmware Update (OTA)"; `docs/reference/wled-ota-gates.md` if the four-gate semantics or the host-side auto-unlock contract changes; the module-docstring on `ota_workflow_service.py` carries the per-device cleanup contract (AP-Enable retry shape, conditional AP-Close, two-track error surface) |
| `RaceLink_Host/racelink/services/host_wifi_service.py` | `docs/RaceLink_Host/standalone-install.md` §"Linux first-time setup" |
| `RaceLink_Host/racelink/services/netsh_wifi_service.py` (the same for Windows) | `docs/RaceLink_Host/standalone-install.md` §"Windows firmware updates (WLED OTA)" |
| `RaceLink_Host/racelink/services/host_settings_service.py` | `docs/RaceLink_Host/webui-overview.md` §"Host Settings"; `docs/reference/web-api.md` §"Host settings" |
| `RaceLink_Host/racelink/services/config_backup_service.py` | `docs/reference/web-api.md` `GET /api/state/backups`; `docs/RaceLink_Host/standalone-install.md` §"File locations" |
| `RaceLink_Host/racelink/services/wait_report.py` | `docs/reference/web-api.md` §"Task snapshot"; `docs/RaceLink_Host/webui-overview.md` §"What the host is doing — the progress display" |
| `RaceLink_Host/racelink/services/rl_presets_service.py` / `presets_service.py` | `docs/glossary.md` (Preset entry); `docs/RaceLink_Host/rl-presets.md` (RL Presets library); `docs/RaceLink_Host/firmware-updates.md` §"WLED Presets" |
| `RaceLink_Host/racelink/services/specials_service.py` | `docs/RaceLink_Host/device-setup.md` §"Configure devices (Specials)" |
| `RaceLink_Host/racelink/services/config_service.py`, `racelink/domain/node_config.py` | `docs/RaceLink_Host/device-setup.md` §"Node config — single-shot commands"; `docs/reference/web-api.md` `POST /api/config` + `GET /api/node-config/schema`; `docs/RaceLink_WLED/master-pairing.md` for the MAC filter options |
| `RaceLink_Host/racelink/domain/node_cfg_file.py` | `docs/RaceLink_Host/firmware-updates.md` §"A `cfg.json` only for the same type of board" |
| `RaceLink_Host/racelink/domain/device_types.py` | `docs/reference/hardware.md` (`DEV_TYPE`); `docs/glossary.md` §"Capability" |
| `RaceLink_Host/racelink/domain/group_numbers.py`, `racelink/services/group_change_gate.py` / `group_restore_service.py`, `RaceLink_RH_Plugin/custom_plugins/racelink_rh_plugin/plugin/group_numbers.py` | `docs/RaceLink_Host/device-setup.md` §"Manage groups" + §"Devices that have not confirmed their group"; `docs/reference/web-api.md` §"Groups"; `docs/RaceLink_RH_Plugin/operator-setup.md` §"When groups get other numbers" |
| `RaceLink_Host/racelink/services/discovery_service.py` / `status_service.py` / `search_result.py` | `docs/RaceLink_Host/device-setup.md` §"Discover devices"; `docs/reference/web-api.md` |
| `RaceLink_Host/racelink/services/startblock_service.py` / `stream_service.py` | `docs/reference/wire-protocol.md` §"Opcodes (M2N + replies)" if format changes; `docs/RaceLink_Host/scene-authoring.md` §"Action kinds" (Startblock Control) if operator UI changes |
| `RaceLink_Host/racelink/state/repository.py` | `docs/RaceLink_Host/architecture.md` §"Threading Model" (the lock); `docs/contributing.md` §"Locking rule" |
| `RaceLink_Host/racelink/web/api.py` | `docs/reference/web-api.md` (route list, request/response shapes); `docs/RaceLink_Host/developer-guide.md` §"Adding a new service" route conventions |
| `RaceLink_Host/racelink/web/sse.py` / `racelink/domain/state_scope.py` | `docs/reference/sse-channels.md` (token map); `docs/RaceLink_Host/architecture.md` §"UI Scope Matrix" |
| `RaceLink_Host/racelink/web/tasks.py` / `request_helpers.py` | `docs/RaceLink_Host/developer-guide.md` §"Adding a new task-manager-driven workflow" |
| `RaceLink_Host/racelink/web/blueprint.py` (Flask blueprint registration; the integration edge for outer adapters via `racelink.web.register_racelink_web`) | `docs/RaceLink_Host/README.md` §"Hosting modes"; `docs/RaceLink_Host/architecture.md` §"Service Layer" |
| `RaceLink_Host/racelink/state/{persistence,migrations,defaults}.py` (v1→v2 multi-network migration lives here) | `docs/RaceLink_Host/multi-network.md` if the migration shape changes; `docs/RaceLink_Host/architecture.md` §"Threading Model" if the lock semantics change |
| `RaceLink_Host/racelink/domain/flags.py` | `docs/reference/wire-protocol.md` §"Flags byte"; `docs/glossary.md` |
| `RaceLink_Host/racelink/domain/wled_effects.py` / `wled_palettes.py` / `wled_palette_color_rules.py` | `docs/RaceLink_Host/developer-guide.md` §"Regenerating WLED metadata" — **these files are auto-generated; do not hand-edit, regenerate** |
| `RaceLink_Host/racelink/domain/wled_deterministic.py` | `docs/reference/deterministic-effects.md`; `docs/RaceLink_Host/developer-guide.md` §"Updating the WLED-deterministic effects list" |
| `RaceLink_Host/racelink/domain/state_scope.py` | `docs/reference/sse-channels.md`; `docs/RaceLink_Host/architecture.md` §"UI Scope Matrix" |
| `RaceLink_Host/racelink/domain/indicators.py` (Python mirror of the indicator catalog) | `docs/RaceLink_WLED/indicators.md`; `docs/glossary.md` §"Indicator" if semantics change |
| `RaceLink_Host/racelink/domain/capabilities.py` (caps filter for scene targets) | `docs/glossary.md` §"Capability"; `docs/RaceLink_Host/scene-authoring.md` if the cap-filter UX changes |
| `RaceLink_Host/racelink/domain/specials.py` / `models.py` | `docs/reference/wire-protocol.md` body layouts if wire-relevant |
| `RaceLink_Host/frontend/src/components/scenes/`, `stores/scenes.ts` | `docs/RaceLink_Host/scene-authoring.md`; `docs/reference/scene-format.md`; `docs/RaceLink_Host/developer-guide.md` §"Adding a new scene-action kind" |
| `RaceLink_Host/frontend/src/components/`, `pages/` (header, device table, dialogs) | `docs/RaceLink_Host/webui-overview.md`; `docs/RaceLink_Host/device-setup.md`; `docs/RaceLink_Host/multi-network.md` for the network and gateway dialogs; the screenshots, see `scripts/README.md` |
| `RaceLink_Host/frontend/src/composables/` (`useConfirm`, `useToast`, `useRaceLinkEvents`, `useTaskProgress` …) | `docs/RaceLink_Host/ui-conventions.md`; `docs/reference/sse-channels.md` if the page uses another event |
| `RaceLink_Host/frontend/src/styles/` | usually no doc impact unless visual conventions change → `docs/RaceLink_Host/ui-conventions.md` |
| `RaceLink_Host/racelink/integrations/standalone/**` | `docs/RaceLink_Host/standalone-install.md`; `docs/RaceLink_Host/README.md` §"Hosting modes" |
| `RaceLink_Host/racelink/_user_paths.py` | `docs/RaceLink_Host/standalone-install.md` §"File locations" |
| `RaceLink_Host/controller.py` | `docs/RaceLink_Host/architecture.md` §"Service Layer" if methods move; `docs/RaceLink_Host/developer-guide.md` if the wiring pattern changes |
| `RaceLink_Host/racelink/_version.py` / wheel filename pattern | `docs/RaceLink_Host/README.md` §"Release artifacts"; `docs/versioning.md`; `docs/changelog.md` |
| `RaceLink_Host/.github/workflows/release.yml` | `docs/RaceLink_Host/README.md` §"Release artifacts"; `docs/versioning.md` |
| `RaceLink_Host/scripts/setup_nmcli_polkit.sh` (or the console-script form) | `docs/RaceLink_Host/standalone-install.md` §"Linux first-time setup" |
| `RaceLink_Gateway/src/main.cpp` (state machine, USB framing, autosync) | `docs/reference/wire-protocol.md` §"Gateway state machine" / §"Host ↔ Gateway flow control"; `docs/RaceLink_Gateway/README.md` |
| `RaceLink_Gateway/src/racelink_transport_core.h` | `docs/reference/wire-protocol.md`; `docs/RaceLink_Gateway/README.md` |
| `RaceLink_Gateway/src/main.cpp` (which opcodes are passed on) | `docs/RaceLink_Gateway/opcode-forwarding.md` |
| `RaceLink_Gateway/src/rf_config_nvs.h`, `RaceLink_WLED/rf_config_nvs.h` (stored radio settings, limits) | `docs/reference/wire-protocol.md` §`P_RfConfig` |
| `RaceLink_Gateway/src/heltec_v4_fem.h` (amplifier of the Heltec V4) | `docs/reference/hardware.md` §"Radio defaults" |
| `RaceLink_Gateway/platformio.ini` (board, pin map, radio defaults) | `docs/reference/hardware.md` §"Gateways" board table + §"Gateway pin map" + §"Radio defaults"; `docs/RaceLink_Gateway/README.md` §"Hardware and build target"; `docs/RaceLink_Gateway/operator-setup.md` §"Radio defaults"; `docs/flashing.md` §"Gateway" asset table if an `[env:…]` is added/renamed or the partition layout changes |
| `RaceLink_Gateway/src/main.cpp` `BUTTON_PIN` (the one gateway pin defined in source rather than in `platformio.ini`) | `docs/reference/hardware.md` §"Gateway pin map" |
| `RaceLink_Gateway/.github/workflows/release.yml` (`RELEASE_ENVS`, artifact naming, which files are published) | `docs/flashing.md` §"The release artifacts" — the asset-name pattern and the app-image-only caveat are pinned there; `docs/versioning.md` |
| `RaceLink_WLED/scripts/release_profiles.py` (`SHIPPING_PROFILE_FILENAMES`) / `stage_wled_profile.py` (`stage_release_assets` naming) | `docs/flashing.md` §"WLED nodes" asset table (`<env>` list, `DEV_TYPE`, `WLED_RELEASE_NAME`, filename pattern); `docs/RaceLink_WLED/README.md` §"Supported hardware profiles" |
| `RaceLink_WLED/racelink_wled.{h,cpp}` (usermod source at repo root) | `docs/RaceLink_WLED/operator-setup.md`; `docs/reference/deterministic-effects.md` if effect determinism changes |
| `RaceLink_WLED/racelink_wled.cpp` `handleButton` / `pollPhysicalButton` / `handleRaceLinkButton` (the button override + gesture state machine) | `docs/RaceLink_WLED/operator-setup.md` §"Physical button (boot/user button)" gesture table; `docs/reference/hardware.md` §"LED, button and battery pins" if the suppression contract changes — **the override is why WLED's `WLED_LONG_AP` / `WLED_LONG_FACTORY_RESET` build flags are inert; do not document them as active behaviour** |
| `RaceLink_WLED/racelink_headless.h` (Headless scene catalog) | `docs/RaceLink_WLED/headless-mode.md`; `docs/RaceLink_Host/developer-guide.md` §"Where the headless state lives"; `docs/glossary.md` if semantics change |
| `RaceLink_WLED/racelink_track_fx.h` (track effects: colour table, group range, fades) | `docs/reference/wire-protocol.md` §`P_TrackFx`; `docs/RaceLink_WLED/operator-setup.md` §"Track effects"; `docs/RaceLink_RH_Plugin/operator-setup.md` §"The `rl_track_effects` panel" if an operator sees the difference |
| `RaceLink_WLED/racelink_indicators.h` (Indicator catalog) | `docs/RaceLink_WLED/indicators.md`; `docs/glossary.md` if semantics change |
| `RaceLink_WLED/build_profiles/*.platformio_override.ini` (new or changed) | `docs/reference/hardware.md` §"Nodes" board table + the radio / LED-button-battery / e-paper / Ethernet pin tables — **any** `-D RACELINK_PIN_*`, `-D RACELINK_EPAPER_*`, `-D RACELINK_ETH_*`, `DATA_PINS`, `BTNPIN` or battery-pin change lands here; `docs/RaceLink_WLED/README.md` §"Supported hardware profiles"; `docs/RaceLink_WLED/operator-setup.md` §"Default factory state" if defaults changed; `docs/RaceLink_WLED/pin-config.md` if a profile's `-D RACELINK_PIN_*` / `-D RACELINK_EPAPER_*` defaults change; `docs/flashing.md` §"WLED nodes" if `DEV_TYPE` / `WLED_RELEASE_NAME` / SoC / `board_build.partitions` change |
| `RaceLink_WLED/racelink_epaper.{h,cpp}` (e-paper async worker; only built when `-D RACELINK_EPAPER` is set) | `docs/RaceLink_WLED/pin-config.md` if the `epaper_pins` block changes |
| `RaceLink_WLED/.github/workflows/release.yml` | `docs/RaceLink_WLED/README.md` §"GitHub release workflow"; `docs/versioning.md` |
| `RaceLink_WLED/wled_source.json` (WLED release and patches) | `docs/RaceLink_WLED/README.md` §"GitHub release workflow"; `docs/versioning.md`; `docs/RaceLink_Host/developer-guide.md` §"Regenerating WLED metadata after a firmware bump" |
| `RaceLink_WLED/led_config_nvs.h`, `RaceLink_Webflasher/src/nvs.ts` / `led.ts` / `rf.ts` (settings the web flasher writes and the node reads) | `docs/flashing.md` §"The web flasher (fw.racelink.dev)" |
| `RaceLink_Webflasher/data/devices.json`, `src/` | `docs/flashing.md` §"The web flasher (fw.racelink.dev)"; its `README.md` |
| `RaceLink_Website/src/` | no page here; check that `docs/index.md` and the website still say the same about the components |
| `RaceLink_RH_Plugin/custom_plugins/racelink_rh_plugin/manifest.json` | `docs/RaceLink_RH_Plugin/adr-0001-manifest-dependency.md`; `docs/RaceLink_RH_Plugin/manifest-dependency-format.md` |
| `RaceLink_RH_Plugin/custom_plugins/racelink_rh_plugin/plugin/ui.py` | `docs/RaceLink_Host/architecture.md` §"UI Scope Matrix"; `docs/RaceLink_RH_Plugin/operator-setup.md` |
| `RaceLink_RH_Plugin/custom_plugins/racelink_rh_plugin/plugin/track_effects.py` | `docs/RaceLink_RH_Plugin/operator-setup.md` §"The `rl_track_effects` panel" |
| `RaceLink_RH_Plugin/custom_plugins/racelink_rh_plugin/plugin/actions.py` | `docs/RaceLink_RH_Plugin/operator-setup.md` (race-event integration) |
| `RaceLink_RH_Plugin/custom_plugins/racelink_rh_plugin/plugin/{source,dataio}.py` (race state and heats, import and export) | `docs/RaceLink_RH_Plugin/operator-setup.md` §"What waits until the race has been stopped" + §"State refresh" |
| `RaceLink_RH_Plugin/custom_plugins/racelink_rh_plugin/plugin/bootstrap.py` | `docs/RaceLink_RH_Plugin/README.md` §"Architecture" |
| `RaceLink_RH_Plugin/.github/workflows/offline-release.yaml` | `docs/RaceLink_RH_Plugin/release-playbook.md`; `docs/RaceLink_RH_Plugin/README.md` §"Release Process" |
| `RaceLink_RH_Plugin/build/deps.json` | `docs/RaceLink_RH_Plugin/README.md` §"Version Mapping" |
| **The wire format itself** (any opcode/flag/struct change) | `racelink_proto.h` with the same content in all three repositories, `docs/reference/wire-protocol.md`, `docs/RaceLink_Host/developer-guide.md` §"Adding a new wire opcode" if process; `docs/versioning.md` §"When to bump what" for the next version |

---

## Table 3 — Document → Backing code

For *"this doc claims something — where is the implementation?"*.
Code paths use the source-repo path. Multiple entries indicate the
authoritative file followed by supporting code.

| Document | Backing code (canonical paths in source repos) |
|---|---|
| `docs/index.md` | (overview only — no specific backing code) |
| `docs/glossary.md` | `RaceLink_Host/racelink_proto.h` (wire terms); `RaceLink_Host/racelink/services/*.py` (host-runtime terms); `RaceLink_WLED/build_profiles/` (build-profile terms) |
| `docs/contributing.md` | `RaceLink_Host/tests/test_*.py` (smoke-test gates); `RaceLink_Host/racelink/domain/flags.py` (flags-byte builder); `RaceLink_Host/racelink/services/control_service.py` (boolean send contract) |
| `docs/versioning.md` | `RaceLink_Host/racelink/_version.py`; `RaceLink_Host/racelink/domain/release.py`; `racelink_version.h` of the gateway and of RaceLink_WLED; `RaceLink_RH_Plugin/build/deps.json`; each repo's `.github/workflows/release.yml` |
| `docs/changelog.md` | each repo's GitHub releases page (manually curated mirror) |
| `docs/troubleshooting.md` | (aggregator — no single backing file) |
| `docs/licenses.md` | each repo's `LICENSE` file |
| `docs/sources.md` | (provenance ledger — no backing code; **excluded from the built site** via `exclude_docs:` in `mkdocs.yml`) |
| `docs/RaceLink_Host/README.md` | `RaceLink_Host/racelink/__init__.py` (`__version__`); `RaceLink_Host/racelink/app.py`; `RaceLink_Host/racelink/web/__init__.py` |
| `docs/RaceLink_Host/architecture.md` | `RaceLink_Host/racelink/app.py`, `controller.py`, `racelink/services/*.py`, `racelink/state/repository.py`, `racelink/web/sse.py`, `racelink/transport/gateway_serial.py` |
| `docs/RaceLink_Host/multi-network.md` | `racelink/services/{gateway_bind_service,rf_migration_service,channel_scan_service}.py`; `racelink/domain/{network_boundary,rf_channels,rf_policy}.py`; `racelink/controller.py` (transport_for_network / transport_for_device / transport_for_group); `racelink/web/api.py` `/api/networks*` + `/api/gateways*` routes; `racelink/services/scene_network_scope.py` + `racelink/transport/{broadcast_target,broadcast_fanout}.py` (scene-driven broadcast scope) |
| `docs/RaceLink_Host/ethernet-networks.md` | `racelink/transport/ethernet_transport.py`; `racelink/services/eth_autosync_service.py`; `racelink/web/api.py` `POST /api/networks`; firmware `RaceLink_WLED/racelink_transport_eth.h`, `racelink_w5500_udp.h` |
| `docs/reference/hardware.md` | `RaceLink_Gateway/platformio.ini` (`[common] build_flags` — radio / OLED / Vext pins, `DEV_TYPE`, both `[env:…]` OLED geometries) + `RaceLink_Gateway/src/main.cpp` (`BUTTON_PIN`); `RaceLink_WLED/build_profiles/*.platformio_override.ini` (per-profile `RACELINK_PIN_*`, `RACELINK_EPAPER_*`, `RACELINK_ETH_*`, `DATA_PINS`, `BTNPIN`, battery pin, `DEV_TYPE`); `RaceLink_WLED/racelink_wled.h` (the `#ifndef` fallback pin defaults + the `DEV_TYPE 50/51 → RACELINK_STARTBLOCK` gate); `RaceLink_WLED/racelink_epaper.cpp` (`RACELINK_EPAPER_BASE_PANEL` panel-class selection); `RaceLink_WLED/racelink_wled.cpp` (`handleButton` — why the compiled-in WLED long-press flags are inert); `RaceLink_Host/racelink_proto.h` (`RL_Dev_Type` enum) |
| `docs/reference/channels.md` | `racelink/domain/rf_channels.py` (the shipped table); `racelink/domain/rf_policy.py` (validator); `tests/test_rf_channels.py` + `tests/test_rf_policy_separation.py` pin the invariants |
| `docs/RaceLink_Host/webui-overview.md` | `RaceLink_Host/frontend/src/` (`components/AppHeader.vue`, `MasterBar.vue`, `DeviceTable.vue`, `DevicesSidebar.vue`, `TaskProgress.vue`); `racelink/web/{sse,tasks,api}.py` |
| `docs/RaceLink_Host/device-setup.md` | `racelink/services/{discovery_service,status_service,specials_service}.py`; `racelink/services/group*`/repository for grouping; `racelink/domain/{capabilities,network_boundary}.py`; frontend `ManageGroupsDialog.vue` / `DevicesSidebar.vue` |
| `docs/RaceLink_Host/firmware-updates.md` | `racelink/services/{ota_service,ota_workflow_service,presets_service}.py`; `racelink/services/host_wifi_service.py`; `reference/wled-ota-gates.md` for the gate matrix |
| `docs/RaceLink_Host/rl-presets.md` | `racelink/services/rl_presets_service.py`; the `OPC_CONTROL` mapping in `reference/opcodes.md` |
| `docs/RaceLink_Host/scene-authoring.md` | `racelink/services/scenes_service.py`, `scene_runner_service.py`, `scene_cost_estimator.py`, `scene_network_scope.py`, `dispatch_planner.py`, `offset_dispatch_optimizer.py`; firmware `racelink_wled.cpp` (offset-mode strict gate, deferred-apply); the cost-badge contract lives in `reference/scene-format.md` |
| `docs/RaceLink_Host/developer-guide.md` | `RaceLink_Host/racelink/services/scenes_service.py`, `racelink/services/scene_runner_service.py`, `racelink/services/scene_cost_estimator.py`; `RaceLink_Host/racelink_proto.h`; `RaceLink_Host/gen_wled_metadata.py` and `racelink/domain/wled_*.py`; `RaceLink_Host/racelink/services/ota_service.py` |
| `docs/reference/wire-protocol.md` | **canonical: `RaceLink_Host/racelink_proto.h`** (mirrored in Gateway + WLED). Helpers: `racelink/protocol/{packets,codec,rules}.py`, `racelink/transport/framing.py`, `racelink/racelink_proto_auto.py`, `gen_racelink_proto_py.py`, `tests/test_proto_header_drift.py` |
| `docs/reference/web-api.md` | `racelink/web/{api,tasks,dto,request_helpers,race_rules}.py` |
| `docs/reference/sse-channels.md` | `racelink/web/sse.py`, `racelink/domain/state_scope.py`; `racelink/services/{gateway_bind_service,missing_transport_tracker}.py` (the gateway events); `frontend/src/composables/useRaceLinkEvents.ts` |
| `docs/reference/scene-format.md` | `racelink/services/scenes_service.py` (validator), `racelink/services/scene_cost_estimator.py` |
| `docs/reference/index.md` | (overview of the reference pages) |
| `docs/reference/opcodes.md` | `racelink/services/control_service.py`, `scene_runner_service.py`, `offset_dispatch_optimizer.py`, `sync_service.py`; firmware `racelink_wled.cpp` (`handleControl`, `handleSync`, `serviceDeferredApply`, `applyPhaseOffsetToTimebase`); `racelink_proto.h` for the wire spec |
| `docs/RaceLink_Host/ui-conventions.md` | `RaceLink_Host/frontend/src/composables/useConfirm.ts`, `useToast.ts`, `useLocate.ts`, `useTaskNavigationGuard.ts`; `components/ui/`; `components/ConfirmHost.vue` |
| `docs/RaceLink_Host/standalone-install.md` | `RaceLink_Host/racelink/integrations/standalone/`; `RaceLink_Host/scripts/setup_nmcli_polkit.sh`; the `racelink-standalone` and `racelink-setup-nmcli` console-script entry points in `pyproject.toml` |
| `docs/flashing.md` | **Artifact names / contents:** `RaceLink_Gateway/.github/workflows/release.yml` (stages `.pio/build/<env>/firmware.bin` — hence *application image only*), `RaceLink_WLED/.github/workflows/release.yml` + `RaceLink_WLED/scripts/{release_profiles,stage_wled_profile}.py` (`SHIPPING_PROFILE_FILENAMES`, `stage_release_assets`), upstream WLED `pio-scripts/output_bins.py` (`build_output/release/WLED_<ver>_<RELEASE_NAME>.bin` is a copy of `firmware.bin`). **Flash offsets:** `RaceLink_Gateway/platformio.ini` (`board = esp32-s3-devkitc-1`, Arduino 8 MB default table) and `RaceLink_WLED/build_profiles/*.ini` (`board_build.partitions = ${esp32.default_partitions}` → upstream `tools/WLED_ESP32_4MB_1MB_FS.csv`; `app0` at `0x10000` in both). **Release-name OTA gate:** upstream WLED `wled00/{ota_update,wled_metadata}.cpp` + `wled00/data/update.htm` ("Ignore firmware validation" ⇒ `skipValidation=1`) |
| `docs/RaceLink_Gateway/README.md` | `RaceLink_Gateway/src/main.cpp`, `racelink_transport_core.h`, `platformio.ini` |
| `docs/RaceLink_Gateway/operator-setup.md` | (operator aggregator; OLED behaviour from `RaceLink_Gateway/src/main.cpp`) |
| `docs/RaceLink_Gateway/opcode-forwarding.md` | `RaceLink_Gateway/src/main.cpp` (the switch over the opcodes) |
| `docs/RaceLink_WLED/README.md` | `RaceLink_WLED/build_profiles/*.platformio_override.ini`; `RaceLink_WLED/.github/workflows/release.yml`; `RaceLink_WLED/version.json` |
| `docs/RaceLink_WLED/operator-setup.md` | `RaceLink_WLED/racelink_wled.{h,cpp}` (factory state, pairing, `applyRaceLinkDefaults()`) |
| `docs/RaceLink_WLED/headless-mode.md` | `RaceLink_WLED/racelink_wled.{h,cpp}` (Headless Master state machine); `RaceLink_WLED/racelink_headless.h` (scene catalog + state structs) |
| `docs/RaceLink_WLED/master-pairing.md` | `RaceLink_WLED/racelink_wled.cpp` (`senderAllowed`, `learnMasterFromSender`, `masterContactedRecently`); `RaceLink_Host/racelink/domain/node_config.py` |
| `docs/RaceLink_WLED/indicators.md` | `RaceLink_WLED/racelink_wled.{h,cpp}` (`handleOverlayDraw()`); `RaceLink_WLED/racelink_indicators.h` (catalog); Host mirror `RaceLink_Host/racelink/domain/indicators.py` |
| `docs/reference/deterministic-effects.md` | upstream WLED `wled00/FX.cpp` per-effect; `RaceLink_Host/racelink/domain/wled_deterministic.py` (the host-side audited set) |
| `docs/RaceLink_RH_Plugin/README.md` | `RaceLink_RH_Plugin/custom_plugins/racelink_rh_plugin/manifest.json`; `pyproject.toml` |
| `docs/RaceLink_RH_Plugin/operator-setup.md` | `RaceLink_RH_Plugin/custom_plugins/racelink_rh_plugin/plugin/ui.py`; `actions.py`; `track_effects.py`; `bootstrap.py` |
| `docs/RaceLink_RH_Plugin/manifest-dependency-format.md` | `RaceLink_RH_Plugin/custom_plugins/racelink_rh_plugin/manifest.json`; `RaceLink_RH_Plugin/scripts/verify_manifest_dependency_formats.py`; the `rhfest-action` it validates against |
| `docs/RaceLink_RH_Plugin/release-playbook.md` | `RaceLink_RH_Plugin/.github/workflows/offline-release.yaml`; `RaceLink_RH_Plugin/scripts/{build_offline_release,bump_manifest_version,resolve_racelink_host_release,sync_racelink_host_dependency}.py`; `RaceLink_RH_Plugin/build/deps.json` |
| `docs/RaceLink_RH_Plugin/adr-0001-manifest-dependency.md` | `RaceLink_RH_Plugin/custom_plugins/racelink_rh_plugin/manifest.json`; the `rhfest-action` it validates against |
| `docs/RaceLink_Host/reply-matching.md` | `RaceLink_Host/racelink/services/pending_requests.py`; `RaceLink_Host/racelink/services/gateway_service.py` `send_and_match` / `send_and_wait_with_retries` |
| `docs/RaceLink_WLED/pin-config.md` | `RaceLink_WLED/racelink_wled.{h,cpp}` (the runtime-configurable `pins` / `epaper_pins` `cfg.json` blocks); `RaceLink_WLED/build_profiles/*.platformio_override.ini` (per-target `-D RACELINK_PIN_*` defaults) |
| `docs/RaceLink_WLED/radio-modules.md` | `RaceLink_WLED/racelink_wled.cpp` (`radioInit()`); the RadioLib SX126x / SX127x class hierarchy (`-D RACELINK_SX1262` vs `-D RACELINK_LLCC68`) |
| `docs/reference/broadcast-ruleset.md` | `RaceLink_Host/racelink_proto.h` (`RULES[]`); `RaceLink_Host/racelink/protocol/rules.py`; firmware `racelink_wled.cpp` (`handlePacket` / per-opcode handlers) |
| `docs/reference/wire-timing.md` | `RaceLink_Host/racelink/transport/framing.py`; `RaceLink_Host/racelink/services/rf_timing.py`; firmware `racelink_transport_core.h` (`scheduleSend` LBT/CAD path) |
| `docs/reference/wled-ota-gates.md` | upstream WLED `wled00/wled_server.cpp` (Gates 1–3), `wled00/ota_update.cpp` + `wled_metadata.cpp` (Gate 4); `RaceLink_Host/racelink/services/ota_service.py` (`_wled_attempt_unlock`); `RaceLink_WLED/racelink_wled.cpp` (`otaSameSubnet = false` usermod override) |
| `docs/roadmap.md` | (forward-looking commitments — no backing code yet) |
