# BMW E9x · CIC CarPlay

> A practical guide to planning a CarPlay retrofit for the E90, E91, E92 and E93 with CIC iDrive.

![BMW E9x](https://img.shields.io/badge/BMW-E9x-1769aa) ![CIC](https://img.shields.io/badge/iDrive-CIC-222222) ![Compatibility](https://img.shields.io/badge/compatibility-verify%20first-orange)

## Before you begin

The third-party package modifies head-unit firmware. Compatibility with your particular CIC has not been verified. Incompatible firmware can leave the head unit unusable. Have a qualified BMW infotainment specialist assess the package and recovery options before any changes.

## Step 1 · Identify your system

- Confirm your car is an E90, E91, E92 or E93.
- Confirm the head unit is CIC. Some E9x cars have CCC or other configurations.
- Record the screen size, head-unit identification and software version.

## Step 2 · Review the package

| File or folder | Contents |
| --- | --- |
| INSTALL.TXT | Example installation output |
| CPLINSTALL.TXT | Example CarPlay installer output |
| VERSION | Package version |
| CICINFO.TXT | Head-unit information |
| CPL, CPLSET, INSTMENU | Installer and configuration assets |
| CPLOGS, ICONS, MFI | Logs and supporting assets |
| LICENSE, NOTICE, license and notice Markdown files | Licensing and attribution |

Example logs do not establish compatibility with another unit. Keep the original package intact for review and check applicable licenses before redistributing components.

## Step 3 · Choose an installation route

For the software package, ask a specialist to confirm the supported hardware and software revision and establish a recovery plan. This guide does not cover applying firmware patches.

A compatible external CIC MMI interface is another option. It is separate hardware with its own installation instructions.

## Step 4 · Install an external interface, if chosen

1. Verify the kit matches the CIC screen and audio configuration.
2. Park the vehicle and follow the manufacturer's power and trim precautions.
3. Have the interface connected according to its wiring diagram. Check display, audio and controller connections before reassembly.
4. Restore the trim and follow the interface instructions to pair the iPhone.

## Step 5 · Test while parked

- [ ] Original iDrive screen and controls work
- [ ] CarPlay opens and reconnects
- [ ] Music and call audio work
- [ ] Microphone and steering-wheel controls work
- [ ] Parking sensors and other factory features still work

If anything fails, stop and consult the installer or interface manufacturer before making further changes.

## References

- [BMW CIC interface installation guide](https://integratedautomotive.co.uk/wp-content/uploads/2024/05/INTEGRATED_AUTOMOTIVE_800-301_800-304_BMW_CIC_CIC-S_IMI_1000_INSTALLATION_GUIDE.pdf)
- [E9x CIC retrofit overview](https://www.bimmer-tech.net/products-cic-navigation-retrofit-e9x)
- [CIC MMI installation video](https://www.youtube.com/watch?v=Nu9lMGj6WRo)
