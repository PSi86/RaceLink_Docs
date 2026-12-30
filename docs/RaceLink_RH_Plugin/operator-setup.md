# RotorHazard Plugin: Operating Concept

How RaceLink shows up inside RotorHazard once the
[`RaceLink_RH_Plugin`](README.md) is installed — what each panel,
field, and action does, how race events bind to scenes, and how
the plugin coexists with RotorHazard's lifecycle.

> **Audience.** Operators running RotorHazard who want to use
> RaceLink to control their LED nodes during a race. For
> standalone-mode operation (without RotorHazard), see the
> [`../RaceLink_Host/webui-overview.md`](../RaceLink_Host/webui-overview.md)
> and the task guides it links to.

The plugin imports the **same** RaceLink core and the **same**
WebUI as standalone mode — it's not a fork, it's an adapter. What
the plugin adds is a small surface inside RotorHazard's settings
and run views, plus the ability to bind RotorHazard race events
(race start, heat advance, finish) to RaceLink scenes. It can also light
the start/finish gate in the colour of each pilot who arrives there.

---

## What you need

* RotorHazard 4.4.0 or newer.
* Python 3.10 or newer, as RotorHazard itself. Plugin v0.2.19 and older need
  Python 3.12 or newer. Raspberry Pi OS *Bookworm* has 3.11.

If RaceLink does not appear in RotorHazard, look for `racelink_rh_plugin` in
RotorHazard's log. A line with `not loaded` names the reason.

---

## Architecture in one paragraph

RotorHazard hosts the plugin process. The plugin loads the
`racelink-host` Python package, mounts the shared RaceLink WebUI at
`/racelink`, and registers three RotorHazard UI panels (`rl_settings`,
`rl_track_effects` and `rl_quickset`) plus a few ActionEffects (so that race events
can fire RaceLink scenes / presets). The host owns the gateway in
plugin mode — RotorHazard never opens the dongle.

For the deeper architecture, see
[`README.md`](README.md) §"Architecture" and the host-side
[`../RaceLink_Host/architecture.md`](../RaceLink_Host/architecture.md) §"WebUI Hosting
Model".

---

## Two surfaces, two purposes

When you install the plugin, RaceLink shows up in two places inside
RotorHazard:

1. **The RotorHazard side panels** — small, focused controls for
   the most common race-day actions (Discover, Set Defaults, Force
   Groups, the Quickset Run button). Located in RotorHazard's
   *Settings* and *Run* views.
2. **The shared WebUI** — the full RaceLink WebUI, mounted at
   `/racelink/` inside RotorHazard's webserver. Contains the Scenes
   editor, RL Preset editor, OTA dialog, Specials, and everything
   else from standalone mode.

The split is intentional: the side panels are what you reach for
during a race; the shared WebUI is where you author scenes / manage
presets between races. Use one or the other depending on the task
at hand.

To get to the shared WebUI from RotorHazard:

```
http://<rotorhazard-host>:5000/racelink/
```

(Port and path may differ if RotorHazard's webserver is configured
non-default.)

---

## The `rl_settings` panel

Lives in RotorHazard's *Settings* view. Bootstrapped once on plugin
load and never re-registered (a previous selective-refresh refactor
fixed the "Redefining panel" log spam).

### Fields

| Field | Type | Purpose |
|---|---|---|
| **`rl_device_config`** | TEXT (read-only) | Shows the current RaceLink device list — one line per device with MAC, group, capability. Updates on `DEVICES` / `DEVICE_MEMBERSHIP` scope events. |
| **`rl_groups_config`** | TEXT (read-only) | Shows the current group list with member counts. Updates on `GROUPS` scope events. |
| **`rl_assignToGroup`** | SELECT | The group **Discover Devices** puts the devices it finds into, or *New Group*. Options refresh on `GROUPS` scope events. Excludes the synthetic group 0 ("Unconfigured"). |
| **`rl_assignToNewGroup`** | TEXT | Name of the new group. The time of the search is added. Static; not refreshed by state-scope events. |

### Quickbuttons

These execute immediately when clicked — no follow-up dialog.

| Button | What it does | Wire impact |
|---|---|---|
| **`rl_btn_get_devices`** | Run **Discover Devices**: search for devices without a group and put them into the chosen or a new group, see [below](#discover-devices-in-the-panel). | `OPC_DEVICES` broadcast, up to three times, then `OPC_SET_GROUP` to each device found. |
| **`rl_btn_force_groups`** | Re-broadcast every device's stored `groupId`. The recovery action when nodes have been reflashed or moved between gateways and their in-radio state has drifted from the host's view of them. | N× `OPC_SET_GROUP` to each device. |
| **`rl_btn_set_defaults`** | Apply the operator-configured default RL preset across the fleet. Shorthand for "everything to known-good state". | 1× `OPC_PRESET` per group / device, depending on configuration. |
| **`rl_run_autodetect`** | Trigger the auto-detect workflow (capabilities, specials defaults). | Per-device probes; mostly sequential `OPC_STATUS` and `OPC_CONFIG`. |

The four quickbuttons are **static** — they're registered once on
plugin load and never re-registered. State changes do not refresh
them.

### Discover Devices in the panel { #discover-devices-in-the-panel }

A group is in one network. So a group with devices takes only those of its
network, and an empty group takes the devices found if they are all in the same
one. *New Group* creates one group for every network in which something was
found, with the name of the network added, and none if nothing answers.

At the end RotorHazard shows what has happened, for example:

> Search finished, 3 devices found. 2 are now in group 'Gate 1'. Not in it,
> because it is in another network: WLED Rev3-4 (network Start).

A device counts as in the group only when it has confirmed it. The button does
nothing while the host is busy with another task, and says so. The
[search in the WebUI](../RaceLink_Host/device-setup.md) lets you look at the
result first and choose which devices go into which group.

---

## The `rl_track_effects` panel

**RaceLink Track Effects** in RotorHazard's *Settings* view. When a pilot
reaches start/finish, the gate there takes on the colour of the pilot's
seat for a moment. It is a soft tint in whatever the gate is showing, never
a flash, so that it does not disturb pilots in flight.

The colours are the ones RotorHazard uses for the race. By default every
seat has its own, so spectators see the same colours in every heat. With
*Color Mode* (*Format* page, panel *Pilots*) RotorHazard can use the colour
of the pilot or of the frequency instead; this applies from the next heat
you select.

It is **off** until you choose a group.

### Setting it up

1. Put the devices at start/finish into a group of their own.
2. Choose this group as **Start/finish group**.
3. Stage a race. This sends the seats' colours to all devices.

| Field | Label in RotorHazard | Default | Meaning |
|---|---|---|---|
| **`rl_fx_start_group`** | Start/finish group | Off | The devices that light up. *Off* sends nothing. |
| **`rl_fx_strength`** | Tint strength (%) | 80 | How much of the seat's colour is mixed in, 0 to 100. The devices correct the brightness afterwards, so low values are hardly visible. |
| **`rl_fx_duration_ms`** | Tint duration (ms) | 1600 | Total time including fading in and out. The devices take at least 800 ms. |

If the group gets another number or is deleted, see
[When groups get other numbers](#when-groups-get-other-numbers).

### What you see at the gate

* **The first pass of each pilot gives no tint.** RotorHazard reports it
  only when the pilot has already left the gate.
* **Several pilots close together:** the colour glides from one to the
  next and does not go dark in between.
* **White instead of a colour:** the device did not receive the colours,
  for example because it was switched on after staging. The next staging
  sends them again.
* **A dark gate** glows dimly. At brightness 0 it stays dark.
* **A new preset, scene or effect** ends the tint within half a second.
* **A status [indicator](../RaceLink_WLED/indicators.md)** hides the tint.

### What it needs

| Component | Version | With an older version |
|---|---|---|
| This plugin | 1.0.0 or newer | The panel is missing. |
| RaceLink_Host | 1.0.0 or newer | The panel is missing. |
| Gateway firmware | 1.0.0 or newer | RotorHazard shows once that the gateway did not answer. No tints. Only the gateways of the start/finish group are asked. |
| Node firmware (RaceLink_WLED) | 1.0.0 or newer | This device does not light up. |

An [Ethernet network](../RaceLink_Host/ethernet-networks.md) has no
gateway and only needs the host and the nodes.

### Radio time

Each crossing takes one packet, about 46 ms at the default radio
settings. With eight pilots on 30-second laps that is about 0.75 s per
minute of racing. A channel with 1 % duty cycle allows 36 s per hour for
everything the gateway sends, which is about 48 minutes of racing with
these tints alone. See [Region & Channels](../reference/channels.md).

---

## The `rl_quickset` panel

Lives in RotorHazard's *Run* view. Same bootstrap-once-then-refresh
selectively pattern as `rl_settings`.

| Field | Type | Refreshes on |
|---|---|---|
| **`rl_quickset_group`** | SELECT | `GROUPS` scope (group renamed, added, deleted) |
| **`rl_quickset_preset`** | SELECT | `PRESETS` scope (WLED preset list reloaded, RL preset CRUD) |
| **`rl_quickset_brightness`** | RANGE 0–255 | Static — never refreshed |

The `rl_quickset_group` dropdown lists every configured group plus
an **"All Devices (Broadcast)"** entry that maps to the wire
broadcast (`recv3=FFFFFF`, `groupId=255`). Selecting it sends one
packet to the whole fleet. This label is the unified vocabulary
across the WebUI scene editor and every RH-plugin group dropdown
(see [Glossary — All Devices (Broadcast)](../glossary.md#all-devices-broadcast)
and the full per-opcode rules in
[Broadcast Ruleset](../reference/broadcast-ruleset.md)).

> **Migration note.** Older plugin builds labelled this entry
> "All WLED Nodes". The string was renamed for accuracy on
> mixed-capability fleets (broadcast packets are accepted by
> every device class, not WLED only — capability-aware addressing
> is on the [Roadmap](../roadmap.md#capability-aware-broadcast-addressing)).
> Existing backup files keep loading; the loader recognises both
> names during the transition.

| Button | What it does |
|---|---|
| **`run_quickset`** | Apply the selected preset + brightness to the selected group (or to **All Devices (Broadcast)**). One-shot, immediate. |

The Quickset is **deliberately preset-focused** in v1. Scenes are
NOT in the Quickset panel — they live as ActionEffects (see below).
This is intentional: Quickset is "fire one effect at one group
right now"; Scenes are "play a saved sequence", which is a different
mental model.

---

## ActionEffects — binding race events to RaceLink

ActionEffects are RotorHazard's mechanism for "when this event
fires, do that thing". Each ActionEffect carries one or more
SELECT fields — RotorHazard's own UI lets the operator bind events
(race start, heat advance, etc.) to specific ActionEffect
configurations.

The plugin registers three ActionEffect kinds:

### `gcaction` — default group action

Apply a WLED preset to a group when an event fires. Two SELECT
fields: `rl_action_group` (which group) and `rl_action_effect`
(which preset).

Refreshes on `GROUPS` and `PRESETS` scope events.

Use case: "On `RACE_START`, apply preset 'Race Start' to group
'Pit Wall'."

### Per-capability special actions

Per device-capability ActionEffects (auto-generated from
`RL_SPECIALS` registry). Each capability — `WLED`, `STARTBLOCK` —
gets its own ActionEffect with capability-specific fields.

Refreshes on `GROUPS` (group-list affects target dropdown),
`DEVICES` (device-list affects target dropdown for unicast
actions), `DEVICE_MEMBERSHIP`, and `PRESETS` scope events.

Use case: "On `HEAT_ADVANCE`, send the startblock 'next-heat'
program to all `STARTBLOCK`-capable devices in 'Start Line'."

#### Pilots on the start blocks { #pilots-on-the-start-blocks }

*Startblock Control by Group* on the event *Heat Change* shows the pilots of the
new heat. One action is enough:

* **All start blocks** is the first entry and what a new action does. It reaches
  the start blocks of all groups and networks.
* **A group** reaches the start blocks of this group only.

Either way each pilot is sent once per network, also when several start blocks
show the same slot. Start blocks that are switched on come first. For one that is
switched off the host waits about a second per slot, so take it out of the group,
or delete it, if it stays away.

### `rl_scene_action` — RaceLink Scene

Picks a saved scene and runs it.
Single SELECT field: `rl_action_scene` (scene picker).

Refreshes on `SCENES` scope (scene CRUD).

A scene does not start while the host tells devices their new group
number. The log then says *"The groups are being updated"*.

Use case: "On `RACE_START`, run scene 'Race Start Cascade'."
This is how multi-action choreographies get bound to events:
author the scene in the WebUI, then bind it to the event in
RotorHazard.

### Fields you have not changed

An action uses what the page shows. RotorHazard saves a field of an action only
once you change it, and shows the preset value until then: usually the first
entry of the list. The plugin uses the same value.

### When an action fails

RotorHazard shows a message that names the action and the reason, for example
*RaceLink: scene 'start' failed, step 2: send_failed*. The same reason comes
once, and again only after the action has worked in between, because an event can
fire many times in a race. The host's log has every failure.

A start block that does not confirm the pilots' names is named, with its slots:
*RaceLink: the pilots are not confirmed by start block Start 2 (slot 1). Is it
switched on and in reach? Shown once, until it confirms again.* The others have
their pilots. Each start block has its own message, so one that is off all day
does not hide the next one.

---

## When groups get other numbers

RotorHazard stores the number of a group. When you give groups other
numbers in the WebUI, the plugin changes the stored numbers so that every
setting stays with its group: **`rl_quickset_group`**,
**`rl_assignToGroup`**, **`rl_fx_start_group`**, and the groups in the
event actions.

If you **delete** a group, its settings have no group any more, and
RotorHazard shows a message that names what stopped working:

| Setting | Afterwards |
|---|---|
| Event action, quickset | **— no group —**. It sends nothing and says so in RotorHazard. |
| Start/finish group | *Off* |
| Group for discovered devices | *New Group* |

* **If you load another configuration** (a snapshot, for example), settings
  follow their group into it. A setting whose group is not part of it stops
  like after a deletion and **is back as soon as that group is back**, unless
  you have chosen another group since. This needs a snapshot made with
  RaceLink_Host 1.0.0 or newer; for an older one the plugin goes by the
  names of the groups.
* **Reload an open settings page of RotorHazard.** It gets the new numbers
  at once, but keeps the old names in its lists until you reload it.
* **Changes made while the plugin does not run** cannot be followed, for
  example with the standalone host on a copy of the data.
* **Event actions are not held back.** An event action that addresses a
  single group while the devices are being told may reach a device that
  still has its old number. Change the groups between races.

---

## State refresh — what gets updated when

Each persisted state change in the host carries a **scope token**.
The plugin's `apply_scoped_update(scopes)` routes each token to
the minimal set of UI element re-registrations.

The full per-element matrix:

| RH UI element | `FULL` (boot) | `GROUPS` | `DEVICES` | `DEVICE_MEMBERSHIP` | `DEVICE_SPECIALS` | `PRESETS` | `SCENES` |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Panel `rl_settings` | ✓ | | | | | | |
| Panel `rl_quickset` | ✓ | | | | | | |
| Panel `rl_track_effects` | ✓ | | | | | | |
| Field `rl_device_config` | ✓ | | ✓ | ✓ | | | |
| Field `rl_groups_config` | ✓ | ✓ | | ✓ | | | |
| Field `rl_assignToGroup` (dynamic) | ✓ | ✓ | | | | | |
| Field `rl_assignToNewGroup` (static) | ✓ | | | | | | |
| Field `rl_quickset_group` (dynamic) | ✓ | ✓ | | | | | |
| Field `rl_quickset_preset` (dynamic) | ✓ | | | | | ✓ | |
| Field `rl_quickset_brightness` (static) | ✓ | | | | | | |
| Field `rl_fx_start_group` (dynamic) | ✓ | ✓ | | | | | |
| Fields `rl_fx_strength`, `rl_fx_duration_ms` (static) | ✓ | | | | | | |
| Quickbutton `rl_btn_*` (static, all 4) | ✓ | | | | | | |
| ActionEffect `gcaction` | ✓ | ✓ | | | | ✓ | |
| Per-capability ActionEffects | ✓ | ✓ | ✓ | ✓ | | ✓ | |
| ActionEffect `rl_scene_action` | ✓ | | | | | | ✓ |

Reading the table: when the operator renames a group, the plugin
fires the `GROUPS` scope. The plugin re-registers
`rl_groups_config`, `rl_assignToGroup`, `rl_quickset_group`,
`rl_fx_start_group`, `gcaction`, and the per-capability ActionEffects — but NOT the
quickbuttons, the device-config field, the brightness slider, or
the scene-action.

This is what fixes the cursor-position-loss / scroll-reset bug
class — pre-D4, every state change re-registered everything,
including elements RotorHazard re-renders eagerly.

For the host-side state-scope token reference, see
[`../reference/sse-channels.md`](../reference/sse-channels.md) and
[`../RaceLink_Host/architecture.md`](../RaceLink_Host/architecture.md) §"UI Scope
Matrix".

---

## Lifecycle inside RotorHazard

### Plugin startup

1. RotorHazard fires `Evt.STARTUP`. The plugin wires the host's
   `onStartup` to this event.
2. `onStartup` runs `discoverPort({})` — claims the gateway USB
   port with `exclusive=True`.
3. The plugin registers the three panels and all ActionEffects
   (`FULL` scope).
4. The plugin subscribes to the host's `on_persistence_changed`
   callback to receive scope tokens for selective refreshes.
5. The shared WebUI mounts at `/racelink/` via
   `racelink.web.register_racelink_web()`.

If `discoverPort` fails (gateway not present), the plugin still
loads. The `rl_settings` panel renders, but the device list is
empty and the master pill in the WebUI shows red. Operator
intervention required.

### Plugin shutdown

Two paths:

1. **`Evt.SHUTDOWN`** — RotorHazard fires this on graceful
   shutdown. The plugin calls `controller.shutdown()` which closes
   the transport (releases the USB port).
2. **`atexit` hook** — registered in addition to the
   `Evt.SHUTDOWN` callback. Catches Hot-Reload, SIGTERM,
   KeyboardInterrupt — situations where `Evt.SHUTDOWN` may not
   fire. Without this, the next plugin start sees `PORT_BUSY`
   because the previous instance leaked the exclusive lock.

The `controller.shutdown()` is idempotent — duplicate fires are
harmless.

### RotorHazard restart while WebUI is open

This used to be a sticky-banner trap: the WebUI showed
"RaceLink Gateway is not available" indefinitely until the operator
manually clicked **Retry connection**. Post-lifecycle-redesign:

1. Operator restarts RotorHazard.
2. RotorHazard's HTTP / SSE goes dark for ~3 s.
3. WebUI shows transient banner "RotorHazard not reachable —
   retrying …" within 3 s.
4. WebUI's SSE auto-reconnect probes `/api/health` with backoff
   (1 s → 2 s → 4 s → 8 s → 10 s clamp).
5. Once RotorHazard is back and the plugin has booted, SSE
   reconnects, banner clears, "Connection re-established" toast
   shows. Operator did nothing.

If the gateway port lock didn't release in time (`PORT_BUSY`), the
gateway-status banner stays transient with auto-retry countdown
2 s → 5 s → 10 s → 20 s → 30 s. Once the old process finally
releases the port, the next auto-retry succeeds. Operator still
did nothing.

For the full lifecycle / banner matrix see
[`../RaceLink_Host/webui-overview.md`](../RaceLink_Host/webui-overview.md)
§"Connection banners and recovery".

---

## Race-day workflow — what to do when

### Pre-race setup (between events)

Use the **shared WebUI** at `/racelink/` for setup:

1. Discover devices (also reachable via `rl_btn_get_devices`).
2. Author RL presets — *Manage RL Presets* in the WebUI.
3. Author scenes — Scenes page in the WebUI.
4. Bind events to scenes / actions — RotorHazard's settings UI,
   using the ActionEffects registered by the plugin.
5. Optional: choose the start/finish group in the
   [`rl_track_effects` panel](#the-rl_track_effects-panel).
6. Optional: firmware update — OTA dialog in the shared WebUI.

### Race day

Use the **side panels** for the common operations:

Between the races, see
[what waits until the race has been stopped](#what-waits-until-the-race-has-been-stopped):

* **Discover** if a node was reflashed / moved → `rl_btn_get_devices`.
* **Re-sync groups** if the network state has drifted →
  `rl_btn_force_groups`.

At any time:

* **Quickset preset+brightness** to a group → the `rl_quickset`
  panel.
* **Set defaults** to put everything into a known state →
  `rl_btn_set_defaults`.

Race events fire automatically via the bindings configured pre-race.
Staging a race also sends the seats' colours if a start/finish group is
chosen.

### What waits until the race has been stopped { #what-waits-until-the-race-has-been-stopped }

From the moment a race is staged until it is stopped, the radio belongs to the
race. RaceLink refuses what asks many devices for an answer or takes them to
another channel, and says *A race is running. This is possible again when it
has been stopped.* A race whose time is up is still running until you press
*Stop*.

| Goes on | Waits |
|---|---|
| Scenes, presets, colours, *Global Fade*, *Locate*, start blocks | *Discover Devices*, *Get Status* for a group or all devices, *Channel Scan* |
| Everything for a single device: its status, its options, its group | Changing the group of several devices, *Set all Groups*, *Re-sync group config*, deleting groups or giving them other numbers |
| Creating and renaming groups, editing scenes and presets, *Save* | Channels, creating and deleting networks, moving groups to another network, *Release devices* in the Network Manager |
| Bringing a gateway back, also putting another one in place of a broken one | Firmware updates, fetching WLED presets, loading another configuration |

What is running when you stage a race:

* **A search, a status query and a channel scan** end within a second. They say
  so, and show what they have found up to then. No device counts as offline or
  gets another group because of it.
* **A firmware update, a channel change and changes to groups** go on, because
  stopping them halfway would leave devices behind. RotorHazard shows a
  message that says what is still running. Until it has finished, colours and
  effects can fail to reach the devices.

RaceLink asks RotorHazard for the state of the race every time, so nothing
stays locked after it. Without RotorHazard, RaceLink knows of no race and
nothing waits.

### Troubleshooting during a race

* If something visibly misbehaves, **check the master pill** in
  the shared WebUI's header. ERROR / LINK_LOST tells you where to
  look.
* To check a single device, tick it in the WebUI and use **Get Status**. For
  several devices it waits until the race has been stopped.
* If a node is stuck in offset mode (a previous cascade scene
  didn't clean up), run a `offset_group(mode=none)` scene to
  flush state. See
  [`../reference/opcodes.md`](../reference/opcodes.md)
  §"Leaving offset mode".

---

## Online vs. offline installation — operator notes

The plugin distributes in two forms; the runtime behaviour is
identical, only the install path differs.

| Mode | What happens at install | What changes for the operator |
|---|---|---|
| **Online** | RotorHazard fetches the plugin and resolves the host wheel from the immutable Git tag in `manifest.json`. Requires internet. | None — the plugin works the same way. |
| **Offline** | Release ZIP carries the host wheel under `custom_plugins/racelink_rh_plugin/offline_wheels/`. First plugin start unpacks and installs the bundled wheel into RotorHazard's Python environment. | First plugin start takes a moment longer (~10–20 s) while the wheel installs locally. Subsequent starts are normal. |

Both modes load `racelink-host` from the **same** RotorHazard
Python environment — there is no separate venv. Once installed,
they're indistinguishable at runtime.

For the install / release flow, see
[`README.md`](README.md) §"Installation Modes" and the
[release playbook](release-playbook.md).

---

## Limitations / known caveats

* **Quickset doesn't show scenes.** v1 design. Scenes are
  ActionEffects only; if you want a "fire scene from Run view",
  bind a scene to a custom event or use the *Run* button in the
  shared WebUI.
* **No history of run results.** Per-action SSE progress is
  emitted in real time but not persisted. Each run shows in the
  scene-editor strip, but there's no run-log audit trail.
* **`OFFSET_MODE` flag in scene-action `flags_override`** is a
  no-op until the WLED-side semantics are fully implemented. The
  flag round-trips but the device behaviour is the same as without
  it. (The *container action* `offset_group` works fully — only
  the per-action `flags_override.offset_mode` toggle is the
  no-op.)
* **One scene at a time.** Running a second scene while the first
  is still executing returns HTTP 409 Conflict. Future revision
  may queue.
* **No cross-host scene replication.** Each host owns its own
  scenes. If you have multiple RotorHazard installations, copy the
  `~/.racelink/rl_scenes.json` manually.

---

## Common problems

### `RHUI Redefining panel/setting/quickbutton ...` log spam

Should not happen post-D4. If it does, the bootstrap-flag mechanism
in the plugin's `ui.py` is regressed — file a bug. Workaround:
restart RotorHazard.

### "RaceLink Gateway is not available" stays red after RH restart

Click **Retry connection** in the WebUI's gateway-status banner.
The plugin's startup hook claims the gateway on `Evt.STARTUP`; if
the event sequence misfires, the manual retry forces another
`discoverPort` attempt.

### `PORT_BUSY` on plugin start

Something else owns the dongle. Most commonly:

* `racelink-standalone` left running from a previous test session.
* A Hot-Reload during plugin development that didn't fire
  `Evt.SHUTDOWN`. The `atexit` hook should catch this — but if a
  crash occurred before atexit ran, the kernel may briefly hold
  the lock. Wait 30 s, **Retry connection**.
* `rl_comms_port` names a port on which RotorHazard has a receiver. The
  log line then ends with "for example as a RotorHazard receiver".

### Quickset shows stale dropdowns

A state-scope sync failure during plugin bootstrap. Trigger any
state change (e.g. a Discover) — the targeted refresh should
populate the dropdowns. If not, restart RotorHazard.

### Devices appear in the WebUI but not in the RH `rl_device_config`

Scope-routing bug: the host fired `DEVICES` but the plugin didn't
re-register `rl_device_config`. Check the plugin log for
exceptions in `apply_scoped_update`. As a workaround, restart
RotorHazard — bootstrap fires a `FULL` scope which resyncs
everything.

For the broader troubleshooting index, see
[`../troubleshooting.md`](../troubleshooting.md).

---

## See also

* [`README.md`](README.md) — installation / development setup /
  release flow.
* [`../RaceLink_Host/webui-overview.md`](../RaceLink_Host/webui-overview.md) —
  shared WebUI structure, lifecycle, and links to the operator task
  guides.
* [`../reference/opcodes.md`](../reference/opcodes.md) — wire-opcode
  pragmatic explanations.
* [`../RaceLink_Host/architecture.md`](../RaceLink_Host/architecture.md) §"UI Scope
  Matrix" — the full state-scope routing matrix.
* [ADR-0001](adr-0001-manifest-dependency.md)
  — why the manifest uses `git+https://`.
