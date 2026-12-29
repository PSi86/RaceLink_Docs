# Headless Mode

A mode in which a single WLED node temporarily takes on the master
role for the rest of the fleet — assigning groups to incoming
unpaired nodes, broadcasting a small catalog of scenes, and driving
fleet-wide brightness — so a session can run without a Gateway+Host
pair. Useful for trade-show demos, field testing, and emergency
fallback when the dongle or laptop is unavailable.

> **A real Gateway always wins.** Headless Mode is a fallback. As soon as
> the headless node hears any message from another master, usually the
> `OPC_SYNC` a Gateway sends every 30 seconds, it steps down and is a
> normal node again.

For the wire-level packet that carries the headless catalog row, see
[`../reference/wire-protocol.md` §`P_Headless`](../reference/wire-protocol.md#p_headless-headless-mode-catalog-trigger-opc_headless-2-b-fixed).
The glossary entry for Headless Mode is in
[`../glossary.md` §Headless Mode](../glossary.md#headless-mode).

## Activating

1. On the node you want to use as the master, **five-click** the
   boot/user button (5 short presses within 500 ms of each other).
2. The node checks whether it has heard its own master, the Gateway that
   gave it its group, within the last **60 seconds**. If so, it refuses:
   it plays `IND_PROBE_REJECTED` (red-orange STROBE for 3 s) and stays a
   normal node. To go on, switch the Gateway off and wait a minute, or
   restart the node.
3. Otherwise it becomes the Headless Master **at once**. It announces
   itself with one `IDENTIFY_REPLY`, plays `IND_HEADLESS_ENTER` (ice-cyan
   STROBE for 5 s), sends an `OPC_SYNC` every 30 seconds from then on,
   and is ready to assign groups and broadcast scenes. It takes
   **Group 1** for itself, see
   [§"Group-id layout"](#group-id-layout) below.
4. If a master the node did not know is on the channel, it hears the
   announcement and claims the node with `OPC_SET_GROUP`. The node then
   steps down a moment after its promotion.

The node remembers its role. After a power-cycle it starts like any
other node: it announces itself one second after the start and once more
three seconds later. If a master answers, the node stays a normal node.
If nobody does, it takes the role back. With a stored slave registry (see
[§"Persistence"](#persistence) below) it then sends an `OPC_SET_GROUP` to
every known slave, so nodes that did not restart together with the master
belong to it again.

## Group-id layout

Headless Mode uses the following Group-id contract:

| Group | Meaning |
|---:|---|
| **0** | Unconfigured pool — never assigned by the master. A slave with `groupId = 0` is "unpaired" and a candidate for assignment. |
| **1** | The Headless Master itself. The node takes it on promotion and goes back to 0 when it steps down. |
| **2 .. 254** | Assigned to slaves, in counter order. |
| 255 | Reserved as the broadcast pseudo-group on the wire (never assigned). |

`HEADLESS_FIRST_GROUP_ID = 2` is the first id handed out, so a freshly
promoted master with no prior slave registry assigns the first joining
device to Group 2.

## Pairing slaves to a Headless Master

A new (unpaired) slave node sends its boot-time `IDENTIFY_REPLY`
broadcasts. The Headless Master receives the broadcast and follows a
two-case decision:

* **Slave reports `groupId = 0`** (genuinely unpaired or factory-reset).
  * If the slave's 3-byte address is **already in the registry**
    (a previously paired device that lost its config), the master
    **recycles the stored group id** — the slave returns to the
    same group it had before, without burning a fresh counter slot.
  * Otherwise the master pulls the next free id from
    `Headless Group Counter` (starting at 2), stores the
    `(addr3, groupId)` pair in the registry, and sends
    `OPC_SET_GROUP` back.
* **Slave reports `groupId != 0`** (already paired, possibly to a
  different master historically). The master **mirrors that
  pairing into its registry without sending any packet** — overwriting
  a working pairing would risk group collisions. The slave keeps its
  id; the master simply now knows where to find it for a future
  proactive re-bind.

A slave that receives an `OPC_SET_GROUP` plays `IND_PAIR_CONFIRMED`
(bright-teal STROBE for 2 s), exactly as with a real Gateway. The slave
does not know that its master is "headless".

The master flashes its own `IND_PAIRING_TX` (green-cyan STROBE,
1.5 s) each time it actually sends a `OPC_SET_GROUP` packet —
both for a new pairing and for every send during the post-reboot
re-bind sweep. Throttled to 200 ms so a 40-slave sweep reads as
a single continuous flash rather than a flicker storm. Routine
scene / sync / brightness broadcasts do **not** trigger this
indicator; the visual signal is specifically "the master is
configuring a slave right now."

## Scenes

The Headless Master cycles through a small catalog of scenes via
single-click on its button. Each click advances to the next row and
broadcasts a 2-byte `OPC_HEADLESS` packet to the fleet. Per-group phase
offset for staggered scenes (Offset Breathe) is computed
receiver-side from the catalog row's `base + groupId * step` formula
— no separate `OPC_OFFSET` packet flies.

| Scene id | Catalog row | Effect |
|---:|---|---|
| 0 | `SCENE_OFFSET_BREATHE` | BREATH staggered across groups (linear formula, 400 ms per group) |
| 1 | `SCENE_SOLID_RED` | Solid red |
| 2 | `SCENE_SOLID_GREEN` | Solid green |
| 3 | `SCENE_ALL_OFF` | Brightness = 0 (everything dark) |
| 4 | `SCENE_RESTORE_BOOT_COLOR` | Each device returns to its own [boot colour](operator-setup.md#persistent-boot-colour) |

The catalog is wire-stable and lives in `racelink_headless.h`;
extending it requires firmware update on every node, since unknown
scene ids are silently dropped on receivers that pre-date the row.

## Brightness

Long-press on the Headless Master fades the strip with an S-curve
(slower near 0 and 255, faster in the middle). The local fade is
visible on the master's strip live; the **final brightness is
broadcast to the fleet exactly once on button release** via
`OPC_CONTROL` with `RL_CTRL_F_BRIGHTNESS`. No per-tick TX during the
fade — the LoRa channel stays uncongested.

## Stepping down

Three events end Headless Mode:

1. **Another 5-click** on the master.
2. **Another master claims the node** with `OPC_SET_GROUP`. The node steps
   down and takes the group it was given.
3. **Any other message from another master**, most often the 30-second
   `OPC_SYNC` of a Gateway that was switched on later. The node steps down
   within about 30 seconds.

The node plays `IND_HEADLESS_EXIT` (amber STROBE for 5 s) and then shows
the last scene again, the same one its slaves are still showing.

**Stepping down ends the pairing, whatever the reason.** The group counter
goes back to 0, the slave registry is emptied, and the node does not take
the role again at the next start. In the cases 1 and 3 its own group is 0
afterwards. This is written to flash right away, so pulling the battery
directly afterwards changes nothing. The next promotion starts from
scratch, with Group 2 for the first slave.

**The slaves keep listening to the old master.** With the
[MAC filter](master-pairing.md) on, which is the default, a node accepts
only the master that gave it its group, until it restarts. After a session
with a Headless Master, power-cycle the slaves before you use them with
the Gateway.

## Persistence

The headless state survives reboots via five fields in
`RaceLink.overrides` in `cfg.json`:

| Field | Meaning |
|---|---|
| `Headless Active` | `true` if this device should re-claim the role at boot |
| `Headless Group Counter` | Next free group id to assign (so a power-cycle does not collide with already-paired slaves). Counter range 2..254; back to 0 when the node steps down. |
| `Headless Current Scene` | Last scene id broadcast (so the master can re-emit it on auto-resume) |
| `Headless Broadcast Bri` | Last brightness broadcast on long-press release |
| `Headless Slaves` | JSON array, up to 40 entries `{a: "AABBCC", g: 2..254}` — the master's record of which 3-byte address is on which group. Drives the proactive re-bind sweep on auto-resume and the recycle-by-MAC path in [§"Pairing slaves to a Headless Master"](#pairing-slaves-to-a-headless-master). |

All fields are visible in the WLED **Config → Usermod Settings →
RaceLink** UI, so an operator can manually clear `Headless Active`
to defuse a stuck headless master or inspect the slave registry
for diagnostic purposes.

**Flash-wear debounce.** Pairing-burst events (e.g. powering on 40
slaves at once) used to fire one `cfg.json` save per slave. The
slave registry now uses a **5-second debounce**: the master accumulates
registry mutations in RAM and writes them out in a single save after
5 s of pairing silence. A typical event therefore costs 2–3 saves
in total instead of ~80, comfortably staying within the LittleFS
wear-leveling headroom. `Headless Active`, `OPC_CONFIG` writes and
`exitHeadlessMode()` continue to save synchronously (rare events
where "save now" is the correct UX).

**Proactive re-bind on resume.** If `Headless Active = true` and
`Headless Slaves` is non-empty at boot, the node takes the role back once
no master has claimed it, then sweeps the registry and sends one `OPC_SET_GROUP` per known
slave with **500 ms spacing**. The interval was tuned to leave enough
channel-free time between consecutive master TXs for the addressed
slave to run CAD + send its `OPC_ACK` back without colliding with
the next master `SET_GROUP` (earlier 50 ms spacing caused CAD-busy
backoffs visible as `rl.debug` climbing on the slaves). Each send is
visible as a brief `IND_PAIRING_TX` flash on the master plus
`IND_PAIR_CONFIRMED` on the receiving slave. A 40-slave sweep takes
~20 seconds — long, but reliable. Slaves accept `OPC_SET_GROUP`
idempotently, so devices that already had the correct group simply
see a brief Pair-Confirmed blink (useful as a "roll-call" cue) without
any functional disruption. If the master's TX queue is still busy when
a sweep tick comes due (e.g. the post-promotion SYNC broadcast is
still in flight), the sweep **retries the same slot** on the next
interval instead of advancing — so the first slave in the registry
is never silently skipped.

**Auto-scene-rebroadcast after pairing.** When a slave joins (proactive
boot-burst or individual reactive pairing) the master automatically
broadcasts the current scene **once, 1 second after the last successful
`SET_GROUP`** in the burst, so freshly-bound slaves snap to the
master's visual state instead of staying on their boot color until
the operator next changes the scene. Successive pairings within the
1-second debounce window collapse to a single rebroadcast — a 10-slave
boot burst produces one `OPC_HEADLESS` packet at the end, not ten.
The rebroadcast is a no-op while the master is on the "no scene yet"
default (currentSceneIdx == 0xFF) — operator picks a scene via 1-click
first.

**Master self-sync on broadcast.** The master re-asserts the invariant
`strip.timebase = -activePhaseOffsetMs` on every SYNC keepalive
(30 s) and on Headless Mode entry. Without this re-anchor the master's
own `strip.timebase` could drift away from the value the slaves
adopt via `handleSync()`, producing visible phase drift on offset
scenes (e.g. SCENE_OFFSET_BREATHE) even though slaves stayed
synchronised with each other.

## Two Headless Masters

Promote only one node. If a second one is promoted anyway, or if two nodes
with the stored role start together, they do not stay masters side by side:
a Headless Master that hears another master steps down. When both send at
nearly the same moment, both can step down. In that case five-click one of
them again and power-cycle the slaves.
