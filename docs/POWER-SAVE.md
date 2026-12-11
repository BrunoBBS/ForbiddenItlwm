# Station power save (`-itlwmps`), personal branch

This branch (`itlwm-power-save`, on top of 0.7.0-beta.3) adds opt-in 802.11 power save for the normal Wi-Fi station on
`iwx` cards (AX201 tested, ThinkPad T14 Gen 2, macOS Sequoia 15.8.3). Without the boot-arg the driver behaves like
0.7.0-beta.3.

## Use

Boot-args:

```
-itlwmps -itlawdloff
```

- `-itlwmps` turns power save on (the firmware dozes between beacons and wakes for each DTIM; 100 ms RX/TX data timeouts,
  as Linux iwlmvm's balanced scheme).
- `-itlawdloff` turns AirDrop off. Keep it: ForbiddenItlwm's AirDrop listener sits on its own channel in promiscuous mode,
  so the radio keeps hopping there and hearing other stations' frames, and power save saves almost nothing.

## Check and compare

Only with `-itlwmps`:

- `ioreg -l -w0 | grep ItlwmPowerSave` shows the power command last sent (`on flags=0x0003 … dtim=1`).
- `sudo sysctl -w debug.itlwm_ps=0` (or `=1`) switches power save live, for an A/B in the same boot.
- `sysctl debug.itlwm_stats` prints counters since the previous read: interrupts, received frames by type, data frames
  (to us / unicast to others / group), firmware notifications by ID, missed beacons, and the beacon timing the firmware has
  next to the latest beacon's (`phase_vs_fw_us` should be 0).

## What it took

1. Power management on with Linux's timeouts, RX timestamps in the firmware's GP2 clock.
2. Beacon-only timing for the BSS (probe responses have no TIM), power save only after the first beacon.
3. The bare AID for the firmware (net80211 keeps `aid | 0xc000`; the firmware looks up the station's TIM bit by it, so a
   dozing station never saw buffered traffic), and `ni_rstamp` kept as the last beacon's time.
4. Data-frame counters, which found the AirDrop listener's traffic.

## Results (battery, display off, idle, AX201, DTIM 1, AirDrop off)

| | Whole system |
|---|---|
| Power save on | 2.92 W |
| Power save off | 3.40 W |
| Wi-Fi off | 2.79 W |

Incoming ping with power save on: about 54 ms average, no loss. With AirDrop on and power save off, the same machine
idled at 3.85 W.
