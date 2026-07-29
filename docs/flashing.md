# Flashing firmware from a release

How to get a published RaceLink firmware `.bin` onto a **factory-fresh
gateway dongle or WLED node** — on Windows and on Linux, with the
`esptool` command line or with a browser-based web flasher.

> **Audience.** Anyone commissioning hardware for the first time, or
> recovering a device that no longer boots. Once a device runs
> RaceLink firmware you normally never touch this page again —
> subsequent updates go over the air from the host WebUI, see
> [`RaceLink_Host/firmware-updates.md`](RaceLink_Host/firmware-updates.md).
>
> Building firmware yourself is a different task; that lives in
> [`RaceLink_Gateway/README.md`](RaceLink_Gateway/README.md) and
> [`RaceLink_WLED/README.md`](RaceLink_WLED/README.md).

---

## The release artifacts

Both firmware repositories publish pre-built binaries on their GitHub
releases page. Nothing has to be compiled to commission a device.

* Gateway — <https://github.com/PSi86/RaceLink_Gateway/releases>
* WLED nodes — <https://github.com/PSi86/RaceLink_WLED/releases>

### Gateway

| Asset | Target hardware |
|---|---|
| `RaceLink_Gateway-<ver>-WirelessStickV3-ESP32S3.bin` | Heltec Wireless Stick V3 — ESP32-S3 + SX1262, 0.49″ 64×32 OLED |
| `RaceLink_Gateway-<ver>-HeltecWiFiLoRa32V4-ESP32S3.bin` | Heltec WiFi LoRa 32 V4 — ESP32-S3 + SX1262, 0.96″ 128×64 OLED |
| `RaceLink_Gateway-<ver>-sha256.txt` | SHA-256 of every `.bin` in the release |

Both builds are `DEV_TYPE=1` (`RaceLink_Gateway_v4`) and differ only in
OLED panel geometry. Flashing the wrong one of the two gives you a
working gateway with a garbled display — annoying, not fatal.

### WLED nodes

Node assets are named
`RaceLink_WLED-<ver>-<env>-<wled-ref>.bin`, where `<env>` is the build
profile and `<wled-ref>` records which upstream WLED release the
usermod was compiled against.

| `<env>` | SoC | Transport | `DEV_TYPE` | `WLED_RELEASE_NAME` |
|---|---|---|---|---|
| `RaceLink_Node_v1_c3_ct62` | ESP32-C3 (HT-CT62 module) | SX1262 | 10 | `RaceLink_Node_V1_TYPE_10` |
| `RaceLink_Node_v3_s2_llcc68` | ESP32-S2 | LLCC68 | 11 | `RaceLink_Node_V3_TYPE_11` |
| `RaceLink_Node_v3_s2_llcc68_epaper` | ESP32-S2 | LLCC68 | 50 | `RaceLink_Node_V3_TYPE_50` |
| `RaceLink_Node_v4_s3_llcc68` | ESP32-S3 | LLCC68 | 12 | `RaceLink_Node_V4_TYPE_12` |
| `RaceLink_Node_v5_s3_eth` | ESP32-S3 | W5500 Ethernet — **no radio** | 13 | `RaceLink_Node_V5_TYPE_13` |
| `RaceLink_Node_v6_s3_heltec_wpaper` | ESP32-S3 (Heltec Wireless Paper) | SX1262 | 51 | `RaceLink_Node_V6_HeltecWPaper_TYPE_51` |

Plus one `RaceLink_WLED-<ver>-sha256.txt` covering every asset.

!!! warning "Picking the wrong `<env>` is the one mistake that hurts"
    The SoC families are not interchangeable. An ESP32-S3 image on an
    ESP32-C3 does not boot, and the radio pin map, LED pin map and
    chip family are all compile-time. Match the `<env>` in the
    filename to your board before you flash anything. The per-profile
    hardware detail is in
    [`RaceLink_WLED/README.md`](RaceLink_WLED/README.md)
    §"Supported hardware profiles".

!!! warning "The published binaries are EU 868 MHz builds"
    Every shipped profile is compiled with `RACELINK_FREQ_HZ=867700000`
    (see [`RaceLink_Gateway/operator-setup.md`](RaceLink_Gateway/operator-setup.md)
    §"Radio defaults"). There is **no runtime way to change the radio
    band**. Operators outside the EU 868 band must build gateway and
    node firmware from source with a compliant frequency — the release
    binaries are not usable for them. Region background is in
    [`reference/channels.md`](reference/channels.md).

### What is *inside* those `.bin` files

Both release workflows publish the PlatformIO **application image**
(`firmware.bin`) under a stable name. They do **not** publish a
full-flash ("factory") image — the second-stage bootloader and the
partition table are separate build artifacts that stay in the build
directory.

**Every release asset — gateway and node alike — goes to flash offset
`0x10000`.** That is the one number you need, and it is the same for
all eight assets. The rest of this section is the *why*; if you just
want to flash, [pick a route](#which-route-do-i-need) and copy the
command.

### Which route do I need?

| The chip already holds … | You need … |
|---|---|
| A compatible ESP32 bootloader + partition table — a retail dev board straight from the shop, or any board that previously ran an Arduino / WLED / RaceLink build | [Route B](#route-b-esptool-application-image-only) — write the release `.bin` alone at `0x10000`. **Identical command for every asset.** |
| Nothing (bare module on a custom PCB, or a chip you just fully erased) | [Route C](#route-c-full-flash-blank-chip) — write bootloader + partition table + OTA selector + application. Three ready-made command blocks, one per SoC. |
| Working WLED or RaceLink firmware | No flashing at all — go over the air, [Route A](#route-a-no-cable-needed) |

If you do not know which case you are in, **try Route B first**: an
application-only write cannot damage the bootloader, so a wrong guess
costs you nothing but a reboot. If the board then stays dark, go to
Route C.

### The numbers, per release asset

You do not have to read this table to flash a device — Route B needs
none of it and Route C tells you which of the three blocks to copy.
It is here so that the layout the release binaries assume is on the
record.

| Release asset | SoC | Bootloader offset | App offset | App partition | Partition table |
|---|---|---|---|---|---|
| `RaceLink_Gateway-…-WirelessStickV3-ESP32S3.bin` | ESP32-S3 | `0x0` | `0x10000` | 3264 KiB | Arduino `default_8MB.csv` |
| `RaceLink_Gateway-…-HeltecWiFiLoRa32V4-ESP32S3.bin` | ESP32-S3 | `0x0` | `0x10000` | 3264 KiB | Arduino `default_8MB.csv` |
| `…-RaceLink_Node_v1_c3_ct62-….bin` | ESP32-C3 | `0x0` | `0x10000` | 1536 KiB | WLED `WLED_ESP32_4MB_1MB_FS.csv` |
| `…-RaceLink_Node_v3_s2_llcc68-….bin` | ESP32-S2 | **`0x1000`** | `0x10000` | 1536 KiB | WLED `WLED_ESP32_4MB_1MB_FS.csv` |
| `…-RaceLink_Node_v3_s2_llcc68_epaper-….bin` | ESP32-S2 | **`0x1000`** | `0x10000` | 1536 KiB | WLED `WLED_ESP32_4MB_1MB_FS.csv` |
| `…-RaceLink_Node_v4_s3_llcc68-….bin` | ESP32-S3 | `0x0` | `0x10000` | 1536 KiB | WLED `WLED_ESP32_4MB_1MB_FS.csv` |
| `…-RaceLink_Node_v5_s3_eth-….bin` | ESP32-S3 | `0x0` | `0x10000` | 1536 KiB | WLED `WLED_ESP32_4MB_1MB_FS.csv` |
| `…-RaceLink_Node_v6_s3_heltec_wpaper-….bin` | ESP32-S3 | `0x0` | `0x10000` | 1536 KiB | WLED `WLED_ESP32_4MB_1MB_FS.csv` |

Reading the table:

* **The app offset is `0x10000` everywhere.** Both partition tables in
  play put the first application partition (`app0`) there, so Route B
  never needs a per-board decision.
* **The bootloader offset is the only per-SoC value.** ESP32-S3 and
  ESP32-C3 boot from `0x0`; **ESP32-S2 boots from `0x1000`**. It only
  matters in Route C.
* **Two further offsets are fixed by the SoC, not by the build:**
  partition table at `0x8000`, OTA-selector (`otadata`) at `0xe000`.
  Both partition tables above agree on `0xe000`.
* **All six node profiles pin the 4 MB WLED table** via
  `board_build.partitions = ${esp32.default_partitions}` — including
  the ESP32-S3 ones, which thereby override WLED's own 8 MB S3 default.
  So every node image expects the same layout regardless of SoC:
  `nvs 0x9000`, `otadata 0xe000`, `app0 0x10000` (1536 KiB),
  `app1 0x190000`, `spiffs 0x310000` (960 KiB) — 4 MB in total. On a
  node with a larger flash chip (the v6 Heltec Wireless Paper has
  8 MB) everything above 4 MB simply stays unpartitioned.
* **The gateway uses the Arduino 8 MB default table** — its
  `platformio.ini` sets no `board_build.partitions`, and the
  `esp32-s3-devkitc-1` board definition declares an 8 MB chip:
  `app0 0x10000` (3264 KiB), `app1 0x340000`, `spiffs 0x670000`,
  `coredump 0x7F0000`.
* **You never need `--flash-mode` / `--flash-freq` / `--flash-size`.**
  All three default to `keep`, so esptool preserves the values the
  compiled bootloader already carries — which is exactly what the build
  intended. Those flags matter only when *merging* an image, see the
  note at the end of Route C.

!!! note "A classic-ESP32 profile is in the pipeline"
    `RaceLink_Node_v7_classic_esp32_emac` (internal-EMAC Ethernet,
    board `esp32dev`, device type 14) exists in the RaceLink_WLED
    repository but is **not part of any release yet**, so it has no
    asset row above. Being a classic ESP32 it would boot from
    `0x1000`, like the S2 profiles.

---

## Route A — no cable needed

If the device already runs RaceLink firmware, use the host's OTA
workflow: **Firmware Update (OTA)** in the WebUI pushes a node `.bin`
over the node's Wi-Fi AP, one device or a whole fleet at a time. That
is the sanctioned upgrade path and it is documented in
[`RaceLink_Host/firmware-updates.md`](RaceLink_Host/firmware-updates.md).

A node running **stock WLED** (not yet RaceLink) can also be converted
over the air — see [§"Bootstrapping a blank node through
WLED"](#bootstrapping-a-blank-node-through-wled).

The gateway has no OTA path. Every gateway update goes over USB.

---

## Prerequisites

### Windows — driver and COM port

Most supported boards reach the PC through a USB-to-serial bridge chip
rather than the SoC's native USB:

| Bridge chip | Typical board | Driver |
|---|---|---|
| Silicon Labs CP210x | Heltec Wireless Stick V3 / WiFi LoRa 32 V4 / Wireless Paper | [Silicon Labs CP210x VCP](https://www.silabs.com/developer-tools/usb-to-uart-bridge-driver) |
| WCH CH340 / CH341 | generic ESP32 dev boards, many clones | [WCH CH341SER](https://www.wch-ic.com/downloads/CH341SER_EXE.html) |
| FTDI FT232 | older dev boards | [FTDI VCP](https://ftdichip.com/drivers/vcp-drivers/) |
| *native USB-Serial-JTAG* | bare ESP32-S3 / C3 wired straight to USB | in-box on Windows 10/11 — appears as *USB Serial Device* |

Find the port in **Device Manager → Ports (COM & LPT)**, or from
PowerShell:

```powershell
[System.IO.Ports.SerialPort]::GetPortNames()
```

Run it once with the board unplugged and once with it connected — the
entry that appears the second time is yours.

### Linux — port and permissions

The board shows up as `/dev/ttyUSB0` (CP210x, CH340, FTDI) or
`/dev/ttyACM0` (native USB-Serial-JTAG). Confirm which:

```bash
ls /dev/ttyUSB* /dev/ttyACM*
sudo dmesg | tail -20
```

Serial access needs group membership, not `sudo`:

```bash
sudo usermod -aG dialout "$USER"   # some distros use `uucp`
```

Log out and back in, then check with `groups`. Flashing as `root` works
but leaves root-owned state behind and is not needed.

!!! note "Ubuntu / Debian: `brltty` steals CH34x adapters"
    The braille-terminal daemon claims some CH340/CH341 adapters the
    moment they are plugged in, so `/dev/ttyUSB0` appears and vanishes
    again within a second. If `dmesg` shows the port being released
    right after it is created, remove or mask the daemon:

    ```bash
    sudo systemctl mask brltty.path brltty.service
    ```

### Verify the download before you flash

Every release ships a checksum file. A truncated download flashes
happily and then fails to boot, which is a miserable thing to debug.

```powershell
# Windows
Get-FileHash .\RaceLink_Gateway-1.2.3-WirelessStickV3-ESP32S3.bin -Algorithm SHA256
```

```bash
# Linux — verifies every file listed in the manifest
sha256sum -c RaceLink_Gateway-1.2.3-sha256.txt
```

---

## Installing `esptool`

`esptool` is Espressif's official flasher and works identically on
Windows and Linux. It needs **Python 3.10 or newer**; a virtual
environment keeps it out of the way of your system Python.

=== "Windows (PowerShell)"

    ```powershell
    python -m venv $HOME\esptool-env
    & $HOME\esptool-env\Scripts\Activate.ps1
    pip install esptool
    esptool version
    ```

    If activation is refused, the execution-policy note in
    [`RaceLink_Host/standalone-install.md`](RaceLink_Host/standalone-install.md)
    §"Windows installation and usage" applies here too.

=== "Linux"

    ```bash
    python3 -m venv ~/esptool-env
    source ~/esptool-env/bin/activate
    pip install esptool
    esptool version
    ```

    `pipx install esptool` works equally well and keeps the tool on
    `PATH` permanently.

=== "No Python at all"

    Espressif publishes standalone builds for Windows, Linux and macOS
    on the [esptool releases
    page](https://github.com/espressif/esptool/releases). Unpack and
    call the executable directly — every command below works
    unchanged.

!!! note "`esptool` vs `esptool.py`, hyphens vs underscores"
    esptool v5 renamed the entry point from `esptool.py` to `esptool`
    and every subcommand from `write_flash` to `write-flash`. The old
    forms still work but print a deprecation warning and are scheduled
    for removal. This page uses the current spelling; if you are on
    esptool v4, substitute `esptool.py write_flash` and so on.

---

## Entering download mode

ESP32 boards flash from a ROM bootloader that must be active. Most dev
boards enter it automatically — esptool toggles DTR/RTS and the board's
auto-reset circuit does the rest. When that fails (`Failed to connect
… No serial data received`), do it by hand:

1. Hold **BOOT** (also labelled `PRG`, `IO0` or `GPIO0`).
2. Tap **RESET** (also labelled `RST` or `EN`).
3. Release **BOOT**.
4. Run the esptool command within a few seconds.
5. Tap **RESET** again afterwards to leave download mode.

Board-specific notes:

* **Heltec Wireless Stick V3 / WiFi LoRa 32 V4 / Wireless Paper** —
  both buttons are present (`PRG` and `RST`); auto-reset normally
  works, so the manual sequence is a fallback.
* **HT-CT62 module (`RaceLink_Node_v1_c3_ct62`)** — a bare module with
  no buttons. Pull `GPIO0` to `GND` while applying power, and flash
  over a USB-UART adapter on the module's `TX`/`RX` pads. The build
  profile records that these modules are unhappy at high rates: start
  at `--baud 115200` and drop to `19200` (some units need `9600`) if
  the connection attempt fails.
* **Bare ESP32-S3 / C3 on native USB** — after a *manual* download-mode
  entry, esptool cannot always reset the chip back out again, because
  the USB peripheral is part of the ROM bootloader. Add
  `--after watchdog-reset`, or just power-cycle the board when the
  write finishes.

---

## Route B — esptool, application image only

This is the normal case for a retail dev board or any board that has
run an Arduino-based sketch before. The existing bootloader and
partition table stay untouched; only the application partition at
`0x10000` is rewritten.

=== "Windows"

    ```powershell
    esptool --port COM5 --baud 460800 write-flash 0x10000 `
      .\RaceLink_Gateway-1.2.3-WirelessStickV3-ESP32S3.bin
    ```

=== "Linux"

    ```bash
    esptool --port /dev/ttyUSB0 --baud 460800 write-flash 0x10000 \
      ./RaceLink_Gateway-1.2.3-WirelessStickV3-ESP32S3.bin
    ```

Node images work exactly the same way — only the filename changes:

```bash
esptool --port /dev/ttyUSB0 --baud 460800 write-flash 0x10000 \
  ./RaceLink_WLED-0.1.7-RaceLink_Node_v4_s3_llcc68-v0.15.3.bin
```

**There is nothing to decide here.** `0x10000` is correct for all eight
release assets, on every SoC, and no `--chip` or flash-parameter flag is
needed — esptool detects the chip itself and leaves the existing
bootloader's flash settings alone.

Do read the chip line esptool prints before it writes:

```text
Detecting chip type... ESP32-S3
```

If that does not name the SoC your `.bin` was built for
([table above](#the-numbers-per-release-asset)), stop and re-check which
file you picked — that mismatch is the one way to waste an afternoon.

!!! note "If the board previously took an OTA update"
    A board that has done an OTA runs from `app1`, and its OTA-data
    partition still points there — so your fresh write to `app0` is
    ignored and the old firmware boots. Reset the OTA selector once:

    ```bash
    esptool --port /dev/ttyUSB0 erase-region 0xe000 0x2000
    ```

    With an empty OTA-data partition the bootloader falls back to
    `app0`.

---

## Route C — full flash (blank chip)

A bare module on a custom PCB, or a chip you erased with
`erase-flash`, has no bootloader. Four images have to be written:

Four images have to be written; the release supplies only the last one.

| Offset | File | Role |
|---|---|---|
| `0x0` or `0x1000` — **per SoC**, see the blocks below | `bootloader.bin` | second-stage bootloader |
| `0x8000` | `partitions.bin` | partition table |
| `0xe000` | `boot_app0.bin` | OTA selector, points the bootloader at `app0` |
| `0x10000` | the release `.bin` | the application |

### Step 1 — get the three missing files

They come from a local PlatformIO build. One `pio run` is enough; you do
**not** have to upload from PlatformIO, and you do not have to keep the
firmware it produces — the release `.bin` is what gets flashed.

* `bootloader.bin` and `partitions.bin` appear in `.pio/build/<env>/`
  of the [gateway](https://github.com/PSi86/RaceLink_Gateway) or WLED
  checkout you built. Build instructions:
  [`RaceLink_Gateway/README.md`](RaceLink_Gateway/README.md) §"Quick
  start" and [`RaceLink_WLED/README.md`](RaceLink_WLED/README.md)
  §"Quick start". Use the **same `<env>`** as the release asset — that
  is what makes the partition table match.
* `boot_app0.bin` ships with the Arduino-ESP32 framework and needs no
  build:
  * Linux — `~/.platformio/packages/framework-arduinoespressif32/tools/partitions/boot_app0.bin`
  * Windows — `%USERPROFILE%\.platformio\packages\framework-arduinoespressif32\tools\partitions\boot_app0.bin`

Copy all three next to the release `.bin` and work in that folder.

### Step 2 — write, using the block for your SoC

Pick by the SoC column of the
[asset table](#the-numbers-per-release-asset). The `--chip` value and
the bootloader offset are the only things that differ; everything else
is identical.

=== "ESP32-S3 — both gateway assets, node v4 / v5 / v6"

    Bootloader at `0x0`.

    ```bash
    # Linux
    esptool --chip esp32s3 --port /dev/ttyUSB0 --baud 460800 write-flash \
      0x0     ./bootloader.bin \
      0x8000  ./partitions.bin \
      0xe000  ./boot_app0.bin \
      0x10000 ./RaceLink_Gateway-0.1.4-WirelessStickV3-ESP32S3.bin
    ```

    ```powershell
    # Windows
    esptool --chip esp32s3 --port COM5 --baud 460800 write-flash `
      0x0     .\bootloader.bin `
      0x8000  .\partitions.bin `
      0xe000  .\boot_app0.bin `
      0x10000 .\RaceLink_Gateway-0.1.4-WirelessStickV3-ESP32S3.bin
    ```

=== "ESP32-C3 — node v1 (HT-CT62)"

    Bootloader at `0x0`.

    ```bash
    # Linux
    esptool --chip esp32c3 --port /dev/ttyUSB0 --baud 115200 write-flash \
      0x0     ./bootloader.bin \
      0x8000  ./partitions.bin \
      0xe000  ./boot_app0.bin \
      0x10000 ./RaceLink_WLED-0.1.7-RaceLink_Node_v1_c3_ct62-v0.15.3.bin
    ```

    ```powershell
    # Windows
    esptool --chip esp32c3 --port COM5 --baud 115200 write-flash `
      0x0     .\bootloader.bin `
      0x8000  .\partitions.bin `
      0xe000  .\boot_app0.bin `
      0x10000 .\RaceLink_WLED-0.1.7-RaceLink_Node_v1_c3_ct62-v0.15.3.bin
    ```

    The lower baud rate is deliberate — see the HT-CT62 note under
    [§"Entering download mode"](#entering-download-mode).

=== "ESP32-S2 — node v3 and v3-epaper"

    Bootloader at **`0x1000`**, not `0x0`.

    ```bash
    # Linux
    esptool --chip esp32s2 --port /dev/ttyUSB0 --baud 460800 write-flash \
      0x1000  ./bootloader.bin \
      0x8000  ./partitions.bin \
      0xe000  ./boot_app0.bin \
      0x10000 ./RaceLink_WLED-0.1.7-RaceLink_Node_v3_s2_llcc68-v0.15.3.bin
    ```

    ```powershell
    # Windows
    esptool --chip esp32s2 --port COM5 --baud 460800 write-flash `
      0x1000  .\bootloader.bin `
      0x8000  .\partitions.bin `
      0xe000  .\boot_app0.bin `
      0x10000 .\RaceLink_WLED-0.1.7-RaceLink_Node_v3_s2_llcc68-v0.15.3.bin
    ```

Substitute your own port and the exact asset filename you downloaded;
leave the offsets alone.

### Step 3 (optional) — collapse it into one factory image

If you commission devices in batches, merge the four files once into a
single image that is written at offset `0` — one file, one offset, and a
web flasher can handle it:

```bash
# ESP32-S3 gateway
esptool --chip esp32s3 merge-bin -o RaceLink_Gateway-0.1.4-WirelessStickV3-factory.bin \
  0x0 bootloader.bin 0x8000 partitions.bin \
  0xe000 boot_app0.bin 0x10000 RaceLink_Gateway-0.1.4-WirelessStickV3-ESP32S3.bin
```

```bash
# ESP32-S2 node — bootloader part stays at 0x1000, output still starts at 0x0
esptool --chip esp32s2 merge-bin -o RaceLink_Node_v3_s2-0.1.7-factory.bin \
  0x1000 bootloader.bin 0x8000 partitions.bin \
  0xe000 boot_app0.bin 0x10000 RaceLink_WLED-0.1.7-RaceLink_Node_v3_s2_llcc68-v0.15.3.bin
```

Write it with `write-flash 0x0 <factory>.bin`, or hand it to a web
flasher at address `0x0`.

`--flash-mode`, `--flash-freq` and `--flash-size` are **not** needed:
like `write-flash`, they default to `keep`, so the compiled bootloader's
own header survives the merge — for the gateway that is qio / 80 MHz /
8 MB, for the node profiles qio (v3: 40 MHz, v4–v6: 80 MHz). Pass them
only if you are deliberately overriding the build. Full option set in
the [esptool
documentation](https://docs.espressif.com/projects/esptool/en/latest/esp32/esptool/basic-commands.html).

!!! warning "A factory image resets the device, not just its firmware"
    Writing a factory image rewrites the partition table, so anything
    the old layout held becomes unreachable and WLED reformats its
    filesystem on the next boot: presets, `cfg.json`, the RaceLink
    master-MAC binding and the group id are all gone. That is correct
    for commissioning and wrong for an update — for updates use
    [Route B](#route-b-esptool-application-image-only) or OTA.

!!! danger "A factory image is a cable-only artifact — never send it over OTA"
    A merged image is not a valid OTA payload, and the checks that
    normally stop it are weaker than you would hope:

    * **WLED's `/update` rejects it**, but with
      `This firmware file is missing compatibility metadata.` — *not*
      with a release-name mismatch. WLED looks for its metadata
      structure in a ~768-byte window at the very start of the upload
      (`METADATA_OFFSET = 256`, `METADATA_SEARCH_RANGE = 512` in
      `wled00/ota_update.cpp`). In a merged image that window holds
      bootloader bytes; the metadata sits ~`0x10100` into the stream,
      far outside it.
    * **On ESP32-S2** the upload dies even earlier: the merged image
      starts with `0x1000` bytes of `0xFF` padding, and the ESP32
      `Update` library aborts on the first chunk because byte 0 is not
      the image magic `0xE9`. On ESP32-S3 / C3 that check *passes* —
      byte 0 is the bootloader's own `0xE9` — so the S2 safety net does
      not exist there.
    * **With "Ignore firmware validation" ticked, nothing stops it.**
      That checkbox pre-sets `releaseCheckPassed`, so the metadata check
      is skipped entirely and every chunk is written into the inactive
      OTA slot. The slot then begins with a bootloader image instead of
      an application, passes the library's bootable-partition check
      (again `0xE9`), and gets marked as the boot target. Recovery means
      a serial re-flash.

    Keep the two artifacts clearly apart: the release `.bin` is the only
    thing that ever goes to `/update` or into the host's OTA dialog; a
    `-factory.bin` only ever goes over USB.

---

## Web flashers — no installation

Chromium-based browsers expose the Web Serial API, which is enough to
run a full flasher in the browser. **Desktop Chrome or Edge 89+ is
required**; Firefox and Safari do not implement Web Serial. The Linux
port permissions above still apply — the browser needs the same access
to `/dev/ttyUSB0` as esptool does.

### esptool-js — for Route B

<https://espressif.github.io/esptool-js/> is Espressif's official
in-browser build of esptool.

1. Click **Connect** and pick the board's serial port from the
   browser's device chooser.
2. Set **Flash Address** to `0x10000` — the same value for every release
   asset.
3. Choose the release `.bin`.
4. Start the **Program** run and wait for the console to report
   completion.
5. Power-cycle the board.

A merged factory image from [Route C step 3](#step-3-optional-collapse-it-into-one-factory-image)
goes in the same way, with the address set to `0x0` instead.

### ESP Launchpad (DIY tab) — for Route C

<https://espressif.github.io/esp-launchpad/> has a **DIY** mode that
accepts several local files, each with its own flash offset — the
browser equivalent of the four-file Route C command. Use it when you
have `bootloader.bin` / `partitions.bin` / `boot_app0.bin` at hand but
no Python environment. Enter the same offsets as the Route C block for
your SoC:

| File | Offset |
|---|---|
| `bootloader.bin` | `0x0` on ESP32-S3 / C3, `0x1000` on ESP32-S2 |
| `partitions.bin` | `0x8000` |
| `boot_app0.bin` | `0xe000` |
| release `.bin` | `0x10000` |

### install.wled.me — *not* for RaceLink firmware

The WLED web installer only serves the official WLED builds from
`wled/WLED`. It cannot flash a RaceLink node image, and pointing it at
a RaceLink node overwrites the usermod with stock WLED — the node then
disappears from **Discover Devices** until RaceLink firmware is flashed
back.

It is, however, the most convenient way to get a *bootloader* onto a
blank node, which is what the next section uses it for.

---

## Bootstrapping a blank node through WLED

For a node whose flash is blank and where you would rather not set up
PlatformIO, stock WLED can supply the missing bootloader and partition
table, and WLED's own OTA page can then install the RaceLink build.
Gateways have no equivalent path — they need Route C.

1. **Flash stock WLED** with <https://install.wled.me> in desktop
   Chrome or Edge. The installer detects the SoC and writes a complete
   image, bootloader and partition table included.
2. **Join the node's access point** and open its web UI — after a stock
   install that is `WLED-AP` / `wled1234` at `http://4.3.2.1`. (The
   RaceLink builds rename the AP to `WLED_RaceLink_AP`; see
   [`RaceLink_WLED/operator-setup.md`](RaceLink_WLED/operator-setup.md)
   §"Default factory state".)
3. **Open the manual OTA form** — *Settings → Security & Updates →
   Manual OTA Update*, i.e. `http://4.3.2.1/update`.
4. **Tick "Ignore firmware validation"**, choose the **release `.bin`**
   for your node, and press **Update WLED!**.
5. The node reboots into RaceLink firmware. Confirm with the checks in
   [§"First boot"](#first-boot).

!!! warning "Why the checkbox is needed — and what it disables"
    WLED's `/update` handler compares the `WLED_RELEASE_NAME` baked
    into the uploaded image against the running build's and rejects a
    mismatch with HTTP 500 (`Firmware release name mismatch`). Stock
    WLED reports e.g. `ESP32-S3`, the RaceLink build reports
    `RaceLink_Node_V4_TYPE_12` — always a mismatch, so the upload only
    succeeds with validation off. Full gate breakdown in
    [`reference/wled-ota-gates.md`](reference/wled-ota-gates.md).

    The checkbox does not disable one gate, it disables **all** payload
    validation for that upload (`releaseCheckPassed` is pre-set in
    `beginOTA`). With it ticked, you are the only guard against two
    things WLED would otherwise refuse:

    * **An image for the wrong SoC family**, which does not boot.
      Verify the `<env>` in the filename against the
      [asset table](#the-numbers-per-release-asset) first.
    * **A merged `-factory.bin`** from
      [Route C step 3](#step-3-optional-collapse-it-into-one-factory-image).
      Upload the plain release `.bin` here — never a factory image; see
      the danger box in that section for what happens if you do.

The partition table written by the WLED installer stays in place; the
RaceLink application reads the table at runtime, so the layout
difference between stock WLED and the RaceLink profiles is harmless.

---

## First boot

### Gateway

* The OLED lights up and shows TX / RX counters.
* Plug it into the host machine, start the host, and check that the
  master pill in the WebUI header turns cyan (`IDLE`) within a second
  of page load.
* Full walkthrough:
  [`RaceLink_Gateway/operator-setup.md`](RaceLink_Gateway/operator-setup.md)
  §"First-time connection".

### WLED node

* The strip lights up in a single solid colour — red, green or blue,
  rolled once on the very first boot and then persisted.
* Five-click the boot button to check the radio path, or triple-click
  it to open the Wi-Fi AP at `4.3.2.1`.
* `http://<node-ip>/json/info` reports the build; the `release` field
  must read the `WLED_RELEASE_NAME` from the table at the top of this
  page.
* Run **Discover Devices** from the host WebUI to pair the node to your
  gateway. The node answers the first gateway that broadcasts, so a
  freshly flashed node needs no preparation.
* Full walkthrough:
  [`RaceLink_WLED/operator-setup.md`](RaceLink_WLED/operator-setup.md).

---

## Erasing and recovery

```bash
esptool --port /dev/ttyUSB0 erase-flash
```

`erase-flash` wipes the **entire** chip — bootloader, partition table,
application, WLED settings, presets and the RaceLink master-MAC
binding. Afterwards the device can only be revived through
[Route C](#route-c-full-flash-blank-chip). Reach for it only when a
device is in an unknown bad state.

Softer options, in increasing severity:

* **Forget master MAC** from the host WebUI — clears the gateway
  binding, keeps everything else. The canonical way to move a node
  between gateways.
* **Reset to RaceLink defaults** in the Device Options dialog — clears
  host-set overrides, see
  [`RaceLink_WLED/operator-setup.md`](RaceLink_WLED/operator-setup.md)
  §"Reset to RaceLink defaults".
* **WLED factory reset** (*Security & Updates → Reset*) — WLED settings
  only.
* **Filesystem erase** (`pio run -t uploadfs`) — wipes presets,
  segments and settings, keeps the firmware.

---

## Troubleshooting

### `Failed to connect to ESP32-S3: No serial data received`

The chip is not in download mode, or nothing is listening on that port.
Work through: correct port selected → driver installed (Windows) →
`dialout` membership (Linux) → data-capable USB cable, not
charge-only → manual [BOOT/RESET sequence](#entering-download-mode) →
`--baud 115200`.

### esptool reports a different chip than expected

Stop. You are about to write an image for the wrong SoC family. Re-read
the `<env>` in the filename against the table at the top of this page.

### The write succeeds but the device stays dark

Almost always Route B on a chip that has no matching bootloader — or an
OTA selector still pointing at `app1`. Try the
[`erase-region 0xe000 0x2000`](#route-b-esptool-application-image-only)
fix first; if that changes nothing, do a full
[Route C](#route-c-full-flash-blank-chip) flash.

### The COM port disappears right after flashing

Expected on boards using the SoC's native USB: the ROM bootloader's USB
device goes away when the application starts, and the application
re-enumerates (or does not, if `ARDUINO_USB_CDC_ON_BOOT=0`). The
RaceLink node profiles all build with CDC-on-boot **off** because the
boards use an external bridge chip, so a vanished port on a bare-USB
board is a symptom, not the disease — check the wiring, not the
firmware.

### `Permission denied: '/dev/ttyUSB0'` on Linux

Group membership has not taken effect. `groups` must list `dialout`; if
it does not, log out and back in. See
[§"Linux — port and permissions"](#linux-port-and-permissions).

### The browser flasher shows no ports

Web Serial needs desktop Chrome or Edge 89+ over HTTPS. Firefox and
Safari do not implement it. On Linux the browser needs the same
`dialout` access as esptool.

### OTA says `This firmware file is missing compatibility metadata`

WLED could not find its metadata structure in the first ~768 bytes of
the upload. The usual cause is uploading a **merged `-factory.bin`**
instead of the plain release `.bin` — in a merged image that window
holds bootloader bytes. Upload the release asset instead; a factory
image is USB-only. The other cause is a binary that is not a WLED build
at all.

Do **not** work around this with *Ignore firmware validation* — that
lets the merged image through into the OTA slot and costs you a serial
re-flash. Detail in the danger box under
[Route C step 3](#step-3-optional-collapse-it-into-one-factory-image).

### OTA returns HTTP 500 `Firmware release name mismatch`

Expected whenever the uploaded image's `WLED_RELEASE_NAME` differs from
the running build's. Tick **Ignore firmware validation** — and re-check
the SoC first, see the warning in
[§"Bootstrapping a blank node through WLED"](#bootstrapping-a-blank-node-through-wled).
The host's OTA dialog exposes the same escape hatch as *Skip
firmware-name validation*; details in
[`reference/wled-ota-gates.md`](reference/wled-ota-gates.md).

### The node pairs but the gateway never hears it

Radio parameters are compile-time on both sides and must match. Check
the gateway's defaults in
[`RaceLink_Gateway/operator-setup.md`](RaceLink_Gateway/operator-setup.md)
§"Radio defaults" against the node profile's `RACELINK_*` flags. A
mismatched `RACELINK_SYNC_WORD`, spreading factor or frequency produces
exactly this silence.

For everything after commissioning, the operator-side index is
[`troubleshooting.md`](troubleshooting.md).

---

## Where the binaries come from

Both releases are produced by a manually dispatched GitHub Actions
workflow that builds the shipping PlatformIO environments and uploads
the application images plus a SHA-256 manifest. The gateway workflow
builds two environments from its own repository; the WLED workflow
checks out upstream `wled/WLED`, stages the RaceLink usermod and each
shipping build profile into it, and builds every `[env:…]` the profile
declares. Version numbering follows the cross-component policy in
[`versioning.md`](versioning.md).

The release flows themselves are documented in
[`RaceLink_WLED/README.md`](RaceLink_WLED/README.md) §"GitHub release
workflow"; the source-build path for both components is in the
respective repository README.
