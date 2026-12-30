# Scene File Format

What a scene looks like in `~/.racelink/rl_scenes.json` and in the
[Web API](web-api.md#scenes). Both use the same scene object. How to build a
scene in the browser is in
[Scene authoring](../RaceLink_Host/scene-authoring.md).

> **Source of truth.** The validator in
> `racelink/services/scenes_service.py` is the canonical authority on
> the on-disk shape. When this document and the validator disagree,
> the validator wins.

## File location

```text
~/.racelink/rl_scenes.json     (Linux)
C:\Users\<username>\.racelink\rl_scenes.json   (Windows)
```

The host reads the file once after its start and writes it with every change
to a scene. Do not edit it by hand while the host runs, the next change
overwrites it.

> **A mistake empties the scene.** If one action of a scene is not valid, the
> host loads the scene without any action, logs `dropping malformed actions`,
> and the next change to any scene writes that to the file. The Web API
> refuses such a scene with 400 instead.

## Top-level shape

```json
{
  "schema_version": 1,
  "next_id": 14,
  "scenes": []
}
```

* `schema_version` (int): currently `1`. Bump on breaking changes.
* `next_id` (int): the `id` of the next new scene. Numbers of deleted scenes
  are not used again.
* `scenes` (list of objects): see below.

## Scene object

```json
{
  "id": 13,
  "key": "intro_effects",
  "label": "Intro Effects",
  "created": "2026-05-21T14:12:06Z",
  "updated": "2026-06-08T19:22:36Z",
  "actions": [],
  "stop_on_error": true,
  "network_scope": { "mode": "auto" }
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | int | set by the host | Never used twice. |
| `key` | string | set by the host | Stable identifier, used in URLs. Made from `label` on create, or from a `key` in the request; rename does not change it. |
| `label` | string | yes | Free-form display text. |
| `created`, `updated` | string | set by the host | UTC. |
| `actions` | list | yes | Up to 20 actions. An empty list is valid, the scene does nothing then. |
| `stop_on_error` | bool | optional, default `true` | When `true` the scene runner aborts at the first failed action and marks the rest "skipped". When `false`, every action runs regardless of earlier failures. |
| `network_scope` | object | optional, default `{"mode": "auto"}` | Which networks a broadcast reaches. `{"mode": "explicit", "network_ids": ["<id>", ...]}` names them, see [Scene broadcast scope](../RaceLink_Host/multi-network.md#scene-broadcast-scope). |

## Action object — common fields

```json
{
  "kind": "rl_preset",
  "target": { "kind": "groups", "value": [3] },
  "params": { "presetId": 4, "brightness": 128 },
  "flags_override": { "arm_on_sync": true }
}
```

| Field | Type | Kinds | Notes |
|---|---|---|---|
| `kind` | string | all | One of: `wled_preset`, `rl_preset`, `rl_effect`, `startblock`, `fade`, `sync`, `delay`, `offset_group`. |
| `target` | object | all except `sync` and `delay`; required | See [Target discriminator](#target-discriminator). |
| `params` | object | the effects, `startblock`, `fade` | What the kind needs, see below. |
| `flags_override` | object | `wled_preset`, `rl_preset`, `rl_effect`; optional | See [`flags_override` semantics](#flags_override-semantics). |
| `duration_ms` | int | `delay` only | On the action itself, not in `params`. |
| `offset`, `actions` | object, list | `offset_group` only | |

A field that does not belong to `sync`, `delay`, `fade` or `offset_group` is
an error. For the effects, `params` is not checked when the scene is saved: a
preset that does not exist fails when the scene runs.

## Action kinds

> **RL preset vs WLED preset.** The two `*_preset` kinds map to the
> two distinct preset concepts defined in
> [`../glossary.md`](../glossary.md#preset) §"Preset" — `wled_preset`
> targets a numeric slot on the device, `rl_preset` materialises a
> host-stored named snapshot.

### `wled_preset` — apply a WLED preset

Sends `OPC_PRESET` with the number of a preset that is stored on the device.

```json
{
  "kind": "wled_preset",
  "target": { "kind": "groups", "value": [4] },
  "params": { "presetId": 11, "brightness": 200 }
}
```

| Field in `params` | Type | Range | Notes |
|---|---|---|---|
| `presetId` | int | 0–255 | The numeric WLED preset slot |
| `brightness` | int | 0–255 | 0 or absent switches the LEDs off |

### `rl_preset` — apply a RaceLink preset

Sends `OPC_CONTROL` with the effect parameters of a preset that the host has
stored.

```json
{
  "kind": "rl_preset",
  "target": { "kind": "broadcast" },
  "params": { "presetId": "breathe_blue", "brightness": 90 }
}
```

| Field in `params` | Type | Notes |
|---|---|---|
| `presetId` | int or string | The `id` of the preset, also as a string, which is what the editor saves (`"4"`), or its `key`. `RL:` in front of the key is allowed. See [`GET /api/rl-presets`](web-api.md#get-apirl-presets). |
| `brightness` | int, 0–255 | Optional. Replaces the brightness of the preset. 0 switches the LEDs off. |

The flags of the preset apply unless `flags_override` says otherwise.

### `rl_effect` — direct effect parameters

Sends `OPC_CONTROL` with effect parameters supplied inline. Useful
when you don't want the indirection of a saved RL preset (e.g.
testing an unsaved combination).

```json
{
  "kind": "rl_effect",
  "target": { "kind": "groups", "value": [1, 3] },
  "params": {
    "mode": 35, "speed": 128, "intensity": 200,
    "custom1": 32, "custom2": 0, "custom3": 0,
    "check1": false, "check2": false, "check3": false,
    "palette": 6,
    "color1": [255, 0, 0], "color2": [255, 170, 0], "color3": [0, 255, 0],
    "brightness": 220
  }
}
```

The encoding is documented in
[`../reference/wire-protocol.md`](wire-protocol.md) §"`OPC_CONTROL`".
Fields that are absent are not sent, and the receiver keeps its current value
for them. `brightness` is the exception: without it the LEDs go off.

### `startblock` — pilots on the start blocks

Sends name and channel of the pilots in the current heat to the start blocks,
via `OPC_STREAM`.

```json
{
  "kind": "startblock",
  "target": { "kind": "groups", "value": [2] },
  "params": { "fn_key": "startblock_control" }
}
```

`startblock_control` is the only function there is. With the target `broadcast` it
goes to every start block in the networks of the scene. The step is `degraded` and
names each start block that has not confirmed, also one that is switched off; the
scene goes on.

### `fade` — global fade

Sends `OPC_FADE` and dims whole groups to a share of their own
brightness, or brings them back.

```json
{
  "kind": "fade",
  "target": { "kind": "except", "value": [1, 4] },
  "params": { "level": 30, "duration_ms": 2000 }
}
```

| Field | Type | Range | Notes |
|---|---|---|---|
| `params.level` | int | 0–100 | Percent of the brightness each device is set to. 100 ends the dimming. |
| `params.duration_ms` | int | 0–60000 | Time until the level is reached |

The target is `broadcast`, `groups` or `except`. `except` exists only for
this kind and takes a list like `groups`. Both lists need at least one
group. A single device is not possible. The Web API refuses a scene with an
"all except" that spares every group.

> **Older hosts.** A host version without this step does not know the kind.
> It empties a scene that contains one, and writes that to the file. Before
> the first fade is saved, the host therefore copies the file to
> `rl_scenes.before-fade.json`.

### `sync` — fire armed effects

Sends `OPC_SYNC` (5-byte / flag-bearing form, with
`SYNC_FLAG_TRIGGER_ARMED=1`). Materialises any pending arm-on-sync
state across the fleet and adjusts `strip.timebase`.

```json
{ "kind": "sync" }
```

Has no target — `OPC_SYNC` is broadcast.

### `delay` — host-side wait

Pause the scene runner for the specified duration. No wire traffic.

```json
{ "kind": "delay", "duration_ms": 2000 }
```

`duration_ms` is 0–60000.

### `offset_group` — container with per-group offsets

Container action that runs its children with a per-group time
offset, producing wave / cascade effects.

```json
{
  "kind": "offset_group",
  "target": { "kind": "broadcast" },
  "offset": { "mode": "linear", "base_ms": 0, "step_ms": 200 },
  "actions": [
    {
      "kind": "rl_preset",
      "target": { "kind": "broadcast" },
      "params": { "presetId": "breathe_blue" },
      "flags_override": { "arm_on_sync": true }
    }
  ]
}
```

| Field | Type | Notes |
|---|---|---|
| `target` | object | `broadcast`, or `groups` with up to 64 of them. `device` is invalid because the offset formula is per-group. |
| `offset` | object | See "Offset modes" below. |
| `actions` | list of actions | Up to 16 children of the kinds `rl_preset`, `wled_preset` and `rl_effect`. The groups of a child must be among those of the container. Whether they carry `offset_mode` is decided by the `mode` of the container. |

> **Legacy shape.** Pre-2026-05 scenes used a standalone
> `groups` field (`"all"` or `[<int>, ...]`). The loader migrates
> it to the unified `target` shape on read; saved scenes always
> use `target`. See [Target discriminator](#target-discriminator)
> for the migration table.

#### Offset modes

| `mode` | Extra fields | Per-device offset formula |
|---|---|---|
| `none` | — | 0 (cleared). Children play immediately with no offset shift. |
| `explicit` | `values`: `[{"id": <group>, "offset_ms": <int>}, ...]`, one entry for each group of the container | The value of the group. Needs a `groups` target. |
| `linear` | `base_ms`, `step_ms` | `base + groupId × step` |
| `vshape` | `base_ms`, `step_ms`, `center` | `base + abs(groupId − center) × step` |
| `modulo` | `base_ms`, `step_ms`, `cycle` | `base + (groupId mod cycle) × step` |

`base_ms` and `step_ms` are signed 16-bit; `offset_ms` is 0..65535; `cycle`
is 1..255; `center` is 0..254.

## Target discriminator

Every action that touches a device target uses the same
discriminated-union shape — top-level effects, `offset_group`
containers, and `offset_group` children all read from the same
schema. See [Broadcast Ruleset](broadcast-ruleset.md) for the
end-to-end rules per OpCode.

```json
// Every device on the wire (recv3=FFFFFF, groupId=255):
"target": { "kind": "broadcast" }

// One or more specific groups:
"target": { "kind": "groups", "value": [3] }
"target": { "kind": "groups", "value": [1, 3, 5] }

// Single device by MAC:
"target": { "kind": "device", "value": "AABBCCDDEEFF" }
```

| `kind` | Required fields | Notes |
|---|---|---|
| `broadcast` | — | `recv3=FFFFFF`, body `groupId=255`. Every device acts. |
| `groups` | `value` — non-empty list of int group ids in 0..254 | Each id is `recv3=FFFFFF` + body `groupId=id` (group-scoped broadcast at the wire). Length-1 is the common case ("send to one group"). Lists are sorted and de-duplicated on save. |
| `except` | `value` — non-empty list of int group ids in 1..254 | All groups except these. Only in a [`fade`](#fade-global-fade). |
| `device` | `value` — 12-char MAC hex (no colons) | Host normalises to upper-case. The wire emission keeps the device's stored `groupId` from the Host repository — `groupId=255` is **not** used as a fallback (see [Single-device pinned rule](broadcast-ruleset.md#single-device-pinned-rule)). |

Group `0` ("Unconfigured") reaches every device that has no group at that
moment, for example after a restart.

`"deleted": true` in a `groups` or `except` target says that the `0` in its
`value` stands for a group that was deleted. The host sets it when a group is
deleted. Such a target sends nothing to group 0; the other groups of the list
are still addressed. The host drops the note when the list has no `0`.

`sync` and `delay` actions have no `target`. The `offset_group`
container has a `target` of its own (broadcast / groups only —
no `device`); each child action also carries its own target.

### Save-time canonicalisation

Two rewrites run when a scene is saved through the host's API:

1. **Selected-equals-known-all → broadcast.** When a `groups`
   target's `value` covers every currently-known group id, the
   shape is rewritten to `{ "kind": "broadcast" }`. This makes
   the runtime / cost-estimator pair unambiguous (both pick
   optimizer Strategy A) and removes the visual ambiguity the
   editor had pre-unification, where "All groups" checkbox vs.
   "every group manually checked" produced different cost
   estimates for the same wire path. The editor surfaces a
   "(All groups selected → will save as Broadcast.)" hint when
   this collapse is about to fire.

2. **Legacy migrations.** Pre-unification shapes are migrated
   on load (the canonical output is always the unified shape):

   | Legacy in JSON | Canonical shape |
   |---|---|
   | `target.kind == "scope"` (offset_group child) | `{ "kind": "broadcast" }` |
   | `target.kind == "group", value: <int>` | `{ "kind": "groups", "value": [<int>] }` |
   | `offset_group.groups == "all"` | `target: { "kind": "broadcast" }` (the standalone `groups` field is removed) |
   | `offset_group.groups == [<int>, ...]` | `target: { "kind": "groups", "value": [<int>, ...] }` |

## `flags_override` semantics

Each non-container action may carry a `flags_override` block that
overrides parts of the canonical flags byte:

```json
"flags_override": {
  "arm_on_sync": true,
  "force_tt0": false,
  "force_reapply": false
}
```

Fields not listed in `flags_override` use the canonical default
(computed by `racelink/domain/flags.py::build_flags_byte`). The
following keys are recognised:

| Key | Maps to flag bit | Notes |
|---|---|---|
| `arm_on_sync` | `RL_FLAG_ARM_ON_SYNC` | Defer apply until the next `OPC_SYNC` |
| `force_tt0` | `RL_FLAG_FORCE_TT0` | Force transition time 0 (no fade) |
| `force_reapply` | `RL_FLAG_FORCE_REAPPLY` | Re-apply even if state hasn't changed |
| `offset_mode` | `RL_FLAG_OFFSET_MODE` | Inside an `offset_group` container the parent's `mode` decides this — setting `offset_mode=False` here on a child is a no-op |
| `keep_dimming` | `RL_FLAG_KEEP_DIMMING` | The colour does not end the dimming of a global fade. Stored only when `true`. |

`RL_FLAG_POWER_ON` and `RL_FLAG_HAS_BRI` are auto-derived from
`brightness` and not user-overridable.

## Validation invariants

A scene is refused if:

1. `label` is empty.
2. it has more than 20 actions, or an `offset_group` more than 16 children.
3. a `kind`, a target or an `offset.mode` is not one of those above.
4. a group id is outside 0..254, or twice in one list.
5. an action carries a field that its kind does not have, see
   [common fields](#action-object-common-fields).
6. `duration_ms` or `level` is outside its range.
7. `network_scope` is `explicit` and an action addresses devices outside these
   networks.

Two scenes with the same `label` are allowed; the second gets another `key`.

## Migration shims

Two on-load migrations keep older persisted scenes loadable:

* **Pre-hierarchy `groups_offset` action.** A flat
  `groups_offset` kind bundled the offset configuration and the
  effect parameters in one action. The loader rewrites it into
  the current `offset_group` container with a single child.
* **Pre-unification target shapes.** `target.kind == "scope"` →
  `"broadcast"`; singular `target.kind == "group"` → `"groups"`
  length-1 list; `offset_group.groups` → `target` field. See
  the table in [Save-time canonicalisation](#save-time-canonicalisation).

As of 2026-05-04 each migration emits a `WARNING`-level log line
on the `racelink.services.scenes_service` logger (one per rewritten
action / per legacy field, four distinct messages: `target.kind=scope`,
`target.kind=group`, `target.kind=groups_offset`, `offset_group.groups
field`). Operators monitoring scene logs will see these if any saved
scene still carries a legacy shape. Removal target: 2026-Q3 — gated
on no warnings firing across a full release cycle.

## Example scene

```json
{
  "schema_version": 1,
  "next_id": 1,
  "scenes": [
    {
      "id": 0,
      "key": "race_start_cascade",
      "label": "Race Start Cascade",
      "created": "2026-05-21T14:12:06Z",
      "updated": "2026-05-21T14:12:06Z",
      "stop_on_error": true,
      "network_scope": { "mode": "auto" },
      "actions": [
        {
          "kind": "offset_group",
          "target": { "kind": "broadcast" },
          "offset": { "mode": "linear", "base_ms": 0, "step_ms": 200 },
          "actions": [
            {
              "kind": "rl_preset",
              "target": { "kind": "broadcast" },
              "params": { "presetId": "breathe_green" },
              "flags_override": { "arm_on_sync": true }
            }
          ]
        },
        { "kind": "delay", "duration_ms": 1000 },
        { "kind": "sync" }
      ]
    }
  ]
}
```
