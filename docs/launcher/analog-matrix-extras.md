# Analog Matrix Extras

This document describes Analog Matrix (Hall Effect) sub-commands and client
behaviour in the Keychron Launcher that go beyond the base protocol.

> **Source:** Reverse-engineered from the Keychron Launcher JavaScript bundle.
> For the base protocol, see [firmware/analog-matrix-protocol.md](../firmware/analog-matrix-protocol.md).

## Naming Differences

The Launcher uses the command name `KC_HE` (0xA9) instead of the firmware's
`KC_ANALOG_MATRIX`. See [command-map.md](command-map.md) for a full
comparison of all sub-command names.

Notable name differences:

| Value | Firmware Name        | Launcher Name              |
|-------|----------------------|----------------------------|
| 18    | `AMC_GET_PROFILE_RAW`| `AMC_GET_PROFILE_BUFFER`   |
| 20    | `AMC_SET_TRAVEL`     | `AMC_SET_TRAVAL` (typo)    |
| 22    | `AMC_SET_SOCD`       | `AMC_SET_ACT_ON_AXIS`      |
| 30    | `AMC_RESET_PROFILE`  | `AMC_CLEAR_PROFILE_BUFFER` |
| 31    | `AMC_SAVE_PROFILE`   | `AMC_SAVE_PROFILE_BUFFER`  |

---

## Additional Sub-Commands

### 0x1D -- AMC_RESET_SINGLE_KEY

Resets a single key's analog configuration back to defaults within a profile,
without resetting the entire profile.

```
Request:  [0xA9] [0x1D] [profile] [row] [col]  (likely)
Response: data[2] = status
```

This is useful for reverting individual key customizations (e.g., a single
DKS or gamepad assignment) without losing other per-key settings.

### 0x50 -- AMC_GET_AXIS_TYPE

"Axis" here means the **magnetic switch model** fitted to the board, not a
joystick axis. The `axis` page lets the user pick it; the default list is
Lime-fast (1), Gateron Jade (2) and TTC KOM (3), and a keyboard definition
can replace it with its own `axisList: [{id, label, color}]`.

```
Request:  [0xA9] [0x50]
Response: data[2]      = switch type id
          data[3..4]   = total travel, LE16, multiplied by the board's
                         travel unit (mm per step) and shown with 2 decimals
```

The Launcher waits for the first matching reply (10 s timeout) and shares
one in-flight read between callers. When the page opens it always reads the
type from the keyboard instead of using a cached value.

### 0x51 -- AMC_SET_AXIS_TYPE

```
Request:  [0xA9] [0x51] [switch type id]
```

The Launcher does not trust the write: it waits for the first report and then re-reads with `0x50`. If the type read
back differs it shows "set error"; if it matches it immediately starts a
calibration run (switching magnets changes the zero point).

---

## Full Sub-Command Map (Launcher)

For reference, here is the complete AMC enum as defined in the Launcher:

| Sub-cmd | Value | Hex    | Description |
|---------|-------|--------|-------------|
| `AMC_GET_VERSION`            | 1   | `0x01` | Protocol version |
| `AMC_GET_PROFILES_INFO`      | 16  | `0x10` | Profile metadata |
| `AMC_SELECT_PROFILE`         | 17  | `0x11` | Switch profile |
| `AMC_GET_PROFILE_BUFFER`     | 18  | `0x12` | Read profile raw bytes |
| `AMC_SET_PROFILE_NAME`       | 19  | `0x13` | Set profile name |
| `AMC_SET_TRAVAL`             | 20  | `0x14` | Set actuation/RT settings |
| `AMC_SET_ADVANCE_MODE`       | 21  | `0x15` | Set DKS/Gamepad/Toggle |
| `AMC_SET_ACT_ON_AXIS`        | 22  | `0x16` | Set SOCD pair (different name) |
| `AMC_RESET_SINGLE_KEY`       | 29  | `0x1D` | Reset single key config |
| `AMC_CLEAR_PROFILE_BUFFER`   | 30  | `0x1E` | Reset profile (different name) |
| `AMC_SAVE_PROFILE_BUFFER`    | 31  | `0x1F` | Save profile (different name) |
| `AMC_GET_CURVE`              | 32  | `0x20` | Joystick response curve |
| `AMC_SET_CURVE`              | 33  | `0x21` | Set response curve |
| `AMC_GET_GAME_CONTROLLER_MODE` | 34  | `0x22` | Get game controller mode |
| `AMC_SET_GAME_CONTROLLER_MODE` | 35  | `0x23` | Set game controller mode |
| `AMC_GET_REALTIME_TRAVEL`    | 48  | `0x30` | Live key travel value |
| `AMC_CALIBRATE`              | 64  | `0x40` | Start calibration |
| `AMC_GET_CALIBRATE_STATE`    | 65  | `0x41` | Calibration state |
| `AMC_GET_CALIBRATED_VALUE`   | 66  | `0x42` | Per-key calibration data |
| `AMC_GET_AXIS_TYPE`          | 80  | `0x50` | Get axis type config |
| `AMC_SET_AXIS_TYPE`          | 81  | `0x51` | Set axis type config |
| *(axis technology bitmap)*   | 82  | `0x52` | Get mechanical/magnetic switch map (hybrid boards) |


### 0x52 -- Mechanical/Magnetic Switch Bitmap

Gated on the `supportMechanical` feature bit (bit 5 of the `AMC_GET_VERSION`
response). Returns a per-key switch technology map for hybrid HE/mechanical
boards:

```
Request : [0xA9] [0x52]
Response: data[2] = row count
          data[3] = col count
          data[4 + 3*row .. +2] = 24-bit LE bitmap per row
                                  bit set   → mechanical switch
                                  bit clear → magnetic (HE) switch
```

### AMC_GET_VERSION Feature Bits

`data[4]` of the `AMC_GET_VERSION` response is a feature bitmap. The
Launcher checks six bits:

| Bit | Feature             |
|-----|---------------------|
| 0   | `switchAxis`        |
| 1   | `resetSingleKey`    |
| 2   | `dkr`               |
| 3   | `turbo`             |
| 4   | `gamepadDisable`    |
| 5   | `supportMechanical` |

The Launcher selects between command-class variants for HE command-set
versions 1--5 (`data[2]`). Snap Tap via the AI tools requires HE version >= 3.

---

## Client-Side Behaviour

Launcher behaviour that a compatible client (or firmware) should know about.
None of it needs extra AMC sub-commands.

- **DKS slot allocation:** adding DKS to several keys reuses the slot
  already holding the same `row/col`, otherwise the first empty slot. If no
  slot is free it stops with "Space full. Delete existing command to set a
  new one." instead of writing past the end. Editing an existing entry
  writes to that entry's own slot index.
- **Five-way stick keys:** layout keys with `stick: 1` are skipped by the
  travel, rapid trigger and calibration selection, by "select all", and by
  the profile import. A stick key may carry `subkey: [[row, col] x 4]`
  (up, right, down, left); the keycap then shows four direction slots and
  each one edits the keymap entry at that `row/col`. The help text says
  "Certain controls, such as the five-way knob, do not require calibration."
- **Calibration completion:** "all keys calibrated" means every layout
  key with a `row/col`, no encoder index (`ei`), not decorative (`d`) and
  not listed in the definition's `skipCalibrationKeys` reports state `"1"`.
  The axis page uses the same rule and shows the five-way note when the
  definition has `skipCalibrationKeys`.
- **Turbo in profile import:** importing a profile file also re-applies
  its turbo keys when the board supports turbo (feature bit 3).

## Notes

- `AMC_RESET_SINGLE_KEY` (0x1D) clears a single key's `analog_key_config_t`
  entry back to the global defaults.
- The `AMC_GET/SET_AXIS_TYPE` (0x50/0x51) commands are in a completely
  different sub-command range (`0x50`+) from the others.
- The `AMC_SET_ACT_ON_AXIS` name for SOCD (0x16) suggests the Launcher may
  treat SOCD and analog axis activation as related concepts.
- The typo `AMC_SET_TRAVAL` (missing 'e') is present in the Launcher's enum
  definition and matches a similar typo (`okmc_traval_config_t`) in the
  firmware C headers.

---

## Related Documents

- [Firmware: Analog Matrix Protocol](../firmware/analog-matrix-protocol.md) -- base protocol docs
- [Firmware: Data Structures](../firmware/data-structures.md) -- analog_key_config_t, okmc_config_t
- [Command Map Comparison](command-map.md) -- full naming comparison
