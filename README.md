# BMW CIC · CarPlay

<p align="center">
  <img src="https://img.shields.io/badge/BMW-E9x-1769aa" alt="BMW E9x" />
  <img src="https://img.shields.io/badge/iDrive-CIC_HIGH-222222" alt="CIC High" />
  <img src="https://img.shields.io/badge/compatibility-verify_first-orange" alt="Verify compatibility" />
</p>

A reference for the CIC CarPlay package, BimmerCode preparation and wired pairing. This is an independent project. Compatibility depends on the exact head unit and software build.

## Contents

- [Compatibility](#compatibility)
- [Equipment](#equipment)
- [Preparation](#preparation)
- [Pair your iPhone](#pair-your-iphone)
- [Checks and troubleshooting](#checks-and-troubleshooting)
- [Sources](#sources)

## Compatibility

| Vehicle or unit | Evidence and limitations |
| --- | --- |
| E90 / E91 / E92 / E93 | E9x target. A CIC High E93 has a positive community report; E90 and E92 reports include failures. E91 compatibility remains unverified here. |
| E87 / E88 | Individual CIC High success reports. |
| E89 Z4 | Individual CIC C1A success reports. |
| E60 / E61 / E70 | Mixed reports, including audio and display problems. |
| F10 / F11 / F20 / F25 / F30 / F07 | Individual reports with varying limitations. |
| CIC Business / MID, CCC, NBT, NBT EVO | Outside the reported CIC High target. Do not assume compatibility. |

These are community reports for related releases. They do not certify the local package or every vehicle in a model range. Have a specialist verify the exact build and recovery options. See the [community compatibility survey](https://github.com/dommett/bmw-cic-carplay/blob/main/docs/COMPATIBILITY.md).

## Equipment

- The original CIC_Carplay package and vehicle identification details.
- A USB drive for the package and a separate USB data cable with Lightning or USB-C at the phone end for wired pairing.
- A compatible OBD adapter if using BimmerCode.

### BimmerCode adapters

The official [adapter selector](https://bimmercode.app/adapters/) is the authoritative list. For E-series, the listed options include the following, subject to phone and vehicle compatibility.

| Connection | Examples |
| --- | --- |
| Bluetooth | OBDLink CX, MX+, LX, UniCarScan UCSI-2100, vLinker BM / BM+ / MC / MC+, Veepeak OBDCheck BLE / BLE+, NEXAS NexLink |
| Wi-Fi | vLinker BM / MC, MHD Wi-Fi, MHD Universal Wi-Fi, THOR Wi-Fi |
| USB cable | OBDLink SX / EX, DCAN USB |

Check the selector for platform restrictions. ENET adapters listed for F/G/I series are not E-series recommendations.

## Preparation

1. Park the vehicle, engage the parking brake and ensure stable vehicle power.
2. Check the CIC model and software identification with a qualified specialist before modifying the head unit.
3. Review the package version and installation logs. The local files include INSTALL.TXT, CPLINSTALL.TXT, CICINFO.TXT, VERSION and the CPL, CPLSET, INSTMENU, CPLOGS, ICONS and MFI folders.
4. For ordinary BimmerCode use, follow the [official quick start](https://bimmercode.app/manual/). Save your original settings before changing supported options.

**Important** — This package modifies internal firmware. This guide does not provide firmware installation or expert-mode activation instructions. BimmerCode also states that head-unit coding requires the original state and may be unavailable after third-party CarPlay changes. Consult its support team about compatibility.

## Pair your iPhone

After a qualified installer has confirmed a successful installation:

1. With the installation drive removed, connect the iPhone to the glovebox USB port using a data-capable USB-A to Lightning or USB-A to USB-C cable.
2. Open the CarPlay entry under Multimedia and select Connect if shown.
3. Accept any CarPlay prompts on the iPhone while parked.
4. Allow time for the first connection. The owner reports roughly 2–4 minutes, which may vary.

## Checks and troubleshooting

- [ ] CarPlay appears and reconnects after a normal restart.
- [ ] Music, calls and microphone work.
- [ ] iDrive and steering-wheel controls respond.
- [ ] Factory menus and parking display remain available.

If pairing fails, check the data cable and phone prompts. If the menu is missing or the CIC behaves abnormally, stop and consult the installer before making further changes.

## Sources

- [Reference video](https://www.youtube.com/watch?v=6_heBucvNBc)
- [BimmerCode E9x options](https://bimmercode.app/vehicles/e90/)
- [BimmerCode quick start](https://bimmercode.app/manual/)
- [BimmerCode supported adapters](https://bimmercode.app/adapters/)
- [Community compatibility survey](https://github.com/dommett/bmw-cic-carplay/blob/main/docs/COMPATIBILITY.md)
