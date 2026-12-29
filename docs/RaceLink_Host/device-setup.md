# Discover & configure devices

From "no devices yet" to a fleet that's grouped, configured, and ready
to drive. This is the first workflow after you've confirmed the
gateway badges are green on the [WebUI Overview](webui-overview.md).

> **Audience.** Operators setting up a deployment. For the on-screen
> map of every bar and badge, read the [WebUI
> Overview](webui-overview.md) first; for authoring effects afterwards
> see [RL Presets](rl-presets.md) and [Scene
> authoring](scene-authoring.md).

A few terms used throughout (full list in the [Glossary](../glossary.md)):

* **Device** — one piece of RaceLink hardware (a WLED node, a
  starting-block, …), identified by its MAC; the table shows the last
  6 hex for brevity.
* **Group** — a named bucket of devices, usually by physical location
  ("Pit Wall", "Start Line"). Most scene actions target a group. A group
  holds devices from **one network only**. A new or emptied group has
  **no network yet** and adopts the network of the **first device that
  joins it** — which also decides whether it is an RF or an Ethernet
  group. Remove the last device and the group reverts to unassigned.
* **Network** — the gateway + radio (RF) or the host's own NIC
  (Ethernet) that a group's devices live on. One network per group.

**Network badges.** Every device row and every assigned group shows a
small coloured **network badge** naming its network, with a kind icon —
a radio glyph for **RF**, a network glyph for **Ethernet** — so the two
kinds read at a glance. The badge appears in the device table, the
Groups sidebar, the **Manage groups** dialog, and the scene editor's
**Select target groups** picker. Static groups (`Unconfigured`,
`All WLED Nodes`) and empty/unassigned groups carry **no badge** — they
belong to no single network.

---

## Discover devices

Click **Discover Devices** in the menu band. First you search, then you
decide what happens to the devices that have answered.

**1. Search.** **Discover in** says which devices answer:

* **Unconfigured (group 0)**, the default: devices without a group. That is
  the state of every device after it was switched on, so this finds new
  devices.
* **Group …**: the devices of that group.
* **All groups**: every device in range, whatever group it is in. Use it to
  see who is there. A device that another gateway has set up answers only
  after it was switched off and on, because until then it listens to its own
  gateway alone.

![Discover Devices dialog — Discover in, with Close and Start](../assets/screenshots/dialog_discover_devices.png)

While the search runs, there is a bar for each network. It empties while
nobody answers and is full again after every answer. When it is empty, the
search asks once more if devices have answered, in case an answer was lost.
A network in which nobody answers is done after 2 s, or after 5 s on radio
settings slower than SF7 at 125 kHz.

**2. Look at the result.** The list shows each device that has answered, its
network, the group it reported and the group the host has for it. **What
happened** says what the search has done:

| Text | Meaning |
|---|---|
| New device | The host did not know it. It is now in the device table, in Unconfigured. |
| New device. Listed in the group it is in | It reported a group that exists here, in the same network. |
| Unchanged | The device is in the group the host has for it. |
| Had no group, got its group back | It was restarted. The host has sent its stored group, and the device has confirmed it. |
| Has not confirmed group … | The host has sent the group, the device did not confirm it. It is sent again when the device answers next. |
| Group … was not sent yet | The device had no turn during the search. It is sent when the device answers next. |
| Group … does not exist here, left as it is | See [below](#devices-that-report-a-group-that-does-not-exist). |
| Taken out of group …, which is not its group here | The number is in use here for other devices, for example in another network. The device now has no group, so that it does not react to messages for that one. |

![Discover Devices dialog — the devices that have answered, the group each one reported, its group in the host and what happened, with a group to assign them to](../assets/screenshots/dialog_discover_result.png)

**3. Assign.** The search itself assigns no new group. Tick devices, choose a
group and click **Apply**. Devices without a group are ticked already.

* **New group…** creates a group and puts the devices in it.
* **0: Unconfigured** takes the devices out of their group.
* A group belongs to one network. Groups of other networks cannot be chosen,
  and devices of several networks have to be assigned one network at a time.

Afterwards the list shows for each device whether it has confirmed its new
group.

### Devices that report a group that does not exist

A device that another host has set up may be in a group whose number is not
in use here. The host leaves it alone. The device table lists it under
**Unconfigured** with the note **reports group …**, and you can address it as
usual. Until you move it to a group, or to Unconfigured, it goes on reacting
to that number. If a group gets this number later, the host takes the device
out of it first.

### "No device answered"

* You have searched for devices without a group, and all of them have theirs.
  Search in **All groups** to see them.
* The devices are off, out of range, or paired to a different gateway.
  Check the gateway badge: if it cycles TX → RX → green, the host did
  transmit and open a window, but nothing replied.
* A device listens to the gateway that gave it its group, and ignores all
  others until it restarts. Switch it off and on, then search again. If it
  still does not answer, *MAC filter persist* is on: only its own gateway
  can release it. See [WLED master
  pairing](../RaceLink_WLED/master-pairing.md) for the full model.
* The device may be **stranded on another channel** — run a [Channel
  Scan](multi-network.md#channel-scan-stranded-device-recovery).

---

## Create groups and assign devices

![New group dialog — name field with Cancel / Create](../assets/screenshots/dialog_new_group.png)

Click the **+** in the Groups sidebar, name the group ("Pit Wall",
"Start Line", …), and **Create**. Existing devices stay where they
are — you move them in next.

### Bulk actions

Tick the devices you want in the table, then use the bulk-actions
toolbar that appears above it:

![Bulk-actions toolbar — Move selected to group dropdown, Move, Rename…, and a selection count](../assets/screenshots/toolbar_bulk_actions.png)

Pick the destination group from **Move selected to group** and click
**Move**. The confirmation shows the count and target for a sanity
check — it sends a `SET_GROUP` packet per device and waits for each
ACK. If a device is offline its ACK times out and that one
reassignment is recorded as failed; the others continue. The
[header shows](webui-overview.md#what-the-host-is-doing-the-progress-display)
which device is being told, and the result. **Rename…**
relabels the selected device.

> **Boundary rule.** A bulk move that would mix devices from different
> networks is rejected (HTTP 400). Moving into **Unconfigured**
> (group 0) is always allowed — it's the cross-network sink. See
> [Multi-Network §Boundary enforcement](multi-network.md#boundary-enforcement).

### Delete a group

The **✕** in a group's row in the sidebar deletes it at once. Its devices
go to **Unconfigured**, and scene steps that target it send nothing from then
on. The scene editor marks them: *The group was deleted, this step sends
nothing*. **All other groups keep their number**, so no
other device needs a message. The number of the deleted group stays free;
a new group is added at the end of the list and does not take it.

To delete several groups, or to close the free numbers, use **Manage
groups**.

### Manage groups

![Manage groups dialog — reorder handles, per-group network badges, multi-select checkboxes, "Update the scenes" toggle, and a Move-selected-to-network panel](../assets/screenshots/dialog_manage_groups.png)

The **↕ Manage groups** button beside **+** opens a dialog for two
things:

* **Numbers.** The number of a group is its place in the list. It is what
  the devices react to, and offset effects calculate the delay from it.
  Drag a group to give it another number, delete groups, or click **Close
  gaps** so that the groups behind a free number move up. This is a draft:
  **nothing changes until you click Apply.** Below the list you see how many
  groups get a new number, how many devices need a message, how many of them
  are offline, and which scenes change. **Reset** drops the draft.
* **Move groups between networks** — apply or reset the numbers first,
  then tick one or more groups (their
  current network badge is shown on the right, if assigned), pick a
  **Target** network, and click **Move selected**. Static groups
  (`Unconfigured`, `All WLED Nodes`) are network-agnostic and can't be
  moved; an empty group shows no badge until a device joins it. Online
  member devices reconfigure to the target network and
  reboot (~5 s offline), then re-pair to the target gateway on their
  own. The full offline-handling (Block / Skip / Force) is in
  [Multi-Network §Move groups between networks](multi-network.md#move-groups-between-networks).

**What happens when you click Apply.** The host changes everything in one
step and then tells the devices concerned, one message each, however many
changes you have collected. Until all of them have been told no scene
starts, because some devices would still react to their old number. In the
same way nothing is changed while a scene runs.

* **Scenes** follow their groups, and the step of a deleted group sends
  nothing. Untick **Update the scenes** only if they shall keep the numbers
  and target whichever group has them then.
* **RotorHazard** follows as well: event actions, quickset, start/finish
  group and the group for discovered devices. See
  [what happens to these settings](../RaceLink_RH_Plugin/operator-setup.md#when-groups-get-other-numbers).
* **If someone else changes the groups** while your draft is open, you
  cannot apply it any more. Reset it and start again from the present list.

### Devices that have not confirmed their group

A device that was off or out of reach when its group changed does not know
its new number. The device table marks it as **not confirmed**, and so
does the Manage groups dialog. Until then the device may still react to its
previous number. The host sends the number again as soon as it hears from
the device: when you query its status, when you search for devices, or when
it is switched on.

A free number is the safe choice as long as devices are missing: nobody
else uses it. If you close the gaps, a device that still has an old number
may react to the group that has this number now.

### Re-sync group config

A device does not keep its group when it is switched off. The host gives it
back on its own: when the device is switched on, and for devices that were
switched on earlier, when the host starts or a gateway is connected. The host
then also asks all known devices for their status, so the table shows a few
seconds after the start who is there.

**Re-sync group config** in the menu band sends every device its stored
group again. Use it when a device reacts to the wrong group.

![Re-sync group config dialog — explainer, "Skip offline devices" toggle, Close / Re-sync](../assets/screenshots/dialog_resync_groups.png)

Online devices ACK in ~300 ms; offline devices time out at ~4.7 s
each unless you tick **Skip offline devices**. A skipped device gets its
group at its next start; one whose group was changed while it was out of
reach gets it when it answers the next status query. Leave it unchecked to
push to every known device now. The dialog shows which device is being told,
and at the end how many have confirmed.

### Devices that won't auto-pair — Pair Assistant

When pre-existing devices don't pair after a gateway change, open the
**Pair Assistant** (the wrench icon, the reconnect banner, or Host
Settings). It walks four recovery cases — re-pair on the current
settings, migrate devices from old to new settings, bring the gateway
to the devices' settings, or recover unknown settings. See
[Multi-Network §Setup-Change Assistant](multi-network.md#setup-change-assistant).

---

## Configure devices (Specials)

The **Specials** button in each device row opens the per-device
**Device Options** dialog.

![Device Options dialog — per-capability properties with live device values plus a Methods section](../assets/screenshots/dialog_specials.png)

Settings are grouped into per-capability sections. WLED nodes expose
LED properties (Target Refresh Rate, ABL Max Current, Default
Brightness `briS`, Transition Duration, Segment geometry);
starting-blocks show their slot layout; etc. Each row carries its
declared schema default as italic helper text.

### Live read on open + divergence resolution

When the dialog opens, the host issues one
[`OPC_GET_CONFIG`](../reference/wire-protocol.md#p_getconfig-read-back-request-opc_get_config-1-b-fixed)
per property and shows the device's live value under each row:

* `device: <value> ✓` — the live value matches the host's stored
  intent. Nothing to do.
* `device: <value> ⚠` — the device disagrees. Two compact buttons
  resolve it:
    * **Push host** — re-send the host's stored value, overwriting the
      device.
    * **Import device** — adopt the device's reported value into the
      host's database (no wire packet sent).
* `device: ?` plus **Retry** — the live read timed out (~1.5 s); Retry
  sends a fresh `OPC_GET_CONFIG`.

### Save — applies at runtime, no reboot

Edit a value and click **Save**. The host sends `OPC_CONFIG`, waits for
the device's ACK, and persists the value. **No follow-up read is
needed** — the ACK proves the device stored it. Every property change
applies immediately at runtime (FPS via `setTargetFps()`, ABL via
`setMilliampsMax()`, geometry via `setGeometry()`, transition via
`transitionDelayDefault`); the **Default Brightness (briS)** row also
snaps the live brightness. The `cfg.json` is written on the next
main-loop iteration so the change survives a reboot.

Until the device answers, usually within a second, the row shows how long
the host still waits. It tries three times, 1.5 s each. Then the row shows one
of these:

* `device: <value> ✓` — the device has confirmed the value.
* `not confirmed by the device` plus **Read device** — no answer came. The
  device may still have received the value, only its answer got lost. **Read
  device** asks it for the value that it has.

### Properties vs Methods

The WLED section carries two kinds of entries (wire view:
[opcodes §"Properties vs Methods"](../reference/opcodes.md#properties-vs-methods)):

* **Properties** — persistent values with input fields and Save
  buttons (the rows above).
* **Methods** — one-shot actions:
    * **WLED Preset** — apply a numeric WLED-preset slot.
    * **RaceLink Preset** — apply a host-side [RL preset](rl-presets.md)
      by id.
    * **Reset to RaceLink defaults** — destructive maintenance action;
      clears every host-set override AND applies the RaceLink baseline
      at runtime (FPS 75, ABL 0, briS 128, transition 700 ms, segments
      collapsed to a single full-strip `seg[0]`). Confirm-gated; after
      success the dialog re-reads every property. All rows match the
      new defaults except the **segment rows** — the host can't know
      the strip length, so click **Import device** on each segment row
      to adopt the device's actual geometry.

---

## Node config — single-shot commands

![Node Config toolbar — command dropdown, Send, and a "Select exactly one device" hint](../assets/screenshots/toolbar_node_config.png)

The **Node Config** dropdown sends a single command to exactly one
selected device:

* **WLAN AP open / closed** — open or close the node's WLED access
  point.
* **Forget master MAC** — release the device from its gateway without a
  restart. It leaves its group and reacts to nothing any more until a
  gateway finds it, so not during a race. The device table shows it as
  *Offline*, and *not confirmed* next to its group, until then. See
  [Forget master MAC](../RaceLink_WLED/master-pairing.md#manual-control-forget-master-mac).
* **Reboot node** — restart the device.

It refuses to act unless exactly one device is selected (the hint text
spells this out).

### Config display (column toggles)

![Config display toolbar — checkboxes toggling which config columns the table shows](../assets/screenshots/toolbar_config_display.png)

The **Config display** toggles choose which device-config columns the
table renders (MAC filter, MAC filter persist, WLAN AP open, …) so you
can surface only the fields relevant to the task at hand.

---

## See also

* [WebUI Overview](webui-overview.md) — the on-screen map and the
  healthy-start checklist.
* [Firmware updates & WLED presets](firmware-updates.md) — OTA flow
  and the WLED Presets uploader.
* [RL Presets](rl-presets.md) / [Scene authoring](scene-authoring.md) —
  authoring the effects you fire on these devices.
* [Multi-Network operator guide](multi-network.md) — networks, Channel
  Scan, Pair Assistant, moving groups between networks.
* [Troubleshooting](../troubleshooting.md) — discovery / bulk-set /
  pairing failure modes.
