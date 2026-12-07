# Mouse / Trackball Protocol

This document describes the mouse and trackball protocols discovered in the
Keychron Launcher, including the NAPE command set for trackball configuration,
polling rate protocols, and mouse-specific HID communication.

> **Source:** Reverse-engineered from the Keychron Launcher JavaScript bundle.

## Overview

Keychron mice and trackballs communicate via two distinct HID collections
depending on their polling rate:

| Collection    | Usage Page | Usage | Protocol | Report Size |
|---------------|------------|-------|----------|-------------|
| `mouse`       | `0xFFC1` (65473) | 1 | 1K | 32 bytes |
| `mouse_4k`    | `0xFF0A` (65290) | 1 | 4K/8K | 64 bytes |

Mouse communication can be either direct USB or through a 2.4 GHz receiver
(dongle), controlled by `workMode`:

| workMode | Transport    | Transceiver Class |
|----------|-------------|-------------------|
| 0        | Direct USB  | Simple or Feature Report |
| 1        | Via dongle  | Queued with retry |

## Protocol Detection

4K mice undergo additional protocol detection to distinguish 4K from 8K
Nordic:

```
Probe: [1, 0, 129, 1, ..., checksum]
If response[6,7] == [0x34, 0x34] → "8k_nordic"
If response[6,7] == [0x2D, 0x36] → "8k_nordic"
Otherwise                         → "4k"
```

Detected protocol values: `"1k"`, `"4k"`, `"8k_nordic"`, and `"kc_lite"`.

### kc_lite Protocol Variant

A fourth protocol family (`kc_lite`) exists for budget mice. It uses 63-byte
payloads on report ID **179 (`0xB3`)** with single-letter command bytes:

| Cmd byte | Operation | Payload | ACK |
|----------|-----------|---------|-----|
| 65 (`0x41`) | DPI / rate level set | `[65, level, level, values[0..5], min(levelNum,3)]` | `data[0]==228 (0xE4)` or `65` |
| 66 (`0x42`) | Advance params | `[66, lod, sensor_wave, sensor_line, sensor_motion, _, scrollDir+1, _, fps20k+1]` | `data[0]==228 && data[2]==66` |
| 67 (`0x43`) | Debounce | `[67, ms]` (+ per-key: `[2]=17, [3]=key_index, [4]=ms`) | `data[0]==228 && data[2]==67` |

Macros use their own 4-byte step encoding:
`[0, kind<<7 | type, value, 0]`; delay steps are `[0, 15, ms_lo, ms_hi]`;
modifier keys are flagged with type `2` and bit masks 1/2/4/8/16/32/64/128
for Ctrl/Shift/Alt/Gui.

Its asynchronous monitor reports differ from the other protocols:

```
data[0] = 231 (0xE7):
  data[1] = 1 → light event: mode=data[2], speed=data[4],
                brightness=data[5], rgb=data[6..8]
  data[1] = 2 → base event: workMode=data[2], connect=data[3],
                power state/value=data[4..5], dpi level/levelNum=data[6]/data[8],
                pollingRate level=data[7]
data[0] = 229 (0xE5): profile change, current = data[1]
```

## Mouse Report IDs

| Report ID | Hex    | Usage |
|-----------|--------|-------|
| 0         | `0x00` | Standard keyboard-style reports |
| 179       | `0xB3` | kc_lite protocol commands |
| 181       | `0xB5` | Mouse reports (incl. 8K haptic motor) |

## Packet Checksum (8K Protocol)

8K mouse packets use a trailing checksum byte at offset 63:

```
buf[63] = (161 - (sum of bytes 0..62)) & 0xFF
```

The constant 161 (`0xA1`) is the checksum seed.

---

## NAPE Command Set

The "NAPE" commands configure trackball and mouse features. They are sent
under the `KC_MISC_CMD_GROUP` (0xA7) command with sub-command values
in the `0x20`--`0x39` range.

> **Note:** These sub-commands share the same top-level command byte (0xA7)
> as the keyboard misc commands (0x01--0x1C), but target mouse/trackball
> firmware. The name "NAPE" appears to be an internal Keychron codename
> for the trackball product line.

### Sub-Command Map

| Sub-cmd | Hex    | Direction | Description |
|---------|--------|-----------|-------------|
| `KC_USER_CMD_NAPE_GET_ORI`        | `0x20` | Read  | Get trackball orientation |
| `KC_USER_CMD_NAPE_GET_DPI`        | `0x21` | Read  | Get DPI profile settings |
| `KC_USER_CMD_NAPE_SET_DPI`        | `0x22` | Write | Set DPI profile selection |
| `KC_USER_CMD_NAPE_SET_DPI_VALUE`  | `0x23` | Write | Set DPI value for a profile |
| `KC_USER_CMD_NAPE_GET_DPI_VALUE`  | `0x24` | Read  | Get DPI value for a profile |
| `KC_USER_CMD_NAPE_SET_TAPHOLDS`   | `0x25` | Write | Set tap-hold button config |
| `KC_USER_CMD_NAPE_GET_TAPHOLDS`   | `0x26` | Read  | Get tap-hold button config |
| `KC_USER_CMD_NAPE_SET_COMBOS`     | `0x27` | Write | Set button combo config |
| `KC_USER_CMD_NAPE_GET_COMBOS`     | `0x28` | Read  | Get button combo config |
| `KC_USER_CMD_NAPE_SET_GESTURE`    | `0x29` | Write | Set gesture config |
| `KC_USER_CMD_NAPE_GET_GESTURE`    | `0x2A` | Read  | Get gesture config |
| `KC_USER_CMD_NAPE_SET_PROFILE`    | `0x2B` | Write | Set active mouse profile |
| `KC_USER_CMD_NAPE_GET_PROFILE`    | `0x2C` | Read  | Get active mouse profile |
| `KC_USER_CMD_NAPE_SET_LAYER`      | `0x2D` | Write | Set active layer |
| `KC_USER_CMD_NAPE_DEL_COMBOS`     | `0x2E` | Write | Delete button combo |
| `KC_USER_CMD_NAPE_DEL_TAPHOLDS`   | `0x2F` | Write | Delete tap-hold entry |
| `KC_USER_CMD_NAPE_BAT_REPORT`     | `0x30` | Write | Send battery report config |
| `KC_USER_CMD_NAPE_GET_BAT_REPORT` | `0x31` | Read  | Get battery report |
| `KC_USER_CMD_NAPE_SET_ORI`        | `0x34` | Write | Set trackball orientation |
| `KC_USER_CMD_NAPE_GET_LAYER_ORI`  | `0x38` | Read  | Get per-layer orientation |
| `KC_USER_CMD_NAPE_SET_LAYER_ORI`  | `0x39` | Write | Set per-layer orientation |

### Trackball pointer, angle and per-layer DPI

The trackball settings are split into pages: `trackball/pointer` (with
sub-pages `dpi`, `pollingrate` and `legacy`) and `trackball/angle`. The angle
page uses a dial (full circle, fine angle in degrees) and can be set per
mouse layer. Per-layer DPI (slot value, selected slot, slot count) and
per-layer angle are read and written with sub-commands `0x3E`--`0x49`; see
[command-map.md](command-map.md#fine-angle-and-per-layer-dpi-0x420x49) for
the packet layouts. Dynamic DPI and scroll guard are covered below.

### Dynamic DPI (8K mice)

An acceleration curve that scales DPI by pointer speed. The Launcher shows
the page only for 8K-protocol mice whose base info has feature byte 15
(`feature4Flag`) bit 5 (`0x20`) set. The curve is stored per profile.

Packets use report ID **179 (`0xB3`)**, 63-byte payload (the ID is written
separately, see [Mouse Report IDs](#mouse-report-ids)):

```
GET : [0x4F, profile]
      reply (filter data[0]==0x4F && data[1]==profile):
        data[1]      profile
        data[2] & 1  enabled
        data[3]      mode
        data[5]      point count N
        data[6+4i .. 7+4i]  speed (LE16)     for i in 0..N-1
        data[8+4i]          gain  (u8)

SET : [0x4E, profile, enabled, mode, 0, N, then N * {speed_lo, speed_hi, gain}]
      (same 4-byte point stride as GET: speed at 6+4i, gain at 8+4i)
```

`mode` values: `0` custom, `1` classic, `2` natural, `3` jump. Modes 1--3 are
presets of five points each that the Launcher copies into the point list:

| Mode | Points (speed, gain) |
|------|----------------------|
| classic | (0,16) (40,24) (80,32) (140,44) (200,56) |
| natural | (0,16) (20,48) (80,48) (120,48) (200,48) |
| jump | (0,16) (14,16) (30,48) (95,48) (200,48) |

The editor clamps `speed` to 0--200 (first point fixed at 0, points strictly
increasing) and `gain` to 0--56. A gain of 16 is the unscaled baseline in all
three presets; treating it as 1.0x is an inference from the preset values, not
confirmed. Custom-mode points are also cached by the Launcher in browser
storage, so switching to a preset does not lose them.

Live speed preview (report ID **181 / `0xB5`**, 20-byte payload):

```
request : [0xAA]
reply   : data[0]==0xAA
          data[1] 1 or 2 → speed = (data[2] | data[3] << 8) / 10
          data[1] 3      → the Launcher re-sends the request
```

The preview only runs while the page is visible and the mouse is awake.

### Scroll Guard

Suppresses accidental wheel events for a short time after a direction change.
Shown when feature byte 16 (`feature5Flag`) bit 0 is set. Report ID **181
(`0xB5`)**, 20-byte payload:

```
GET : [0x6A, profile]
      reply (filter data[0]==0x6A):
        data[2] == 3         → enabled (anything else → disabled)
        data[3] | data[4]<<8 → time (LE16)

SET : [0x5A, profile, status, time_lo, time_hi, time_lo, time_hi]
      status = 3 (enabled) or 0 (disabled); time is written twice
      ack: data[0]==0xE4 && data[2]==0x5A
```

The default time in the UI is 500; the bundle does not label the unit
(milliseconds is likely). Why the time is repeated at offsets 5--6 is
unknown (possibly a second wheel direction).

### Additional Mouse Sub-Commands

| Sub-cmd | Hex    | Direction | Description |
|---------|--------|-----------|-------------|
| `Get_Force_Gesture_Scroll` | `0x33` (51) | Read | Get force gesture scroll setting |
| `Set_Force_Gesture_Scroll` | `0x32` (50) | Write | Set force gesture scroll setting |

---

## Feature Details

### DPI Configuration

Mice support multiple DPI profiles (typically 4-6). Each profile has
independent X and Y DPI values. The Launcher shows:
- Current DPI profile index
- DPI value per profile
- Maximum report rate supported

#### Trackball DPI Gears and Custom DPI

Trackballs receive enhanced DPI stage controls:
- **DPI Gears (`gearLevelNum`):** Selectable number of active DPI stages (e.g. 1 to 5 stages)
  configured via `getDpiGearValue()` and `setDpiGearValue(levelCount)`.
- **Custom DPI Input:** Direct integer DPI input via `cumstemDPIValue` and `saveCumstemDPI()`.
- **Dedicated Polling Rate Gears:** Trackballs query `pollingGearsSupport` and allow switching
  polling rate stages (`pollingRateLevel`) independently.

### Lift-Off Distance (LOD) & Multi-Level Slider

Mice support configurable Lift-Off Distance (LOD). The advance settings module
(`mouse/advance`) introduces an interactive vertical drag-and-drop LOD slider:

- **Slider Mode (`useLodSlider`):** Automatically engaged when the device exposes
  more than 3 discrete LOD levels (`lodOptions.length > 3`).
- **Interactive Visualizer:** Renders an animated mouse elevation diagram where the mouse graphic
  displaces vertically according to `--lod-mouse-offset` and displays a height indicator
  `--lod-arrow-height`.
- **Multi-Level Hardware Flag (`lodLevelSupport`):**
  When supported by device firmware, the payload sets:
  ```js
  setSysFeature({
    lod: lodLevelSupport ? 0 : (lod ?? 0),
    lodLevel: lodLevelSupport ? (lod ?? 0) : 0,
    sensor: [wave, line, motion, fps20k],
    scrollDir: +!!scrollDir
  })
  ```

### Left Click Lock Keycode (`KC_MS_BTN1_LOCK`)

A latching left-click action:
- **Identifier:** `KC_MS_BTN1_LOCK` (labeled `mouse.key.leftLock`)
- **Behavior:** Toggles a persistent latch on the primary mouse button (Button 1 / Left Click),
  allowing click-and-drag actions without continuously holding the physical button.

### Receiver Pairing Vendor IDs

Mice paired via 2.4 GHz receivers can write custom pairing keys. Pair-key
support is checked for these vendor IDs:
- Supports `VID 0x3434` (13364, Keychron standard)
- Supports `VID 0x362D` (13869, secondary OEM / partner vendor ID)

---

## Trackball First-Class Support & QuickStart

Trackballs are their own product category (`Product Category 3: Trackball`):

- **Dedicated Module:** Handled by route `/trackball/assist`.
- **QuickStart Action Binding:**
  - Physical trackball buttons can be rebound to `KC_F16`--`KC_F20`.
  - When pressed, Keychron Assistant intercepts the keycode and launches a registered application
    (`KeyBindType.App`) or opens a target URL (`KeyBindType.Url`).
  - Physical keycodes are restored on unbinding using `restorePhysicalKey()` and the device's
    `defaultKeyCodes` map.
- **Interactive Diagram Customization:**
  - **Layer Renaming:** Users can rename trackball layers inline via `layer-rename` and `layer-name-input`
    (persisted to local storage).
  - **QuickStart Overlay:** `applyQuickStartLabels()` dynamically replaces the QMK keycode labels on the
    trackball diagram with the bound application name or URL.
  - **Casing Color Cover:** Supports selectable shell/housing colors (`colorCovers`, `switchColor`)
    saved per device ID.
  - **Battery & Charging:** Live battery percentage and charging state rendered directly over the trackball graphic.
- **Dynamic Device Renaming:** Trackball custom names are queried and mapped via `loadTrackballCustomNames()`.

---

## Orientation (Trackball)

The trackball sensor orientation can be rotated to match the physical
mounting angle. Get/set via `NAPE_GET_ORI` / `NAPE_SET_ORI`.

Angles are quantised in 45° steps: the wire value is `angle / 45`
(0=0°, 1=45°, ... 7=315°).

**Per-layer orientation:** sub-commands 56/57 (`0x38`/`0x39`) extend
this with per-layer angles:

```
GET_LAYER_ORI : [0xA7, 56, layer]            → data[2] = angle / 45
SET_LAYER_ORI : [0xA7, 57, layer, angle/45]
```

The global commands (32/52) still apply when no layer is selected; the UI
falls back to them for the "default" angle.

### Trackball State Monitor

Trackballs push asynchronous state using `KC_GET_CURRENT_LAYER` (0xA3) as
the report marker:

```
data[0] = 0xA3
data[1] = active layer
data[2] = orientation units (angle = 45 * value)
data[3] = current DPI index/value
```

The Launcher diffs this stream to emit `LAYER_CHANGE`, `ANGLE_CHANGE`, and
`DPI_CHANGE` monitor events (see [wireless-communication.md](wireless-communication.md)).

### Haptic Motor (8K Mice)

8K-protocol mice expose a haptic motor configuration sent as 20-byte
reports on report ID **181 (`0xB5`)**:

```
Get:
  Request : data[0] = 105 (0x69)
  Response: data[0] = 105
            data[1] = levelTotal
            data[2] = levelCount (defaults to levelTotal)
            data[3..4] = level pair 1 [strength, duration]
            data[5..6] = level pair 2 [strength, duration]
Set:
  Request : data[0] = 89 (0x59)
            data[1] = levelCount (default 6)
            data[2..5] = two [strength, duration] pairs
  ACK     : report with data[0] == 228 (0xE4) && data[2] == 89
```

Not supported on `1k`/`4k` protocols.

### Tap-Hold

Button tap-hold configuration allows a single button to perform different
actions on tap (quick press) vs hold (sustained press). Entries can be
added and deleted.

### Button Combos

Button combinations (pressing multiple buttons simultaneously) can be
mapped to specific actions. Entries can be added and deleted.

### Gestures

Trackball gesture recognition -- specific movement patterns (e.g., swipe,
scroll) are mapped to actions.

### Force Gesture Scroll

A special scroll mode where trackball gestures are interpreted as scroll
inputs. Toggled via sub-commands `0x32` / `0x33`.

### Battery Report

For wireless mice, battery state can be queried:
- `chargeFlag` -- whether the device is charging
- `batteryLevel` -- remaining battery percentage

### Profiles

Mice support multiple saved profiles (DPI, button mapping, etc.), similar
to keyboard analog matrix profiles.

---

## Keyboard-Integrated Pointing Device

Keyboards can carry a trackball or touchpad. They
stay `Keyboard` devices (VIA raw HID, `0xFF60`) and get extra pages:

| Page | Shown when | Commands |
|------|-----------|----------|
| `angle` | backend `o_menu` contains `ANGLE` | `Get/Set_Layer_Ori` |
| `pointer` (DPI) | backend `o_menu` contains `POINTER_DPI` | `*_Dpi*`, `*_Layer_Dpi*`, `*_Custom_Dpi` |
| `advance` → keyset tabs `modtap`, `simultaneous`, `trackball`, `touchpad` | backend `ks_menu` list | `*_Tapholds`, `*_Combos`, `*_Gesture`, `*_Force_Gesture_Scroll`, `*_Auto_Mouse*`, `*_Touch_Speed` |

All of these go through the nested `[0xA7, 0x20, sub, ...]` group described in
[command-map.md](command-map.md#nape-settings-group-0xa7--0x20). Feature
objects are always created on keyboards (`feature.combo`, `tapHold`,
`gesture`, `touch`, `autoMouse`, `angle`, `dpi`); the backend flags decide
whether the UI uses them.

**Auto-mouse layer:** fields are `threshold`, `timeoutMs`, `layer` and up to
four `holdKeys` (`0xFF` = unused). By the names (QMK-style auto mouse layer),
the keyboard switches to `layer` once movement passes `threshold` and leaves
it after `timeoutMs`; the exact firmware behaviour is not visible in the
Launcher.

## Feature Flags

The 8K/Nordic base-info packet (request `[0x06]` on report 179) carries five
feature bytes. Flags the Launcher reads:

| Byte | Bit | Flag |
|------|-----|------|
| `feature1Flag` | 0 | `scrollSupport` |
| | 1 | `debounceSupport` |
| | 3 | `MaxAndStepSupport` |
| | 4 | `pollingGearsSupport` |
| | 5 | `profileSupport` |
| | 6 | `rouseOriginSupport` |
| | 7 | `fps20kSupport` |
| `feature2Flag` | 1 | `pairKeySupport` |
| | 2 | `angleSupport` |
| | 3 / 5 / 6 | `triggerSenseSupport` = `"ALL"` / `"LIGHT"` / `"MAGNETIC"` (first set bit wins) |
| | 7 | `scrollSustainSupport` (shows the `leftScrollSustain` / `rightScrollSustain` button functions) |
| `feature3Flag` | 0 | `dpiSeparateSupport` |
| | 1 | `reportRateSeparateSupport` |
| | 7 | `reportRate7LevelSupport` |
| `feature4Flag` | 1 | `customKeySupport` (button custom functions, `mouse/trackball` page) |
| | 2 | `motorSupport` |
| | 4 | `lodLevelSupport` |
| | 5 | `dynamicDpiSupport` (see [Dynamic DPI](#dynamic-dpi-8k-mice)) |
| `feature5Flag` | 0 | `scrollGuardSupport` (see [Scroll Guard](#scroll-guard)) |
| | 5 | `wirelessEnhancementSupport` (Anti-Interference Mode) |

## Extension Settings (8K Mice)

A generic "extension" key/value store, only used on the `8k` protocol (other protocols return `null`).

Single item, report **181 (`0xB5`)**, 20-byte payload, 5 s timeout:

```
GET : [0x47, 0x02, id]
      reply: data[0]==0x47 && data[1]==0x02 && data[2]==id → value = data[3..]
      error: data[0]==0xE4 && data[2]==0x47 && data[1] > 1
SET : [0x47, 0x01, id, value...]       (value from data[3])
      ack:   data[0]==0xE4 && data[2]==0x47, data[1] <= 1 is success
```

Batch, report **179 (`0xB3`)**, 63-byte payload, 5 s timeout:

```
GET : [0x4D]
      reply: data[0]==0x4D → blob = data[2..62] (61 bytes)
      error: data[0]==0xE4 && data[2]==0x4D && data[1] > 1
SET : [0x4C, 0, blob...]   caller passes {offset: bytes}; offset 1..61,
                           bytes land at packet index offset+1, ranges may
                           not overlap or run past offset 61
      ack:   data[0]==0xE4 && data[2]==0x4C, data[1] <= 1 is success
```

The UI does not call the batch commands. Extension ids defined in the
bundle:

| Id | Name | Id | Name |
|----|------|----|------|
| 1 | `Lod` | 10 | `AngleTune` |
| 2 | `RippleControl` | 11 | `PresetLiftCutOff` |
| 3 | `Angle` | 12 | `SensorMode` |
| 4 | `MotionSync` | 13 | `WakeupSources` |
| 5 | `LiftStateIndicator` | 14 | `AutoRfPowerControl` |
| 6 | `ScrollDirection` | 15 | `KeyscanRate` |
| 7 | `GamingMode` | 16 | `LiftGuard` |
| 8 | `Fps20k` | 17 | `WirelessEnhancement` |
| 9 | `AngleTuneEnable` | | |

The UI uses only id 17: the `mouse/advance` page shows an
"Anti-Interference Mode" switch ("Improves connection stability in complex
wireless environments") when `wirelessEnhancementSupport` is set. Value byte
`1` = on, `2` = off. The batch blob layout (which id sits at which offset)
is not visible in the bundle.

## Trigger Sense (HE Mouse Buttons)

Mice with `triggerSenseSupport` get the `mouse/he` page: travel presets
("easy / recommended / hard"), rapid trigger, motor, LED/PD lighting toggle
and a live "scope" plot of travel and optical beam state. Not supported on
`1k`/`4k`.

63-byte payloads on report ID **179 (`0xB3`)**, 22 bytes per button:

```
Get:  [0x65]                         → data[0] = 0x65, data[1] = count,
                                        then count × 22-byte sections at data[2]
Set:  [0x55, count, sections...]     → ACK data[0] = 0xE4 && data[2] = 0x55

Section (offset from section start):
  +0      index
  +1..2   deadBand[0], deadBand[1]
  +3..4   percentPoint[0], percentPoint[1]
  +5..8   scalePoint[0], scalePoint[1]   (LE16 each; UI keeps [1] = max(5, [0] - 10))
  +9      percentValue
  +10..11 scaleValue (LE16)
  +12     low nibble = triggerMode, high nibble = rtEnable
  +13..16 rtValue[0], rtValue[1]         (LE16 each, press / release)
  +17     adcFlag: 1 → +18..21 = two LE16 ADC readings
                   2 → +18 = irTrigger
```

The trigger mode (`+12` low nibble) can be set per button on mice that
distinguish the two buttons.

### IR / HE Mode Button Function

Buttons (on the mouse or on a configurable receiver) can be bound to custom
function type **15** (`CustomFunction`) with sub-type **3** (`IrHeMode`).
It switches buttons between optical (IR) and magnetic (HE) sensing:

```
key params = [3, target, action]
  target: 0 = left button, 2 = right button, 204 (0xCC) = both
  action: 0 = toggle, 1 = IR, 2 = HE
```

UI names: `modeToggleAll`, `modeIrLeft`, `modeHeRight`, and so on.

## Mouse Key Functions

8K mice use 63-byte packets on report **179 (`0xB3`)**:

```
Get all : [0x61]             → data[1] = count, then variable-length entries
                               (key index = low 5 bits of the first byte,
                               entry length = 2 + (first >> 5))
Get key : [0x62, index]      → data[3] = function type, data[4..] = params
Set key : [0x52, index, 0, type, params...]
          ack data[0]==0xE4 && data[1]==0 && data[2]==0x52
```

Configurable receivers use `0x30` / `0x31` / `0x32` instead (see
[bridge-dongle-protocol.md](bridge-dongle-protocol.md#commands)).

**Fn layer (QA builds only):** the key page can switch between a
"default" and an "fn" layer when the mouse reports version >= 6 and the
Launcher runs in its QA environment. The Fn layer uses `0x66` for get key and
`0x56` for set key (ack on `data[2]==0x56`); "get all" still sends `0x61`
but then reads every key in the layout with `0x66`. On the Fn layer the code
writes every choice from the basic tab as type 11 (`Fn`) with no params, which
looks unfinished.

Function types:

| Type | Name |
|------|------|
| 0 | `Remove` |
| 1 | `Mouse` |
| 2 | `Keyboard` |
| 3 | `Media` |
| 4 | `Macro` |
| 5 | `Dpi` |
| 6 | `Light` |
| 7 | `Game` |
| 8 | `ShortCut` |
| 9 | `Disable` |
| 10 | `Profile` (param `[n]`: 0..4 = profile 1..5; 16 is shown as "Cycle Profile") |
| 11 | `Fn` (Fn-layer key, no params) |
| 13 | `PollingRate` |
| 15 | `CustomFunction` / `Custom` (sub-type in the first param byte, below) |

`CustomFunction` sub-types:

| Sub-type | Params | Meaning |
|----------|--------|---------|
| 1 | `[1, 15, 10, 10]` | "Trackball To Scroll" (`cursorScroll`). The constants are fixed in the code; 15 is probably all four directions (see below), 10/10 is unknown (likely speed or step). Only offered in QA builds when `customKeySupport` is set |
| 2 | `[2, dirMask, 7, modMask, keycode]` | Cursor key (`cursorKey`): maps a trackball direction to a key. `dirMask` up=1, down=2, left=4, right=8; `modMask` Ctrl=1, Shift=2, Alt=4, Win=8 (right-hand variants 16..128); `keycode` is the HID usage from the mouse keycode table. The meaning of the constant 7 is unknown |
| 3 | `[3, target, action]` | IR / HE mode (see above) |

### Mouse Trackball Page (`mouse/trackball`)

Page for mice that carry a small trackball (shown when `customKeySupport`
is set; feature byte 4 bit 1). It lists the four scroll directions; for each
one the user picks optional modifiers (Control, Shift, Alt/Option,
Win/Command) and one basic key, then "Submit" writes a `cursorKey` function
(sub-type 2 above). The button index is hard-coded to **2**,
so the trackball appears to be wired as button 2 (the middle position).
Only one direction is sent per submit.

## Game Presets

The `mouse/profile` page offers one-click presets. Levels are indices
(polling rate and LOD indices into the device's tables; trigger-travel and
rapid-trigger levels only apply to HE mice):

| ID | Game | DPI | Polling | LOD | Debounce | Trigger travel | Rapid trigger |
|----|------|-----|---------|-----|----------|----------------|---------------|
| m001 | CS 2 | 800 | 3 | 3 | 4 | 4 | 0 |
| m002 | Apex | 1600 | 5 | 1 | 4 | 5 | 2 |
| m003 | Fortnite | 1600 | 5 | 1 | 4 | 5 | 0 |
| m004 | Valorant | 800 | 3 | 3 | 4 | 4 | 2 |
| m005 | Marvel Rivals | 1600 | 5 | 1 | 4 | 5 | 2 |
| m006 | Overwatch | 1600 | 5 | 1 | 4 | `triggerMode` 1 | -- |
| m007 | PUBG | 800 | 3 | 3 | 4 | 4 | 0 |
| m008 | Call of Duty | 1600 | 5 | 3 | 4 | `triggerMode` 1 | -- |
| m009 | Battlefield | 1600 | 5 | 3 | 4 | 4 | 0 |
| m010 | DOTA2 | 1600 | 5 | 1 | 4 | `triggerMode` 1 | -- |
| m011 | LOL | 1600 | 5 | 1 | 4 | `triggerMode` 1 | -- |
| m012 | Delta Force | 1600 | 5 | 3 | 4 | 4 | 2 |

m006, m008, m010 and m011 set `triggerMode: 1` instead of trigger-travel
and rapid-trigger levels. Every preset uses debounce **4**. Choosing a
preset also switches the active profile and emits a profile-change event.

**Debounce limits:** the advanced page reads an optional
`sys.debounceMin` from the device JSON and uses it as the slider minimum.
Picking a value below 4 ms opens a confirmation dialog first.

---

## Dongle Version Command

Mice can be paired to a dongle, and the Launcher queries the dongle version directly. The request uses `data[0] = 0x00`, `data[2] = 0x81 (129)`, `data[3] = 0x00`.

```
Request:  [0x00, 0x00, 0x81, 0x00]
Response: Filters for data[0] == 0x00 && data[3] == 0x00
          Byte 8: Version Minor/Patch (Minor = (data[8] & 240) >> 4, Patch = data[8] & 15)
          Byte 9: Version Major (Major = data[9])
          Result string: `${Major}.${Minor}.${Patch}`
```

## Mouse State Packet Parsing

When a mouse connects (direct USB or via dongle), the Launcher parses a
state packet containing system parameters:

| Field                 | Description |
|-----------------------|-------------|
| `state`               | Connection state |
| `vid` / `pid`         | Device identification |
| `reportRateMax`       | Maximum polling rate supported |
| `chargeFlag`          | Charging indicator |
| `batteryLevel`        | Battery percentage |
| `profileIndex`        | Active profile |
| `dpiIndex`            | Active DPI profile |
| `dpiX` / `dpiY`       | Current DPI values |
| `reportRate`          | Current polling rate |

### Base Info (Device Data)

Mice have an extensive settings object for system properties, acquired using a
request containing `[0x04, 0, 0x83, 0x03]`:

| Offset | Field                 | Description |
|--------|-----------------------|-------------|
| 0-1    | `systemSleepTime`     | Idle sleep timeout (LE16, seconds) |
| 2-3    | `bleSystemSleepTime`  | BLE idle sleep timeout (LE16, seconds) |
| 4      | `reportRate`          | Current polling rate |
| 5      | `debounceTime`        | Button debounce (ms) |
| 6      | `quickResponse`       | Quick response mode |
| 7      | `buttonWakeupEnable`  | Wake on button press |
| 8      | `moveWakeupEnable`    | Wake on mouse movement |
| 9      | `wheelWakeupEnable`   | Wake on scroll wheel |
| 10     | `wheelReverse`        | Invert scroll wheel direction |
| 11     | `irButtonMode`        | IR button mode |
| 12     | `mouseLeftKeyMode`    | Left click mode |
| 13     | `mouseRightKeyMode`   | Right click mode |
| 14     | `rfPowerMode`         | RF transmission power |
| 15     | `bleNum`              | Bluetooth host slot number |
| 16     | `rptFlag`             | Supported polling rates flag |
| 17-22  | `rptTable`            | 6-byte array of available polling rates |

### Polling Rate

Polling rate is reported as a level index with available levels:

```
levelsVal: [0, 1, 2, 3, 4, 5]  (indices into rate table)
reportRateMax: (hardware maximum)
pollingRate.level: [current_level, ...]
```

---

## Known Mouse Products

| Product Name         | Product ID | Dongle PID | Protocol |
|----------------------|------------|------------|----------|
| M3mini4K             | `0x0620`   | `0xD037`   | 4K       |
| M44K                 | `0x0621`   | `0xD040`   | 4K       |
| M3mini4K (aluminium) | `0x0622`   | `0xD041`   | 4K       |
| M3M24k               | `0x0623`   | `0xD045`   | 4K       |
| M6 4K                | `0x0624`   | `0xD046`   | 4K       |
| M34K                 | `0x07A0`   | `0xD03C`   | 4K       |

---

## Related Documents

- [Launcher Overview](overview.md) -- transceiver classes, buffer construction
- [Bridge / Dongle Protocol](bridge-dongle-protocol.md) -- mouse receiver slots
- [Command Map Comparison](command-map.md) -- NAPE command enum
- [AI Assistant](ai-assistant.md) -- mouse tool catalog built on these commands
