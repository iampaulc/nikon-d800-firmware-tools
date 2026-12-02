# Nikon D800 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (28914 functions)** for the **Nikon D800** (`D800_0111.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D800_0111.bin` (15.13 MB)
- **SHA-256**: `fc1273aafd9787a665f662224e4b1aa1e0ff12a5af7befb1e3ec5cd112f6f0ab`
- **Modules**: `a630m011100.bin`, `b630111b.bin`
- **Ghidra 12.2 Decompilation**: **28914 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D800_0111.bin
node open-camera-firmware.mjs unpack D800_0111.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D800_0111_mod.bin --brand nikon
```
