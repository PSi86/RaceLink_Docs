# Region & Channels — the shipped channel tables

RaceLink's host carries a small per-region lookup table of named
channel slots. The multi-network UI binds against this table rather
than against raw `P_RfConfig` values; the operator picks a channel
by name, and the host resolves the seven wire-format fields at
apply-time.

The table is shipped as code constants (not operator-editable) so
that every entry is pre-audited for compliance, has a stable
name-to-frequency mapping, and clears the cross-channel separation
validator out of the box.

For the operator-facing flows that consume this table (Network
Manager dialog, bind wizard, RF migration, Channel Scan), see
[`../RaceLink_Host/multi-network.md`](../RaceLink_Host/multi-network.md).
For the wire format the table maps to, see
[`../reference/wire-protocol.md`](../reference/wire-protocol.md)
§`P_RfConfig`.

## Table shape

Per region, the host ships at most **5 channels**. Each entry
carries:

| Field | Type | Purpose |
|---|---|---|
| `id` | `int` (1..5) | Stable operator-visible id, 1-based dense |
| `name` | `str` | Short label ("Default", "Alt-1", "High") |
| `freq_hz` | `uint32` | Carrier frequency in Hz |
| `bw_khz_x10` | `uint16` | Bandwidth × 10 (1250 = 125.0 kHz) |
| `sf` | `uint8` | Spreading factor (5..12) |
| `cr_den` | `uint8` | Coding rate denominator (5..8 ⇒ 4/CR) |
| `sync_word` | `uint8` | LoRa SyncWord (PHY-level discriminator) |
| `tx_power_dbm` | `int8` | TX power at the antenna (-9..22, signed). A Heltec V4 gateway cannot go below [5 or 2 dBm](hardware.md#gateway-pin-map) |
| `preamble` | `uint16` | Preamble symbols |

The `id` is what `RL_Network.channel_id` stores; the seven
wire-format fields below it are what flows into `OPC_RF_CONFIG`
/ `GW_CMD_SET_RF_CONFIG` after a `channel_rf_config(region,
channel_id)` lookup.

### EU868 — shipped slots

The 863-870 MHz range is divided into sub-bands with different duty
cycles, with alarm bands in between. A channel has to lie completely
inside one sub-band. All five shipped channels do, and their sub-bands
allow at least 1 % duty cycle without listen-before-talk.

| Id | Name | Frequency | SF | BW | SyncWord | TX | Sub-band and duty cycle |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | Default | 867.700 MHz | 7 | 125 kHz | `0x12` | 14 dBm | 865.0-868.0 MHz, 1 %. The build-flag default; devices ship on this. |
| 2 | Alt-1 | 868.200 MHz | 7 | 125 kHz | `0x12` | 14 dBm | 868.0-868.6 MHz, 1 % |
| 3 | Alt-2 | 866.600 MHz | 7 | 125 kHz | `0x12` | 14 dBm | 865.0-868.0 MHz, 1 % |
| 4 | Alt-3 | 867.200 MHz | 7 | 125 kHz | `0x12` | 14 dBm | 865.0-868.0 MHz, 1 % |
| 5 | High | 869.525 MHz | 7 | 125 kHz | `0x12` | 14 dBm | 869.4-869.65 MHz, 10 % |

Channel 5 has the most airtime. Its frequency is also the LoRaWAN
downlink frequency (RX2), so other devices may use it. Channels 3 and 4
lie between the four frequencies on which RFID readers may transmit
(865.7, 866.3, 866.9 and 867.5 MHz).

The sub-bands are those of
[CEPT ERC Recommendation 70-03](https://docdb.cept.org/document/845),
Annex 1.

#### Frequencies that are no longer offered

Earlier versions used other frequencies for channels 3 to 5. They did
not lie inside one sub-band:

| Channel | Earlier | Now |
|---|---:|---:|
| 3 Alt-2 | 868.700 MHz | 866.600 MHz |
| 4 Alt-3 | 869.200 MHz | 867.200 MHz |
| 5 High | 869.700 MHz | 869.525 MHz |

* **An existing network keeps its frequency.** The update moves
  nothing. The network shows as "Custom" with its real frequency, and
  the Network Manager suggests moving it. See
  [Moving a network off a frequency that is no longer offered](../RaceLink_Host/multi-network.md#moving-a-network-off-a-frequency-that-is-no-longer-offered).
* **A node** does the same: its info page shows
  `custom · 868.700 MHz` instead of a channel number.
* **A Channel Scan of all channels** also searches the three earlier
  frequencies, so a node that was switched off during the move can
  still be found.
* **Update the host first, then the nodes.** While an old and a new
  version are mixed, channels 3 to 5 mean different frequencies to
  them. Channels 1 and 2 are not affected.
* **US915 is unchanged.**

### US915 — shipped slots

US915 is the 902-928 MHz band. The five slots sit inside the
902.3-914.9 MHz LoRaWAN uplink range; ≥500 kHz separation between
every same-SyncWord pair.

| Id | Name | Frequency | SF | BW | SyncWord | TX |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Default | 904.300 MHz | 7 | 125 kHz | `0x12` | 14 dBm |
| 2 | Alt-1 | 905.300 MHz | 7 | 125 kHz | `0x12` | 14 dBm |
| 3 | Alt-2 | 906.300 MHz | 7 | 125 kHz | `0x12` | 14 dBm |
| 4 | Alt-3 | 907.300 MHz | 7 | 125 kHz | `0x12` | 14 dBm |
| 5 | High | 908.300 MHz | 7 | 125 kHz | `0x12` | 14 dBm |

## Separation rule

Two networks the host drives simultaneously must satisfy at least
one of:

* `abs(freq_a - freq_b) >= 500 kHz`, **or**
* `sync_word_a != sync_word_b`.

The SyncWord short-circuit is the LoRa PHY's native discriminator;
two transmitters on the same frequency but different SyncWords look
like noise to each other's receiver. The 500 kHz threshold leaves
headroom for transient drift on 125 kHz channels. The validator
lives in `racelink/domain/rf_policy.py::validate_networks_separation`
and is exercised by the channel-edit save path as well as the
bind / migrate flows in
[`../RaceLink_Host/multi-network.md`](../RaceLink_Host/multi-network.md).

## Compliance disclaimer

The shipped channels are picked to fit common operator deployments
in EU and US ISM bands and pass a desk review against the relevant
ETSI / FCC documents. **Operators are responsible for verifying
their own deployment is legal** — duty cycles, power limits, and
antenna conventions vary by country, local frequency coordination,
and the actual deployment context (indoor vs outdoor, fixed vs
mobile). RaceLink does not enforce duty-cycle limits in firmware;
the operator stays within the ceiling by configuring scenes that
don't saturate the airtime budget.
