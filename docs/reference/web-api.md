# Web API Reference

The host exposes a JSON HTTP API that the WebUI and the RotorHazard
plugin call. Everything is mounted under the WebUI's prefix (default
`/racelink`):

```text
http://<host>:5077/racelink/api/...     (standalone)
http://<host>:5000/racelink/api/...     (RotorHazard plugin, default port)
```

For the SSE channel and state-scope tokens that complement these
endpoints, see [SSE channels](sse-channels.md). For the wire-format
constants (`OPC_*`, flags byte, P_Config option codes) referenced
below, see [Wire protocol](wire-protocol.md).

> **Source.** Everything in this page is derived from
> `RaceLink_Host/racelink/web/api.py`,
> `RaceLink_Host/racelink/web/blueprint.py`,
> `RaceLink_Host/racelink/web/request_helpers.py`, and
> `RaceLink_Host/racelink/web/dto.py`. When the source and this page
> disagree, the source wins.

## Conventions

* All POST/PUT bodies are JSON. Empty / non-JSON bodies are tolerated
  (treated as `{}`); the route then either applies defaults or
  returns a 400 if a required field is missing.
* Validation errors raise `RequestParseError`
  (a `ValueError` subclass, in `request_helpers.py`), which the route
  handler catches and translates to **HTTP 400** with a body of
  `{"ok": false, "error": "<message>"}`.
* Routes that kick off a long-running operation use the **task
  manager**: only one task can run at a time. While a task is
  running, conflicting routes return **HTTP 409**:
  ```json
  { "ok": false, "busy": true, "task": <task snapshot> }
  ```
* While the timing system has a race running, from its staging until it is
  stopped, some routes return **HTTP 409** without `busy`:
  ```json
  { "ok": false, "race": true, "error": "A race is running. …" }
  ```
  See [Routes that wait for the end of a race](#routes-that-wait-for-the-end-of-a-race).
* Long-running routes return immediately with
  `{"ok": true, "task": <snapshot>}`. Progress is delivered over SSE
  on the `task` event — see [SSE channels](sse-channels.md).
* Routes that depend on a service which isn't wired up
  (`scenes_service`, `rl_presets_service`, `scene_runner_service`)
  return **HTTP 503** with `{"ok": false, "error": "<service> not available"}`.
* All other unhandled exceptions are caught at the top of each
  handler, logged with type + traceback, and translated to
  **HTTP 500** with `{"ok": false, "error": "<TypeName>: <message>"}`.

## Routes that wait for the end of a race

| Route | Refused during a race |
|---|---|
| `POST /api/discover` | always |
| `POST /api/status` | unless `selection` names exactly one device |
| `POST /api/gateways/<ident_mac>/channel-scan` | always |
| `POST /api/devices/update-meta` | with `groupId`, unless `macs` names exactly one device |
| `POST /api/groups/delete`, `/resort`, `/force`, `/migrate-network` | always |
| Creating, deleting and migrating a network, clearing its master pairing | always |
| Updating a network | unless only `name` changes |
| Radio settings of a gateway or a device | always |
| Answering a gateway conflict | unless the gateway takes over the settings of the network: `retune_gateway`, and `rebind` without `accept_gateway` |
| `POST /api/onboarding/repair` | unless case A with one entry in `target_macs` and `run_discover: false` |
| `POST /api/fw/start`, `POST /api/presets/download` | always |
| `POST /api/reload`, `/api/state/clear`, `/api/state/backups/<id>/restore` | always |

Everything else goes on. A search, a status query and a channel scan that are
running when a race is staged end early. Their results have `"stopped": true`
then and hold what was found until that moment. Without a timing system there is
no race, and nothing is refused.

The source is `RaceLink_Host/racelink/web/race_rules.py`.

## Common shapes

### Task snapshot

Returned by every route that starts a task-manager job (under the
`task` key) and by `GET /api/task`. Source:
`RaceLink_Host/racelink/web/tasks.py`.

```jsonc
{
  "id": 42,                    // monotonic, per-process
  "name": "discover",          // see "task names" below
  "state": "running",          // running | done | error
  "started_ts": 1714498220.13,
  "ended_ts": null,            // unix ts when state became done/error
  "meta": { /* task-specific; see per-task notes */ },
  "rx_replies": 0,
  "rx_window_events": 0,
  "rx_count_delta_total": 0,
  "last_error": null,          // string when state="error"
  "result": null,              // task return value when state="done"
  "waits": [                   // what the task waits for now, one entry per gateway
    {
      "gateway_id": "AA:BB:CC:DD:EE:FF",
      "kind": "search",        // search | status | reply | restart, see below
      "round": 2, "rounds": 3, // how often the question has been sent, at most
      "answered": 5,           // different devices so far
      "expected": null,        // how many can answer, where that is known
      "window_s": 0.6,         // length of the current wait
      "remaining_s": 0.42,     // left of it when the snapshot was made
      "done": false
    }
  ]
}
```

`window_s` and `remaining_s` are `null` while the question is being sent and
when nothing is left to wait for on that gateway. The task is over when its
`state` says so, not when `remaining_s` is 0.

| `kind` | What the host waits for |
|---|---|
| `search` | Devices that answer a search. The question is repeated until no further device answers. Every answer starts the wait again. |
| `status` | Status of the known devices, `expected` of them. Every answer starts the wait again. In round 2 the missing ones are asked one by one. |
| `reply` | The answer of one device to one message. A round is an attempt. |
| `restart` | A fixed time in which a gateway or devices restart. |

A task with steps has them in `meta`: `index` is the step that runs, counted
from 1, `total` how many there are, and `addr` or `mac` the device it is
about. `index` 0 means that no step has begun. `channel_scan` counts from 0.
A task can end before the last step, when the remaining ones are not needed.
The step `verification` of a channel change has `wanted` and `found`: how many
devices the host looks for, and how many the rounds so far have found.

Task `name` values currently emitted by the API:
`discover`, `status`, `bulk_set_group`, `force_groups`, `transfer_groups`,
`special_config`, `presets_download`, `fwupdate`, `channel_scan`,
`rf_migration`, `migrate_groups_to_network`, `clear_master_persist`,
`onboarding_case_b`, `onboarding_case_c`.

### Gateway readiness snapshot

Returned by `/api/gateway` and as the `gateway` field of `/api/master`.
Source: `_gateway_status()` in `api.py` + `Controller.gateway_status`.

```jsonc
{
  "ready": true,
  "last_error": null,         // string | null
  "failure_count": 0
  // additional fields when the controller's getter is wired:
  // port, baud, state, etc.
}
```

### Master snapshot

Source: `MasterState.snapshot()` in
`RaceLink_Host/racelink/web/sse.py`.

```jsonc
{
  "state": "IDLE",            // mirrored from gateway EV_STATE_*
  "state_byte": 0,
  "state_metadata_ms": 0,
  "last_event": "CONTROL_SENT",
  "last_event_ts": 1714498220.13,
  "last_error": null,
  "gateway_version": "1.0.0",     // null: before 1.0.0, or see the state
  "gateway_version_state": "ok"   // see "Versions" below; null: no gateway attached
}
```

### Versions

Devices and gateways have a version and a state beside it, which compares the
first two numbers with those of the host. See
[Which versions fit together](../versioning.md#which-versions-fit-together).

| State | Meaning |
|---|---|
| `ok` | made for this host |
| `older` | made for an older host. The version is `null` before 1.0.0 |
| `newer` | made for a newer host |
| `unknown` | nothing reported yet, the version is `null` |

### Device row

Returned by `/api/devices` and inside the `master` blob. Source:
`serialize_device()` in `RaceLink_Host/racelink/web/dto.py`.

```jsonc
{
  "addr": "AABBCC",            // MAC suffix (last 3 bytes hex)
  "name": "Pit-1",
  "dev_type": 2,               // see GLOSSARY § "Capability"
  "dev_type_name": "RL_Node_v4_S3",
  "dev_type_caps": ["WLED"],
  "caps": 2,
  "groupId": 1,
  "group_pending": false,      // true: the node has not confirmed groupId yet
  "foreign_group": null,       // the number the node itself has, if no group here has it
  "unconfirmed": [],           // of "flags", "effectId", "brightness": sent, not reported by the node since
  "dimmed": false,             // by a global fade; null: not known until the next status
  "flags": 0,
  "configByte": 0,
  "presetId": 3,
  "effectId": 0,
  "brightness": 200,
  "specials": { /* per-capability */ },
  "voltage_mV": 4012,
  "node_rssi": -67,
  "node_snr": 8,
  "host_rssi": -69,
  "host_snr": 7,
  "version": "1.0",            // first two numbers of the firmware release, or null
  "version_state": "ok",       // see "Versions" above
  "last_seen_ts": 1714498220.13,
  "last_ack": null,
  "online": true
}
```

### Group row

Returned by `/api/groups`.

```jsonc
{
  "id": 0,
  "name": "Unconfigured",
  "static": false,            // true for system groups (e.g. group 0)
  "dev_type": 0,              // capability filter (0 = mixed)
  "device_count": 3,
  "caps_in_group": { "WLED": 3, "STARTBLOCK": 0 },
  "lap_pct": null             // position on the lap in percent, or null
}
```

---

## Health & state

### `GET /api/health`

Cheap liveness probe used by the WebUI's auto-reconnect loop.

**Response 200**:

```jsonc
{ "ok": true, "ts": 1714498220.13, "phase": "ready" }
```

`phase` is `"booting"` until the controller finishes
startup, then `"ready"`.

### `GET /api/master`

Full master snapshot (state mirror, in-flight task, gateway status).

**Response 200**:

```jsonc
{
  "ok": true,
  "master":  <master snapshot>,
  "task":    <task snapshot> | null,
  "gateway": <gateway snapshot>
}
```

### `GET /api/task`

Current in-flight task only. Returns `null` for the `task` field when
no task has run yet; otherwise the most recent snapshot (running, done,
or error).

**Response 200**: `{ "ok": true, "task": <task snapshot> | null }`

### `POST /api/task/cancel`

Ask the running task to stop. Only two tasks can: a firmware update finishes
the device it is at and leaves out the rest, a preset download stops before it
fetches the file. All others go on to their end. The result has
`"cancelled": true` if the task has stopped early.

**Request body**: ignored.

**Response 200**: `{ "ok": true, "task": <task snapshot> }`. If no task is
running: `{ "ok": false, "error": "no task running" }`, also with 200.

### `GET /api/gateway`

The state of the connection as a whole. For single gateways see
[`GET /api/gateways`](#get-apigateways).

**Response 200**: `{ "ok": true, "gateway": <gateway snapshot> }`

### `POST /api/gateway/retry`

Retry the gateway connection (port reopen + state reset).

**Request body**: ignored.

**Response 200**: `{ "ok": <bool>, "gateway": <gateway snapshot> }` —
`ok` mirrors `gateway.ready`.

### `POST /api/gateway/query-state`

Send `GW_CMD_STATE_REQUEST`; await the matching `EV_STATE_REPORT`;
return the resolved state. Used by the master-pill ↻ refresh button.
Bounded by a ~500 ms timeout so a stalled gateway doesn't block the
WebUI thread. It asks one gateway; for all of them see
[`POST /api/gateways/query-state`](#post-apigatewaysquery-state).

**Request body**: ignored.

**Response 200** (gateway available):
```jsonc
{
  "ok": true,
  "state": "IDLE",
  "state_byte": 0,
  "state_metadata_ms": 0
}
```

**Response 503** (gateway service unavailable):
```jsonc
{
  "ok": false,
  "state": "UNKNOWN",
  "state_byte": 255,
  "state_metadata_ms": 0,
  "error": "gateway_service unavailable"
}
```

### `GET /api/options`

Returns the WLED-preset dropdown options for the WebUI's
`<select>` widgets.

**Response 200**: `{ "ok": true, "presets": [{"value": "...", "label": "..."}] }`

---

## Devices

### `GET /api/devices`

**Response 200**: `{ "ok": true, "devices": [<device row>, ...] }`

### `POST /api/discover`

Search for devices. The search is a broadcast, repeated until no further device
answers (three times at most); `discoveryGroup` decides who answers it.

**Request body**, all fields optional:
```jsonc
{
  "discoveryGroup": 0,        // 0 (default): devices without a group
                              // 1..254: the devices of that group
                              // 255 or "all": every device
  "targetGroupId": 1,         // put the devices that answer in this group;
                              // default 0: assign nothing
  "newGroupName":  "Pit-A"    // create a group and use it as the target
}
```

A group is in one network. A target with devices takes only those of its
network, an empty one takes the devices that answer if they are all in the same
network, otherwise none. With `newGroupName` every further network gets a group
of its own, named `Pit-A (Start)`.

`targetGroupId: 0` assigns nothing. To take devices out of their group use
[`POST /api/devices/update-meta`](#post-apidevicesupdate-meta) with
`groupId: 0`. The WebUI does not use a target: it searches first and assigns
the devices picked from the result.

**Response 200** (task started):
```jsonc
{ "ok": true, "task": <task snapshot> }
```

The task ends when the groups it sends to known devices are confirmed, or
have failed. Its result:

```jsonc
{
  "found": 3,
  "summary": "3 devices answered",
  "nodes": [
    {
      "addr": "90706926CA18",
      "name": "Gate 2",
      "network_id": "…",
      "known": true,          // the host knew it before the search
      "reported": 0,          // the group the device has reported
      "group_before": 12,     // its group in the host; null for a new device
      "group": 12,            // and after the search
      "outcome": "set",
      "left_out": false       // true: not put into the target group, because
                              // it is in another network
    }
  ],
  "discoveryGroup": "all",    // or the number
  "createdGroupId": null,     // the group created for newGroupName
  "createdGroupIds": [],      // and those for further networks
  "targetGroupId": null,
  "stopped": false            // true: a race has begun, the search ended early
}
```

| `outcome` | Meaning |
|---|---|
| `unchanged` | The device is in the group it has reported, as before. |
| `joined` | It is listed in the group it has reported, and was not before. |
| `set` | It was sent `group`, and has confirmed it. |
| `not_confirmed` | It was sent `group` and has not confirmed it. The device row has `group_pending: true`. |
| `not_sent` | It was not sent `group` yet, and gets it when it answers next. The device row has `group_pending: true`. |
| `no_such_group` | No group has the number it reported. Nothing was changed, and `foreign_group` in the device row is that number. |

**Response 409** if a task is already running.

### `POST /api/status`

Run a fleet status poll. `selection`/`macs` and `groupId` are mutually
exclusive — when both are absent, the broadcast group filter (`255`)
is used.

**Request body**:
```jsonc
{
  "selection": ["AABBCC", "DDEEFF"],   // optional; alias: "macs"
  "groupId": 1                          // optional
}
```

**Response 200** (task started):
```jsonc
{ "ok": true, "task": <task snapshot> }
```

Task result: `{ "updated": <int>, "groupId": <int|null>, "selectionCount": <int>,
"stopped": <bool> }`. After `"stopped": true` a device that has not answered keeps
the state it had.

### `POST /api/devices/update-meta`

Bulk rename / regroup. Two paths:

* **Pure rename** (no `groupId` field, single MAC, `name` set):
  synchronous, no RF I/O. Returns the result inline.
* **Group change** (`groupId` set): wrapped in a TaskManager job
  named `bulk_set_group`. Already-offline devices skip the SET_GROUP
  wire send. They get the group when they report that they have none,
  which is at their next start.

**Request body**:
```jsonc
{
  "macs":    ["AABBCC", "DDEEFF"],
  "groupId": 2,                         // optional; triggers async path when present
  "name":    "Pit-1"                    // optional
}
```

**Response 200, sync**:
```jsonc
{
  "ok": true,
  "changed": 1,
  "skipped_offline": 0,
  "timed_out": 0,
  "total": 1
}
```

**Response 200, async**: `{ "ok": true, "task": <task snapshot> }`.
Task `meta` carries `{stage, index, total, addr, groupId, message}`.

### `POST /api/devices/control`

Send `OPC_CONTROL` to a group or to a list of devices.

**Request body**:
```jsonc
{
  "macs":      ["AABBCC"],     // EITHER macs (per-device unicast)
  "groupId":   1,               //  OR groupId (broadcast within group)
  "flags":     0,
  "presetId":  3,
  "brightness": 200
}
```

* Exactly one of `macs` / `groupId` must be present (else 400).
* `flags`, `presetId`, `brightness` are required (else 400).
* For body field semantics see Glossary § "Flags byte" and
  [Wire protocol](wire-protocol.md) § "P_Preset".

**Response 200**:
```jsonc
{
  "ok": true,
  "changed": 1                  // # of messages the gateway has sent (0
                                //   when it is offline or refused them)
}
```

### `POST /api/devices/indicate`

Trigger an `OPC_INDICATE` overlay on one or more devices —
operator-facing flow is the "Locate" / device-name click in the
WebUI ([WebUI Overview](../RaceLink_Host/webui-overview.md)). The
indicator is rendered as a frame-buffer overlay on each receiver
and auto-restores when `duration_sec` expires; the underlying
effect is not disturbed (see
[wire-protocol § `P_Indicate`](wire-protocol.md#p_indicate-status-indicator-overlay-opc_indicate-2-b-fixed)).

**Route name** intentionally uses *indicate* (matching the wire
opcode `OPC_INDICATE`). *identify* is reserved for the
RF-discovery opcode `OPC_DEVICES`; the operator-facing button
label is "Locate".

**Request body**:
```jsonc
{
  "macs":            ["AABBCC"], // non-empty list of MAC suffixes (12-char hex accepted; last 3 bytes used)
  "indicator_type":  4,           // optional; default = IDENTIFY (4). See racelink_indicators.h / IndicatorType.
  "duration_sec":    5            // optional; default = 5. Clamped to 0..255. 0 = cancel running indicator.
}
```

**Response 200**:
```jsonc
{
  "ok":     true,
  "count":  1,                    // devices the message was sent to; none of them confirms it
  "failed": [                     // the others
    { "mac": "AABBCCDDEEFF", "error": "no gateway for this device, nothing was sent" }
  ]
}
```

**Errors**: 400 (`macs` missing or not a non-empty list,
`indicator_type` / `duration_sec` not coercible to int); 503
(`control_service` unavailable, e.g. plugin not yet bound).

### `GET /api/devices/<mac>/rf_config`

Ask a device for the radio settings it runs on. `<mac>` is the full address,
12 hex digits.

**Response 200**: `{ "ok": true, "rf_config": { ... } }`, the fields as for
[a gateway](#get-apigatewaysident_macrf_config).

**Errors**: 400 (address), 404 (unknown device), 504 (no answer).

### `POST /api/devices/<mac>/rf_config`

Give one device other radio settings. It confirms, stores them and restarts.
Its network does not change, so the host does not reach it afterwards unless
the gateway changes, too. To move a network or a group use
[`migrate`](#post-apinetworksidmigrate) or
[`migrate-network`](#post-apigroupsmigrate-network).

**Request body**: `{ "rf_config": { ... } }`, all seven fields.

**Response 200**: `{ "ok": true, "ack_status": 0 }`

**Errors**: 400 (fields missing, or `ack_status` with the reason why the device
refuses the values), 404 (unknown device), 504 (no answer).

### `GET /api/specials`

**Response 200**: `{ "ok": true, "specials": <SpecialsService config> }` —
shape is the per-capability "specials" form schema. See
`RaceLink_Host/racelink/services/specials_service.py`.

### `POST /api/specials/config`

Send an `OPC_CONFIG` packet that updates a single per-device
**property** (e.g. WLED FPS, ABL max mA, segment geometry,
STARTBLOCK slot count). Wrapped in a TaskManager job.

**Request body**:
```jsonc
{
  "mac":   "AABBCC",
  "key":   "wled_fps",          // capability-specific knob name
  "value": 60                    // scalar integer OR
                                  //   { "start": 0, "stop": 18 } for
                                  //   uint16-pair shapes (segment geometry)
}
```

The `key` → `option` byte mapping is resolved by `SpecialsService`.
The host packs `value` into `data0..3` per the schema's `bytes` /
`shape` fields (see
[`opcodes.md` §"Properties vs Methods"](opcodes.md#properties-vs-methods)).

**Response 200**: `{ "ok": true, "task": <task snapshot> }`.

Task `meta` carries `{mac, key, message}`. The task itself waits for
ACK, 1.5 s for each of up to three attempts; on ACK it updates the in-memory `specials`
dict and persists with scope `DEVICE_SPECIALS`. The ACK is the
device's persistence confirmation — the route does **not** issue
a follow-up `OPC_GET_CONFIG` after the write.

### `POST /api/specials/action`

Trigger a one-shot per-device action (e.g. a startblock identify
beep). Synchronous.

`startblock_control` waits for the start block and returns details as `result`.
Their field `problem` is `null`, or says why the pilots are not shown, for example
`"no confirmation from Start 2 for slot 1"`. `ok` is `true` in both cases:
the message was sent. `wled_reset_overrides` waits for the answer too, and ends
with an error without one. Presets are sent without waiting, they have no answer.

**Request body**:
```jsonc
{
  "mac":      "AABBCC",
  "function": "startblock_control",   // capability-specific function key
  "params":   { /* per-function */ }   // optional
}
```

**Response 200**:
```jsonc
{
  "ok": true,
  "result":  <comm-handler return value>,
  "function": "startblock_control",
  "params":   { /* coerced */ }
}
```

**Errors**: 400 (missing/invalid mac/function, broadcast not allowed,
unsupported function, params coercion failed); 404 (device not found);
500 (action failed).

### `POST /api/specials/get`

Read one per-device **property** live from the device via
`OPC_GET_CONFIG`. Used by the Device Options dialog when it opens
to populate each row's "device value" badge.

**Request body**:
```jsonc
{ "mac": "AABBCC", "key": "wled_fps" }
```

The `key` → `option` byte mapping is resolved by `SpecialsService`;
sending a key that maps to a method-class option (e.g. `0x0F`)
returns no reply and the route reports `{"ok": false,
"error": "timeout"}`.

**Response 200 (success)**:
```jsonc
{
  "ok": true,
  "mac": "AABBCC",
  "key": "wled_fps",
  "value": 60                          // scalar OR
                                        // { "start": 0, "stop": 18 } for
                                        // uint16-pair shapes
}
```

**Response 200 (timeout / no reply)**:
```jsonc
{ "ok": false, "mac": "AABBCC", "key": "wled_fps", "error": "timeout" }
```

**Errors**: 400 (missing/invalid mac/key, broadcast not allowed,
option not readable); 404 (device not found); 500 (controller
missing the read service — should not occur on a healthy build).

Bypasses the global TaskManager gate so the dialog can fire
several reads in quick succession during its open pass without
blocking other operator actions.

### `POST /api/specials/config/import`

Adopt the device's reported value into the host's
`dev.specials[<key>]` **without** sending an `OPC_CONFIG` packet.
Used by the Device Options dialog's "Import device" button when
the operator chooses to accept the device-side value rather than
push the host-side value to the device.

**Request body**:
```jsonc
{
  "mac":   "AABBCC",
  "key":   "wled_fps",
  "value": 60                          // matches the option's scalar/pair shape
}
```

**Response 200**:
```jsonc
{
  "ok": true,
  "mac": "AABBCC",
  "key": "wled_fps",
  "value": 60,
  "written": ["wled_fps"]              // flat keys actually persisted
                                        // (two for uint16-pair shapes)
}
```

**Errors**: 400 (missing fields, option not supported, value
validation failed); 404 (device not found).

### `GET /api/node-config/schema`

The settings [`POST /api/config`](#post-apiconfig) can send, with the texts of
the WebUI.

**Response 200**:
```jsonc
{
  "ok": true,
  "schema": {
    "bits": [ { "bit": 0, "label": "MAC filter" }, ... ],   // of configByte
    "commands": [
      { "value": "0x01:1", "option": 1, "data0": 1, "label": "MAC filter enabled" },
      { "value": "0x81:1", "option": 129, "data0": 1, "label": "Reboot node",
        "destructive": { "message": "..." } }               // ask first
    ]
  }
}
```

### `POST /api/config`

Send a raw `OPC_CONFIG` packet to a single device. Lower-level than
`/api/specials/config` — the client is responsible for the
`option` byte and four data bytes; no host-side state mirror is
updated.

**Request body**:
```jsonc
{
  "mac":   "AABBCC",            // alias: "macs": ["AABBCC"] (must be exactly 1)
  "option": 1,                   // see wire-protocol.md § "P_Config"
  "data0": 0, "data1": 0, "data2": 0, "data3": 0   // optional, default 0
}
```

`option` must be one of `{0x01, 0x02, 0x03, 0x04, 0x81}` (else 400).
Broadcast (`mac == "FFFFFF"`) is rejected (else 400).

**Response 200**:
```jsonc
{
  "ok": true, "sent": 1, "recv3": "AABBCC", "option": 1,
  "data0": 0, "data1": 0, "data2": 0, "data3": 0
}
```

The gateway has sent the message. Whether the device received it is not
checked; no ACK is awaited here.

**Errors**: 502 with `{"ok": false, "error": "..."}` when the message
was not sent: the gateway refused it or did not confirm it, or no
gateway is attached for the device.

Option `0x02` (*Forget master MAC*) takes several confirmed messages, so it
runs as the task `forget_master`, and the answer is
`{ "ok": true, "task": <task snapshot> }`. The task ends with an error if the
device has not confirmed; the text says what state it is in. A device the host
does not know is refused (404). `0x80`, which hosts up to v0.1.9 used without
effect, does the same.

---

## Groups

### `GET /api/groups`

**Response 200**:
```jsonc
{
  "ok": true,
  "groups":   [ <group row>, ... ],
  "slots":    18,            // one more than the highest number, free ones included
  "reserved": [],            // numbers of static groups that are not listed
  "revision": "53fdf2dd"     // changes when a number stands for another group
}
```

The synthetic group `id=0` ("Unconfigured") is always included. The
legacy "All WLED Nodes" entry is filtered out. A number below `slots` that
is neither listed nor reserved is free: its group was deleted.

### `POST /api/groups/create`

**Request body**:
```jsonc
{
  "name":     "Track-A",
  "dev_type": 0                  // optional; 0 = mixed; alias: "device_type"
}
```

The group gets the number after the last one. Free numbers are not taken.

**Response 200**: `{ "ok": true, "id": <new gid> }`.

**Errors**: 400 (`name` empty/missing or
[reserved](#reserved-group-names), or no number left: 254 is the last one).

#### Reserved group names

*Unconfigured*, *All WLED Nodes* and *All WLED Devices*, in any case. The
host gives them a meaning of its own.

### `POST /api/groups/rename`

**Request body**:
```jsonc
{ "id": 2, "name": "New name" }
```

`id` validated by `require_int(label="group id")`.

**Response 200**: `{ "ok": true }`. **Errors**: 400 (missing id, invalid
group id, static group, [reserved name](#reserved-group-names)).

### `POST /api/groups/delete`

Delete one group. Its number stays free, all other groups keep theirs. Its
devices go to `groupId=0`. The scene steps that target it are marked as
[`deleted`](scene-format.md#target-discriminator) and send nothing.

**Request body**: `{ "id": 2, "revision": "53fdf2dd" }`. `revision` is
optional, see [`resort`](#post-apigroupsresort).

**Response 200** and **errors**: as for
[`resort`](#post-apigroupsresort). In addition `moved_devices` (same as
`devices_changed`), `renumbered_devices` (always 0) and `renumbered_scenes`
(same as `scenes_changed`) from the time when the groups behind the deleted
one moved up.

### `POST /api/groups/resort`

Give groups other numbers and delete groups, all in one step.

**Request body**:
```jsonc
{
  "order":  [0, 3, 1, null, 4],     // index = new number, value = present one
  "delete": [2],                    // optional
  "carry_scene_references": true,   // optional; default true
  "revision": "53fdf2dd"            // optional; from GET /api/groups
}
```

* `null` in `order` leaves a number free. Without `null` all gaps are closed.
* Every group appears exactly once, in `order` or in `delete`. Group 0 and
  static groups keep their number and may be given as `null`.
* Scenes follow their groups; a deleted group becomes 0, marked as
  [`deleted`](scene-format.md#target-discriminator). With
  `carry_scene_references: false` they keep their numbers.

**Response 200**:
```jsonc
{
  "ok": true,
  "mapping": { "1": 2, "2": 0, "3": 1 },  // present -> new number, only changes
  "deleted": [2],
  "scenes_changed": 2,
  "devices_changed": 5,
  "devices_offline": 1,       // of these; they get the number when they answer
  "task": <task snapshot>     // null: no device that is online is concerned
}
```

The devices are told in a TaskManager job named `transfer_groups`, one
SET_GROUP per device. Its result has `{changed, skipped_offline, timed_out,
total}`. No scene starts until it has finished. A device that could not be
told has `group_pending: true` in its [row](#device-row) until it confirms
the number.

**Errors**, nothing is changed then:

* 400: invalid order, unknown or static group, more than 254 numbers.
* 409: a scene or another task is running, or the groups are not those of
  `revision` any more (`detail.code` is `stale_revision`).
* 500: the scenes could not be saved.

### `POST /api/groups/force`

Re-broadcast every device's stored `groupId` to the network
(SET_GROUP per device). Wrapped in a TaskManager job named
`force_groups`.

**Request body**:
```jsonc
{ "skipOffline": false }    // optional; default false
```

* `skipOffline=false` (default): pushes SET_GROUP to *every* device,
  including offline ones — the operator's "re-sync ALL" semantic.
* `skipOffline=true`: skips offline devices. They get their group at
  their next start, or, if it was changed while they were out of reach,
  when they answer the next status query.

**Response 200**: `{ "ok": true, "task": <task snapshot> }`.
Task `meta` carries `{stage, index, total, addr, message, skipOffline}`.

### `POST /api/groups/lap-positions`

Store where groups stand on the lap, for
[track effects](../glossary.md#track-effect) on a part of the lap. There
is no control for this in the WebUI.

**Request body**: group ids with their position in percent, 0 (at
start/finish) up to but not including 100. `null` clears a position.
Groups that are not named keep theirs.
```jsonc
{ "positions": { "1": 0, "2": 37.5, "5": null } }
```

As long as no group has a position, all groups with devices count as
evenly spaced in the order of their ids. As soon as one has a position,
only groups with a position belong to the track.

**Response 200**: `{ "ok": true }`.

**Errors**: 400 (`positions` missing or empty, invalid or static group,
position out of range). Nothing is changed then.

---

## Networks & channels

For what the operator sees, see the
[Multi-Network operator guide](../RaceLink_Host/multi-network.md). This
section covers the networks, the radio channels and the gateways.

### `GET /api/networks`

**Response 200**:
```jsonc
{
  "ok": true,
  "default_network_id": "...",
  "networks": [
    {
      "id": "...",
      "name": "Pit-Lane",
      "kind": "rf",               // or "ethernet"
      "gateway_mac": "...",
      "region": "EU868",
      "channel_id": 2,            // null = not a channel of the table ("Custom")
      "rf_config": { ... },       // the P_RfConfig fields, or null
      "retired_channel": false,   // true = runs on a frequency that is no longer offered
      "eth_config": null,
      "created_ts": 1754000000,
      "live": { ... },            // master snapshot of this network, or null
      "device_impact": { ... }    // devices that would not accept another gateway
    }
  ]
}
```

`rf_config` is what the gateway and the nodes run on. `channel_id` is a
label for it: the host corrects it, or sets it to `null`, whenever it does
not match the settings.

### `POST /api/networks`

Create an [Ethernet network](../RaceLink_Host/ethernet-networks.md). The host
can reach its nodes right away. A radio network belongs to a gateway and is
created with [`resolve`](#post-apigatewaysident_macresolve).

**Request body**:
```jsonc
{
  "name": "Pit Lane",
  "kind": "ethernet",                      // the only one possible here
  "node_port": 5078,                       // optional, these are the defaults
  "host_port": 5079,
  "bind_host": "0.0.0.0",
  "broadcast_host": "255.255.255.255"
}
```

**Response 200**: `{ "ok": true, "network": <network row without live and device_impact> }`

**Errors**: 400 (`name` missing, other `kind`).

### `PUT /api/networks/<id>`

Change the stored network. This sends nothing to devices. While its gateway is
attached, move a network with
[`migrate`](#post-apinetworksidmigrate), so that it does not differ from it.

**Request body** (all fields optional):
```jsonc
{
  "name": "Pit-Lane",
  "region": "EU868",
  "channel_id": 2,        // also sets rf_config from the channel table
  "rf_config": { ... }    // raw values; take precedence over channel_id
}
```

Send only the fields that should change. To rename a network, send `name`
alone: a `channel_id` always sets the frequency that the number has now.

**Errors**: 400 (empty name, unknown region or channel), 404 (unknown
network). Too close to another network is 400 with `detail.code`
`rf_separation`.

### `DELETE /api/networks/<id>`

Delete a network that is not used any more. Its gateway is not changed; it
then belongs to no network.

**Response 200**: `{ "ok": true, "deleted_id": "..." }`

**Errors**: 404 (unknown network) and 400:

* It is the last network.
* `detail.code` `devices_attached`: devices still belong to it. `error` says
  how many, `detail.device_macs` names up to eight.
* `detail.code` `groups_attached`: groups still belong to it, up to eight
  names in `detail.group_names`.

### `POST /api/networks/<id>/migrate`

Move a network to other radio settings: its devices first, then its gateway.
Runs as the task `rf_migration`, see
[Multi-Network](../RaceLink_Host/multi-network.md#devices-that-do-not-answer).

**Request body**:
```jsonc
{
  "channel_id": 3,               // a channel of the table, with "region" if that
                                 // changes, too
  "target_rf_config": { ... },   // or raw values: the P_RfConfig fields
  "stop_if_missing": true,       // optional, default false: change nothing if a
                                 // known device does not answer
  "force_offline":   false       // optional: also send to devices that do not answer
}
```

The task first asks on the present channel who is there. If `stop_if_missing`
ends it, its result has `"ok": false`, `"stage": "missing"` and the MACs in
`missing`. Without it the change goes on, and `missing` still names them. The
stored network changes when the gateway has taken the new settings.

**Errors**: 400 (unknown channel, or too close to another network), 404
(unknown network).

### `POST /api/networks/<id>/clear-master-persist`

Release the devices of a network from the gateway they have stored
(*MAC filter persist*), before the network gets another gateway. This needs
the present gateway: a device that does not answer keeps its gateway. See
[WLED master pairing](../RaceLink_WLED/master-pairing.md).

**Request body**: `{ "forget_master": false }` (optional). A released device
still listens only to its gateway until it restarts. With `true` it forgets
the gateway at once and waits for a new one to find it.

Task-manager job `clear_master_persist`. Its result:
```jsonc
{
  "cleared": ["AABBCCDDEEFF"],
  "skipped": [{ "mac": "...", "reason": "..." }],   // did not answer
  "failed":  [{ "mac": "...", "error": "..." }],
  "forget_master": false
}
```

A network without devices is answered at once, with empty lists, `message` and
no `task`.

**Errors**: 404 (unknown network).

### `POST /api/groups/migrate-network`

Move groups with all their devices to another network.

**Request body**:
```jsonc
{
  "group_ids": [3, 4],
  "target_network_id": "...",
  "offline_mode": "block"     // optional: block (default) | skip | force
}
```

| `offline_mode` | Devices that are offline |
|---|---|
| `block` | Nothing starts. 400 with `detail.code` `offline_block` and all of them in `detail.offline_macs` |
| `skip` | belong to the new network in the host, but are not told |
| `force` | are told like all others |

The groups and their devices belong to the new network afterwards, also those
that could not be told. These still are on the old channel. The task
`migrate_groups_to_network` lists them in `stranded` of its result; its
`per_device` has one row for each device and `groups_flipped` the groups. How
to get them back: [Channel Scan](../RaceLink_Host/multi-network.md#channel-scan-stranded-device-recovery).

**Errors**: 400 (no groups, no target, offline devices, or one of the networks
is an Ethernet network and the other is not), 404 (unknown group).

### `POST /api/onboarding/repair`

The cases A, B and C of the
[Pair Assistant](../RaceLink_Host/multi-network.md#setup-change-assistant).

**Request body**:
```jsonc
{
  "case": "B",
  "params": {
    "network_id":    "...",       // B and C: whose gateway does it. Required
                                  // when more than one gateway is attached
    "old_rf_config": { ... },     // B
    "new_rf_config": { ... },     // B
    "device_rf_config": { ... },  // C
    "target_macs":   null         // A and B, optional: only these devices
  }
}
```

A answers with `{ "ok": <bool>, "result": {...} }`. B and C run as the tasks
`onboarding_case_b` and `onboarding_case_c`. In their result, `error` says why
the host has refused or stopped, `stranded` lists the devices of the network
that do not answer with the new settings, and `unknown` (B) those that answered
with the old settings but belong to another network or are new. These were not
changed.

**Errors**: 400 (`network_id` missing with several gateways, unknown, or
without a gateway).

### `GET /api/channels`

The [channel table](channels.md).

**Response 200**:
```jsonc
{
  "ok": true,
  "regions": {
    "EU868": [
      { "id": 1, "name": "Default", "freq_hz": 867700000, ...,
        "occupied_by": [{ "id": "...", "name": "Pit-Lane" }] }
    ],
    "US915": [ ... ]
  },
  "retired": {                // frequencies that are no longer offered
    "EU868": [{ "name": "Alt-2", "freq_hz": 868700000, ... }],
    "US915": []
  }
}
```

`retired` entries have no `id`. They serve to find and move devices that
still use one, and are not a choice for a network.

### `GET /api/gateways`

The attached gateways and whether they fit their network.

**Response 200**:
```jsonc
{
  "ok": true,
  "gateways": [
    {
      "ident_mac": "AA:BB:CC:DD:EE:FF",
      "state": "conflict",            // pending | bound | conflict | unbound
      "network_id": "...",            // null: belongs to no network
      "network_name": "Track",
      "rf_config_actual":   { ... },  // what the gateway runs on
      "rf_config_expected": { ... },  // what is stored for the network
      "conflict_fields": ["freq_hz"], // where the two differ
      "migration_pending": false,
      "last_evaluated_ts": 1754000000.0,
      "token": "...",                 // for resolve
      "version": "1.0.0",             // release of the gateway, or null
      "version_state": "ok"           // see "Versions"; null for an Ethernet network
    }
  ]
}
```

| `state` | Meaning |
|---|---|
| `pending` | not compared yet |
| `bound` | runs on the settings of its network |
| `conflict` | belongs to a network, but runs on other settings |
| `unbound` | belongs to no network |

An Ethernet network has a row as well. Its `ident_mac` is `ETH:<network id>`,
it has `"kind": "ethernet"` and is always `bound`.

### `POST /api/gateways/<ident_mac>/resolve`

Answer a `conflict` or give an `unbound` gateway a network. What the choices
mean for the devices is explained in
[Multi-Network](../RaceLink_Host/multi-network.md).

**Request body**:
```jsonc
{
  "action": "retune_gateway",
  "params": { "token": "...", ... }
}
```

`token` is that of the row or event the decision is based on. If the gateway
has been compared again since, the request is refused. Without a `token` this
is not checked.

| `action` | Possible in | What happens |
|---|---|---|
| `retune_gateway` | conflict | The gateway gets the settings of the network and restarts. No message to devices |
| `accept_gateway` | conflict | The network takes over the settings of the gateway. Devices on the old settings are not reached any more |
| `accept_host` | conflict | The gateway and the devices of the network move to the settings of the network, as the task `rf_migration`. Optional: `stop_if_missing`, see [`migrate`](#post-apinetworksidmigrate) |
| `create_network` | conflict, unbound | A new network for this gateway: `name`, `region` (default `EU868`), `channel_id`. Without `channel_id` it takes the settings the gateway has |
| `rebind` | conflict, unbound | The gateway gets the existing network `network_id`. `on_mismatch` says what happens if the settings differ: `ask` (default, leads to a conflict), `retune_gateway` or `accept_gateway` |

**Response 200**: `ok`, the new `state` and `token`. Depending on the action
also `network_id`, `rf_config`, `rebooting` (the gateway restarts),
`conflict_fields`, and for `accept_host` `migration_pending` and `task`.

**Errors**: 400 with the reason in `error`, among them an unknown gateway, an
old `token`, an action the state does not allow, an Ethernet network, and a
channel that another network uses.

### `GET /api/gateways/<ident_mac>/rf_config`

Ask a gateway for the radio settings it runs on.

**Response 200**:
```jsonc
{
  "ok": true,
  "reason": 0, "reason_name": "ok",
  "rf_config": {
    "freq_hz": 867700000,
    "bw_khz_x10": 1250,      // 125.0 kHz
    "sf": 7,
    "cr_den": 5,
    "sync_word": 18,
    "tx_power_dbm": 14,
    "preamble": 8
  }
}
```

**Errors**: 404 (no such gateway), 504 (no answer).

### `POST /api/gateways/<ident_mac>/rf_config`

Give a gateway other radio settings. Its devices do not follow, and the
network keeps its settings, so this usually leads to a `conflict`. To change
the channel of a network use [`migrate`](#post-apinetworksidmigrate).

**Request body**:
```jsonc
{
  "rf_config": { ... },   // all seven fields
  "persist": true         // optional; true: stored, the gateway restarts
                          // false: until the next restart
}
```

**Response 200**: as for `GET`. **Errors**: 400 (fields missing, or the
gateway refuses the values: `reason` says why), 404, 504 (no answer).

`GET` and `POST /api/gateway/rf_config` do the same for the first transport
the host has. With several gateways or an Ethernet network that can be the
wrong one, so use the address of the gateway.

### `POST /api/gateways/query-state`

Ask all gateways for their radio state, see
[`POST /api/gateway/query-state`](#post-apigatewayquery-state) for the fields.
Each row also has `ident_mac`. An Ethernet network is always `IDLE`.

**Response 200**: `{ "ok": true, "gateways": [ ... ] }`

### `POST /api/gateway/rediscover`

Look for gateways now, also for those whose search was given up.

**Request body**: ignored.

**Response 200**:
```jsonc
{
  "ok": true,
  "attached": 1,              // newly found
  "missing": [
    {
      "ident_mac": "AA:BB:CC:DD:EE:FF",
      "network_id": "...", "network_name": "Track",
      "next_retry_in_s": 4.2  // null: no further attempt is planned
    }
  ]
}
```

### `POST /api/gateway/cancel-reconnect`

Stop looking for a gateway that is missing.

**Request body**: `{ "ident_mac": "AA:BB:CC:DD:EE:FF" }`; without it, all that
are missing now.

**Response 200**: `{ "ok": true, "cancelled": ["..."], "missing": [ ... ] }`

### `POST /api/gateways/<ident_mac>/channel-scan`

Task-manager job, see
[Channel Scan](../RaceLink_Host/multi-network.md#channel-scan-stranded-device-recovery).

**Request body**:
```jsonc
{
  "region": "EU868",
  "channel_ids": [1, 2],      // optional; without it: all channels and the retired frequencies
  "identify_dwell_s": 2.0     // optional; wait for the first answer, 1 to 10
}
```

Values outside 1 to 10 are set to the nearest limit. Anything that is not a
number is answered with 400.

The task result has one row per scanned frequency in `channels_result`.
A row for a retired frequency has `"retired": true`, `"channel_id": null`
and the frequency as `channel_name`.

`stopped` is true if a race has ended the scan early; the row of the channel it
was on has `"error": "not finished"` then. `error` in the result is a text if the
gateway has not confirmed that it is back on its channel. Until it has, messages
to its network are not sent.

During the scan no message reaches the network of this gateway. A scene step
reports `not sent in network … (the gateway is on another channel at the
moment)`.

---

## Persistence

### `GET /api/state/backups`

The snapshots of the configuration, newest first. A snapshot holds devices,
groups, networks and scenes; RL presets are shared by all configurations.
`counts` in each row says how many. It has no `scenes` if the snapshot comes
from an older host. `POST /api/state/backups` (`{"label": "..."}`) makes one,
`DELETE /api/state/backups/<id>` deletes it.

### `POST /api/state/backups/<id>/restore`

Replace the configuration with a snapshot, after making one of the present
state. A snapshot without scenes leaves the present scenes as they are. They
may then address other groups than before.

**Errors**: 400 (unknown, or written by a newer host; `{"force": true}`
loads it all the same).

### `POST /api/state/clear`

Make a snapshot, then start with an empty configuration: no devices, groups or
scenes, and one network.

### `POST /api/save`

Manual save of the in-memory state (devices, groups, presets,
scenes) to disk.

**Request body**: ignored.

**Response 200**: `{ "ok": true }`. **Errors**: 500 (DB lock, disk
full, etc.) — body includes `"error": "<TypeName>: <message>"`.

### `POST /api/reload`

Re-load state from disk. Pushes a `FULL` SSE refresh on success.

**Request body**: ignored.

**Response 200**: `{ "ok": true }`. **Errors**: 500.

---

## Firmware uploads

### `POST /api/fw/upload`

Upload a firmware binary (multipart/form-data — *not* JSON).

**Form fields**:

| Field  | Type | Notes |
|---|---|---|
| `file` | binary | the firmware payload |
| `kind` | string | `"firmware"` or `"cfg"` |

**Response 200**:
```jsonc
{
  "ok": true,
  "file": {
    "id": "<opaque>", "kind": "firmware", "name": "wled.bin",
    "size": 1234567, "sha256": "...", "uploaded_ts": 1714498220.13
  }
}
```

`file.id` is later passed as `fwId` / `cfgId` in `POST /api/fw/start`.

**Errors**: 400 (validation: missing file, wrong kind, size, MIME).
409 if a task is running.

### `GET /api/fw/uploads`

**Response 200**: `{ "ok": true, "files": [<file info>, ...] }`.

### `POST /api/fw/start`

Start an OTA workflow. Wrapped in a TaskManager job named `fwupdate`.

**Request body**:
```jsonc
{
  "macs":          ["AABBCC", "DDEEFF"],   // required; non-empty
  "doFirmware":    true,                   // optional; default true
  "doPresets":     false,                  // optional; default false
  "doCfg":         false,                  // optional; default false
  "fwId":          "<from fw/upload>",     // required when doFirmware
  "presetsName":   "race-event.json",      // required when doPresets
  "cfgId":         "<from fw/upload>",     // required when doCfg
  "retries":       3,                      // optional; clamp 1..10
  "stopOnError":   false,                  // optional; default false
  "skipValidation": false,                 // optional; default false
  "wifi": {                                // see "WiFi sub-body" below
    "ssids":       ["WLED_RaceLink_AP"],
    "password":    "wled1234",
    "iface":       "wlan0",
    "bssid":       "",
    "timeoutS":    20,
    "otaPassword": "wledota",
    "hostWifiEnable": true,
    "hostWifiRestore": true
  },
  "baseUrl":       "http://4.3.2.1"        // optional; OTA targets default to wled.local
}
```

At least one of `doFirmware` / `doPresets` / `doCfg` must be true
(else 400). A `cfg.json` that is not from a RaceLink node is refused (400);
one from another type of board makes the device fail before anything is
uploaded, see
[Firmware updates](../RaceLink_Host/firmware-updates.md#a-cfgjson-only-for-the-same-type-of-board).
`skipValidation=true` is forwarded as
`skipValidation=1` in WLED's `/update` form, bypassing WLED's
release-name check — used when migrating between firmware forks.

**Response 200**: `{ "ok": true, "task": <task snapshot> }`. The
`fwupdate` task's `meta` carries the per-stage pointer
`{stage, index, total, retries, addr, attempt?, message, baseUrl}`
plus two §9 fields the WebUI's progress panel relies on:

* `macs: string[]` — the planned target list captured at Start. The
  dialog's re-entry path restores row identity from this verbatim, so
  a header re-entry shows the right rows even if the operator changed
  the device selection since.
* `deviceState: { [addr]: "queued" | "running" | "ok" | "error" }` —
  authoritative per-device row state, mutated as each device
  transitions through `RACELINK_AP_ON` → `WAIT_HTTP` → `UPLOAD_FW` →
  `DEVICE_DONE` (or `DEVICE_ERROR`). Each emit carries a fresh shallow
  copy so a slow SSE consumer cannot see a future mutation aliased into
  an earlier event.

The two new explicit terminal stages (`DEVICE_DONE`, `DEVICE_ERROR`)
fire immediately after each per-device terminal so a row flips to
`ok` / `error` without waiting for the next addr to advance.

#### WiFi sub-body shape

Resolved by `parse_wifi_options()` in `request_helpers.py`. All
fields are optional; any can also live at the body root with a
`wifi`-prefixed alias (`wifiSsid`, `wifiPassword`, `wifiIface`,
`wifiBssid`, `wifiTimeoutS`, `wifiOtaPassword`).

| Field | Type | Default | Notes |
|---|---|---|---|
| `ssids` | `string[]` | `["WLED_RaceLink_AP", "WLED-AP"]` | candidate APs (newer firmware first); singular `ssid` (comma-split) accepted for back-compat |
| `password` | `string` | `"wled1234"` | WLED AP password |
| `iface` | `string` | `"wlan0"` | host wireless interface |
| `bssid` | `string` | `""` | pin to a specific BSSID |
| `timeoutS` | `number` | `20` | overall scan+connect budget |
| `otaPassword` | `string` | `"wledota"` | WLED OTA password (for the auto-unlock POST on 401 from `/update`) |
| `hostWifiEnable` | `bool` | `true` | enable host's WiFi radio for the workflow |
| `hostWifiRestore` | `bool` | `true` | restore host's WiFi radio afterwards |

If the resolved SSID list is empty after normalisation, the route
returns 400 (the workflow has no AP to look for). The legacy
`connName` field is silently ignored.

---

## WLED preset files

### `POST /api/presets/upload`

Upload a `presets.json` from the operator's machine.
multipart/form-data; field `file`.

**Response 200**:
```jsonc
{
  "ok": true,
  "file":  { "name": "x.json", "size": 1234, "saved_ts": 1714498220.13 },
  "files": [<file info>, ...]
}
```

**Errors**: 400 (validation); 409 (busy).

### `GET /api/presets/list`

**Response 200**: `{ "ok": true, "files": [<file info>, ...], "current": "<name>" }`.

### `POST /api/presets/select`

Activate one of the uploaded preset files for the host's "current"
preset slot.

**Request body**: `{ "name": "race-event.json" }`.

**Response 200**: `{ "ok": true, "current": "race-event.json" }`.
**Errors**: 404 (file not found); 400 (parse failed); 409 (busy).

### `POST /api/presets/download`

Download a node's `presets.json` to the host. Wrapped in a
TaskManager job named `presets_download`. Same WiFi sub-body as
`/api/fw/start`.

**Request body**:
```jsonc
{
  "mac":     "AABBCC",
  "baseUrl": "http://4.3.2.1",     // optional
  "wifi":    { /* as above */ }
}
```

**Response 200**: `{ "ok": true, "task": <task snapshot> }`.
**Errors**: 400 (missing/invalid mac, empty SSID list); 409.

---

## RaceLink-native presets (RL presets)

RL presets are parameter snapshots applied via `OPC_CONTROL`.
See Glossary § "Preset" for the disambiguation between RL preset
and WLED preset.

### `GET /api/rl-presets`

**Response 200**: `{ "ok": true, "presets": [<RL preset>, ...] }`.

`<RL preset>` shape: `{key, label, params, flags, ...}` — see
`RaceLink_Host/racelink/services/rl_presets_service.py`.

### `GET /api/rl-presets/schema`

Return the 14-field editor schema with select-option generators
resolved (effects metadata, palette list, palette-color rules). The
WebUI's `ensureRlPresetUiSchema` consumes this.

**Response 200**: `{ "ok": true, "schema": <RL_PRESET_EDITOR_SCHEMA> }`.

### `POST /api/rl-presets`

Create an RL preset.

**Request body**:
```jsonc
{
  "label":  "Track sweep",
  "params": { /* per-effect */ },         // optional
  "flags":  0,                             // optional
  "key":    "track-sweep"                  // optional; auto-generated if omitted
}
```

**Response 200**: `{ "ok": true, "preset": <RL preset> }`.
**Errors**: 400 (missing/empty label, invalid params).

### `GET /api/rl-presets/<key>`

**Response 200**: `{ "ok": true, "preset": <RL preset> }`.
**Errors**: 404.

### `PUT /api/rl-presets/<key>`

Update an existing RL preset. All body fields are optional — pass
only what's changing.

**Request body**:
```jsonc
{ "label": "...", "params": {...}, "flags": 0 }
```

**Response 200**: `{ "ok": true, "preset": <RL preset> }`.
**Errors**: 400 (validation); 404.

### `DELETE /api/rl-presets/<key>`

**Response 200**: `{ "ok": true }`. **Errors**: 404.

### `POST /api/rl-presets/<key>/duplicate`

**Request body**: `{ "label": "Copy of …" }` (optional).

**Response 200**: `{ "ok": true, "preset": <RL preset> }`.
**Errors**: 400 (validation); 404 (source not found).

---

## Scenes

For the on-disk scene format (the actions list shape), see
[Scene file format](scene-format.md).

### `GET /api/scenes`

**Response 200**: `{ "ok": true, "scenes": [<scene>, ...] }`.

### `GET /api/scenes/editor-schema`

Per-action-kind UI hints + LoRa parameters for the cost-estimator
tooltip. Used by the scene editor frontend.

**Response 200**:
```jsonc
{
  "ok": true,
  "kinds": [
    {
      "kind": "rl_preset",
      "ui": {
        "presetId":  { "widget": "select", "options": [...] },
        "brightness":{ "widget": "slider", "min": 0, "max": 255 }
      },
      /* + canonical kind metadata: label, target_kinds, defaults, ... */
    },
    /* wled_preset, rl_effect, startblock, delay, sync, offset_group */
  ],
  // Per §13 both schema endpoints serve the user-intent flag list
  // from ``racelink.domain.flags.USER_FLAG_DEFS`` so the RL-preset
  // editor and the per-action override block render identical labels.
  "flags": [
    { "key": "arm_on_sync",   "label": "Arm on SYNC" },
    { "key": "force_tt0",     "label": "Force TT=0" },
    { "key": "force_reapply", "label": "Force reapply" },
    { "key": "offset_mode",   "label": "Offset mode" }
  ],
  // Per §8b every editor-rendered enum carries an operator-facing
  // label alongside the wire value — no hard-coded strings on the
  // frontend.
  "target_kinds": [
    { "value": "broadcast", "label": "Broadcast" },
    { "value": "groups",    "label": "Group" },
    { "value": "device",    "label": "Device" }
  ],
  "container_target_kinds": [
    { "value": "broadcast", "label": "Broadcast" },
    { "value": "groups",    "label": "Group" }
  ],
  "offset_group": {
    "max_groups":   64,
    "max_children": 16,
    "group_id":     { "min": 0, "max": 254 },
    "offset_ms":    { "min": 0, "max": 65535 },
    // ``modes`` carries the formula picker labels + descriptions
    // sourced from ``OFFSET_FORMULA_MODE_LABELS``.
    "modes": [
      { "value": "none",     "label": "none",     "description": "no per-group offset" },
      { "value": "linear",   "label": "linear",   "description": "base + gid · step" },
      { "value": "vshape",   "label": "vshape",   "description": "base + |gid − center| · step" },
      { "value": "modulo",   "label": "modulo",   "description": "base + (gid mod cycle) · step" },
      { "value": "explicit", "label": "explicit", "description": "per-group table" }
    ],
    "base_ms":             { "min": -32768, "max": 32767 },
    "step_ms":             { "min": -32768, "max": 32767 },
    "center":              { "min": 0, "max": 254 },
    "cycle":               { "min": 1, "max": 255 },
    "supports_broadcast_target": true,
    "child_kinds":         ["rl_preset", "wled_preset", "rl_effect"],
    "child_target_kinds":  [
      { "value": "broadcast", "label": "Broadcast" },
      { "value": "groups",    "label": "Group" },
      { "value": "device",    "label": "Device" }
    ]
  },
  "lora": { /* SF, BW, CR, preamble, sync byte */ }
}
```

### `GET /api/scenes/<key>`

**Response 200**: `{ "ok": true, "scene": <scene> }`. **Errors**: 404.

### `POST /api/scenes`

Create a scene.

**Request body**:
```jsonc
{
  "label":         "Race start",
  "actions":       [ /* per scene-format.md */ ],
  "key":           "race-start",     // optional; auto-generated if omitted
  "stop_on_error": true,             // optional; default true
  "network_scope": { "mode": "auto" }, // optional; default auto
  "group_names":   { "5": "Pit Wall" } // optional, see below
}
```

`group_names` protects against scenes that were edited while the groups
got other numbers. A scene names its groups by number; give the names you
have shown to the operator for these numbers. If one of them has another
name now, or is gone, the request is refused with 409 and `detail.code`
`groups_changed`. `PUT` and `run` take the same field.

**Response 200**: `{ "ok": true, "scene": <scene> }`. Emits SSE
refresh with scope `SCENES`. **Errors**: 400 (validation: missing
label, invalid actions); 409 (`groups_changed`).

### `PUT /api/scenes/<key>`

Update a scene. All body fields optional.

**Request body**: `{ "label": "...", "actions": [...], "stop_on_error": true,
"network_scope": {...}, "group_names": {...} }`.

**Response 200**: `{ "ok": true, "scene": <scene> }`. Emits SSE
`SCENES` refresh. **Errors**: 400; 404; 409 (`groups_changed`).

### `DELETE /api/scenes/<key>`

**Response 200**: `{ "ok": true }`. Emits SSE `SCENES` refresh.
**Errors**: 404.

### `POST /api/scenes/<key>/duplicate`

**Request body**: `{ "label": "Copy of …" }` (optional).

**Response 200**: `{ "ok": true, "scene": <scene> }`. Emits SSE
`SCENES` refresh.

### `GET /api/scenes/<key>/estimate`

Projected wire cost for a saved scene (packets, bytes, airtime).

**Response 200**:
```jsonc
{
  "ok": true,
  "total":      { "packets": 12, "bytes": 192, "airtime_ms": 556.0, "wall_clock_ms": 700.0 },
  "per_action": [
    { "packets": 1, "bytes": 16, "airtime_ms": 46.3, "wall_clock_ms": 58.3, "detail": {} },
    /* ... */
  ],
  "lora": { /* see editor-schema */ }
}
```

**Errors**: 404.

### `POST /api/scenes/estimate`

Estimate cost for an unsaved draft. Validates `actions` through
`SceneService._canonical_actions()` before estimating.

**Request body**:
```jsonc
{ "label": "draft", "actions": [...] }    // label optional
```

**Response 200**: same shape as `/api/scenes/<key>/estimate`.
**Errors**: 400 (validation).

### `POST /api/scenes/<key>/run`

Run a scene synchronously. The HTTP response holds open until the
runner finishes (worst-case ~20 minutes for 20 actions × 60 s
delays; realistic scenes finish in seconds). Per-action progress is
broadcast on the SSE bus on the `scene_progress` topic before/after
each action — see [SSE channels](sse-channels.md).

**Ephemeral-draft path:** when the body contains an `actions` list,
the runner executes that list instead of the persisted scene; the
saved scene is untouched.

**Request body** (optional):
```jsonc
{
  "label":         "...",       // optional; default "draft"
  "actions":       [ ... ],     // optional; triggers draft path
  "stop_on_error": true         // optional; falls back to saved scene's setting
}
```

**Response 200**:
```jsonc
{
  "ok": true,
  "result": {
    /* SceneRunResult.to_dict():
       ok, error, actions: [{ok, error, ...}], started_ts, ended_ts, ... */
  }
}
```

**Response 404**: when neither the saved scene nor a draft body
exists (`error: "scene_not_found"`). **Errors**: 400 (draft validation).

---

## Host settings

### `GET /api/host-settings`

**Response 200**:
```jsonc
{ "ok": true, "battery": { "mV_2s": 6800, "mV_6s": 20400 } }
```

Below these voltages the host reports a low battery, for packs of two and of
six cells.

### `POST /api/host-settings`

**Request body**: `{ "battery": { "mV_2s": 6900 } }`. A value that is left out
stays as it is. Allowed are 4000 to 8400 for `mV_2s` and 12000 to 25200 for
`mV_6s`.

**Response 200**: as for `GET`. **Errors**: 400 (outside these limits).

---

## WiFi (host)

### `GET /api/wifi/interfaces`

Probe the host's wireless interfaces (used by the OTA workflow's
"select interface" dropdown).

**Response 200**:
```jsonc
{ "ok": true, "ifaces": [{ "name": "wlan0", "state": "up", ...}] }
```

Shape per `HostWifiService.wifi_interfaces()`.

---

## Error responses summary

| Status | Triggers |
|---|---|
| 400 | request validation (missing/invalid field, empty body where required, scene-action validator failure, file-upload validation, broadcast not allowed for unicast op) |
| 404 | resource not found (preset, scene, group id, device address) |
| 409 | task busy — body carries the running task's snapshot; or a race is running — `"race": true` |
| 500 | unhandled exception (incl. transport errors, persistence failures) — body carries `"<TypeName>: <message>"` |
| 501 | reserved (`/api/specials/get`) |
| 503 | service not wired up (`scenes`, `rl_presets`, `scene_runner`); gateway service unavailable |
| 504 | a gateway or device did not answer (radio settings) |

Error body shape is consistently
`{"ok": false, "error": "<message>" /* + extras for some routes */}`.

`detail.code` names an error for programs. The text in `error` can change, the
code does not:

| `detail.code` | Route | Meaning |
|---|---|---|
| `stale_revision` | deleting or renumbering groups | a group number stands for another group now |
| `groups_changed` | saving or running a scene | a group the scene addresses is gone or has another name |
| `scope_violation`, `unknown_network_id` | saving a scene | an action or its list of networks does not fit, see [Architecture](../RaceLink_Host/architecture.md) |
| `devices_span_multiple_networks`, `group_network_mismatch` | putting devices into a group | devices and group are not in the same network |
| `network_kind_mismatch` | moving groups to another network | one is an Ethernet network, the other is not |
| `offline_block` | moving groups to another network | devices are offline |
| `rf_separation` | updating or migrating a network | too close to the channel of another network |
| `devices_attached`, `groups_attached` | deleting a network | something still belongs to it |
