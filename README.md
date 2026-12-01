# fujifilm-x-t2-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-T2** (`FWUP0010.DAT`, v4.65).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-T2** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0010.DAT` (v4.65, 53.54 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `dd02ec5a862cf0e6f03a519a600ed99435efa442848249945b13ca6d78fabb25` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x23025c.bin` | `0x23025c` | 32-bit | `0xb51000` | `0xcf7c60` | 1 | `decompiled/stream_00_0x23025c.c.gz` |
| `stream_01_0x44025c.bin` | `0x44025c` | 32-bit | `0x13d4000` | `0x13dad58` | 1 | `decompiled/stream_01_0x44025c.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0010.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0010.DAT
node open-camera-firmware.mjs unpack FWUP0010.DAT unpacked/
```
