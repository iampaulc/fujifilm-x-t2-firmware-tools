# Fujifilm X-T2 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-T2** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `FWUP0010.DAT` (v4.65, 53.54 MB)
- **SHA-256**: `dd02ec5a862cf0e6f03a519a600ed99435efa442848249945b13ca6d78fabb25`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x23025c.bin` | `0x23025c` | 32-bit | `0xb51000` | `0xcf7c60` | 1 | `decompiled/stream_00_0x23025c.c.gz` |
| `stream_01_0x44025c.bin` | `0x44025c` | 32-bit | `0x13d4000` | `0x13dad58` | 1 | `decompiled/stream_01_0x44025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0010.DAT
node open-camera-firmware.mjs unpack FWUP0010.DAT unpacked/
```
