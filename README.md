# LARPWATT

Tactical power telemetry terminal for macOS. A full-screen HUD showing how many
watts your Mac is pulling, live from the battery controller.

Every number is real (read from `ioreg`, no sudo). The styling is the only fiction.

```
./larpwatt                 # boot sequence → HUD
./larpwatt --no-boot       # straight to the HUD
./larpwatt -t amber -i 0.5 # amber theme, sample every 0.5s
./larpwatt --once          # one plain-text reading
./larpwatt --json          # one reading as JSON (includes the raw frame hex)
```

Needs Python 3 (stdlib only) and a MacBook (desktop Macs have no battery
controller to read). Terminal must be at least 80×24; bigger is better.

## Keys

| Key | Action |
|---|---|
| `Q` / `Esc` | abort |
| `P` / `Space` | freeze / resume feed |
| `+` / `-` | faster / slower sampling (0.25s – 5s) |
| `T` | cycle theme: phosphor → amber → ice → blood |
| `R` | zero the session counters |

## Panels

- **CORE DRAW**: watts the Mac is using right now (the SMC's `SystemLoad`).
- **POWER FLOW**: grid → core → cells, animated in the direction power moves.
  Peak / avg / min, energy burned this session (Wh), sample count.
- **SYSTEMS**: intake vs the adapter's rating, core load, battery reserve + ETA.
- **SCOPE**: history of core draw, with the adapter's limit as a dashed line.
- **RAW FRAME // HEX**: each sample packed into a binary frame and dumped
  `xxd`-style as it "prints". Bytes that changed since the last frame are
  highlighted.
- **CELL TELEMETRY**: pack voltage/current, temp, cycles, health, per-cell voltages.
- **EVENT LOG**: grid lost/restored, new peaks, threat-level changes, low reserve.

## Threat level

On AC: core draw as a fraction of the adapter's rating:
`<35%` NOMINAL · `<60%` GUARDED · `<85%` ELEVATED · `<100%` HIGH · `≥100%` CRITICAL
(above 100% the battery is helping out). On battery: driven by charge level.

## Frame format (big-endian)

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | magic `LPW\x01` |
| 4 | 4 | sequence number |
| 8 | 4 | unix time (s) |
| 12 | 2 | pack voltage (mV) |
| 14 | 2 | pack current (mA, signed, + = charging) |
| 16 | 4 | power in from charger (mW) |
| 20 | 4 | system load (mW) |
| 24 | 4 | battery power (mW, signed) |
| 28 | 2 | temperature (0.01 °C) |
| 30 | 1 | charge (%) |
| 31 | 1 | flags: bit0 AC, bit1 charging, bit2 full, bit3 measured, bit4 stale |
| 32 | 8 | cell voltages (4 × mV, zero-padded) |
| 40 | 1 | gauge blob length N |
| 41 | N | raw `BatteryState` bytes straight from the gauge chip |
| 41+N | 4 | CRC-32 of everything before it |

## Install as a command (optional)

```
ln -s ~/projects/larpwatt/larpwatt /opt/homebrew/bin/larpwatt
```

## Why it says SYNCING after you plug/unplug

macOS updates "charger connected" and "power in" instantly, but the battery's
gauge chip only refreshes its current/voltage every 1–60 s. For that window the
raw data contradicts itself (e.g. a **negative** system load, or cells "charging"
with no charger). larpwatt flags those readings as stale, holds the last good
load as an estimate (`~10.0W`), shows the cells as `SYNC…`, and logs
`GAUGE SYNCING` / `GAUGE SYNCED` in the event log.
