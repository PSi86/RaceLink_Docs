# Changelog

A consolidated timeline of operator- and contributor-visible changes
across the four RaceLink repositories. Format inspired by
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) — each
release is grouped into **Added** / **Changed** / **Fixed** /
**Removed** / **Breaking** sections.

> **Source of truth.** Each repository maintains its own GitHub
> releases page (see [Useful queries](#useful-queries) below); this
> changelog is a curated cross-repo summary for operators and
> contributors. Engineering detail (commit SHAs, test counts,
> internal symbol renames, stage-by-stage commit breakdowns) lives
> in the maintainer-internal engineering ledger and never reaches
> this file.

## 2026-12-30 — Host and plugin 1.0.1: RotorHazard receivers on USB are left alone

**Only the host and the RotorHazard plugin have a new version, 1.0.1.** The
gateways and nodes stay at 1.0.0 and need no update. If you use RotorHazard,
update the plugin, it brings the new host with it.

### Fixed
- **The search for gateways no longer writes to RotorHazard receivers on USB.**
  The host wrote its question into every USB port, also into one that
  RotorHazard had open: at every start, and every five seconds while a known
  gateway was missing. It now skips each port that RotorHazard or another program
  of the same user has open, and says so in the log. This concerns receivers such as
  an ESP32-C5, which has the same USB identification as some gateways. How to
  use both on one computer is described in
  [Troubleshooting](troubleshooting.md#a-rotorhazard-receiver-and-a-gateway-on-the-same-computer).
- **A gateway port that is set by hand and already in use is refused** with
  `PORT_BUSY`. Until now the host opened it as well, and two programs shared it.
- **If no gateway is found, the message names the ports that were not searched**
  because something else has them open.

## 2026-12-30 — RaceLink 1.0.0: races first, a new search, and groups that keep their numbers

**All parts have the same version now: 1.0.0** for the host, the RotorHazard
plugin, the gateway and the node firmware. Before, each counted on its own; the
last versions of that time are host 0.1.9, plugin 0.2.19, gateway 0.1.10 and node
0.1.14. From now on parts with the same first two numbers are made for each other,
see [Which versions fit together](versioning.md#which-versions-fit-together).
The page compares them for you and marks devices and gateways that do not fit.

Update the host and the RotorHazard plugin together, then the gateways, then
the nodes. An older plugin offers free group numbers as a group named
*(deleted)*, and so does an older host. Nodes with older firmware go on working
with the new host. What needs new firmware on a device says so.

### Breaking
- **Deleting a group no longer moves up the groups behind it.** Programs that
  use `POST /api/groups/delete` and expect that need
  [`POST /api/groups/resort`](reference/web-api.md#post-apigroupsresort), which
  deletes a group and closes the gap.
- **Do not go back to an older host once a scene contains a Global Fade.** Older
  versions empty such a scene and save it that way. The host keeps a copy
  of the scene file from before the first fade, `rl_scenes.before-fade.json`.
- **EU868 channels 3, 4 and 5 have new frequencies,** see below. Update the
  host before the nodes, because old and new versions disagree about these
  channels. Programs that select one of them by number get the new frequency.
- **Programs that search, scan, or change groups and channels** get a 409 with
  `"race": true` while a race is running, see the
  [Web API](reference/web-api.md#routes-that-wait-for-the-end-of-a-race).
- **Programs that use `POST /api/onboarding/repair`** have to name the network
  if several gateways are attached, see the
  [Web API](reference/web-api.md#post-apionboardingrepair).
- **Programs that upload a `cfg.json`** through `POST /api/fw/start` get an
  error if it is not from a RaceLink node, or from another type of board.
- **Programs that read `version` of a device** in the Web API get a text such as
  `"1.0"` or `null`. It was a number that never changed. See
  [Versions](reference/web-api.md#versions).

### Added

**Race**

- **The start/finish gate lights up in the colour of the pilot's seat when
  the pilot arrives there.** It is a soft tint in the running effect, never
  a flash. Choose the group, strength and duration in the new RotorHazard
  panel *RaceLink Track Effects*. The function is off until you choose a
  group. It needs the new host, gateway and node firmware. See
  [the panel's description](RaceLink_RH_Plugin/operator-setup.md#the-rl_track_effects-panel).
- **Track effects for integrations.** The host can play such a tint on any
  groups or on a part of the lap. Groups can store their position on the
  lap through `POST /api/groups/lap-positions`; there is no control for it
  in the WebUI yet. See
  [Track effects](RaceLink_Host/architecture.md#track-effects).
- **An event action in RotorHazard does what the page shows.** A field that nobody
  has changed was shown with its preset value but not used: an action without a
  chosen group or scene did nothing. **Check your event actions after the update:**
  one that did nothing until now works with the values it shows.
- **RotorHazard shows when an event action has failed,** with the reason. See
  [When an action fails](RaceLink_RH_Plugin/operator-setup.md#when-an-action-fails).

**Scenes and effects**

- **New scene step *Global Fade*.** It dims all groups, only some, or all
  except some to a share of their own brightness, and brings them back.
  The next colour ends the dimming, unless its step has *Keep dimming*
  ticked. The device table shows which devices are dimmed, or *dimmed?* while
  the host does not know it. It needs the new host, gateway and node firmware.
  See [Scene authoring](RaceLink_Host/scene-authoring.md#global-fade).
- **More effects in the effect list.** Morse Code, Xmas Twinkle, Analog Clock 2D
  and the palette Fireworks came with WLED 16.1.0. 29 others have been in the
  firmware for long but were missing in the list, for example Theater Rainbow,
  Chase 2, Running Dual, Fairy and Rolling Balls. Devices with older firmware
  show Solid for the first three. Of all these only Scan Dual and Running Dual run
  in step on several devices and carry the `*`, see
  [the full list](reference/deterministic-effects.md#effects-added-to-the-list-with-wled-1610).
- **Real names and controls for 16 particle effects.** The list showed "Psdrip"
  without a single control, for example; now it is PS DripDrop with all of them.

**Devices and groups**

- **The page shows which firmware is on a device,** and marks devices and
  gateways that are not made for this host. The column *FW* showed 2 for every
  device until now. Firmware before 1.0.0 is shown as *before 1.0*. A node also
  names its version on its WLED info page. See
  [Firmware versions](RaceLink_Host/webui-overview.md#firmware-versions).
- **RotorHazard settings follow their group** when it gets another number: the
  event actions, the quickset, the group for discovered devices and the
  start/finish tint. If the group was deleted they send nothing and say so.
  They have it again when a configuration with this group is loaded. See
  [When groups get other numbers](RaceLink_RH_Plugin/operator-setup.md#when-groups-get-other-numbers).
- **The device table marks devices that have not confirmed their group.**
  They get it as soon as they answer.
- **The device table marks an effect, a brightness and flags that the device has
  not confirmed** with a **?**. It showed what was sent as if the device had
  reported it. An effect that waits for a SYNC is shown after the SYNC, an
  effect for all groups on every device, and after a start of the host no
  longer *Solid* for all. See
  [Values with a question mark](RaceLink_Host/webui-overview.md#values-with-a-question-mark).
- **The device table shows devices that report a group that does not exist
  here.** They are listed under Unconfigured and can be addressed.
- **After its start the host asks all known devices for their status,** so the
  table shows who is there.

### Changed

**Race**

- **A race comes first.** From the staging until you stop the race, RaceLink
  refuses searches, status queries of many devices, channel scans, changes of
  channels, networks and group numbers, and firmware updates. Scenes, presets,
  colours, fades, start blocks and everything for a single device go on. A
  search, a status query or a channel scan that is running ends by itself; for
  anything else that is running, RotorHazard shows a message. See
  [What waits until the race has been stopped](RaceLink_RH_Plugin/operator-setup.md#what-waits-until-the-race-has-been-stopped).

**Searching for devices**

- **Discover Devices shows what it has found.** The dialog lists every
  device that has answered, with the group it reported, its group in the
  host and what happened. You assign the devices from that list, to a group,
  to a new one or to Unconfigured. The search itself assigns no new group.
  `POST /api/discover` returns the same list. See
  [Discover devices](RaceLink_Host/device-setup.md#discover-devices).
- **All groups finds every device in range,** also one whose group does not
  exist on this host. It no longer asks for each group in turn.
- **A search is faster.** A network in which nobody answers is done after 2 s
  instead of 5 s. Radio settings slower than SF7 at 125 kHz keep the 5 s.

**Groups**

- **Deleting a group leaves its number free.** All other groups keep
  theirs, and only the devices of the deleted group get a message. Until
  now all groups behind it moved up, and devices that were not told went on
  reacting to their old number.
- **Manage groups collects your changes.** Reorder groups, delete several
  and close gaps, then apply it all at once. Each device gets at most one
  message. The dialog shows beforehand what will change, and no scene starts
  while devices are being told their new number. See
  [Manage groups](RaceLink_Host/device-setup.md#manage-groups).
- **The step of a deleted group sends nothing.** Until now it reached every
  device without a group, so all of them after a restart. The scene editor
  marks such steps. Steps from groups that were deleted earlier still go to
  Unconfigured, because they look the same as chosen ones; check them once.

**Channels and networks**

- **EU868 channels 3, 4 and 5 are at 866.6, 867.2 and 869.525 MHz** instead of
  868.7, 869.2 and 869.7 MHz. The earlier ones reached into alarm bands.
  Numbers and names stay the same, channels 1 and 2 and the US915 region are
  unchanged. Existing networks and nodes keep their frequency until you move
  them. A Channel Scan of all channels also searches the three earlier
  frequencies. See
  [Region & Channels](reference/channels.md#frequencies-that-are-no-longer-offered).
- **A channel change asks first who is there.** After a start of the host it
  took all devices for switched off, told none of them, moved the gateway
  alone and reported success. If a device does not answer, the dialog names it
  now before anything changes. See
  [Devices that do not answer](RaceLink_Host/multi-network.md#devices-that-do-not-answer).
- **A network has a new channel when its gateway has it.** The Network Manager
  stored it before asking, so *Cancel* left the network on another channel than
  its gateway and devices.
- **The Pair Assistant asks for the network** if several gateways are
  attached, and refuses what would leave devices behind or put two networks on
  one channel. Devices need not be switched off and on for it any more. See
  [the four cases](RaceLink_Host/multi-network.md#setup-change-assistant).

**The page**

- **The header says in words what is running, with a bar.** It names the
  device that is being told or asked, says when one does not answer, and shows
  the result at the end. Searches and channel scans show how long they still
  wait. The dialogs for re-syncing, group numbers, moving
  groups and radio settings show the same. See
  [the progress display](RaceLink_Host/webui-overview.md#what-the-host-is-doing-the-progress-display).
- **A device stays online when its settings are read.** After *Device Options* had been
  opened, a device was shown as offline until its next status, and got a new group
  only then. A device is now offline when it has left a message unanswered, not
  while the host waits for the answer.
- **A setting for a silent device is given up after 5 s instead of 18 s.**
  The host still tries three times.
- **Effects that need an LED matrix are no longer offered.** There are 54 of them,
  for example GEQ, Black Hole and PS Fire. On a strip they show Solid. A node with an
  ESP32-C3 does not have them and plays the next effect in the list. "Binmap" is gone
  from the list too: WLED has no such effect any more. A preset that holds one of these
  keeps it and still shows its name.
- **Scenes with "Stop on first error" now also stop when the gateway did
  not send a message.** This is the default setting. Until now such a
  scene went on with a step missing. Switch the option off for scenes
  that should always play through.
- **A snapshot of the configuration contains the scenes.** Loading one brings
  them back. A snapshot from before has none; the present scenes stay then, and
  the page says so.

**Firmware and programs**

- **The node firmware is built on WLED 16.1.0.** Effect numbers and settings
  stay as they are; Meteor shows one meteor as before. WLED's own info page now
  calls the battery voltage *invalid* when it is above the configured maximum,
  4.2 V by default. RaceLink reads the voltage all the same. See
  [Battery-powered nodes](RaceLink_WLED/operator-setup.md#battery-powered-nodes).
- **Web API:** tasks report what they wait for, see the
  [task snapshot](reference/web-api.md#task-snapshot). `GET /api/networks` has a
  new field `retired_channel`, and `GET /api/channels` a new key `retired`.

### Fixed

**Messages that got lost, or counted as sent**

- **A message is no longer lost when the gateway is busy,** or when two parts of
  the host send at the same time. The host sends one message after the other
  and repeats it if the gateway refuses it.
- **No device misses a command because it is still answering.** A device about
  to answer a status query or a search hears nothing, about half a second. The
  next command waits for the answers now.
- **What was not sent counts as failed.** That goes for presets, colours,
  offsets, Sync steps and the commands of the Node Config toolbar. The page
  showed the new state or "Sent" anyway.
- **A message to a group whose gateway is not attached** went out on another
  gateway and counted as sent. It is not sent now. In a scene such a step says
  so, and the scene goes on. A message to Unconfigured or to all devices
  reaches every network, not the first one only.
- **A scene during a channel scan says that it was not sent.** The gateway is on
  other channels then and nobody hears it, but every step counted as sent. The
  same goes for the Pair Assistant while it fetches devices.
- **An Offset Group was left out completely** if one of its steps had no
  receiver. The other steps are sent now.
- **The scene editor says what a run left out.** It showed only `Run failed.` as
  soon as one step was not complete, also when the scene had gone on.
- **"Locate" says when nothing was sent,** and why. The page showed "Locating…"
  in any case.

**Start blocks**

- **Umlauts and accents in a pilot's name no longer leave gaps.** *Jörg* was
  shown as `J RG`; now it is `JOERG`, and *André* is `ANDRE`.
- **A start block that has not confirmed the pilots is reported,** with its name
  and the slot: in the scene editor, in Device Options, and by the event action in
  RotorHazard. All three showed a success. A scene goes on in this case.
- **A start block step with the target "Broadcast" reaches all start blocks.** It
  sent nothing until now.
- **The event action for start blocks has the entry "All start blocks",** and it is
  the one a new action uses. RotorHazard showed the first group instead, while the
  pilots went to all start blocks. If several of them show the same slot, all get
  the pilot now; without a chosen group it was only the first one.
- **A start block that is switched off no longer delays the others.** They get
  their pilots first.
- **RotorHazard names every start block that does not confirm.** One that was off
  hid the next one that failed.
- **A heat change no longer blocks the radio when the start blocks are
  switched off.** Every message was sent three times, and one heat change
  could take 29 s. It is now sent once if no start block is online.
- **Pilots sent to a group are confirmed by its start blocks only.** Every other
  device of the network answered too, which took radio time. Needs new firmware
  on the devices; old and new ones work together.
- **The 3.7″ start block draws every picture in full.** It used to draw only the
  difference to the previous one, and the result was not clean. A picture takes
  about three seconds now. Needs new firmware on the start block.

**Devices and groups**

- **Devices that were switched on before the host get their group back.**
  So do devices that were switched on before their gateway was connected,
  and devices that answer a search. Until now they stayed without a group
  until *Re-sync group config*, which now also shows how many it has reached.
- **A search could miss a device** when several answered at the same time. It
  asks again now until no further device answers.
- **A search no longer puts a device into the wrong group.** A device that
  reported the number of a deleted group was added to the group that had
  this number by then, or to a group of another network.
- **Discover Devices in the RaceLink panel of RotorHazard looks at the
  networks.** It put the devices of all networks into one group,
  and messages to that group reached only one of the networks. It takes the
  devices of the group's network now, creates one new group for every network,
  saves the result, and says what has become of the devices. See
  [Discover Devices in the panel](RaceLink_RH_Plugin/operator-setup.md#discover-devices-in-the-panel).
- **A scene that was open while the groups changed** is no longer saved or
  run with the old numbers. The editor asks you to check it first.
- **Two group changes in a row for one device** can no longer arrive in the
  wrong order.
- **Get Status no longer loses its result when many devices are silent.**
  With four or more of them on one gateway it could report `0 online`,
  although others had answered. A device that is still in another group than
  the host thinks is no longer shown as offline when you ask for its status
  alone.
- **A setting counts as set only when the device has confirmed it.** The
  Device Options showed a new value as that of the device before it had
  answered, and also when it never did.
- **A device without a battery no longer appears in the low-battery warning.**
  It measures an open input, for example 0.8 V on an Ethernet node on USB.
- **"Forget master MAC" works.** The host sent a number that no device knows.
  The device confirmed it, so the page reported a success. It is released from
  its gateway now, and the next one that finds it gives it its group back. The
  page says whether the device has confirmed it. See
  [Forget master MAC](RaceLink_WLED/master-pairing.md#manual-control-forget-master-mac).

**Channels and gateways**

- **The Heltec V4 gateway transmits at full strength.** Its amplifier was never
  switched on, so devices heard this gateway only from nearby. Needs new
  firmware on the gateway. The power at the antenna is the one that is set,
  14 dBm. See [Gateway pin map](reference/hardware.md#gateway-pin-map).
- **A channel change no longer reports nodes as failed that have moved.**
  Nodes restarted before their answer was on the air. The host now looks
  for them on the new channel and counts everyone who answers there. New
  node firmware also sends its answer before it restarts. Either part
  works alone.
- **Changing back to an earlier channel no longer leaves nodes behind.**
  The host skipped them because of an outdated stored value and reported
  success.
- **A Channel Scan could move a device into another network,** and out of its
  group, if it had just been switched on.
- **A gateway that does not come back after a channel scan** is no longer taken
  for present. The scan says so, and nothing is sent to its network until it is
  back. The dialog did not show any error of a scan before.
- **"Dwell per channel" of the channel scan had no effect.** Every channel
  without an answer took 5 s, whatever was set.
- **Renaming a network no longer sends its channel along**, so a new
  name cannot change the frequency.
- **A node that the host moved to another channel shows the new channel
  number.** Its info page kept the old number beside the new frequency.
- **The gateway wizard names the device** that gets new radio settings. It
  counted every step as a device.

**Firmware updates**

- **Firmware and `cfg.json` can be uploaded together.** The device restarted
  after the `cfg.json`, and the firmware always failed.
- **A `cfg.json` goes only to the same type of board.** The file of another one
  left a device without a radio. See
  [Firmware updates](RaceLink_Host/firmware-updates.md#a-cfgjson-only-for-the-same-type-of-board).
- **Updates no longer fail because the node gives the host no
  Wi-Fi address.** After 12 s the host uses an address of its own. This
  applies to hosts on Linux.
- **An update reaches the right node when several node Wi-Fis are
  open.** They all have the same name, and the host often joined another
  node; the update then failed after 90 s. This applies to hosts on Linux
  and to nodes with a Wi-Fi password.
- **A node reports its battery voltage right after its start,** not 0 V for the
  first ten seconds. Needs new firmware on the node.

**RotorHazard plugin**

- **The plugin loads with Python 3.10 and 3.11,** which Raspberry Pi OS
  *Bookworm* has. It needed Python 3.12; on anything older RotorHazard left it
  out and only wrote `invalid syntax` to its log.

**Documentation**

- **The page about the [scene file](reference/scene-format.md)** named fields
  that the host does not have. A scene written after it was stored without its
  steps.
- The [Web API](reference/web-api.md) and the
  [page about the events](reference/sse-channels.md) are complete now.

### Wire protocol
The protocol has no version of its own any more (`PROTO_VER_MAJOR`,
`PROTO_VER_MINOR`). Nothing compared it. The first two numbers of the releases
take its place.

- **A node reports its release** in the byte `fw` of `IDENTIFY_REPLY`, which was
  2 until now. **A gateway reports it** in `EV_STATE_REPORT`. Older hosts work
  with both, and show the number of a node as it comes, 32 for 1.0.
- **New packets** `OPC_SEAT_COLORS` (`0x0F`), `OPC_TRACK_FX` (`0x10`) and
  `OPC_FADE` (`0x11`), and two new flags in the flags byte. Nodes with older
  firmware ignore them, gateways with older firmware do not pass them on.
- **A gateway reports messages it does not know.** Until now it dropped
  them without a word.
- **The brightness in `OPC_SYNC` has no effect any more.** The gateway
  repeated it every 30 seconds, so a brightness sent to one group could dim
  another one half a minute later.
- **`OPC_STREAM` to a group is confirmed by start blocks only.**

## 2026-08-01 — Configure at flash time, and update without losing it

### Added
- **The LED output can be set while flashing.** Data pin, chip type and
  pixel count per output, prefilled from what the selected build actually
  compiles. Previously a strip that differed from the profile meant a
  rebuild or a trip through the WLED UI on every device. Requires
  RaceLink_WLED **v0.1.10** or newer; the step does not appear for older
  versions, because their firmware cannot read the seed.
- **The radio channel is visible and changeable on the device.** WLED's
  usermod settings show the channel the node is really on — as a region
  and a channel number, not six raw values — and changing it moves the
  node. A node stranded on a channel no gateway uses can now be reached
  over its own Wi-Fi AP and put back, instead of being re-flashed. The
  info panel gained a line with region, channel and frequency.
- **A firmware-only update mode in the flasher.** Writes the application
  partition alone and keeps the radio channel, LED output, Wi-Fi, presets
  and master binding. The same thing an over-the-air update does, over the
  cable — for a device with no Wi-Fi in reach, or one whose firmware no
  longer boots far enough to accept one.

### Fixed
- **The `RL_RF` block in the usermod settings showed the compile-time
  defaults, not the device's state.** It read 867.7 MHz on every node
  regardless of what the radio was doing, and nothing read it back on
  save. Anyone using it to check a configured channel was reading a
  constant.

### Changed
- Each release now publishes the channel table it understands, so the
  flasher offers exactly the channels the selected version knows. A
  channel added later is not offered for an older release, whose firmware
  would store it, fail to recognise it, and leave the node on a frequency
  nothing else uses.

## 2026-08-01 — Ethernet networks

Nodes on the LAN instead of on the radio, with the host as their gateway. It
came with the host v0.1.8. See
[Ethernet networks](RaceLink_Host/ethernet-networks.md).

### Added
- **`RaceLink_Ethernet` device firmware.** An Ethernet build of the
  RaceLink_WLED usermod (`-D RACELINK_ETH`) for an ESP32-S3 + Wiznet
  W5500 module: a self-contained W5500 SPI/UDP driver, non-blocking DHCP
  with a static-IP fallback, an Ethernet web-UI panel (link / IP), and
  the `RaceLink_Node_v5_s3_eth` build target (device type 13).
- **Full opcode parity over Ethernet.** The host's `EthernetTransport`
  now sends the complete M2N set — control, config / get-config, sync,
  offset, indicate, set-group and streaming — in addition to discovery /
  status / preset. The firmware's transport-agnostic dispatch handles
  every opcode regardless of medium. The stdlib **mock node**
  (`scripts/mock_ethernet_node.py`) answers the full set too, so the
  host's loopback end-to-end tests cover every opcode without hardware.
- **Host-driven autosync for Ethernet networks.** An Ethernet network
  has no gateway to emit the periodic `OPC_SYNC` that keeps node
  timebases aligned, so the host drives it — one timebase-only `OPC_SYNC`
  broadcast per attached Ethernet network every **30 s** (configurable
  via `rl_eth_autosync_interval_s`). RF networks are left to their
  gateways; the loop is a no-op on RF-only deployments.
- **Runtime-configurable W5500 SPI pins.** The Ethernet build's W5500
  pins (SCLK / MOSI / MISO / CS / RST / INT) are now editable in WLED's
  **Config → Usermod Settings → RaceLink** UI, exactly like the LoRa
  radio pins on RF builds. The `-D RACELINK_ETH_*` build flags become
  per-target defaults; a saved change reboots to re-init Ethernet on the
  new pins. Pins are reserved through WLED's PinManager, so a conflict
  with an LED-bus pin fails loudly at init.

### Changed
- **DHCP lease renewal is non-blocking.** The W5500 driver tracks the
  lease (option 51) and rebinds at ~85 % of its lifetime via the existing
  non-blocking state machine; a failed renewal keeps the current lease IP
  instead of dropping to the static fallback (which is reserved for
  initial-acquisition failure). The Ethernet link state is now read live
  in the info panel instead of being polled every 500 ms.
- **The WLED Ethernet info panel** shows the live link / IP and UDP port;
  the redundant read-only W5500 pin-map row was dropped (the pins now live
  in the usermod settings).

### Fixed
- **Ethernet link status showed "no link" alongside a valid DHCP IP.**
  The link flag was read once right after reset, before auto-negotiation
  finished. It now refreshes from the PHY register so the info line
  reflects the real link state.

### Wire protocol
Unchanged. The Ethernet firmware reuses `racelink_proto.h` byte-for-byte,
so there is no Ethernet-specific protocol version. On `RACELINK_ETH`
builds the LoRa-only `OPC_RF_CONFIG` / `OPC_GET_RF_CONFIG` now reject with
`ACK_BAD_TYPE` instead of persisting a meaningless PHY config and
rebooting (the host's `EthernetTransport` never sends them).

## 2026-07-31 — Smaller, readable releases

### Changed
- **Two files per build environment instead of five.** Gateway
  **v0.1.7** and RaceLink_WLED **v0.1.9** publish
  `<env>-<version>-ota.bin` (the application, for OTA and the host's
  firmware dialog) and `<env>-<version>-usbflash.bin` (the merged
  factory image, written at `0x0`). A six-target release went from 32
  assets to 13.
- **Shorter names.** The product, the `TYPEn` device type and the
  upstream WLED release left the filename — all three are in
  `…-assets.json`. The longest asset name went from 100 characters to
  under 60. The build environment is still spelled out in full, because
  it is the identifier the release index and the web flasher's device
  catalog already share.
- **The two files name what you do with them.** `-ota` and `-usbflash`
  replace `-app` and `-factory-usb-serial-only`. Forcing a factory image
  through an OTA path is the one mistake that bricks a device, and the
  new pair is harder to confuse at a glance.

### Removed
- **`…-bootloader.bin`, `…-partitions.bin` and `…-boot_app0.bin` are no
  longer published separately.** They are still merged into the factory
  image; writing `-usbflash.bin` at `0x0` reaches the same state in one
  command, on every SoC, with no per-SoC bootloader offset to look up.
  Their offsets, sizes and digests are recorded as the `parts` list in
  `…-assets.json`. For a build of your own they are still where
  PlatformIO puts them, in `.pio/build/<env>/`.
- **`…-sha256.txt`.** It restated the per-file digests that
  `…-assets.json` already carries.

### Breaking
- Anything that downloaded a release asset **by filename** needs
  updating; the names changed. Anything that reads `…-assets.json` does
  not — including the web flasher, which needed no change at all.
  Releases up to gateway v0.1.6 and RaceLink_WLED v0.1.8 keep the old
  layout and stay flashable.

## 2026-07-30 — Flashable releases and a web flasher

### Added
- **Factory images in every release.** Gateway **v0.1.6** and
  RaceLink_WLED **v0.1.8** publish, per build environment, the
  application image, the bootloader, the partition table, the OTA
  selector, and all four merged into one
  `…-factory-usb-serial-only.bin` written at offset `0x0`. A blank chip
  can now be commissioned from a release without a local toolchain —
  previously that needed a full PlatformIO build, and for nodes the only
  alternative was a detour through stock WLED and its *Ignore firmware
  validation* checkbox.
- **A machine-readable release index.** Each release carries a
  `…-assets.json` naming every file's kind, flash offset, size and
  SHA-256, so consumers never have to parse filenames.
- **The web flasher at <https://fw.racelink.dev/>.** Commissions a
  gateway, node or startblock from a Chromium-based desktop browser over
  USB. It verifies the download against the digest the release published,
  refuses an image built for a different chip, records each device's MAC
  and can export the session as CSV.
- **The radio channel can be set while flashing.** The web flasher writes
  the chosen channel into the image, so a device starts on it rather than
  on the European default. This matters most for nodes: a node has no
  serial command interface, so its frequency otherwise arrives over LoRa
  — from a gateway that must already be on the node's frequency to reach
  it at all.

### Changed
- **Release asset names now state what they are.** Gateway assets carry
  the device type (`…-TYPE1-app.bin`); node assets carry the device type
  and the upstream WLED release they wrap
  (`…-TYPE12-wled_v16.0.0-app.bin`), so both versions are readable from
  the filename.
- **The gateway's platform version and partition table are pinned.**
  Releases now publish images that name concrete flash offsets, so
  neither may drift between two releases. The layout itself is unchanged.

### Fixed
- **Node asset names were malformed.** Up to v0.1.7 the staging code
  folded the whole WLED release name into the file extension, producing
  names such as
  `RaceLink_WLED-0.1.7-RaceLink_Node_v1_c3_ct62-v16.0.0.0.0_RaceLink_Node_V1_TYPE_10.bin`.
- **[Flashing firmware from a release](flashing.md) described artifacts
  that did not exist.** It listed idealised asset names and an upstream
  WLED version (`v0.15.3`) that no release had used. Both are corrected,
  and the guide now covers the factory images and the web flasher.
- **The guide said the radio band could not be changed at runtime** and
  told operators outside EU868 to build firmware from source. The
  firmware accepts 863–928 MHz at runtime, which covers US915; what is
  fixed is the band the *hardware* was built for.

## 2026-07-29 — Initial-flashing guide for the release binaries

The docs covered building firmware from source and updating it over the
air, but never the step in between: getting a published `.bin` onto a
factory-fresh dongle or node. Both firmware repositories publish
pre-built binaries, so that gap is now closed.

### Added
- **[Flashing firmware from a release](flashing.md)** — new User-Guide
  page covering the whole commissioning path on **Windows and Linux**:
  the per-repository release-asset tables (which `<env>` belongs to
  which board, `DEV_TYPE`, `WLED_RELEASE_NAME`), checksum verification,
  USB-bridge drivers and COM-port / `dialout` setup, `esptool`
  installation, download-mode entry, the application-only flash at
  `0x10000`, the four-file full flash for a blank chip, `merge-bin` for
  a single factory image, the browser flashers
  (esptool-js, ESP Launchpad DIY), the stock-WLED bootstrap path for
  blank nodes, first-boot checks, erase / recovery, and a
  symptom-driven troubleshooting list.
- **Per-asset flash-layout table.** For each of the eight published
  assets: SoC, bootloader offset, app offset, app-partition size and
  which partition table the build pins. The app offset is `0x10000` for
  every asset, so the normal flash is a single decision-free command;
  the bootloader offset is the only per-SoC value (`0x0` on ESP32-S3 /
  C3, **`0x1000` on ESP32-S2**) and the full-flash route ships one
  ready-made command block per SoC instead of leaving the derivation to
  the reader.
- **Glossary entries** for [application image](glossary.md#application-image),
  [factory image](glossary.md#factory-image) and
  [download mode](glossary.md#download-mode).
- **Troubleshooting index** gained a *Flashing / commissioning*
  section — see [`troubleshooting.md`](troubleshooting.md).

### Changed
- The gateway and WLED **operator-setup** pages and the **Firmware
  Update (OTA)** page now point at the flashing guide for the first
  flash instead of at the build-from-source READMEs. The WLED README
  leads with "you may not need to build at all".
- **Regional note sharpened.** The published binaries are EU-868
  builds; there is no runtime way to change the radio band, so non-EU
  deployments must build from source. Called out in
  [`RaceLink_Gateway/operator-setup.md`](RaceLink_Gateway/operator-setup.md)
  §"Radio defaults" and in the flashing guide.

### Documented (no code change)
- **The release `.bin` files are application images, not factory
  images.** Both workflows publish PlatformIO's `firmware.bin`; the
  second-stage bootloader and partition table are not part of a
  release. Consequence: an application-only write at `0x10000` works on
  a board that already carries a compatible bootloader (retail dev
  board, or anything that previously ran an Arduino / WLED build), but a
  bare module on a custom PCB needs the full four-file flash. Both
  routes are spelled out in the new guide.
- **All six node profiles pin the 4 MB WLED partition table**
  (`board_build.partitions = ${esp32.default_partitions}` →
  `WLED_ESP32_4MB_1MB_FS.csv`, `app0` 1536 KiB), including the ESP32-S3
  ones — which thereby override WLED's own 8 MB S3 default. The gateway
  pins nothing and lands on Arduino's `default_8MB.csv` (`app0`
  3264 KiB) via the `esp32-s3-devkitc-1` board definition.
- **`--flash-mode` / `--flash-freq` / `--flash-size` are never needed**
  for flashing a release asset — all three default to `keep`, so the
  compiled bootloader's own header values survive.
- **Converting a stock-WLED node to RaceLink firmware over the air**
  requires WLED's *Ignore firmware validation* checkbox, because the
  release-name gate always reports a mismatch. Gate detail:
  [`reference/wled-ota-gates.md`](reference/wled-ota-gates.md).

## 2026-06-22 — Gateway handling: restart-free detection + assign flow

### Added
- **Scan Gateways.** A header button that re-enumerates the USB ports
  on demand and attaches any gateway on a free port — so plugging in a
  new or swapped gateway no longer needs a host restart.
- **Unexpected-gateway bar + Gateway Assign dialog.** An `unbound`
  gateway now raises a non-blocking amber bar instead of auto-popping a
  modal. Its **Assign…** button opens a dialog with one row per
  unexpected gateway and, per row, the choice to create a new network,
  **replace the gateway of an "orphaned" network** (the network whose
  bound gateway went missing — pre-selected for a one-click
  hardware-swap), or bind to any other RF network. Multiple gateways are
  assigned in one pass, so re-mapping a whole multi-gateway setup onto
  new hardware is a single flow. See
  [Detecting and assigning gateways](RaceLink_Host/multi-network.md#detecting-and-assigning-gateways).

### Changed
- **Bind wizard auto-opens for `conflict` only.** Unexpected (`unbound`)
  gateways are routed to the new assign flow; the header `⚠ Pair…`
  button and the SetupChangeAssistant's unknown-gateway action follow
  the same split.

### Fixed
- **RF gateway can no longer be bound to an Ethernet network.** The
  rebind path now rejects a cross-kind bind on the server, and the
  network pickers only list RF networks — an Ethernet network runs over
  the host NIC and has no gateway to take over.

## 2026-06-03 — Startblock group streaming + multi-gateway discovery/IDENTIFY routing + Heltec Wireless Paper

Three threads landed together: the starting-block scene action now
streams slot data efficiently to a whole group, multi-gateway hosts route
discovery and auto-restore to the gateway that can actually reach a
device, and a new e-paper node board joins the lineup.

### Added

* **Heltec Wireless Paper node board** —
  `RaceLink_Node_v6_s3_heltec_wpaper`, device type **51**
  (`NODE_WLED_STARTBLOCK_HWP`). An ESP32-S3 + SX1262 LoRa board with a
  built-in 2.13″ 250×122 e-paper panel, built as a **starting-block**
  node — it shares the v3 startblock's pilot-slot / e-paper feature set
  (the `RACELINK_STARTBLOCK` feature now covers device types 50 **and**
  51). The GxEPD2 panel class is compile-time selectable
  (`RACELINK_EPAPER_PANEL_E0213A367` / `_FC1` / default `GDEY037T03`)
  because Heltec ships this board with two different panels; a Vext
  (active-low) e-ink power rail is enabled before the display inits.
* **`RaceLink_Node_v5_s3_eth`** (the Ethernet node) and the new Heltec
  profile are both registered as shipping build profiles. See
  [WLED build profiles](RaceLink_WLED/README.md#supported-hardware-profiles).

### Changed

* **Startblock Control streams only the slots a group actually covers.**
  The scene [Startblock Control](RaceLink_Host/scene-authoring.md#startblock-control)
  action used to push all eight pilot slots to a whole group regardless
  of how many startblock devices were present or which slots they showed.
  It now reads each device's *number of slots* / *first slot* config,
  computes the covered slot set, and broadcasts only those slots — one
  packet per covered slot, reaching every device that shows it. A group
  with no startblock device streams nothing instead of fanning out eight
  frames.
* **Stream ACKs are only awaited from the devices that should answer.**
  A broadcast `OPC_STREAM` to a group now scopes its expected-ACK set to
  the **online** startblock devices that cover the slot; a plain WLED node
  sharing the group, an offline member, or a device that doesn't cover the
  slot is never awaited and can't burn the retry budget. Previously a
  single offline member could turn a ~1 s startblock update into ~30 s of
  dead retransmits. When no expected device is online the broadcast still
  fires once.
* **A new or emptied group stays network-agnostic until its first
  member.** Groups no longer carry a network until a device joins them —
  the first member sets the group's network (RF or Ethernet). This is
  what lets a discovered Ethernet device be dropped into a fresh group
  (see [Ethernet networks](RaceLink_Host/ethernet-networks.md#isolation-between-kinds)).
* **Scene editor group picker shows network badges.** The *Select target
  groups* dialog now carries the same RF / Ethernet network badge the
  devices page and sidebar show; static and unbound groups stay
  badge-less. See
  [Multi-Network §Network badges](RaceLink_Host/multi-network.md#network-badges).

### Fixed

* **Multi-gateway: a device is bound to the gateway that hears it.** On a
  host with two or more gateways an RF-discovered device never had a
  `network_id` stamped, so every unicast to it fell back to the first
  gateway — a node that IDENTIFYed on gateway B had its auto-restore
  `SET_GROUP` sent on gateway A, never heard it, and so was never assigned
  a group or learned its master. The IDENTIFY handler now binds an
  *unbound* device to the network of the gateway that just heard it (it
  never overrides an existing binding) and reconciles that device's group
  to the same network, so group-targeted scene sends route correctly too.
* **Discovery reaches every gateway.** *Discover* now broadcasts
  `OPC_DEVICES` across **every** attached transport, not just the first,
  so devices on a second gateway show up. Freshly discovered devices land
  in the group the operator created for them rather than whatever was
  selected in the sidebar.
* **A child action's "broadcast" honours its container's scope.** A
  broadcast child inside an `offset_group` container used to fan out to
  every network the scene touched; it now resolves to the parent
  container's networks only. A top-level broadcast keeps its fleet-wide
  meaning.

### Wire protocol

`PROTO_VER_MAJOR/MINOR` unchanged. `NODE_WLED_STARTBLOCK_HWP` (device
type `51`) is an additive enum value; the startblock config properties
(`0x8C` slot count / `0x8D` first slot) now apply to device types **50
and 51**.

---

## 2026-05-27 — Network-move end-to-end + parallel multi-gateway status

The per-group network move shipped its UI in the previous release, but
several layers had to line up before a move actually relocated a node.
This release closes those gaps so moving a group to another network
works without any manual master-clear or Channel-Scan, and makes the
multi-gateway status poll fast.

### Fixed

* **Moving a group to another network now completes end-to-end.** From
  the operator's side: after the move the node briefly reboots (~5 s
  offline), comes up on the target network's radio settings, and
  re-binds to the target gateway on its own — no manual re-pair. Under
  the hood three layers were fixed: the gateway firmware now forwards
  the RF-config opcodes it previously dropped silently; the WLED node
  clears its master persistence on an RF change so it accepts the new
  gateway; and the host marks the device offline during the reboot and
  routes the follow-up group assignment through the target gateway
  instead of the old one. See
  [WLED master pairing](RaceLink_WLED/master-pairing.md).
* **Node config / stream / RF read-back reach the right gateway.** On a
  multi-gateway setup, per-device actions like *WLAN AP open* (Node
  Config), preset streaming, and the RF read-back used by the
  Setup-Change-Assistant were always sent through the first gateway and
  timed out for any device on a second gateway. They now route to the
  gateway that owns the device's network.
* **A moved node is no longer shown online by mistake.** A status reply
  arriving via a gateway that doesn't own the device's network no
  longer flips the device to "online" — the operator sees the true
  state during a migration instead of a misleading green dot.
* **Scene network scope is honored on a draft Run.** Running an
  unsaved scene from the editor now respects the scene's network scope.
  Previously the draft Run fell back to auto-mode and a broadcast
  action could reach every network even when the scope pinned one.

### Changed

* **`Get Status (all)` polls every gateway in parallel.** Each gateway
  is queried on its own with an independent reply collector, so the
  wall-clock cost is bounded by the slowest single gateway's reply
  window rather than the sum across gateways. The result is identical,
  just faster, and a device on a second gateway no longer needs a
  per-device retry pass.
* **Pair Assistant uses the region + channel picker.** The "migrate to
  new settings" (B) and "align gateway to devices" (C) flows now pick a
  **Region** and **Channel** from the shipped channel table — the same
  picker the Network Manager uses — instead of raw frequency / spreading
  factor / bandwidth number fields. See
  [Region & Channels](reference/channels.md).
* **Scene editor footer is pinned.** The cost-estimator **Total** badge
  and the Delete / Duplicate / Save / Run buttons stay fixed at the
  bottom of the editor, so they're reachable without scrolling past a
  long action list. The Pair Assistant dialog is also wider so the
  region + channel dropdowns fit without a horizontal scrollbar.

### Wire protocol

Unchanged. `OPC_RF_CONFIG` carries the same 12-byte body; its node-side
behaviour was extended to also clear master persistence before the
reboot (see
[Wire protocol — RF configuration](reference/wire-protocol.md) and
[WLED master pairing](RaceLink_WLED/master-pairing.md)).

---

## 2026-05-27 — BroadcastTarget + scene-derived sync scope

### Changed

* **SYNC fires only on involved networks.** A scene whose non-sync
  actions resolve to a strict subset of networks (e.g. target group
  on network A only) now scopes its `sync` action to that subset.
  Uninvolved networks see no SYNC traffic and cannot accidentally
  fire pre-loaded `arm_on_sync` effects.
* **Multi-gateway SYNC is fast again.** Two-gateway setups were
  measured ~104 ms `OPC_SYNC` USB round-trip before this release;
  the threaded fan-out brings it back to ~52 ms, bounded by the
  slowest gateway's air time rather than the sum. Three or more
  gateways scale the same way.
* **Sync-only scenes fall back to all-attached.** Scenes containing
  only `sync` / `delay` actions can't derive a scope from action
  targets — they keep the conservative pre-refactor "fire on every
  attached gateway" behaviour. A deprecation warning is logged so
  the fallback can be tightened to an error in a future release.

### Added — operator-pinned `scene.network_scope` (follow-up iteration)

* **Scope chip in the scene editor header.** Click to open an Auto
  / Explicit picker with a checkbox list of networks. Auto-mode
  chip shows the live server-resolved preview ("Auto · TrackA +
  TrackB"); Explicit pins a specific set.
* **Per-action target filter cascade.** When the scope is Explicit,
  the action's group / device dropdown filters to in-scope networks
  only. Out-of-scope choices disappear from the editor.
* **Out-of-scope warning chip.** Switching to a smaller Explicit
  scope marks any now-out-of-scope action with an *"out of scope"*
  warning + red border on the target picker. Saving is rejected
  with HTTP 400.
* **Sidebar scope badge.** Scenes with Explicit scope show a small
  "N nets" badge next to the label; an amber dot appears when one
  of the scope's networks no longer exists.
* **Fan-out pill in the editor.** When the scene's broadcasts reach
  2+ gateways, a green *"Fan-out: 2 gateways"* pill surfaces above
  the action list. The cost-estimator's airtime figure stays
  single-network (parallel airtime; wall-clock is bounded by the
  slowest radio, not summed).

### Fixed

* Broadcast `PRESET` / `CONTROL` / `OFFSET` fan-out on multi-
  gateway setups — previously only `SYNC` honoured scene scope, so
  broadcast ops with `target_group == 255` failed routing at N≥2
  gateways.

### Wire protocol

Unchanged.

---

## 2026-05-27 — Per-group network migration + unified Manage-groups dialog

A group ended up on the wrong network and the operator had no UI
path to fix it — the bulk-regroup endpoint actively refused
cross-network moves, so the only recovery was NVS-reset + complete
re-discovery. This release adds a group-granular migration path and
consolidates the WebUI surface into a single dialog.

### Added

* **Manage groups dialog** (sidebar ↕ button, formerly "Reorder
  groups") bundles drag-reorder with multi-group network migration.
  Pick rows via checkboxes, choose a Target network, click **Move N
  selected**. Reorder + move are independent Apply buttons —
  operator can do either, both, or several moves in a row without
  closing the dialog.
* **Offline-mode dialog flow:** default **Move** uses *block* —
  refuses if any device is offline and reveals **Skip offline** /
  **Force offline** buttons. Skip flips metadata only for offline
  devices (Channel Scan recovers physically); Force attempts the
  wire push anyway.

### Changed

* **Network badge** moved out of the DeviceTable column (now
  removed) into the sidebar group rows and the header band above
  the device table for the currently-selected group. Read-only in
  both places.

### Removed

* `ResortGroupsDialog.vue` + `NetworkMoveDialog.vue` — replaced by
  `ManageGroupsDialog.vue`.

### Wire protocol

Unchanged.

---

## 2026-05-22 — Multi-network reconnect hardening + UX polish

Stage 5 (2026-05-21) shipped the end-to-end multi-USB-gateway plan.
Six bench-test rounds against two physical gateways on a Pi exposed
follow-up issues. This release covers the surgical fixes that
closed each round.

### Changed

* **Central master pill is gone.** The header's master bar now
  carries one pill **per attached gateway** instead of a single
  pill driven by the primary slot. Each pill colour-codes the
  combined Bind + RF state (TX = blue, IDLE = green, RX_WINDOW =
  warm yellow, ERROR = red, conflict = amber border, unbound = red
  border, pending = grey). Hover for full details.
* **Pair Assistant is no longer auto-open.** Replaces the prior
  "popup on every USB flicker" model. Reachable via the new
  reconnect banner, the `⚠ Pair…` header button (visible while any
  gateway needs attention), or the host-settings menu.

### Added

* **Per-network reconnect banner.** When a gateway disappears
  mid-session only that one transport drops out — sibling gateways
  stay fully online. A red banner lists every missing network's
  gateway with a live 5 s countdown, per-row Cancel, global "Cancel
  all", and an "Open Pair Assistant" button. The countdown ticks
  locally and resyncs on every SSE update.
* **Hot-reconnect for known gateways.** The host polls every 5 s
  while any persisted `gateway_mac` is missing from the transport
  list. Replug → next poll attaches it → pill comes back. No host
  restart needed.
* **"Re-discover now"** button in Pair Assistant — operator-driven
  trigger that runs the soft rediscover immediately + clears any
  per-MAC cancels.

### Removed

* **GatewayRfConfigDialog.** The 📡 header button is gone — the
  NetworkManagerDialog channel-edit flow with the Migrate prompt
  covers the operator-visible RF-config use case.

### Fixed

* **Bind-wizard "all dashes" mismatch.** When `GET_RF_CONFIG`
  returned no readback, the wizard used to pop with every "Gateway
  reports" cell blank. Bind eval now parks the record at PENDING
  (grey pill) instead of CONFLICT, no spurious wizard.
* **Pair Assistant title** changed from "Pair Assistant (Single
  Gateway)" to "Pair Assistant" — the Single-Gateway constraint is
  documented in the dialog description, not the title.
* Secondary transport silent on RX, IDENTIFY_REPLY, and disconnect
  detection (listener was not installed).
* Single-transport disconnect leaving a dead transport in the
  controller's transport list with `controller.ready = False`.
* Cascade where one disconnect caused the sibling to flap-cycle
  every 5 s (the soft-rediscover IDENTIFY probe was landing on the
  live sibling's USB-CDC stream).

### Wire protocol

`PROTO_VER_MAJOR/MINOR` unchanged (host + UI only).

---

## 2026-05-21 — Multi-USB-gateway support

The multi-USB-gateway plan landed end-to-end: one host can now drive
several attached gateways, each carrying its own LoRa channel and
its own subset of networks/devices. Single-gateway operators see no
behaviour change.

### Added

* **`RL_Network` domain model** — the operator-visible bundle of a
  name, a `gateway_mac` binding, and an `rf_config`. Groups and
  devices belong to exactly one network at a time. The v1→v2
  persistence migration synthesises a default network on first
  boot so single-gateway deployments inherit the data model
  transparently.
* **Region + channel tables.** EU868 and US915 each ship five
  named channel slots (≥500 kHz separation between every
  same-SyncWord pair). The Network Manager dialog binds against
  the table; the host resolves the seven wire-format `P_RfConfig`
  fields at apply-time. See
  [`reference/channels.md`](reference/channels.md).
* **Gateway-bind state machine.** Per attached gateway:
  `pending` / `bound` / `conflict` / `unbound`. The
  **GatewayBindWizard** auto-opens for `conflict` / `unbound` and
  renders the per-field diff with resolve options
  (accept_gateway / accept_host / create_network / rebind).
* **RF migration engine.** Four-phase pipeline (pre-check → device
  push → gateway switch → verification). Triggered by the bind
  wizard's `accept_host` flow or by `POST
  /api/networks/{id}/migrate`. Stranded devices land in Channel
  Scan recovery.
* **Channel Scan service.** Walks a region's channel table on one
  gateway (volatile-switch → settle → broadcast `OPC_DEVICES` →
  dwell → partition into known/unknown). `try/finally` restores
  the pre-scan config even on mid-channel failure.
* **Cross-network fan-out** — `OPC_SYNC` and broadcast
  `PRESET` / `CONTROL` / `OFFSET` route via per-network helpers
  (`transport_for_group` / `transport_for_device`).
* **Network Manager + Setup-Change Assistant + scene picker.** A
  two-pane CRUD UI plus a session-once auto-open assistant that
  diffs against the persisted setup and offers one-click hand-offs
  to the right wizard.

### Changed

* **Network-boundary enforcement.** Bulk regroups that span
  networks now return HTTP 400 with a structured detail payload
  before the TaskManager job runs. New groups inherit the default
  network's id.

### Wire protocol

`PROTO_VER_MAJOR/MINOR` unchanged. New opcodes are **additive**:
`OPC_RF_CONFIG` / `OPC_GET_RF_CONFIG` / `GW_CMD_SET_RF_CONFIG` /
`GW_CMD_GET_RF_CONFIG` / `EV_RF_CHANGED` (`0xF6`). Pre-Stage-1
firmware silently ignores them per the protocol's forward-compat
rule. No persistence-format breakage from the v1→v2 migration
engine.

### Docs touched (new)

* [`reference/channels.md`](reference/channels.md) — region/channel
  tables.
* [`RaceLink_Host/multi-network.md`](RaceLink_Host/multi-network.md) —
  operator-facing guide covering bind wizard, RF migration,
  Channel Scan, Setup-Change Assistant, boundary enforcement.

---

## 2026-05-20 — Host WebUI: brand visual identity

End-to-end visual sweep that ports the
[racelink.dev](https://racelink.dev) brand language into the Host
WebUI without restructuring components or operator flows.

### Added

* **RaceLink wordmark** in the header (pink-glowing dot + "RACE" in
  off-white + "LINK" with a pink→cyan gradient text-clip).
* **Self-hosted fonts.** Chakra Petch (display) + Sora (body) as
  GDPR-friendly WOFF2 — no third-party font CDN calls.
* **Brand background.** Two radial glows (pink top-left, cyan
  top-right, both ~12 % opacity) layered over a faint 64 px
  speed-grid that fades out toward the bottom.
* **Button variant taxonomy** — `brand` (Save / Create / Apply /
  Confirm), `run` (Run / Start / Re-sync / Send / Start update),
  `destructive` (Delete + destructive confirm CTAs). Restyled
  `destructive` to fit the outline language.

### Changed

* `--color-accent` tuned blue → neon cyan → medium teal so links,
  checkbox/radio fills, and focus rings stop screaming.
* `--color-card` moved to a semi-transparent dark surface so panels
  read as glass plates over the body atmosphere.
* Native form controls (`<input type="checkbox|radio|range">`,
  `<progress>`, `<meter>`, `<select>`) declare `accent-color:
  var(--color-accent)` — UA defaults (Edge cyan, Firefox blue) no
  longer leak through.

### Fixed

* Favicon was 404-ing because no `<link rel="icon">` was declared.
  Now wired through Vite's `public/` directory so it resolves under
  any URL prefix.

### Docs touched

* **New** contributor playbook: `RaceLink_Host/docs/webui-styling-tips.md`.
* **Updated** `RaceLink_Host/ui-conventions.md` §"Button visual
  variants" cross-references the verb vocabulary with the new
  variant names.

### Non-changes

No protocol, API, or operator-flow changes. Same buttons in the
same places fire the same packets. No new dependencies. No
light-mode support (the reference site has none).

---

## 2026-05-19 — WLED: Headless reliability + SYNC precision

Field-testing pass after the 2026-05-18 Headless landing surfaced
four issues; all four fixed plus a structural cleanup. No wire-
protocol or operator-action changes.

### Fixed

* **First slave silently dropped on Headless-master reboot.** With
  two persisted slaves, only the second received its
  `OPC_SET_GROUP`. Retry-on-busy + 500 ms inter-send grace delay
  ensure the slave is never silently skipped. A 40-slave sweep now
  takes ~20 s, reliable.
* **Master timebase drift on offset scenes.** Slaves stayed in
  sync; the master drifted because it never re-anchored its own
  `strip.timebase` after `setActivePhaseOffsetMs()`. The master
  now re-asserts the invariant after every SYNC.
* **SYNC precision ±240 ms** (Headless-master) vs ±15 ms (regular
  Gateway). The LBT branch hard-overwrote `jitterMaxMs` to a
  50..300 ms random delay, so the `ts24` body field was sampled at
  caller's `millis()` but transmitted up to 300 ms later. Headless
  SYNC now bypasses LBT.
* **Pairing-TX indicator firing for routine SYNC keepalive.**
  Renamed `IND_TX_BLIP` → `IND_PAIRING_TX` (catalog ID 5
  unchanged — wire-stable). Only `SET_GROUP` sends arm the
  indicator; routine traffic produces no flash.

### Added

* **Auto-scene-rebroadcast after pairing.** When a slave joins
  (proactive boot-burst OR individual reactive pairing) the master
  broadcasts the current scene once, 1 s after the last successful
  `SET_GROUP` in the burst. Freshly bound slaves snap to the
  master's visual state instead of staying on their boot colour.
  Debounced (1 s window) so a 10-slave burst collapses to one
  packet. No-op when the master has no current scene yet —
  operator picks a scene first.

### Master-side ACK telemetry (diagnostic only)

Slaves' ACKs to `OPC_SET_GROUP` are now logged on the master
(`RX ACK from XXXXXX echoOpcode=0x03 status=0`) and counted in
`rxAccepted`. No visual indicator — the pairing-TX flash already
covers the per-send case.

### Wire protocol

`PROTO_VER_MAJOR/MINOR` unchanged. Firmware-internal behaviour
fixes + a renamed (but wire-stable) indicator ID.

### Coordinated firmware sync (recommended)

The Gateway + Host copies of `racelink_transport_core.h` need the
same `scheduleSend()` body sync for the SYNC-precision fix to
benefit cross-repo; Gateway's `rl_queueTxNoCad()` can simplify to
a one-liner once done. WLED-side changes work standalone.

---

## 2026-05-19 — Host: faster OTA error path + live error detail + Total-Time badge

Field feedback on the firmware-update workflow surfaced three
operator pain-points after a device fails. All fixed in one pass.
No wire-protocol or operator-action changes.

### Fixed

* **Failure path ~11 s → ~3 s.** AP-Enable per-device ACK wait
  switched from a single 8 s attempt to `1.5 s × 2`. Healthy
  devices ACK in <1 s; the retry recovers a single dropped frame
  without paying the 8 s penalty.
* **AP-Close skipped on the clean-success path.** A successful
  firmware POST triggers a WLED reboot that drops the AP
  automatically — sending an explicit AP-Close into the reboot
  window timed out 3 s per device for nothing. AP-Close now fires
  **only** when AP-Enable ACKed *and* a later step failed (wrong
  OTA password, bad firmware binary, HTTP 401 / 500 / timeout, …),
  so the device's still-broadcasting AP doesn't leak its
  credentials.
* **Live error detail in the per-device row.** The OTA workflow
  publishes a parallel MAC → message map every time it emits a
  stage event. `FwProgressPanel.vue` reads it directly and shows
  the message inline on the red row (e.g. `Timeout waiting for
  CONFIG ACK from <MAC> (AP-enable)`).
* **`RuntimeError:` Python class-name prefix dropped** from all
  operator-visible error strings.
* **Live ETA timer no longer starts at "0:07"** on hosts without
  NTP sync — the timer now anchors on a server-supplied
  `elapsed_s` field instead of `Date.now()/1000 - started_ts`.

### Added

* **Total time: M:SS** badge in the OTA summary panel.

---

## 2026-05-18 — WLED: persistent boot colour + Headless slave registry + pairing-TX indicator

Three coordinated WLED-firmware changes that close long-standing
gaps in node identity persistence and Headless-Mode reboot
behaviour, plus a visible "I'm transmitting" cue for the Headless
Master.

### Added

* **Persistent per-device boot colour.** The boot-time R/G/B pick
  is now rolled once on the very first boot and immediately
  persisted to `cfg.json`. Every subsequent boot reuses the stored
  value — a device always lights up in the same colour until the
  operator changes it. The physical-button click cycle doubles as
  a boot-colour editor: 10 s after the last click, the currently-
  displayed colour is written back.
* **Headless Master persistent slave registry.** Up to 40
  `(addr3, groupId)` records persisted in `cfg.json`. Survives
  reboot and battery swap. After auto-resume probe the master
  sweeps its registry and sends one `OPC_SET_GROUP` per known
  slave so slaves that did not power-cycle alongside the master
  regain their pairing without having to re-emit `IDENTIFY_REPLY`.
  A full 40-slave sweep reads as a continuous green-cyan flash on
  the master.
* **`IND_PAIRING_TX` indicator.** Local-only (never wire-
  triggered). Fires on `SET_GROUP` sends; routine traffic (scene
  broadcast, brightness, 30 s SYNC keepalive, IDENTIFY probes)
  produces no flash. 200 ms throttle prevents back-to-back sends
  from extending the indicator deadline into a sustained overlay;
  a 40-slave re-bind sweep reads as one continuous flash rather
  than a flicker storm.

### Changed

* **Group-id layout.** `HEADLESS_FIRST_GROUP_ID` was 1; the master
  conceptually owned no group. Now: master = group 1 (set on entry,
  cleared on exit), first slave = group 2. Group 0 = unconfigured
  pool, group 255 = broadcast pseudo-group.

### Fixed

* **Flash-wear from pairing-burst saves.** Used to fire one
  `cfg.json` save per slave (40 slaves → ~80 saves / 30 s). A 5 s
  debounce now collapses a 40-slave burst into a single save.

### Wire protocol

`PROTO_VER_MAJOR/MINOR` unchanged. `IND_PAIRING_TX` is append-only
and never travels on the wire; older firmware silently drops
unknown indicator types. The new `Headless Slaves` cfg.json key is
read-as-empty by pre-change firmware, so a mixed-firmware operator
path is benign.

### Non-changes

No operator action required for existing fleets. Coordinated flash
not required — slaves are agnostic to the master-side changes;
`OPC_SET_GROUP` semantics on the wire are unchanged. The first
slave paired under the new firmware on an upgraded master will be
assigned to Group 2 (was Group 1); pre-existing pairings continue
to work via the idempotent Case A path.

---

## 2026-05-17 — Indicator catalog + overlay-rendering refactor + host UI polish

A multi-thread session that landed the operator-facing **Click-to-
Locate** feature, then iteratively cleaned up rendering side
effects.

### Added

* **Click-to-Locate.** Clicking a device name in `DeviceTable.vue`
  (when not in rename-edit mode) and the per-row "Locate" button
  in `BatteryDevicesDialog.vue` both POST `/api/devices/indicate`
  to fire a magenta strobe on the targeted node for 5 s. UI verb
  is "Locate". Toast wording: "Locating …" / "Locate failed …".
* **`IND_IDENTIFY`** (catalog row, magenta `0xFF00CC`,
  operator-locate trigger).

### Changed

* **Indicator catalog standardisation.** STROBE-only (BREATH
  retired for indicators — too subtle in race environments).
  Urgency-coded speed: 235 = slow / positive event, 245 = medium /
  informational / operator action, 250 = fast / error.
* **Indicator rendering — frame-buffer overlay.** The previous
  `setMode(STROBE)` + snapshot/restore approach is gone; indicators
  now render via `Usermod::handleOverlayDraw()` after every segment
  effect has been blended into the strip frame-buffer. The
  underlying effect is never interrupted, so `SEGENV.step` /
  `aux0` advance during the overlay and the device returns to
  fleet phase the instant the overlay clears.

### Fixed

* **MasterBar pill staying IDLE while the banner said "Gateway
  link lost."** The pill now shows `ERROR` (red) whenever
  `gateway.gateway.ready === false`, even if no firmware-side
  `STATE_REPORT` reached the host.
* **`err:` detail field reliably cleared** on the false→true
  `ready` transition.
* **Per-device OTA estimate** bumped 21 s → 30 s to match field
  observations.
* **Post-first-device countdown counting up** instead of down.
  Observed average is now frozen at each `deviceIndex` advance, so
  `remaining = avg × total - elapsed` counts down monotonically at
  1 s/s.

---

## 2026-05-17 — Wire: rename `OPC_SCENE` → `OPC_HEADLESS`

### Changed

* **Identifier-only rename.** The wire byte value (`0x0B`) and body
  layout are **unchanged** — mixed binaries built before and after
  this rename interoperate byte-for-byte.
* `struct P_Scene` → `struct P_Headless` in lockstep.
* `RaceLinkHeadless::buildScenePacket()` →
  `RaceLinkHeadless::buildHeadlessPacket()`. Same signature, same
  emitted bytes.

### Motivation

Today's host-side **RaceLink Scenes** travel as `OPC_CONTROL` on
the wire. A future refactor may give them a dedicated opcode
named `OPC_SCENE` — exactly the name yesterday's Headless-Mode
trigger had grabbed. Renaming today removes the collision before
either side has shipped to operators.

### Coordinated update required across the three repos

The Host's `gen_racelink_proto_py.py` re-run bubbles the new
constant into `racelink_proto_auto.py` automatically. Gateway- and
Host-side passthrough is pending follow-up.

---

## 2026-05-16 — WLED: Headless Mode + central Indicator system

Two coordinated feature waves on the WLED node.

### Added — Headless Mode

* **Five-click on the boot/user button** promotes the device to
  Headless Master after a 1.5-second IDENTIFY_REPLY probe. Any
  incoming M2N traffic during the probe (typically `OPC_SET_GROUP`)
  refuses the promotion (red strobe indicator).
* **Persisted across reboots.** A power-cycled headless master
  re-runs the probe at boot, so a real Gateway that came back up
  while the device was off correctly overrides the headless mode.
* **Master role on the device** — automatic group assignment
  (counter persisted in `cfg.json`, wraps at 254); 30-second
  `OPC_SYNC` autosync keepalive; long-press drives a non-linear
  S-curve brightness fade locally, final value broadcast once on
  release.
* **Gateway always wins (runtime override).** Any M2N packet from
  a non-self sender during active headless triggers immediate
  step-down. Removes the previously possible "two simultaneous
  masters on the channel" race window.

### Added — Indicators

* New central status-notification mechanism. `OPC_INDICATE` carries
  `{type: u8, durationSec: u8}`; receivers look the type up in a
  shared catalog (`racelink_indicators.h`), overlay the indicator
  for the requested duration, restore the underlying segment at
  expiry.
* Initial catalog: `IND_PAIR_CONFIRMED`, `IND_PROBE_REJECTED`,
  `IND_HEADLESS_ENTER`, `IND_HEADLESS_EXIT`. All animated, no pure
  R/G/B/W — project rule.
* **Duration `0` = cancel.** A Host can send `OPC_INDICATE
  (any_type, 0)` to clear an active indicator without showing a
  new one.

### Changed

* **Pair-confirmation visual.** The previous indefinite white
  breath after `OPC_SET_GROUP` is replaced by a 5-second hot-pink
  breath (`IND_PAIR_CONFIRMED`). Operators using the visual cue to
  confirm pairing will need to glance within ~5 s.
* **Probe-reject visual.** The previous 1 Hz red/black blink
  mechanism replaced by an indicator overlay.

### Wire protocol

`PROTO_VER_MAJOR/MINOR` unchanged. Both new opcodes are
**additive** (`OPC_HEADLESS = 0x0B`, `OPC_INDICATE = 0x0C`) — older
firmware silently drops the packets via the RULES-table length
check.

### Non-changes

No operator-visible behaviour change for Gateway+Host fleets. A
device that has never been promoted to headless operates exactly
as before.

---

## 2026-05-15 — Host: firmware-update workflow stabilised + live ETA

Multi-device OTA used to fail intermittently on the 2nd or 3rd
device of a fleet. A 10-device fleet now finishes in ~3:30 min with
zero retries or recoveries needed.

### Fixed

* **Per-device sync sequence rewritten.** Post-upload host
  disconnect with `nmcli -w 0`, wait for `IDENTIFY_REPLY` after the
  reboot, wait for the standard `_restore_known_device_group`
  worker to push `SET_GROUP` and ACK, only then send AP-Close.
  AP-Close is now ACK-blocked instead of fire-and-forget.
* **BSSID selection cascade** drops stale scan-cache entries so
  NetworkManager can't pick a previously-flashed node's dead AP.

### Added

* **Pre-commit ETA next to Start button** (`~21 s × <target
  count>`).
* **Live `elapsed · ~remaining left` timer** in the progress panel
  that self-refines once one device completes.
* **Single-line summary in the status pill** (`fwupdate done ·
  (211.4s) · 10/10 ok`) instead of the full per-device JSON dump.

---

## 2026-05-15 — Host: modal-locked long-running dialogs + cooperative task cancel

Long-running operations that previously left the operator without a
status view if the dialog was dismissed mid-flight now lock their
dialog and expose an explicit Cancel button.

### Added

* **`POST /api/task/cancel`** — single generic cancel endpoint.
* **Cancel button** in the Firmware Update dialog. Cancel waits
  for the current device's flash + verify + reconnect to finish
  before breaking out of the per-device loop, so no node is left
  in a half-flashed bootloader state. Worst-case operator wait
  after clicking Cancel is ~60-90 s (one full per-device round-
  trip).
* **`lockClose` prop** on dialogs — `interactOutside` and
  `escapeKeyDown` are blocked; the corner X button is hidden. The
  only way out is an explicit in-dialog action.
* **Browser navigation guard** during long-running tasks (back /
  forward, refresh, tab close, in-app routes) prompts via the
  native confirm.
* **Three-phase Firmware Update state machine** (`config` →
  `progress` → `summary`). Summary phase renders successful /
  failed / skipped device lists, host-Wi-Fi-restore status and
  workflow-level errors.

### Changed

* Same lockdown pattern applied to **WledPresetsDialog**
  (download path) and a lighter variant in **DiscoverDialog**.

### Non-changes

The Wi-Fi-restore in the `finally` block runs regardless, so
cancel cannot strand the host on a device AP.

### Wire protocol

Unchanged.

---

## 2026-05-14 — Host: unified RX reply matcher + single-packet OPC_STREAM

### Fixed

* **Startblock Control on a device with empty slots silently
  rejected.** `OPC_STREAM` now accepts single-packet streams
  (`totalPackets >= 1`) on both sender and receiver. Previously
  anything shorter than two 8-byte chunks was rejected, which is
  exactly the region the startblock per-slot payload falls into
  when a slot has no pilot assigned. Saves ~30-50 ms of time-on-
  air per empty slot at SF7 / BW250.
* **Noisy `try_match MISS opc=ACK ... pending_keys=0` debug
  log** on every legitimate stream / discovery / status ACK. The
  replacement `NO_MATCH` line only fires when a matcher actually
  had the right bucket key but its full filter rejected the event
  — a genuinely diagnostic signal.

### Changed

* **Reply-matching primitive unified.** Host-internal cleanup
  merges the previous unicast and broadcast matchers into one
  data structure (`PendingMatcher`). One wait loop, one primitive
  (`GatewayService.send_and_match`). New developer-guide page:
  [Reply Matching (PendingMatcher)](RaceLink_Host/reply-matching.md).

### Wire protocol

`PROTO_VER_MAJOR/MINOR` unchanged. The `OPC_STREAM` ctrl-byte
encoding is identical; only the accept/reject predicate on both
endpoints widened.

### Coordinated flash required

OPC_STREAM single-packet support depends on matching firmware on
both sides. Roll Gateway and all WLED-startblock nodes together.
Hosts on either matcher generation continue to interoperate with
both firmwares (the host change is purely internal refactoring).

---

## 2026-05-07 — RaceLink_WLED: V3↔V4 sync investigation retrospective

A two-day investigation into V3 (ESP32-S2) ↔ V4 (ESP32-S3) phase-
sync drift on sharp-edged effects (Strobe), plus a related "weak
Breathe" symptom on internally-triggered pair-confirmation effects.

**Several speculative code-level patches were tried; none
demonstrably solved the V3↔V4 drift.** The weak-Breathe symptom was
identified as operator-side state divergence (segment geometry on
devices was historically normalized by an auto-applied Boot Preset;
removing the preset exposed the underlying divergence) — a firmware
fix is not needed.

The full retrospective with per-change rollback pointers lives in
the maintainer-internal session archive at
`_private/sessions/dev-session-2026-05-sync-investigation.md`
(gitignored, local-only — relocated from the published docs in
Gruppe 6).

---

## 2026-05-06 — RaceLink_WLED: async ePaper + runtime-configurable pins

### Changed

* **Async ePaper rendering.** The GxEPD2 e-paper driver is now
  driven from a dedicated FreeRTOS worker task. Both `epaperInit()`
  (boot screen, ~1 s) and every refresh (~1 s on the GDEY037T03
  panel) used to block WLED's main loop, freezing LED effects, the
  web UI and LoRa servicing for the duration. The async refactor
  pushes all GxEPD2 calls off the main loop.
* **Runtime-configurable radio + ePaper pins.** Configurable via
  **Config → Usermod Settings → RaceLink** in the WLED Web UI.
  The previous `-D RACELINK_PIN_*` and `-D RACELINK_EPAPER_*`
  build flags become *defaults* per build profile rather than
  hard-coded values, so first-boot behavior on every shipping
  target is unchanged. A saved pin change triggers an automatic
  reboot to re-init SPI on the new pins. Pins are now allocated
  through WLED's PinManager — a conflict with an LED-bus pin fails
  loudly at `radioInit()` time instead of silently breaking SPI.

### Non-changes

* **Radio chip family stays compile-time.** SX1262 vs LLCC68 (and
  any future chip choice) is still selected at build time via
  `-D RACELINK_SX1262` / `-D RACELINK_LLCC68`. Rationale: the
  underlying RadioLib chip-family APIs (SX126x vs SX127x) are not
  interchangeable at the abstract base.

### Breaking — for external embedders only

`epaperInit()` C++ signature changed from no-argument to seven pin
arguments. Only one in-tree caller exists; no external callers.
Operators flashing the new firmware on top of an existing install
keep their `cfg.json` — pin values fall back to the build-time
defaults when a `pins` / `epaper_pins` block is absent.

### Docs touched (new)

* [RaceLink_WLED → Pin configuration](RaceLink_WLED/pin-config.md)
  — operator guide.
* [RaceLink_WLED → Radio modules](RaceLink_WLED/radio-modules.md) —
  developer guide.

---

## 2026-05-04 — Preset terminology cleanup

**Breaking.** Disambiguates the long-standing "WLED Control" vs
RL-preset confusion in operator-saved data and the SSE topic
vocabulary. Wire protocol unchanged.

### Breaking

* **Saved scenes containing `{"kind": "wled_control"}` actions fail
  to load.** Operators must re-save those scenes — the WebUI scene
  editor now offers `Apply RL Effect` (with the 14-field parameter
  form) in their place.
* **Saved Specials configs referencing the `wled_control`
  function key fail to load.** Operators must re-configure the
  affected device's Specials → WLED → RaceLink Preset entry.
* **Third-party SSE consumers subscribed to the `presets` topic
  must switch** to `rl_presets` (RL preset CRUD) and/or
  `wled_presets` (WLED preset upload/select). The legacy union
  topic is gone.
* **Plugins / scripts calling `Controller.sendWledControl` or
  `ControlService.send_wled_control`** must update their call sites
  (renames listed in the maintainer-internal engineering ledger).
  RotorHazard plugin shipping with this release is updated in
  lockstep.

### Removed

* `state_scope.PRESETS` token (and SSE topic `presets`). Callers
  must use `state_scope.RL_PRESETS` / `state_scope.WLED_PRESETS`.

### Changed

* `wled_control` Specials function renamed to `rl_preset`.
  Operator-facing label "WLED Control" → "RaceLink Preset".
* `wled_control` scene action kind renamed to `rl_effect`.
* Classical `wled_preset` (WLED's per-device numeric preset slot,
  `OPC_PRESET`) and host-side `rl_preset` (lookup of a named RL
  preset, emits `OPC_CONTROL`) are unchanged.

### Wire protocol

`OPC_PRESET`, `OPC_CONTROL`, and packet identifiers are unchanged.
RaceLink_Gateway and RaceLink_WLED firmwares interoperate
byte-for-byte with both pre- and post-rename hosts.

---

## 2026-05-04 — Sidebar group rows: live counts + flash

### Added

* **`M / N` per row** — devices currently online out of total
  devices in the group — with a hover tooltip explaining what
  "online" means (replied to the last status query or sent an
  unsolicited `IDENTIFY_REPLY` recently). Falls back to the
  server-side `device_count` when the device list hasn't loaded
  yet on first render.
* **Group rows now flash** the same way the device-table rows do
  when any of their devices receives data. First-render-doesn't-
  flash semantics so a fresh page load doesn't strobe the sidebar.

### Wire protocol

Unchanged (UI-only change).

---

## 2026-05-03 — WebUI: Chrome SSE slot-pool stall fix

### Fixed

* **20–50 s UI freeze in Chrome after ~5 quick switches between
  `/racelink/` and `/racelink/scenes` via in-page links.** The
  freeze also affected any parallel RotorHazard tab on the same
  origin. F5 reload was always fine; Firefox was never affected.
  The fix is three layers (explicit `pagehide` close on the
  client, shorter SSE idle-ping cadence on the server,
  `Connection: close` on the SSE response) — full technical
  write-up in
  [`reference/sse-channels.md`](reference/sse-channels.md)
  §"Connection lifecycle and Chrome HTTP/1.1 slot pool".

### Wire protocol

Unchanged.

---

## 2026-05-03 — Groups target picker: search dialog

### Changed

* **Groups target picker** in the scene editor's unified target
  picker replaces the inline checkbox grid with a compact summary
  chip + a modal selection dialog. The summary shows the selected
  groups in small text together with the total group count and
  total device count across the selection, so the operator can
  scan an action without opening the picker. **Edit groups…**
  opens a dialog with a search field (filters by name or id), a
  scrollable result list, and three batch buttons (Select all
  hits, Deselect all hits, Invert hits). Designed for fleets
  with many groups.

### Wire protocol

Unchanged (UI-only change). No on-disk migration — scene format
unchanged.

---

## 2026-05-02 — Estimator ↔ runner structural sync

### Fixed

* **Cost-badge under-report on sparse-subset `offset_group`
  containers.** A stray `.controller` indirection in the API's
  group-id resolution silently returned `[]`, closing the
  optimizer's Strategy-C gate. Pre-fix reported 8 packets / 121 B;
  post-fix correctly reports 5 packets matching the wire.
* **SYNC body sizing.** The estimator was sizing `OPC_SYNC` with
  `flags=0` (4-byte legacy form); the runner has always sent
  `trigger_armed=True` (5-byte form). The planner now sizes with
  `SYNC_FLAG_TRIGGER_ARMED` so the cost badge matches the wire.

### Changed

* **Single source of truth for dispatch planning.** A new pure
  module is now consulted by both the cost estimator and the
  scene runner — per-kind logic that used to live in two parallel
  implementations is now in one place. A parity test suite runs
  every action shape through (planner, estimator, runner-with-
  recording-stubs) and asserts identical packet counts.

### Wire protocol

Unchanged.

---

## 2026-05-01 — Broadcast / target-picker unification

### Changed

* **Unified `target` shape across every scene action:**
  `{kind: "broadcast"} | {kind: "groups", value: [...]} | {kind:
  "device", value: "<MAC>"}`. The scene editor exposes the
  unified three-radio picker (Broadcast / Groups / Device)
  everywhere, replacing the previous mix of "Group/Device" radios
  + "All groups" checkbox + multi-select + "Scope (broadcast)"
  radio. Pre-unification shapes (`scope`, singular `group`,
  standalone `groups` field on `offset_group`) are migrated on
  read; save-time canonicalisation collapses "every known group
  selected" → `broadcast` so future-added groups are also hit.

### Added

* **Broadcast option** on top-level effect actions (was not
  available before).
* **New** [Broadcast Ruleset](reference/broadcast-ruleset.md)
  reference page (full per-opcode rules across Host / Gateway /
  WLED).
* **New** [Roadmap](roadmap.md) page recording two future-feature
  commitments (capability-agnostic broadcast addressing, group-
  agnostic re-identification).

### Wire protocol

`PROTO_VER_MAJOR/MINOR` unchanged; host + UI change only. Old
persisted scenes load as-is and are rewritten on next save.

---

## 2026-04-30 — Documentation consolidation

### Added

* **`RaceLink_Docs` repository** — the consolidated public
  documentation collection.

### Non-changes

No code or wire-protocol changes.

---

## Template for new entries

```markdown
## YYYY-MM-DD — <release name or component>

### Added
* <operator-facing or contributor-facing addition>

### Changed
* <behaviour or naming change>

### Fixed
* <bug fix>

### Removed
* <surface that was deleted>

### Breaking
* <on-disk shape change, public-API rename, …>

### Wire protocol
<unchanged / additive / older parts cannot follow>
```

Engineering trail (commit SHAs, test counts, internal renames,
stage-by-stage breakdown) goes into the maintainer-internal
engineering ledger, not here.

---

## Useful queries

GitHub releases per repository:

* https://github.com/PSi86/RaceLink_Host/releases
* https://github.com/PSi86/RaceLink_Gateway/releases
* https://github.com/PSi86/RaceLink_WLED/releases
* https://github.com/PSi86/RaceLink_RH-plugin/releases

The wire format is defined in `racelink_proto.h`. A copy that differs from the host repository fails
`tests/test_proto_header_drift.py` there.
