# Kenwood CR-ST100S (FS2340 customisation -0082)

Second-device data point for the FS2340 (Venice X / Chorus4) platform.

## Identity

- Product: Kenwood CR-ST100S.
- Customisation: `ir-mmi-FS2340-0000-0082`, firmware line `V4.6.17` (`.EX5_11-1B3`).
- SoC: Frontier Chorus4 (F81440-B). CPU: Imagination META / MiniM HTP.

## SPI flash

- Part: cFeon QX64A-104HIP = EON EN25QX64A, 8 MiB (0x800000), SOIC-8, 3.3 V.
- JEDEC ID: `1c 71 17`.
- XGecu TL866II+ / minipro: no native profile; read as `EN25QH64A@SOP8` with
  ID check bypassed (`-y`). That profile expects `1c 70 17`; the real `1c 71 17`
  mismatch is cosmetic.
- In-circuit clip read fails (bus contention by the powered SoC); desolder +
  socket read is reliable.

## Partition layout (addresses)

| Region | Range | Notes |
|---|---|---|
| Header + loaders | `0x0`–`0x12000` | magic `0055aa01`; 8-byte directory entries |
| APPN (application) | `0x12000`–`0x781000` | directory `APPN -> 0x12000`; app data ends well short of the reserved end |
| FSSP | `0x781000`–`0x782000` | settings/filesystem pointer |
| LNVS | `0x7a1000`–`0x7ae000` | directory `LNVS -> 0x7a1000`; non-volatile settings |
| Factory block | `0x7ff000`–`0x800000` | radio-id block |

Header directory: entries at `0x10` (`APPN`) and `0x18` (`LNVS`); slots at
`0x20`–`0x38` are zero/unused.

## Application container (confirms platform format)

- 124-byte header: `0x1176`, header length 124, 1; version text at `0x0c`;
  product at `0x2c`; MD5 of post-header bytes at `0x6c`.
- Flash contents from `FLASH_BASE 0x12000`: `enco` marker at `+0x80`, block
  table at `+0x90`.
- Block table entry (20 bytes, LE): id, flash address, packed size, next id,
  unpacked size; id 0 ends the table.
- Block: marker `0x63`, DEFLATE body (MSB-first bit order), 2-byte big-endian
  `~CRC16` trailer. CRC16 = CCITT/XMODEM (init 0xFFFF, poly 0x1021).

## USB-DFU recovery

- Entry: power on (from fully off) holding the navigate/select knob pressed in
  plus Mode. Screen shows "Waiting for PC wizard".
- Adjacent combo (navigate/select-press + Menu) takes a different branch (not
  DFU).
- DFU device: `10a4:c252`, Frontier Silicon "Test DFU device".
- Plain DFU 1.1 (`bcdDFUVersion 1.01`, not DfuSe). One interface, one alt
  setting (alt 0). `wTransferSize` 4096.
- Functional descriptor `bmAttributes 0x0F`: download + upload supported,
  manifestation tolerant, will detach.
- Alt 0 exposes the raw flash window `[0x12000, 0x781000)` (length 0x76f000).

DNLOAD (write) handler, from static RE of the secondary loader:

- Payload = raw app-window bytes in strictly sequential 4096-byte blocks
  (`wValue` 0..0x76e) over `[0x12000, 0x781000)` (0x76f blocks), terminated by
  a zero-length block. Not ISU-wrapped, not the record format, no DFU suffix.
- Per block: SPI 4K sector erase (`0x20`) then page-program (`0x02`). One
  DNLOAD block = one 4K sector (transfer size = sector size).
- No content validation (no CRC/MD5/magic/version/size) and no read-back
  verify; bytes are written verbatim. Integrity is enforced only at next boot
  by the flash boot loader's per-block CRC16 chain-walk.
- Manifestation tolerant: zero-length DNLOAD finalizes, no forced reset.
- UPLOAD uses SPI fast-read (`0x0B`); DNLOAD uses only erase+program. The
  read-instability below therefore affects upload only, not writes.

## Finding: in-system DFU upload is read-unstable vs socket read

Comparing a desoldered-socket dump against repeated DFU uploads of the same
`[0x12000,0x781000)` window:

- Socket dump (TL866II+): 0 errors; all 358 DEFLATE blocks pass their CRC16.
- Each DFU upload carried ~11-13 corrupted bytes, each flagged by the
  containing block's CRC16.
- The corrupted positions differ on every read and do not overlap between
  reads (observed across three independent uploads); some appear as short
  2-byte runs. Errors never recur at a fixed address.
- One upload also stalled mid-transfer (timed out at ~0x30a000) and left the
  DFU state machine wedged until a power-cycle.

Conclusion: the instability is a transient fault in the SoC's in-system flash
read path (per-read, address-varying), not USB transport (CRC-protected) and
not bad flash cells (which would fail at fixed addresses). Practical rules:
treat a desoldered-socket dump as ground truth; do not trust a byte-exact DFU
readback; verify a DFU write by per-block CRC16 and re-read any failing block.
Because errors never coincide across reads, majority-voting several uploads
reconstructs the true contents if a socket read is unavailable.

## Front-panel key ladders (AUX ADC, 10-bit, idle 0x3ff)

- Ladder ch0 thresholds: 62 169 272 384 491 590 691 796 897.
- Ladder ch1 thresholds: 62 170 280 398 513 620 730 847 961.
- Loader recovery-window format `[ch0_lo, ch0_hi, ch1_lo, ch1_hi]`; the two
  windows select the USB-DFU branch and an adjacent branch.
