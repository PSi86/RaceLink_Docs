# Wire timing — per-packet wall-clock breakdown

Reference for the per-packet wall-clock cost of a host-initiated send,
from `_send_m2n` entry through the gateway's LoRa transmit cycle and
back to the host's `EV_TX_DONE` wakeup. Distilled from a 2026-05-09
diagnostic instrumentation run; the absolute numbers serve as a
baseline for future regression checks.

> **Source of truth.** `racelink/transport/gateway_serial.py::_send_m2n`,
> `racelink/services/scene_runner_service.py::run`, and the firmware-
> side TX path in
> [`RaceLink_Gateway/src/racelink_transport_core.h::scheduleSend / service`](../RaceLink_Gateway/README.md).
> The Semtech AN1200.13 airtime formula lives in
> `racelink/services/scene_cost_estimator.py::lora_airtime_ms`.

## Per-packet wall-clock decomposition

Every host-initiated unicast or broadcast frame passes through the
following stages. The columns below name the WTIME diagnostic labels
(used inside `gateway_serial.py` during the 2026-05-09 instrumentation
run); the labels are no longer in the source but they remain useful
shorthand for the breakdown.

| Stage  | Definition                                                                                 | Typical cost                     | Notes |
|--------|--------------------------------------------------------------------------------------------|----------------------------------|-------|
| `build`| Frame assembly (`bytes([type_full]) + recv3 + body`) and acquiring `_tx_outcome_cv`.       | ~30 µs                           | Pure Python; sub-millisecond on a Pi 4. |
| `write`| `ser.write(frame)` followed by `ser.flush()`.                                              | ~1.4 – 2.7 ms                    | USB-CDC submission + kernel flush. Linux honours `set_low_latency_mode(True)` on FTDI/CP210x; ESP32-S3 native CDC uses the URB poll defined by the device's `bInterval`. |
| `wait` | `Condition.wait_for(TX_DONE)` — covers the gateway service-loop pickup, radio mode-switch, LoRa airtime, TX_DONE interrupt, USB return, and the host RX-reader wakeup. | LoRa airtime + ~10 ms gateway/USB overhead | Dominant component. |
| `txev` | `_emit_tx(TX_M2N)` — fires the listener fan-out (master state update, gateway-service hooks). | ~30 µs                         | All listeners use non-blocking `put_nowait` for SSE distribution. |
| `outc` | `_emit_tx(TX_OUTCOME)` — final outcome event (SUCCESS / REJECTED / TIMEOUT / USB_ERROR).   | ~20 µs                           | Same fan-out path as `txev`. |

`build` + `write` + `wait` + `txev` + `outc` is the full wall-clock the
caller of `transport.send_*` observes. The runner's
`ActionResult.duration_ms` field measures `_dispatch` start to end and
therefore covers exactly this span (plus the trivial Python wrapping
in `_run_*` and `_execute_plan`).

## Reference values — 2026-05-09

**Hardware:** RotorHazard plugin on Raspberry Pi 4 (Linux); Heltec WiFi
LoRa 32 V3 gateway (ESP32-S3, native USB-CDC enumerated as
`/dev/ttyACM*` via the `cdc_acm` kernel driver); WLED node with
SF7 / BW125 kHz / CR4:5 / explicit-header / CRC-on / preamble = 8 sym.

### Per-packet WTIME breakdown

Six consecutive packets within a single scene execution, mixed action
kinds, no SSE clients connected:

```
opcode         body_len  build  write   wait    txev  outc  total
OPC_OFFSET     7         34 µs  2681 µs 53967 µs 39 µs 25 µs 56748 µs
OPC_OFFSET     2         36 µs  2372 µs 50951 µs 31 µs 17 µs 53409 µs
OPC_OFFSET     2         23 µs  1454 µs 53237 µs 22 µs 12 µs 54749 µs
OPC_OFFSET     2         23 µs  1380 µs 52350 µs 21 µs 12 µs 53789 µs
OPC_CONTROL  21          24 µs  1977 µs 77724 µs 25 µs 16 µs 79768 µs
OPC_SYNC       5         23 µs  2209 µs 51931 µs 76 µs 17 µs 54259 µs
```

* Average per-packet `total` (this run): **~58.7 ms**
* Average per-packet `wait` (this run): **~57.0 ms**
* Variance across `wait` for same-size packets: **±2 ms** (consistent
  with normal scheduler jitter)

### Per-action SceneRunner timestamps

Single OPC_SYNC action, idx = 2, no SSE clients:

```
start_emit         19 µs   (no-op when progress_cb is None / no clients)
dispatch        54 672 µs   (= the OPC_SYNC packet's _send_m2n cost)
terminal_emit      29 µs
duration_ms_field  55       (= dispatch time, rounded)
wall_total_us   54 721 µs   (start_emit → terminal_emit return)
```

Action wrap-overhead is ≤ 50 µs for headless runs — negligible
compared to the wire path.

## Comparison vs. theoretical LoRa airtime

For SF7 / BW125 / CR4:5 / CRC-on / explicit-header / preamble = 8 sym,
[`lora_airtime_ms`](https://github.com/PSi86/RaceLink_Host/blob/main/racelink/services/scene_cost_estimator.py)
computes pure Time-on-Air. Subtracting from the observed `wait`
isolates the overhead inside `wait` (gateway pickup, radio setup,
TX_DONE return).

| Frame size                                     | Theoretical airtime | Observed `wait` | Overhead in `wait`  |
|------------------------------------------------|--------------------:|----------------:|--------------------:|
| 9 B (Header7 + 2 B body, OPC_OFFSET tail)      | ~41 ms              | ~52 ms          | **~11 ms**          |
| 12 B (Header7 + 5 B body, OPC_SYNC)            | ~41 ms              | ~52 ms          | **~11 ms**          |
| 14 B (Header7 + 7 B body, OPC_OFFSET head)     | ~46 ms              | ~54 ms          | **~8 ms**           |
| 28 B (Header7 + 21 B body, OPC_CONTROL)        | ~67 ms              | ~78 ms          | **~11 ms**          |

The mean overhead inside `wait` is **~10 ms** in this run. `write` adds
~2 ms, so a whole send costs **~12.5 ms** on top of its airtime. That
matches the calibration constant baked into the cost estimator
(`WIRE_OVERHEAD_MS_PER_PACKET = 12.0` in
`racelink/services/scene_cost_estimator.py`). Recalibrate only after a
hardware or firmware change that shifts the mean by more than ~3 ms.

## After a question to all nodes

A node answers 50 to 300 ms after a question. From the question on until its
answer is out, its radio is in standby and hears nothing. When it finds the
channel busy, it tries again 100 to 200 ms later, now and then twice.

`_send_m2n` therefore waits after a broadcast `OPC_STATUS` or `OPC_DEVICES`:

| Situation | The next message goes out |
|---|---|
| Nobody answers | 700 ms and two packet airtimes after the question, about 0.8 s at SF7 |
| Nodes answer | 400 ms and two packet airtimes after the last answer, about 0.5 s at SF7 |
| Answers do not end | after 1.5 s and two packet airtimes |

The airtime is the measured time of the question itself. In 79 answered
questions with four to five nodes the last answer was there after 0.58 s
(median), 0.92 s at most. The wait applies to messages of any other part of the
host too: scenes, RotorHazard events, single commands. `OPC_SYNC` gets the time
at which it is really sent. A question to a single node holds up nothing.

The scene cost estimator does not know this wait.

## The estimator's two prediction columns

`scene_cost_estimator.py::ActionCost` publishes two time fields per
action and per scene total:

* `airtime_ms` — pure LoRa Time-on-Air (Semtech AN1200.13). Useful as a
  diagnostic ("how many ms of radio resource does this action use?").
* `wall_clock_ms` — `airtime_ms + N × WIRE_OVERHEAD_MS_PER_PACKET`. The
  predictor against which the runner's measured `actual: NNN ms`
  should be compared.

When eyeballing run results, always compare `actual` against
`wall_clock_ms` (or add `N × 12 ms` to `airtime_ms` manually as a
quick mental check). Comparing `actual` against `airtime_ms` will
always look like a regression — by construction, the wall-clock
includes the wire overhead the airtime does not.

## Recalibration procedure

If the gateway, host hardware, or LoRa parameters change materially
(different SF/BW, different USB chip, different host platform):

1. Re-instrument `_send_m2n` with per-stage timestamps (the WTIME
   labels above are the canonical breakdown).
2. Run a representative scene 2–3 times and capture the per-packet
   `total` values for at least three frame sizes.
3. Compute the per-packet overhead = `total − lora_airtime_ms(frame)`
   averaged across the captured packets. `frame` is the 7-byte header
   plus the body.
4. Update `WIRE_OVERHEAD_MS_PER_PACKET` in
   `racelink/services/scene_cost_estimator.py` with the new mean.
5. Run `pytest tests/test_scene_cost_estimator.py` — at least one
   round-trip test pins the constant in a fixture.

The constant is also surfaced via `lora_parameters()` so the editor's
cost-badge tooltip stays in sync without any extra plumbing.
