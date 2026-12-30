# Troubleshooting

Operator-side index of common problems and where the answer lives.
Each entry links to the page that has the substantive explanation —
this page is a **navigation aid**, not the source of truth.

## Flashing / commissioning

### "esptool says: Failed to connect … No serial data received"

Wrong port, missing USB-bridge driver, missing `dialout` membership on
Linux, a charge-only cable, or the board is simply not in download mode.
→ [`flashing.md`](flashing.md) §"Entering download mode" and
§"Troubleshooting".

### "The flash succeeded but the device stays dark"

The release `.bin` files are **application images**, not full-flash
images. On a chip with no matching bootloader the write lands but
nothing boots — a full four-file flash is needed.
→ [`flashing.md`](flashing.md) §"Route C — full flash (blank chip)".

### "OTA fails with 500 Firmware release name mismatch"

The uploaded image's `WLED_RELEASE_NAME` differs from the running
build's. Expected when converting a stock-WLED node to RaceLink
firmware; tick *Ignore firmware validation* — after verifying the SoC.
→ [`flashing.md`](flashing.md) §"Bootstrapping a blank node through
WLED"; gate detail in
[`reference/wled-ota-gates.md`](reference/wled-ota-gates.md).

## Gateway connection

### The master pill is red and the banner says "Gateway not available"

* `PORT_BUSY` — another process is using the dongle. Close it and
  click *Retry connection*.
  → [`RaceLink_Host/webui-overview.md`](RaceLink_Host/webui-overview.md)
  §"Connection banners and recovery".
* `NOT_FOUND` — the dongle is not plugged in or the OS has not
  enumerated it.
* `LINK_LOST` — the dongle was working but disappeared. The host
  auto-retries with backoff.
  → [`RaceLink_Host/webui-overview.md`](RaceLink_Host/webui-overview.md)
  §"Connection banners and recovery".

### The master pill stays in `UNKNOWN`

The host has not received a state report yet. Click ↻ next to the
pill to send a `GW_CMD_STATE_REQUEST`. Useful after a USB reconnect.
→ [`RaceLink_Host/webui-overview.md`](RaceLink_Host/webui-overview.md)
§"The master bar — gateway badges".

### Two processes can't share the gateway

Only one process can own the USB-LoRa dongle at a time
(`exclusive=True`). If you try to run RotorHazard + standalone
against the same dongle, the second one fails with `PORT_BUSY`.
→ [`RaceLink_Host/architecture.md`](RaceLink_Host/architecture.md) §"Gateway Ownership".

### A RotorHazard receiver and a gateway on the same computer

USB receivers such as an ESP32-C5 can be plugged in beside the gateways.
The host leaves every port alone that RotorHazard has open.
Host 1.0.0 and older write into it when they search for a gateway: at
every start, and every five seconds while a known gateway is missing.

In RotorHazard, choose the receiver by its name under
`/dev/serial/by-id/`, not as `/dev/ttyACM0`. The numbers can change when
the computer starts or a device is plugged in again, and then
RotorHazard looks for its receiver at a gateway. The name stays the
same in every USB socket. *List Ports* on the *Advanced Settings* page shows the names.

## Discovery / device list

### "No device answered"

* The default search reaches only devices without a group. Search in **All
  groups** to see every device in range.
* Devices off / out of range / paired to a different gateway.
* A device listens to the gateway that gave it its group until it restarts.
  Switch it off and on.
  → [`RaceLink_Host/device-setup.md`](RaceLink_Host/device-setup.md)
  §"Discover devices" and §"Node config — single-shot commands".
* The network is on EU868 channel 3, 4 or 5, and the host and the device
  firmware are from before and after these channels changed. The number
  then means two different frequencies. Compare the frequency in MHz, not
  the number.
  → [`reference/channels.md`](reference/channels.md) §"Frequencies that
  are no longer offered".

### "Bulk set group failed"

The bulk-set sends `OPC_SET_GROUP` to each selected device and waits
for an ACK. Offline devices time out individually; the others
continue. Check the masterbar's task summary for the per-device count.
→ [`RaceLink_Host/device-setup.md`](RaceLink_Host/device-setup.md)
§"Bulk actions".

### A device reacts to the wrong group

* The device table shows **not confirmed** next to its group: it was off or
  out of reach when its group changed. Bring it into range and query its
  status, then the host sends the group again.
* It is not marked: send all groups again with **Re-sync group config**.

→ [`RaceLink_Host/device-setup.md`](RaceLink_Host/device-setup.md)
§"Devices that have not confirmed their group".

## Scenes

### "The groups are being updated" or "The groups have changed"

* **"The groups are being updated. Try again in a moment."** The host is
  sending new group numbers to the devices. The scene did not start.
* **"The groups have changed: 5 was …"** The scene was open while someone
  changed the groups, and one of its numbers stands for another group now.
  Nothing was saved or run. The editor shows the present groups; check the
  targets, then save or run again.

### "Run reports OK but nothing happens"

* Targeted group has no capable devices (the editor's cap filter
  prevents this in new scenes; old scenes may not have been edited
  since C5 shipped).
* Targeted devices are offline.
* Targeted devices are still in offset mode and the action carries
  `OFFSET_MODE=0`. The strict gate drops these silently.
  → [`RaceLink_Host/scene-authoring.md`](RaceLink_Host/scene-authoring.md)
  §"Common scene-editor pitfalls" and §"Working with offset mode".

### "Scene editor says I have unsaved changes but I just saved"

The dirty check is byte-exact on the canonical scene shape. Even
whitespace in the label counts.
→ [`RaceLink_Host/scene-authoring.md`](RaceLink_Host/scene-authoring.md)
§"Common scene-editor pitfalls".

### "Cost badge says ≈ 50 ms but my scene takes 5 seconds"

The cost badge shows *radio airtime* — how long the LoRa packets
spend in the air. Delays (`Delay` action) and host-side runner
overhead are not included.
→ [`RaceLink_Host/scene-authoring.md`](RaceLink_Host/scene-authoring.md)
§"Common scene-editor pitfalls".

### Cyclic effects (Breathe, Pacifica, …) phase-lock across groups

A *cyclic* effect (one whose render is a direct function of
`strip.now`) used to collapse to zero phase difference in offset
mode. Recent WLED-usermod firmware fixes this via a persistent
per-device phase offset re-asserted after every SYNC — flash the
node. For older firmware, prefer state-machine effects
(*Traffic Light*, *Color Wipe*, *Scan*) when authoring offset scenes.
→ [`reference/opcodes.md`](reference/opcodes.md) §"Cyclic-effect phase-lock"
(canonical explanation);
[`reference/deterministic-effects.md`](reference/deterministic-effects.md);
[`RaceLink_Host/scene-authoring.md`](RaceLink_Host/scene-authoring.md)
§"Working with offset mode".

## Track effects

### The start/finish gate does not light up in the seat's colour

* It was the pilot's first pass in this race. It never gives a tint.
* **Tint strength** is low, or the seat's colour is close to the colour of
  the running effect.
* **Start/finish group** in RotorHazard's *RaceLink Track Effects* panel is
  *Off*, or the gate is in another group.
* The panel is missing: the RaceLink_Host version is too old.
* RotorHazard reported that the gateway did not answer: its firmware is too
  old. After the update, stage the race again.
* The node's firmware is too old. A node that supports it has the row
  **RaceLink Track FX** on WLED's *Info* page.
* The gate's brightness is 0, or it shows realtime data.

→ [`RaceLink_RH_Plugin/operator-setup.md`](RaceLink_RH_Plugin/operator-setup.md)
§"The `rl_track_effects` panel".

### The gate lights up white instead of in the seat's colour

The node did not receive the seats' colours, for example because it was
switched on after the race was staged. The next staging sends them again.

## WebUI

### "The whole UI freezes for 20–50 seconds after switching pages a few times in Chrome"

Specifically: switching between *Devices* (`/racelink/`) and
*Scenes* (`/racelink/scenes`) using the in-page links, in Chrome
or another Chromium-based browser. After roughly 5 switches in
quick succession, the next page load — and *every* request to the
same host, including a parallel RotorHazard tab — stalls for tens
of seconds.

This is fixed in current builds by the host's three-layer SSE
connection-lifecycle handling (explicit `pagehide` close,
2 s server-side ping, `Connection: close` on the SSE response).
If you can still reproduce it, you are probably running a build
from before the fix.
→ [`reference/sse-channels.md`](reference/sse-channels.md) §"Connection lifecycle and Chrome HTTP/1.1 slot pool".

Workarounds for older builds: use F5 to navigate (it tears the
SSE socket down hard) or use Firefox (its connection pool
semantics differ and never exhibited the symptom).

## OTA / firmware update

### "HTTP 401 from `/update`"

WLED rejected the firmware POST. Possible causes:

* **Same-network gate.** Most common cause on AP+STA fleets. The
  host POSTs `/settings/sec` automatically on 401 to flip
  `otaSameSubnet=false` and clear any OTA lock. The change persists
  in the device's `cfg.json`.
* **OTA lock with a non-default password.** Override the
  "WLED OTA password" field in the OTA dialog (default `wledota`).
  → [`RaceLink_Host/firmware-updates.md`](RaceLink_Host/firmware-updates.md)
  §"Common OTA failure modes".

### `"AP '<SSID>': authentication failed"`

Wrong WiFi PSK, **or** the device's hostapd is briefly rate-limiting
after recent failed attempts. Wait ~30 s and retry once before
assuming a configuration mistake.
→ [`RaceLink_Host/firmware-updates.md`](RaceLink_Host/firmware-updates.md)
§"Common OTA failure modes".

### `"PIN code required"`

The device has `settingsPIN` set in WLED Security. Clear the PIN on
the device or the OTA cannot proceed (the host does not currently
auto-enter the PIN).

### `"Firmware release name mismatch"`

WLED rejected the binary because its `WLED_RELEASE_NAME` differs
from the running firmware's. Tick "Skip firmware-name validation" in
the OTA dialog and retry. Leave the box unchecked once the fleet is
on a consistent firmware.
→ [`RaceLink_Host/developer-guide.md`](RaceLink_Host/developer-guide.md) §"WLED
OTA gate matrix" — Gate 4.

### "What does NOT help: changing the host's IP/netmask"

The same-network gate uses *the device's* `Network.localIP()`, not
the host's. No host-side IP reconfiguration brings the host into the
device's STA subnet. The host-side auto-unlock POST is the fix.
→ [`RaceLink_Host/firmware-updates.md`](RaceLink_Host/firmware-updates.md)
§"Common OTA failure modes";
[`RaceLink_Host/developer-guide.md`](RaceLink_Host/developer-guide.md) §"WLED
OTA gate matrix".

## WLED node operation

### Physical button on WLED node does not respond

The single short-press (colour change) and the press-and-hold
(brightness fade) gestures are gated behind a 60-second
master-quiet timer: while a paired gateway is talking to the
node, both gestures are suppressed so the button cannot interfere
with a live race. Either wait for ≥60 s of radio silence or power
off the gateway. The triple short press (open hotspot) ignores
the gate and always works.
→ [`RaceLink_WLED/operator-setup.md`](RaceLink_WLED/operator-setup.md) §"Physical button"
and §"Common problems".

## Linux first-time setup

### `nmcli` permission errors during OTA

Run the bundled setup helper once as root:

```bash
sudo $(which racelink-setup-nmcli)
```

Then restart RotorHazard or `racelink-standalone`. The
`$(which …)` form is required because `sudo` strips the venv's
`bin/` from `secure_path`.
→ [`RaceLink_Host/standalone-install.md`](RaceLink_Host/standalone-install.md) §"Linux
first-time setup for firmware updates".

## Build / development

### Gateway: build fails because a pin definition is missing

Check the build flags in `platformio.ini`. The source explicitly
requires several radio and OLED pin definitions at compile time.
→ [`RaceLink_Gateway/README.md`](RaceLink_Gateway/README.md) §Troubleshooting.

### WLED node: build fails because the environment name does not exist

Make sure the env name passed to `pio run -e ...` matches the
`[env:...]` section inside the selected profile.
→ [`RaceLink_WLED/README.md`](RaceLink_WLED/README.md) §Troubleshooting.

### WLED node: wrong pin mapping or non-working radio

Check the `RACELINK_PIN_*` definitions and modem selection in the
chosen build profile.
→ [`RaceLink_WLED/README.md`](RaceLink_WLED/README.md) §Troubleshooting.

## Diagnostic logs

* The host's diagnostic log goes either to the RotorHazard log
  (plugin mode) or to stderr (standalone mode).
* Every broad-except path logs the exception type + traceback now
  so the log is genuinely useful.
* For wire-level questions see
  [`reference/wire-protocol.md`](reference/wire-protocol.md).
* For code questions see
  [`RaceLink_Host/developer-guide.md`](RaceLink_Host/developer-guide.md) and
  [`RaceLink_Host/architecture.md`](RaceLink_Host/architecture.md).
