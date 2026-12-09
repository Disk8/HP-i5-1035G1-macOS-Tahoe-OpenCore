# HP 240 G8 — Hackintosh

OpenCore EFI for the HP 240 G8 (Intel Ice Lake), updated for macOS Tahoe 26.

![macOS](https://img.shields.io/badge/macOS-Tahoe_26-000000?logo=apple&logoColor=white) ![OpenCore](https://img.shields.io/badge/Bootloader-OpenCore-blue) ![Intel](https://img.shields.io/badge/Intel-Ice_Lake-0071C5?logo=intel&logoColor=white)

## Hardware

| Component | Specification |
| --- | --- |
| Laptop | HP 240 G8 |
| CPU | Intel Core i5-1035G1 |
| GPU | Intel UHD Graphics G1 |
| RAM | 16 GB DDR4 2666 MHz |
| SSD | WD Blue 500 GB |
| Wi-Fi | Intel AX201 |
| SMBIOS | MacBookPro16,2 |

## Compatibility

**Verified on Tahoe:**
- CPU power management and Turbo Boost
- Metal 3 graphics acceleration
- Hardware decoding: H.264, HEVC and VP9
- Widevine DRM in Firefox

**Previously working on Monterey (not individually retested on Tahoe):**
- Keyboard, touchpad, USB-A / USB-C
- Audio, microphone, 3.5 mm jack
- Webcam, card reader, brightness control
- Battery status, sleep / wake, Wi-Fi

**Known limitations:**
- FairPlay DRM in Safari (black screen in DRM test)
- HDMI — not working on Monterey; Tahoe status unverified

## Installation

Generate your own SMBIOS identifiers (`SystemSerialNumber`, `MLB`, `SystemUUID` and `ROM`) before using this EFI. Personal identifiers are not intended to be included in the public configuration.

Back up your existing EFI before making any changes.

## Credits

- [Acidanthera](https://github.com/acidanthera) — OpenCore and kexts
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) — OpenCore guide
- [@8DireZ3](https://github.com/8DireZ3) — touchpad support
