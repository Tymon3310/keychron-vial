# DFU Protocols

The Keychron Launcher supports **several firmware update paths**,
each targeting different hardware. This document describes all of them as
reverse-engineered from the Launcher JavaScript bundle.

> **Source:** Reverse-engineered from the Keychron Launcher. See also
> [firmware/wireless-dfu-factory.md](../firmware/wireless-dfu-factory.md).

## Firmware Payload Acquisition

Before any flashing can occur, the Launcher requests the firmware binaries from the Keychron API.

The primary API endpoint used to query firmware updates is:
```
GET https://launcher.keychron.com/api/merchandise/product/vpId/{vpId}
Headers:
  Client: launcher
  Env: Prod
```

The `vpId` is an integer calculated by combining the Vendor ID and Product ID:
`vpId = (vendorId * 65536) + productId`

For example, a Keychron device with `VID 0x3434` (13364) and `PID 0x0437` (1079) has a `vpId` of `875824183`.

If an update is available, the API returns a JSON response containing a download URL for the firmware binary (usually hosted on `cdn.shopify.com` or `sysmgr.keychron.cn`). The Launcher downloads this binary and then routes it to one of the DFU paths below based on the device's hardware type.

## DFU Path Summary

The firmware page first looks at the product definition's `bootloader`
field: `PCA`, `XJ`, `XJ_NEW`, `Nations` and `NXP` have their own flashers,
`KLD` and `telink` use the `AA 55` DFU page (see [zmk-support.md](zmk-support.md#firmware-updates));
anything else goes through WebUSB, where the flasher class is chosen by the
USB device's product name.

| # | Class | Target Hardware | Transport | Selected by |
|---|-------|-----------------|-----------|-------------|
| 1 | STM32 DFU | STM32 MCU | WebUSB (`dfu`/`dfuse` library) | WebUSB device name contains "STM" or "DFU in FS Mode" |
| 2 | STM32WB Bulk | STM32WB MCU | WebUSB bulk transfer (endpoint 1) | WebUSB device name contains "WB" |
| 3 | Nordic nRF | nRF SoC (e.g. B Pro keyboards) | Web Serial (SLIP/HCI, 115200 baud) | `bootloader` = `PCA` |
| 4 | XJ (Xinji) | XJ-based devices | HID report ID 1 (VID `0x34B7`) | `bootloader` = `XJ` |
| 5 | XJ New | Newer XJ devices | HID report ID 0 | `bootloader` = `XJ_NEW` |
| 6 | Realtek CFU | Realtek MCU / Optical Sensor | HID report IDs 45 (`0x2D`) & 42 (`0x2A`) | Device `VID 0x0BDA` (3034), `PID 0x4762` (18274) |
| 7 | Nations (GMJS) | Nations N32 MCU ("Keychron N32 DFU Device") | HID, 64-byte reports | `bootloader` = `Nations` |
| 8 | NXP blhost | NXP LPC5516 | HID, NXP `blhost` command framing | `bootloader` = `NXP` |
| 9 | `AA 55` firmware DFU | Realtek RTL8762G (Ultra, `KLD`) and Telink boards | HID usage page `0x8C`, reports `0xB2`/`0xB1` | `bootloader` = `KLD` or `telink` (firmware page routes `firmware/kld`, `firmware/telink`) |
| 10 | Atmel DFU | ATmega32U4 (`VID 0x03EB`, `PID 0x2FF4`) | WebUSB, Atmel FLIP style DFU class requests | WebUSB device name `ATm32U4DFU`, `ATmega32U4` or `ATmega32U4 DFU` (case insensitive) |

Additionally:
- **Bluetooth DFU:** Updates wireless module firmware over the keyboard's USB HID connection.
- **GMJS Bootloader:** GMJS flashing (`updateByGmjs`) accepts both `VID 0x19F5` (6645) and Keychron `VID 0x3434` (13364).

### Protocol Picker (Match Device)

When the product definition gives no usable `bootloader`, the firmware page
guesses the transport: `Nations` and `XJ` mean HID, a name that matches the
ATmega32U4 pattern or contains `STM`, `WB` or `DFU in FS Mode` means WebUSB.
If it still cannot decide it scans already-permitted devices and, failing
that, shows a "protocol select" dropdown. The help text lists the device
names to pick in the browser dialog: `STM32`, `WB`, `DFU in FS Mode`,
`Boot ROM Open`, `N32 DFU Device` and `ATm32U4DFU`. The radio label for
the WebUSB choice is "STM32 / WB / ATmega32U4".

### NXP blhost Commands

The NXP path speaks the standard NXP MCU bootloader (`blhost`) protocol over
HID. Commands are built as
`[tag, flags, 0, paramCount, param0 (u32 LE), param1 (u32 LE), ...]`. In
replies, `data[1..2]` is the payload length and the payload starts at
`data[3]`; a 32-bit status at payload offset 4 must be `0`. Timeout is 10 s.

### Nations (GMJS) Framing

Firmware is cut into 128-byte blocks. Each block is sent as
`[1, 1, seq, len, data..., cksum]` (`cksum` = two's complement of the byte
sum), split over 64-byte reports. The device acknowledges each block with
`data[0] = 1, data[1] = 1`; after the last block the host sends
`[1, 1, seq, 0, cksum]` to finish.

### Bootloader Name Query

When the keyboard advertises `Bootloader_Jump`, the firmware page asks it for
the name of the bootloader it will jump to, and shows that name in the
"select your device" step:

```
Request : [0xA7, 0x02, 0x03]
Response: data[0] = 0xA7, data[1] = 0x02
          data[4]      = name length n
          data[5..5+n) = ASCII name
```

Display names:

| Name reported | Shown as |
|---------------|----------|
| `HPM DFU Device` | `HPM DFU Device/L0_HE_8K OTA` |
| `LPC5516` | `LPC5516 / USB COMPOSITE DEVICE` (NXP, flashed with the `NXP`/blhost path) |
| `Keychron N32 DFU Device` | `N32 DFU Device` when the board's bootloader type is `Nations` |

The bootloader type in the product definition picks the flasher:
`PCA` (Nordic serial over Web Serial), `XJ`, `XJ_NEW`, `Nations` (`updateByGmjs`), `NXP`
(`updateByBlHost`, HID blhost), otherwise WebUSB DFU. `KLD`/`telink` boards
use a separate page with the `AA 55` DFU.

### DFU Event Enum

All DFU classes report progress via a shared event system:

| Value | Name       | Description |
|-------|------------|-------------|
| 0     | `Erase`    | Erasing flash |
| 1     | `Flashing` | Writing firmware |
| 2     | `Complete` | Update successful |
| 3     | `Error`    | Update failed |

---

## 1. STM32 DFU (WebUSB)

Uses the standard USB DFU protocol (DFU 1.1 / DfuSe) via the `dfu.js` and
`dfuse.js` WebUSB library.

### Detection

- Triggered when the USB device name contains `"STM"` or `"DFU in FS Mode"`
- Checks `DFUVersion == 282` (0x011A) and `interfaceProtocol == 2` for DfuSe

### DFU Descriptor

The Launcher parses the DFU functional descriptor (`bDescriptorType == 33`):

| Field                  | Size | Description |
|------------------------|------|-------------|
| `bmAttributes`         | 1    | Capability bits |
| `wDetachTimeOut`       | 2    | Detach timeout (ms) |
| `wTransferSize`        | 2    | Max transfer size per packet |
| `bcdDFUVersion`        | 2    | DFU version (0x011A = DfuSe) |

`bmAttributes` bits:
- Bit 0: `CanDnload` -- device can receive firmware
- Bit 1: `CanUpload` -- device can send firmware (readback)
- Bit 2: `ManifestationTolerant` -- device survives manifest without reset
- Bit 3: `WillDetach` -- device detaches itself after DFU_DETACH

### Sequence

1. Open WebUSB device and claim DFU interface
2. Parse DFU descriptor for transfer size and capabilities
3. Erase target flash sectors
4. Download firmware in `wTransferSize`-byte chunks
5. Verify and manifest (reset to run new firmware)

---

## 2. STM32WB Bulk Transfer

A simpler protocol for STM32WB chips using raw WebUSB bulk transfers on
endpoint 1.

### Flash Base Address

`0x08000000` (standard STM32 flash start)

### Commands

| Bytes          | Description |
|----------------|-------------|
| `[0x5E, 0xF0]` | Erase chip command |
| `0x6A` header  | Write data command |

### Write Packet Format

```
Byte  Field           Description
----  -----           -----------
 0    0x6A            Write command
 1    0x00            Reserved
 2    0x00            Reserved
 3    0x00            Reserved
 4-7  address         Target address (LE32)
 8    0x00            Reserved
 9    0x01            Block count (1)
10    0x00            Reserved
11    0x00            Reserved
12..  data            Firmware data (256-byte chunks)
```

Total packet size: 12-byte header + 256 bytes data = 268 bytes.

### Sequence

1. Open WebUSB device, claim interface
2. Send erase command `[0x5E, 0xF0]`
3. Write firmware in 256-byte chunks at sequential addresses
4. Reset device

---

## 3. Nordic nRF DFU (SLIP/HCI)

Updates Nordic nRF chips (e.g. the nRF52840 in B Pro keyboards) with the
legacy Nordic serial DFU protocol and SLIP framing. The firmware is a Nordic
DFU `.zip` (`manifest.json`, init packet `.dat`, application `.bin`).

### Transport

- Web Serial: `navigator.serial.requestPort()`, opened at **115200 baud**
- Written through the port's `writable` stream (no HID reports)
- SLIP framing; each packet ends with `0xC0`

### SLIP Encoding

```
Original byte    Encoded as
--------------   ----------
0xC0 (END)       0xDB 0xDC
0xDB (ESC)       0xDB 0xDD
All others       Pass through
```

Every packet ends with `0xC0` (SLIP END marker).

### HCI Packet Format

```
Byte  Field           Description
----  -----           -----------
 0-3  header          SLIP header (4 bytes, encoded)
 4..  payload         Command payload
 N    crc16_lo        CRC-CCITT LSB
 N+1  crc16_hi        CRC-CCITT MSB
 N+2  0xC0            SLIP END marker
```

#### SLIP Header Construction

```
header[0] = seq | ((seq+1)%8 << 3) | (1 << 6) | (1 << 7)
header[1] = type | ((length & 0x0F) << 4)
header[2] = (length & 0xFF0) >> 4
header[3] = (~(header[0] + header[1] + header[2]) + 1) & 0xFF  // checksum
```

Where:
- `seq` = sequence number (mod 8, incremented per packet)
- `type` = 14 (0x0E) for DFU transport
- `length` = payload length

### CRC-CCITT

CRC-CCITT with initial value `0xFFFF` and polynomial `0x1021`:

```
for each byte b in data:
    crc = (crc >> 8 & 0xFF) | (crc << 8 & 0xFF00)
    crc ^= b
    crc ^= (crc & 0xFF) >> 4
    crc ^= (crc << 8) << 4
    crc ^= ((crc & 0xFF) << 4) << 1
return crc & 0xFFFF
```

### DFU Opcodes

| Value | Operation    | Description |
|-------|-------------|-------------|
| 1     | INIT        | Send init packet (`.dat` file from firmware ZIP) |
| 3     | CREATE      | Start DFU session (specify data type and length) |
| 4     | WRITE       | Write firmware data chunk |
| 5     | VALIDATE    | Validate written firmware |

### Firmware Package

Nordic DFU firmware is distributed as a ZIP file containing:
- `manifest.json` -- describes the update contents
- `*.dat` -- init packet (device type, version, etc.)
- `*.bin` -- firmware binary

### Sequence

1. Parse firmware ZIP (manifest, `.dat`, `.bin`)
2. **CREATE** -- send opcode 3 with data type 4 (DATA) and total binary length
3. **INIT** -- send opcode 1 with the `.dat` init packet contents
4. **WRITE** -- send opcode 4 with firmware data in 512-byte chunks (200ms delay between chunks)
5. **VALIDATE** -- send opcode 5 to verify firmware integrity
6. **Activate** -- close connection, device reboots into new firmware

---

## 4. XJ (Xinji) Chip Flash

Updates Xinji-based devices using a custom HID protocol on report ID 1.

### Header Byte

`0xA5` (165) -- magic marker for XJ flash commands.

### Commands

| Byte sequence              | Description |
|---------------------------|-------------|
| `[0xA5, 0x0C, 0, 1, 2, 0, 0, 4, 0, 0, 0, 0, 0, 1, 0]` | Erase chip |
| `writeMem` / `configMem`  | Write memory regions |
| `sendFile`                | Write firmware data (508-byte chunks) |
| `sendAck`                 | Acknowledge / sync |
| `reset`                   | Reset device |

### Response Filtering

Responses are identified by `data[0] == 0xA1` (161).

### Data Transfer

Firmware data is sent in 508-byte chunks per HID report.

### Vendor ID

XJ devices use vendor ID `0x34B7` (13495), separate from Keychron's main
`0x3434`.

---

## 5. XJ New Protocol

An updated version of the XJ protocol using HID report ID 0 instead of 1.

### Header

`[0x99, 0x55, 0x80, ...]` -- different magic bytes from the original XJ.

### Data Transfer

Firmware data is sent in 64-byte chunks (matching the HID report size).

---

## 6. Realtek Component Firmware Update (CFU)

Used for Realtek MCU and optical sensor updates (e.g. `VID 0x0BDA` / 3034, `PID 0x4762` / 18274).
It implements Microsoft's Component Firmware Update (CFU) protocol over WebHID.

### Package Format

Distributed as a ZIP archive containing two binary parts:
- `*offer*.bin`: Handshake and version manifest.
- `*payload*.bin`: Firmware binary blocks.

### Step 1: Offer Transmission (Report ID 45 / 0x2D)

Sends the offer buffer to report ID 45:

```js
await device.sendReport(45, offer);
```

### Step 2: Chunked Payload Transmission (Report ID 42 / 0x2A)

The payload binary is divided into sequential blocks of up to 52 bytes:

```
Byte  Field           Description
----  -----           -----------
 0    flags           0x80 for first chunk, 0x40 for last chunk, 0x00 for intermediate
 1    length          Payload chunk length (up to 52 bytes)
 2-3  sequence        Sequence number (LE16, chunk index a)
 4-7  byte_offset     Firmware byte offset (LE32, 52 * a)
 8..  data            Payload data bytes (up to 52 bytes)
```

Each packet is 60 bytes total (8-byte header + up to 52 bytes data).
Packets are sent on report ID 42 with a 10ms pacing delay between reports.

---

## Atmel DFU for ATmega32U4 (WebUSB)

This is the classic Atmel (FLIP) DFU
bootloader that QMK boards with `BOOTLOADER = atmel-dfu` use, driven through
the same `dfu.js` WebUSB wrapper as the STM32 path.

### Detection

- The WebUSB product name must match
  `^(?:ATm32U4DFU|ATmega32U4(?:\s+DFU)?)$` (case insensitive).
- `open()` refuses anything other than `VID 0x03EB` (1003) /
  `PID 0x2FF4` (12276).
- Interface: the first alternate with class `0xFE` / subclass `0x01`, or
  interface 0 alternate 0 with class, subclass and protocol all 0 and no
  endpoints (the Atmel bootloader reports itself that way).
- After opening, `DFU_GETSTATUS`; if the state is `dfuERROR` (10) or the
  status is non-zero it sends `DFU_CLRSTATUS`, otherwise if the state is not
  `dfuIDLE` (2) it sends `DFU_ABORT`.

### Firmware Check

Only a raw `.bin` is accepted, size 1..28672 bytes (28 KiB, the 32 KiB flash
minus the 4 KiB bootloader). The image is padded with `0xFF` to a multiple
of 128 bytes (the ATmega32U4 page size).

### Commands

All commands are `DFU_DNLOAD` blocks with an incrementing `wValue`
(transaction counter, starts at 0):

```
Chip erase   : [0x04, 0x00, 0xFF]
Program range: [0x01, 0x00, start_hi, start_lo, end_hi, end_lo]  (end inclusive)
               padded to 32 bytes, then the data, then 16 bytes of padding
Read range   : [0x03, 0x00, start_hi, start_lo, end_hi, end_lo]
               followed by DFU_UPLOAD of the same length
Start app    : [0x04, 0x03, 0x00]
               then a zero-length DFU_DNLOAD (class request 1) to leave DFU
```

### Sequence

1. Open, then chip erase and wait.
2. Program in 1024-byte blocks (progress 0..90 %), waiting after each.
3. Verify by reading back every 1024-byte block (progress 90..100 %). Any
   mismatch fails with "verification failed at 0x...".
4. Send "start app" and the empty download. A `NetworkError` here is
   ignored because the device resets and disappears.

`waitReady` polls `DFU_GETSTATUS` for up to 20 s while the state is
`dfuDNBUSY` (3) or `dfuDNLOAD-IDLE` (4), sleeping `max(pollTimeout, 10)` ms.
Status `errCHECK_ERASED` (9) is tolerated while busy; any other non-zero
status, or state `dfuERROR`, sends `DFU_CLRSTATUS` and fails.

Which Keychron or Lemokey product ships with an ATmega32U4 is not visible in
the bundle (product records come from the backend).

---

## Bluetooth Module DFU

Updates the Bluetooth/2.4 GHz wireless module (e.g., LKBT51) firmware.
This is sent *over the keyboard's USB HID connection* -- the main MCU acts
as a passthrough to the wireless module.

This is the same `AA 55/56` protocol that Keychron's standalone Windows
updater uses for `.kfw` files; see [../firmware/kfw-format.md](../firmware/kfw-format.md)
for the file format and the updater's view of the protocol.

Before flashing, the Launcher reads the module model with `0x60` and checks
that the model string appears as plain ASCII somewhere in the selected file.
It does not parse `.kfw` containers (whose header is nibble-swapped) and
sends the file's bytes as they are.

### Packet Format

All BLE DFU packets use a framing envelope:

```
Byte  Field               Description
----  -----               -----------
 0    0xAA (170)          PacketType_Header marker
 1    type                0x55 (no-ack) or 0x56 (ack-required)
 2    length              Payload length
 3    byteNor(length)     Bitwise NOT of length (validation)
 4    sequence            Packet sequence number
 5    command             DFU command byte
 6..  data                Command-specific payload
 N    checksum            Additive checksum (varies by command)
```

### Packet Types

| Value | Hex    | Name                   | Description |
|-------|--------|------------------------|-------------|
| 170   | `0xAA` | `PacketType_Header`    | Start-of-packet marker (all packets) |
| 85    | `0x55` | `PacketType_Send_NoAck`| Fire-and-forget command |
| 86    | `0x56` | `PacketType_Send_Ack`  | Command requiring acknowledgment |
| 87    | `0x57` | *(response marker)*    | Multi-packet response continuation |

### DFU Commands

| Command | Hex    | Name                    | Type   | Description |
|---------|--------|-------------------------|--------|-------------|
| 96      | `0x60` | `getBluetoothDfuVersion`| NoAck  | Get BT module model, FW version, HW version |
| 97      | `0x61` | `getDFUVersion`         | NoAck  | Get DFU protocol version |
| 98      | `0x62` | `bluetoothUpdate`       | NoAck  | Prepare for firmware update |
| 99      | `0x63` | `bluetoothStartUpdate`  | Ack    | Start firmware transfer |
| 100     | `0x64` | `bluetoothWriteFile`    | Ack    | Write firmware data chunk |
| 101     | `0x65` | `bluetoothVerify`       | NoAck  | Verify firmware CRC32 |
| 102     | `0x66` | `bluetoothSwitch`       | NoAck  | Switch to new firmware |
| 103     | `0x67` | `bootloaderSwitch`      | NoAck  | Enter bootloader mode |
| 110     | `0x6E` | `getPatchVersion`       | *(special)* | Get Nordic patch/softdevice version |

### DFU Sequence

1. **Get BT DFU Version** (0x60) -- query module info (multi-packet response
   with state machine: Init → Pending, reassembled from multiple reports)
2. **Get DFU Version** (0x61) -- store DFU protocol version
3. **Bluetooth Update** (0x62) -- signal update intent
4. **Start Update** (0x63) -- begin transfer (includes DFU version in payload)
5. **Write File** (0x64) -- send firmware in 16-byte chunks, sequential
   packet numbering, up to 5 retries on failure (1500ms timeout)
6. **Verify** (0x65) -- `[AA 55 0B F4 01 65 crc×2 sum_lo sum_hi]`: the CRC32
   of the whole file, little-endian, sent twice. The reply is accepted when it
   matches `AA 57 04 FB .. A3 .. 65 0000` (non-zero status = CRC error).
7. **Switch** (0x66) -- boot into new firmware

### Request Matching

The keyboard-side BLE DFU client sends every command through one
`request()` helper:

- A reply is accepted only if it starts `AA 55`, is at least 9 bytes long,
  echoes the command byte at `data[7]` and the sequence byte at `data[6]`.
- `data[8] == 0xFF` means the module rejected the command (flash error).
- For multi-report replies (only `0x60`), the total length is
  `data[2] + 5`; later reports are appended until that length is reached,
  skipping reports that start `AA 55`, `0xE2` or `0xBC` (unrelated
  notifications that can arrive in between).
- Timeouts: 1500 ms per command, no retry. Write File (`0x64`) uses 200 ms
  and up to 5 retries per chunk.
- `0x61` (Get DFU Version) must return `data[9]` = 1 or 2, otherwise the
  update is refused. `data[10]` is stored as the write-packet version.
- `0x62` (Bluetooth Update) always runs `0x61` first.
- A `0x60` reply shorter than 36 payload bytes is treated as an error.

A second copy of the client (used by another HID transport class)
filters replies on `data[1] == 0xAA &&
data[2] == 0x57`, i.e. with one leading byte. That is where the `0x57`
marker in the tables above comes from; the main client only matches
`AA 55` at offset 0.

### Write File Packet (0x64) -- Version 0

```
Byte  Field           Description
----  -----           -----------
 0    0xAA            Header
 1    0x56            Ack required
 2    length          data_length + 1 + 2 + 2
 3    byteNor(len)    NOT of length
 4    sequence        Packet sequence number (incrementing)
 5    100 (0x64)      Write command
 6    0x00            Padding
 7    sequence        Sequence echo
 8..  data            Firmware data (16 bytes)
 N    checksum_lo     Additive checksum LSB
 N+1  checksum_hi     Additive checksum MSB
```

Checksum = `(100 + sequence + sum_of_data_bytes) & 0xFFFF`, stored LE.

### Write File Packet (0x64) -- Version 1

When `upgradeDfuVersion == 1`, the packet has a slightly different layout:
- Byte 6 = `0x00`
- Byte 7 = sequence
- Data starts at byte 8

### Multi-Packet Response Reassembly (0x60)

The `getBluetoothDfuVersion` response spans multiple HID reports:

1. **First packet**: Check `data[0] == 0xAA && data[1] == 0x57`. Extract
   total length from `data[2]`. Read payload from `data[5..]`.
2. **Subsequent packets**: Append raw bytes until `remaining == 0`.
3. **Parse assembled buffer**:
   - `moduleModel` (ASCII): bytes `4` to `13`
   - `fwVersion` (ASCII): bytes `16` to `24`
   - `hwVersion` (ASCII): bytes `26` to `35`

### Nordic Patch Version (0x6E)

A special command that uses raw bytes instead of the enum-based packet
builder:

```
Request:  [0xAA, 0x56, 3, 0xFC, 1, 110, 110]
Response: Filter for data[0]==0xAA && data[1]==0x55 && data[7]==110
          Parse bytes [14,13,12,11] as binary version string
```

### CRC32

CRC32 with polynomial `0xEDB88320`, init `0xFFFFFFFF` and **no final XOR**
(the same variant as the `.kfw` header):

```
for each byte:
    lookup = crc XOR byte
    for 8 iterations:
        if lookup & 1: lookup = (lookup >>> 1) XOR 0xEDB88320
        else:          lookup = lookup >>> 1
    crc = (crc >>> 8) XOR lookup
return crc            # = zlib.crc32(data) XOR 0xFFFFFFFF
```

### `byteNor(n)`

Simple bitwise complement for packet length validation:

```
byteNor(n, bits=8):
    return bitwise NOT of n, masked to `bits` width
```

---

## HID Report IDs by DFU Path

| Report ID | DFU Path               |
|-----------|------------------------|
| 0         | XJ New, BLE DFU (keyboard), VIA tunneled |
| 1         | XJ (original)          |
| 178 / 177 | `AA 55` DFU out / in (usage page `0x8C`: modules, receivers, `KLD`/`telink` keyboards) |

The Atmel ATmega32U4 path uses WebUSB control transfers, not HID.

The Nordic `PCA` path uses Web Serial, not HID reports.

---

## Related Documents

- [Firmware: Wireless DFU & Factory Test](../firmware/wireless-dfu-factory.md) -- firmware-side 0xAA/0xAB
- [Bridge / Dongle Protocol](bridge-dongle-protocol.md) -- FR_DFU_OVER_VIA
- [Launcher Overview](overview.md) -- checksums, buffer construction
