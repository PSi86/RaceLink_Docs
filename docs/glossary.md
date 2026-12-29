# RaceLink Glossary

Single canonical reference for every RaceLink term that an operator,
contributor, firmware developer or plugin maintainer might encounter.
Where a term has both an operator-friendly meaning and a wire-level
definition, both are given; cross-link to the deeper reference at the
end of each entry.

## Operator-facing concepts

### Device

One piece of RaceLink hardware (a WLED node, a starting block, …).
Identified by its 12-character MAC address; the host shows the last
six in the device table for brevity. Has a *type* that determines its
*capability*.

### Group

A named bucket of devices. Operators usually group by physical
location ("Pit Wall", "Start Line", "Tower 3"). The group is what most
scene actions target — sending a packet to a group broadcasts to every
device whose `groupId` matches. A group holds devices from **one
[network](#network-rl_network) only**; an empty group is
network-agnostic (no badge) and adopts the network — and
[kind](#network-kind) — of the first device that joins it.

Group ids are `1..254`. A group keeps its id until you give it another
one: when a group is deleted its id stays free, and the others do not move
up. See [Manage groups](RaceLink_Host/device-setup.md#manage-groups).
Inside the host every group also has a `uid`, which stays with it when its
number or name changes. It never goes out on the radio.
Group `0` is the synthetic "Unconfigured"
group every newly-discovered device starts in. Group `255` is the
broadcast id (sent to every device). The full per-opcode rules
for who-acts-on-what are in the
[Broadcast Ruleset](reference/broadcast-ruleset.md).

### Group 0 / "Unconfigured"

The synthetic group that newly-discovered devices land in. It also lists
devices that [report a group that does not exist here](RaceLink_Host/device-setup.md#devices-that-report-a-group-that-does-not-exist). A scene step
can target it, and then reaches every device that has no group at that
moment. The step of a deleted group is something else: it
[sends nothing](reference/scene-format.md#target-discriminator).

### All Devices (Broadcast)

The user-facing label for the wire broadcast option in every
scene-editor target picker and every RH-plugin group dropdown. On
the wire it maps to `recv3 = FFFFFF` plus `groupId = 255` — every
device parses the packet and (for the workhorse opcodes
`OPC_PRESET` / `OPC_CONTROL` / `OPC_OFFSET`) accepts it. Selecting
every currently-known group manually canonically *is* a broadcast:
the host's save-time canonicaliser rewrites the persisted scene to
`{"kind": "broadcast"}` so the runtime and the cost estimator agree
on the wire path. Full per-opcode rules live in the
[Broadcast Ruleset](reference/broadcast-ruleset.md). The internal
JSON discriminator was previously called `scope` (offset_group
children only) — that name now refers exclusively to SSE channel
scopes; persisted `"scope"` shapes are migrated to `"broadcast"`
on read.

### Capability

What a device can do, derived from its type. Today: `WLED` (LED
control) and `STARTBLOCK` (race-start hardware). A starting block is
also `WLED`-capable; a plain WLED node is not `STARTBLOCK`-capable.
The scene editor filters target dropdowns by capability so a
non-capable target cannot be selected by accident.

### Preset

The word "preset" refers to **two distinct things** in RaceLink — a
historical artefact that the codebase was cleaned up to
disambiguate (the 2026-04-25 protocol-naming cleanup):

* **WLED preset** — a numeric slot (0–255) on a WLED node's own
  preset list, configured via WLED's web UI. Applied by the
  `Apply WLED Preset` scene action, which sends an `OPC_PRESET`
  packet carrying just the slot number. Wire form: 4-byte
  `P_Preset` body.
* **RL preset** — a RaceLink-native named snapshot of effect
  parameters (mode, speed, intensity, colours, etc.) stored on the
  host. Applied by `Apply RL Preset`; the host materialises the
  parameters and sends an `OPC_CONTROL` packet (variable-length, up
  to 21 B body).

### Effect

The word "effect" has been disambiguated from "preset". An **effect**
is the set of WLED parameters that drive a segment's appearance:
`mode` (the effect-mode index, e.g. *Breathe* or *Rainbow Cycle*),
`speed`, `intensity`, custom sliders, palette, colours. Sent live via
`OPC_CONTROL` (the `Apply RL Effect` scene action).

The device table's **Effect** column shows the device's currently
active effect mode (decoded from the `effectId` byte in
`STATUS_REPLY` to the WLED effect name, e.g. `Breathe`). This is
the *live state on the device* — distinct from the host-tracked
"last preset I asked the device to apply", which is what the
Device Options dialog's RL-preset dropdown pre-selects from
`dev.presetId`.

A historical maintenance plan (the "effect vs. preset" cleanup) renamed
several misleading symbols in the source code so that "effect" now
means strictly "WLED segment effect parameters" and never "WLED preset
list". A few internal symbols still use the legacy term where renaming
is a public-API change; flag B1/B2 in the cleanup plan if you intend
to refactor further.

### Boot effect

The visual the WLED node shows immediately after power-up when WLED's
*Apply preset at boot* setting is `0`: the `racelink_wled` usermod
paints a **persisted Solid colour** on the main segment so an operator
can see the node is alive and can visually identify a specific device
across power cycles. The colour is rolled once on the very first boot
(`esp_random() % 3` → red, green or blue), written to `cfg.json`, and
reused on every subsequent boot. The operator can change it by walking
the physical-button click cycle (R → G → B → random RGB); 10 s after
the last click the currently-displayed colour is written back as the
new boot colour. Random RGB picks are stored verbatim as a 3-byte
triple and re-applied exactly at the next boot. The boot pick also
seeds the physical-button click ring so the next two clicks cover the
remaining two primaries before the cycle switches to random colours.
When *Apply preset at boot* is non-zero, WLED's standard preset path
runs untouched and the boot effect does not fire (the persisted colour
is still kept in `cfg.json` and continues to drive
`SCENE_RESTORE_BOOT_COLOR` over the wire). See
[`RaceLink_WLED/operator-setup.md`](RaceLink_WLED/operator-setup.md)
§"Boot effect", §"Persistent boot colour" and §"Click colour cycle".

### Pairing visual feedback

The `IND_PAIR_CONFIRMED` indicator (bright-teal STROBE, ~5 s) the WLED
node renders after accepting `OPC_SET_GROUP` from a gateway. Replaces
the prior preset-based feedback (legacy preset slot 11) so the
operator can freely use all 250 WLED preset slots, and replaces the
prior persistent-white-breath feedback so the node returns to its
pre-pair visual after the indicator expires (the gateway is expected
to push a scene/preset right after; if it doesn't, the device looks
the same as any unpaired idle node). See
[`RaceLink_WLED/operator-setup.md`](RaceLink_WLED/operator-setup.md)
§"Pairing visual feedback" and §"Indicators".

### Indicator

A short-lived, animated visual overlay on the WLED node's main
segment that signals a status event (pair confirmation, probe
rejection, headless enter/exit, operator-initiated locate). Lives
in a wire-stable catalog in `racelink_indicators.h`. Triggered
either locally (e.g. `OPC_SET_GROUP` arrives → `IND_PAIR_CONFIRMED`
for 5 s) or remotely via the `OPC_INDICATE` wire packet; a
`durationSec == 0` payload cancels an active indicator. The full
catalog, rendering model, and preemption rules live in
[`RaceLink_WLED/indicators.md`](RaceLink_WLED/indicators.md); the
wire format is in
[`reference/wire-protocol.md` §`P_Indicate`](reference/wire-protocol.md#p_indicate-status-indicator-overlay-opc_indicate-2-b-fixed).

### Track effect

A soft overlay in a seat's colour on one or more gates while a race is
running. The colour is mixed into the running effect, fades in and out and
ends by itself. The host decides where, how strongly and for how long; the
nodes only know the seats' colours, which they get when a race is staged.
Not an [indicator](#indicator), which is a strobe and signals a status.
The RotorHazard plugin uses a track effect for the start/finish gate, see
[`RaceLink_RH_Plugin/operator-setup.md`](RaceLink_RH_Plugin/operator-setup.md#the-rl_track_effects-panel).

### Lap position

Where a [group](#group) stands on the lap, in percent; 0 is start/finish.
Stored with the group (`lap_pct`) and used for
[track effects](#track-effect) on a part of the lap. Set through the
[Web API](reference/web-api.md#post-apigroupslap-positions). Without any
positions, all groups with devices count as evenly spaced in the order of
their ids.

### Headless Mode

An operating mode in which a single WLED node temporarily acts as the
master for the rest of the fleet — assigning groups, broadcasting
scenes and brightness — so a session can run without a Gateway+Host
pair. Activated by a five-click on the node's boot button after a
1.5-second `IDENTIFY_REPLY` probe verifies no real master is on the
channel. The master self-assigns **Group 1** (slaves get Group 2..254;
Group 0 = unconfigured pool, 255 = broadcast pseudo-group). A real
Gateway **always wins** — any M2N traffic from a non-self sender
causes immediate step-down. The full operator workflow (activation,
pairing, scene catalog, persistence, proactive re-bind) lives in
[`RaceLink_WLED/headless-mode.md`](RaceLink_WLED/headless-mode.md).

### Scene

A saved playlist of *actions* that runs in order. Persisted on the
host, runnable via the **Run** button on the Scenes page. See
[`reference/scene-format.md`](reference/scene-format.md) for the
on-disk format.

### Action

One step in a scene. Action kinds:

* `wled_preset` — `Apply WLED Preset` — load a numeric WLED preset
  on the target.
* `rl_preset` — `Apply RL Preset` — apply an RL preset (effect
  parameters) on the target.
* `rl_effect` — `Apply RL Effect` — direct effect parameters
  in-line, no separate preset record.
* `startblock` — `Startblock Control` — send a starting-block
  program.
* `sync` — fire all devices waiting on arm-on-sync.
* `delay` — host-side wait between actions.
* `offset_group` — container action that runs its children with
  per-group time offsets (e.g. a chase / wave effect).

Each action carries an optional `flags_override` block that overrides
parts of the canonical flags byte; see *Flags* below.

### Offset Group

The container action that lets the same effect fire on N groups with
each group offset by a few ms — producing a wave or cascade effect
instead of a simultaneous fire. Configured via *Mode* (the formula
that turns each device's `groupId` into a per-device delay) plus
*Participants* and *Children*. See
[`RaceLink_Host/scene-authoring.md`](RaceLink_Host/scene-authoring.md)
§"Working with offset mode" for the full operator workflow.

### Specials

Per-device-type configuration knobs (e.g. starting-block display
brightness, WLED-specific options). Edited via the device's
**Device Options** dialog (formerly the *Specials* dialog). Each
capability tab carries two kinds of entries: **Properties** (rows
with input + Save) and **Methods** (action buttons). See *Property
(OPC_CONFIG)* and *Method (OPC_CONFIG)* under "Wire-protocol terms"
below for the conceptual split.

### Device Options dialog

The per-device modal that opens from the device-table's *Type*
link. Renders one tab per declared capability (WLED, STARTBLOCK,
…). On open, the host reads each property from the device via
`OPC_GET_CONFIG` and shows a divergence badge if the device's live
value disagrees with the host's stored intent. See
[`RaceLink_Host/device-setup.md`](RaceLink_Host/device-setup.md)
§"Configure devices (Specials)" for the operator workflow and
[`reference/opcodes.md`](reference/opcodes.md#live-read-and-divergence-resolution)
for the wire-level details.

### Master pill

The coloured badge in the page header showing the current gateway
state (`IDLE` / `TX` / `RX-WIN` / `RX` / `ERROR` / `UNKNOWN`). The
host receives the state byte directly from the gateway via
`EV_STATE_CHANGED` events — it never infers state from outcome
events. Hover for the full explanation; click ↻ to refresh.

### Gateway

The USB dongle that bridges the host to the LoRa fleet. The host
opens it with `exclusive=True` so only one process can hold the
port at a time.

### Master-quiet gate

A 60-second post-RX timeout used by the WLED node's physical-button
state machine: the colour-change and brightness-fade gestures only
fire when no packet from the paired master MAC has been received for
at least the timeout window. Prevents the button from interfering
with a live race and re-arms automatically once the gateway falls
silent. The triple-press hotspot gesture deliberately ignores the
gate so operators always have a recovery path. See
[`RaceLink_WLED/operator-setup.md`](RaceLink_WLED/operator-setup.md)
§"Physical button".

### Network (`RL_Network`)

The operator-visible bundle of a name, a `gateway_mac` binding,
and an `rf_config`. A device belongs to exactly one network at a
time; a [group](#group) inherits its network from its members (an
empty group is network-agnostic). The boundary is enforced
server-side at every bulk regroup. A single-gateway deployment runs on the "Default"
network created by the v1→v2 persistence migration; multi-gateway
setups can have several networks at once with the
[separation rule](reference/channels.md#separation-rule) keeping
their radios out of each other's way. Every network also carries a
[**kind**](#network-kind). See
[`RaceLink_Host/multi-network.md`](RaceLink_Host/multi-network.md).

### Network kind

The transport *type* of a network: `rf` (a LoRa channel bound to a USB
gateway) or `ethernet` (UDP over the host's own NIC). The two are
parallel transport options — neither replaces the other. Persisted on
`RL_Network.kind` (networks persisted before the kind field default to
`rf`). RF networks bind a `gateway_mac` and carry an
`rf_config`; Ethernet networks carry neither and use UDP-port / bind
settings instead. Groups, isolation, and scene targeting are
kind-agnostic — they key off `network_id`. Migrating across kinds is
refused (`network_kind_mismatch`).

### Ethernet network

A network of [kind](#network-kind) `ethernet`: an IP/LAN network where
the host's own network interface is the transport (no separate gateway),
reaching devices over UDP instead of LoRa. Devices speak the **full**
RaceLink opcode set framed in UDP datagrams (not just discovery /
status / preset). The device firmware (`RaceLink_Ethernet`, an Ethernet
build of the RaceLink_WLED usermod for an ESP32-S3 + W5500) is
implemented and its core flows are verified on a real W5500 node, with
broader on-device validation ongoing — still a **draft proof-of-concept**.
See [`RaceLink_Host/ethernet-networks.md`](RaceLink_Host/ethernet-networks.md).

### Channel

A named slot in the host's region table (max five per region —
see [`reference/channels.md`](reference/channels.md)). Picking a
channel for a network resolves to the seven wire-format
`P_RfConfig` fields. The Network Manager dialog binds to channels;
the Advanced (raw `rf_config`) flow bypasses the table. The fields
decide where a network runs; the channel number is a label for them.

### Bind state

Per-`ident_mac` classification of an attached gateway. One of
`pending` (just attached), `bound` (NVS RF matches network),
`conflict` (bound but RF disagrees), `unbound` (no network
carries this `ident_mac`). The `GatewayBindWizard` auto-opens
for any non-`bound` state. See
[`RaceLink_Host/architecture.md`](RaceLink_Host/architecture.md)
§"Bind-state machine".

### `gateway_mac`

`RL_Network.gateway_mac` is the hardware identity that ties a
network to a physical gateway. The host's `transport_for_network`
helpers look up the attached transport by its `ident_mac` against
this field. A gateway replacement is therefore an
"`gateway_mac` rewrite" via the bind wizard's **rebind** action,
not a re-create of the network.

### `last_known_rf_config`

Per-device snapshot of the RF settings the node was on the last
time the host heard from it. Surfaced in the DeviceTable badge's
tooltip and consumed by the migration engine's pre-check
(devices already on the target config are skipped). Refreshed
on every successful Channel Scan + at the end of a migration's
Phase 3 verification.

### RF migration

The four-phase "Devices ZUERST, Gateway DANACH" pipeline driven by
`rf_migration_service`: pre-check → device push via
`OPC_RF_CONFIG` → gateway switch via
`GW_CMD_SET_RF_CONFIG(persist=true)` → verification via
discovery. See
[`RaceLink_Host/multi-network.md#rf-migration`](RaceLink_Host/multi-network.md#rf-migration).

### Channel Scan

Operator-driven sweep of a region's channel table on one gateway,
including the
[frequencies that are no longer offered](reference/channels.md#frequencies-that-are-no-longer-offered).
Volatile-switches the gateway through each channel, dwells for
IDENTIFY_REPLY frames, restores the original config on exit. The
recovery tool for **stranded** devices — see
[`RaceLink_Host/multi-network.md#channel-scan-stranded-device-recovery`](RaceLink_Host/multi-network.md#channel-scan-stranded-device-recovery).

### Stranded device

A device that didn't come back online after an RF migration. Its
`last_known_rf_config` still points at the old channel; the
operator's recovery is to run a Channel Scan that finds it on
its actual channel and updates the host's view.

## Wire-protocol terms

### Header7

Every LoRa-bearing packet's 7-byte prefix: `sender3 (3) | receiver3
(3) | type_full (1)`. `sender3` and `receiver3` are the last 3 bytes
of the MAC address; `type_full` combines the direction bit and the
7-bit opcode.

### Direction byte

`DIR_M2N = 0x00` (Master → Node, host outgoing) and `DIR_N2M = 0x80`
(Node → Master, node reply). The high bit of `type_full` selects
direction; the receiver checks direction first and silently drops
wrong-direction frames.

### Opcode (`OPC_*`)

7-bit identifier of the packet type. Defined in `racelink_proto.h`.
The current set includes:
`OPC_DEVICES`, `OPC_SET_GROUP`, `OPC_STATUS`, `OPC_PRESET`,
`OPC_CONFIG`, `OPC_SYNC`, `OPC_STREAM`, `OPC_CONTROL`, `OPC_OFFSET`,
`OPC_GET_CONFIG`, `OPC_HEADLESS` (Headless-Mode catalog trigger),
`OPC_INDICATE` (status-indicator overlay),
`OPC_SEAT_COLORS` / `OPC_TRACK_FX` (track effects),
`OPC_FADE` ([global fade](#global-fade)),
`OPC_RF_CONFIG` / `OPC_GET_RF_CONFIG` (per-node RF reconfiguration),
plus `OPC_ACK` used as a reply only. See
[`reference/wire-protocol.md`](reference/wire-protocol.md) §Opcodes for the full
table.

### `OPC_RF_CONFIG` / `OPC_GET_RF_CONFIG`

LoRa opcodes (`0x0D` / `0x0E`, M2N) that push a new
`P_RfConfig` to a node or read its current settings back. Used
by the Stage-3 RF migration engine. Broadcast-forbidden (would
brick every reachable node); unicast-only. Receiver validates,
persists to NVS, ACKs, then reboots onto the new settings once
the ACK is sent. See
[`reference/wire-protocol.md`](reference/wire-protocol.md) §`P_RfConfig`.

### `P_RfConfig`

12-byte wire body carrying the seven LoRa modem fields:
`freq_hz`, `bw_khz_x10`, `sf`, `cr_den`, `sync_word`,
`tx_power_dbm` (signed int8), `preamble`. The single source of
truth for "what's the radio doing" between host, gateway, and
nodes. See
[`reference/wire-protocol.md`](reference/wire-protocol.md) §`P_RfConfig`.

### `EV_RF_CHANGED`

USB-signal frame (`0xF6`) emitted by the gateway in reply to
`GW_CMD_SET_RF_CONFIG` / `GW_CMD_GET_RF_CONFIG`. Body =
`[reason_byte, P_RfConfig (12)]`. On a persist-mode `SET` the
gateway emits the event ~100 ms BEFORE rebooting so the host
still catches it. See
[`reference/wire-protocol.md`](reference/wire-protocol.md) §"USB-signal frames".

### `OPC_HEADLESS`

Wire opcode (`0x0B`, M2N broadcast) that triggers a row from the
shared Headless-Mode catalog (`racelink_headless.h`). Body is
`P_Headless { sceneId: u8, brightness: u8 }`. Receivers expand the
`sceneId` locally — including any per-group phase offset for
SCENE_FLAG_USE_OFFSET rows — so the wire stays at a single packet
per Headless trigger. Emitted by a device running in Headless Master
mode or by external Gateway-side software that includes the shared
catalog. Renamed from `OPC_SCENE` on 2026-05-17 to keep the
"`OPC_SCENE`" name reserved for a future host-level RaceLink-Scene
opcode (today's RaceLink Scenes travel as `OPC_CONTROL`); the wire
byte value `0x0B` is unchanged. See
[`reference/wire-protocol.md` §`P_Headless`](reference/wire-protocol.md#p_headless-headless-mode-catalog-trigger-opc_headless-2-b-fixed).

### `OPC_INDICATE`

Wire opcode (`0x0C`, M2N broadcast or unicast) that triggers a
short-lived indicator overlay from the shared catalog
(`racelink_indicators.h`). Body is `P_Indicate { type: u8,
durationSec: u8 }`. `durationSec == 0` is a cancel signal (clears
any active indicator without showing a new one). See
[`reference/wire-protocol.md` §`P_Indicate`](reference/wire-protocol.md#p_indicate-status-indicator-overlay-opc_indicate-2-b-fixed).

### `OPC_SEAT_COLORS` / `OPC_TRACK_FX`

Wire opcodes (`0x0F` / `0x10`, M2N broadcast, no reply) behind the
[track effects](#track-effect). `OPC_SEAT_COLORS` carries the pilots'
colours before a race. `OPC_TRACK_FX` starts one tint on a range of group
ids, with seat, strength and duration. See
[`reference/wire-protocol.md` §`P_TrackFx`](reference/wire-protocol.md#p_trackfx-soft-overlay-in-a-seats-colour-opc_track_fx-7-b-fixed).

### Global fade { #global-fade }

A scene step that dims whole groups to a share of their own brightness and
back: all groups, only some, or all except some. The next colour of a
device ends it, unless that step has *Keep dimming* ticked. On the wire it
is `OPC_FADE` (`0x11`). See
[Scene authoring §Global Fade](RaceLink_Host/scene-authoring.md#global-fade).

### Property (`OPC_CONFIG`)

A persistent value stored on the device that can be read back via
`OPC_GET_CONFIG`. Examples: WLED FPS (`0x05`), ABL max mA (`0x08`),
segment geometry (`0x06`/`0x07`), `briS` (`0x09`), transition
duration (`0x0A`), STARTBLOCK number-of-slots (`0x8C`) and first
slot (`0x8D`). The Device Options dialog renders properties as
input rows with Save buttons and a divergence badge that compares
the host-stored intent against the live device value. See
[`reference/wire-protocol.md` §"Properties vs Methods"](reference/wire-protocol.md#properties-vs-methods).

### Method (`OPC_CONFIG`)

A one-shot side-effecting `OPC_CONFIG` command with no meaningful
"current value" to read back. Examples: Forget master MAC (`0x02`),
Reset to RaceLink defaults (`0x0F`), Reboot node (`0x81`). The Device Options dialog renders methods as
action buttons; destructive methods are gated behind a confirm
prompt. The hybrid options (`0x01`, `0x03`, `0x04`) are persistent
state but exposed via `STATUS_REPLY.configByte` rather than
`OPC_GET_CONFIG`, so the dialog UX treats them as toggle methods.

### Flags byte

A single byte shared across `OPC_PRESET` and `OPC_CONTROL` (and the
persisted RL-preset form):

| Bit | Constant | Meaning |
|---|---|---|
| 0 | `RL_FLAG_POWER_ON` | Brightness > 0 (auto-derived) |
| 1 | `RL_FLAG_ARM_ON_SYNC` | Defer apply until next `OPC_SYNC` |
| 2 | `RL_FLAG_HAS_BRI` | Brightness field is meaningful |
| 3 | `RL_FLAG_FORCE_TT0` | Force transition time 0 (no fade) |
| 4 | `RL_FLAG_FORCE_REAPPLY` | Re-apply even if state hasn't changed |
| 5 | `RL_FLAG_OFFSET_MODE` | Use the device's stored offset (gates participation) |
| 6 | `RL_FLAG_KEEP_DIMMING` | Do not end the dimming of a [global fade](#global-fade) |
| 7 | `RL_FLAG_DIMMED` | In `STATUS_REPLY` only: the node is dimmed by a global fade |

Always built via `racelink/domain/flags.py::build_flags_byte` on the
host side — never hand-assemble.

### `ARM_ON_SYNC`

A flag bit that defers an action's apply until the next `OPC_SYNC`.
Used to fire effects on multiple devices simultaneously (with offset
mode adjusting the per-device delay).

### `OFFSET_MODE`

A flag bit that says "use the device's stored offset configuration".
When set, the device participates in offset mode (the effect plays
with its per-device delay); when unset, the device plays the effect
without offset.

The acceptance gate is **strict and symmetric**: a packet with
`OFFSET_MODE=1` is dropped if the device has no offset configured
(`pendingChange.mode == NONE` and no active offset); a packet with
`OFFSET_MODE=0` is dropped if the device is currently in offset
mode. See [`reference/wire-protocol.md`](reference/wire-protocol.md)
§"Acceptance gate" for the full table.

### Pending change / pending-deferred

Receivers store a configuration change (e.g. an `OPC_OFFSET` packet)
as a *pending change* until it is *materialised* — either by the
next accepted `OPC_PRESET`/`OPC_CONTROL` (immediate-apply path) or by
`OPC_SYNC` (deferred-apply path).

The materialisation step writes the pending state into the active
state and clears the pending flag. The split exists so an operator
can configure offsets first and fire the effects later, rather than
having to atomically push everything in one packet.

### Strip timebase / `strip.now`

WLED maintains a per-segment time base
(`strip.now = millis() + strip.timebase`) that effects use to compute
their animation. RaceLink synchronises `strip.timebase` across nodes
via `OPC_SYNC`, so deterministic effects render identically — a
prerequisite for offset mode and ARM-on-SYNC.

The phase-lock issue (covered in
[`reference/opcodes.md`](reference/opcodes.md) §"Cyclic-effect
phase-lock") is what happens when this synchronisation also makes
time-dependent cyclic effects
phase-lock instead of staying offset; the firmware applies a
persistent per-device phase offset to `strip.timebase` to keep cyclic
effects offset.

### `EV_TX_DONE` / `EV_TX_REJECTED`

Outcome events emitted by the gateway for every host-initiated
frame. Exactly one outcome arrives per call: `EV_TX_DONE` for a
successful transmit, `EV_TX_REJECTED` (with a reason byte —
`TX_REJECT_TXPENDING`, `TX_REJECT_OVERSIZE`, `TX_REJECT_ZEROLEN`,
`TX_REJECT_UNKNOWN`) for a refusal.

### `EV_STATE_CHANGED` / `EV_STATE_REPORT`

Transition event (`STATE_CHANGED`) and reply to a manual query
(`STATE_REPORT`). Both carry the gateway's state byte and any state
metadata. The host's master pill mirrors this state byte 1:1.

### Response policy (`RESP_*`)

Each opcode has a `(direction, response)` rule in
`racelink/protocol/rules.py::RULES`. Possible policies are
`RESP_NONE` (fire-and-forget; broadcasts, `OPC_SYNC`, `OPC_OFFSET`),
`RESP_ACK` (receiver replies with `OPC_ACK`; most M2N unicasts) and
`RESP_SPECIFIC` (receiver replies with a specific opcode, e.g.
`OPC_DEVICES` → `IDENTIFY_REPLY`).

## Host-runtime terms

### `state_repository.lock`

The single state lock (`RLock`) protecting device + group repository
mutations and iterations. **Never hold across RF I/O** — that
deadlocks the gateway reader thread. See `RaceLink_Host/architecture.md` §
"Locking Rule".

### `_send_lock` / `_tx_lock` / `_tx_outcome_cv`

Primitives inside `gateway_serial.py`. `_send_lock` (`Lock`) lets one
`_send_m2n` call at a time through, from the write to its outcome
event. `_tx_lock` (`Lock`) guards the USB write, the outcome slot and
the mirrored gateway state; `_tx_outcome_cv` is the `Condition` on it
that a sender waits on. The `Condition` releases `_tx_lock` while
waiting, so `_tx_lock` alone does not keep other senders out.

### Pending request registry

`racelink/services/pending_requests.py`. Tracks unicast requests
that expect a reply, matched by `(sender, ack_of_or_opc)`. Replaces
the deprecated `wait_rx_window` helper for the host's
synchronous-reply contract.

### State scope token

A token from `racelink/domain/state_scope.py` (`FULL`, `NONE`,
`DEVICES`, `DEVICE_MEMBERSHIP`, `DEVICE_SPECIALS`, `GROUPS`,
`PRESETS`) that names the kind of state change a `save_to_db(...)`
call represents. Drives selective UI updates in both the
RotorHazard adapter and the SSE-fed browser WebUI.

### Standalone mode

A hosting mode where RaceLink runs as its own Flask app with the
shared RaceLink WebUI mounted at `/racelink`. The packaged entry
point is `racelink-standalone`. Default bind:
`http://127.0.0.1:5077/racelink`.

### Plugin mode (RotorHazard)

A hosting mode where the `RaceLink_RH-plugin` adapter installs into
RotorHazard, imports `racelink-host` as a package, and mounts the
shared WebUI inside the RotorHazard process. The plugin owns the
gateway in this mode (RotorHazard itself does not open the dongle).

## Build / release terms

### Build profile (WLED)

A `.platformio_override.ini` file under `RaceLink_WLED/build_profiles/`
that captures the per-hardware-variant compile-time settings (modem,
SPI pins, LED pins, battery measurement, optional e-paper). Profiles
shipped today: `RaceLink_Node_v1_c3_ct62`,
`RaceLink_Node_v3_s2_llcc68`, `RaceLink_Node_v3_s2_llcc68_epaper`,
`RaceLink_Node_v4_s3_llcc68`, `RaceLink_Node_v5_s3_eth` (Ethernet /
W5500 node), and `RaceLink_Node_v6_s3_heltec_wpaper` (Heltec Wireless
Paper startblock, device type 51).

### Application image

The `.bin` that holds only the compiled firmware application, written
to the `app0` partition at flash offset `0x10000`. This is what
PlatformIO calls `firmware.bin` and **what both RaceLink release
workflows publish** — the second-stage bootloader and the partition
table are separate build artifacts that are not part of a release. An
application image alone therefore only boots on a chip that already
carries a compatible bootloader and partition table. Contrast
[factory image](#factory-image); the practical consequences are in
[`flashing.md`](flashing.md).

### Factory image

A single `.bin` covering the whole flash layout from offset `0x0` —
bootloader, partition table, OTA selector and application merged
together (`esptool merge-bin`). Boots on a blank chip and is what
browser flashers expect when they ask for one file at offset `0`. No
RaceLink release ships one today; [`flashing.md`](flashing.md)
§"Route C" has the recipe for building one locally.

### Download mode

The ESP32 ROM-bootloader state in which `esptool` (or a browser
flasher) can write flash. Entered automatically by most dev boards via
the USB bridge's DTR/RTS auto-reset circuit, or manually by holding
**BOOT** (`GPIO0`), tapping **RESET**, then releasing **BOOT**. See
[`flashing.md`](flashing.md) §"Entering download mode".

### `cfg.json`

WLED's persistent configuration file under LittleFS. Contains the
effective values of `otaSameSubnet`, `otaLock`, `otaPass` and so on.
A `/settings/sec` POST writes back to it.

### `WLED_RELEASE_NAME`

A compile-time string that WLED stamps into its firmware binary; used
by Gate 4 of the OTA acceptance check (a binary's `WLED_RELEASE_NAME`
must match the running firmware unless the operator ticks "Skip
firmware-name validation"). See
[`RaceLink_Host/developer-guide.md`](RaceLink_Host/developer-guide.md) § "WLED
OTA gate matrix".

### `RHFest`

The RotorHazard-Fest validator that gates plugin manifests on
RotorHazard's plugin store. Accepts dependency entries either as a
package name with optional version specifier, or as a `git+https://…`
URL (the format RaceLink_RH_Plugin uses). See ADR-0001 in
[`RaceLink_RH_Plugin/adr-0001-manifest-dependency.md`](RaceLink_RH_Plugin/adr-0001-manifest-dependency.md).
