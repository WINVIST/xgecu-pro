# XGecu Pro 1.2.2 for macOS

**High priority for T76 users whose SPI autodetect reports `0x000000`.**

The T76 autodetect command now sends the required 12-byte request. This corrects
the general SPI probe used by **Auto Detect SOIC16** and applies to both the
8-pin and 16-pin modes of the bundled CLI. The probe reads the JEDEC ID without
changing flash contents. Regression tests cover the packet and ID decoding in
both modes.

On the affected Mac running macOS 27.2.1, the corrected build returned JEDEC
ID `C2201B` from the general probe with a Macronix MX66L1G45G and T76 firmware
00.1.18. Multiple catalog entries can share this ID, so select the exact chip
marking before continuing.

The Apple Silicon DMG and ZIP include SHA-256 files and a first-launch guide.
