# XGecu Pro 1.2.1 for macOS

If the general **Auto Detect SOIC16** probe returns an idle bus, the app offers
a chip-specific ID check for the 3.3 V Macronix MX66L1G45G in a 300 mil SOIC16
package. Confirm the printed marking and adapter before accepting the check.
It uses the same profile as **Check Setup** and selects the chip only after
reading JEDEC ID `C2201B`. This check does not erase or program the chip.

Programming and readback with the manually selected MX66L1G45G profile were
confirmed on a T76 connected to macOS 27.2.1. The new fallback is covered by
automated ID checks. Physical validation of the new dialog and retry is pending.

The Apple Silicon DMG and ZIP include matching SHA-256 files. The app is
ad hoc signed. Follow the enclosed first-launch guide after verifying the download.
