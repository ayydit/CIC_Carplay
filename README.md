# BMW CIC · CarPlay

![BMW E9x](https://img.shields.io/badge/BMW-E9x-1769aa) ![CIC High](https://img.shields.io/badge/iDrive-CIC_HIGH-222222) ![Status](https://img.shields.io/badge/compatibility-verify_first-orange)

A simple step-by-step guide to adding Apple CarPlay to a BMW with a **CIC High** iDrive head unit (E9x).

**What you need**

- A BMW with a CIC High head unit
- An iPhone and a USB data cable
- A supported BimmerCode adapter and the BimmerCode app
- A USB drive (formatted) and a computer to copy the files onto it

---

## Step 1 · Check compatibility

Do this first, before changing anything.

1. Confirm your car has a **CIC High** head unit. Compatibility varies between E9x cars and software versions. See the [community compatibility reports](https://github.com/dommett/bmw-cic-carplay/blob/main/docs/COMPATIBILITY.md).
2. Check which adapters work with your car and phone on the [BimmerCode adapter list](https://bimmercode.app/adapters/). Only use an adapter from that list.

> BimmerCode warns that third-party CarPlay modifications can prevent head-unit coding. If you are unsure about your car, ask a specialist first.

## Step 2 · Change the head unit settings in BimmerCode

1. Install BimmerCode on your phone and plug your compatible adapter into the car's OBD port. Follow the [official connection guide](https://bimmercode.app/manual/) if you need help.
2. Park the car, apply the parking brake, and switch the ignition **on** with the engine **off**. Turn off the lights and ventilation.
3. Open BimmerCode and tap **Connect**. Select your adapter and follow the prompts. **Save the original settings** so you can go back later.
4. Open the head unit and turn on **Expert mode**.
5. Go to **HMI (3000)**.
6. Change each of these settings to **aktiv**:
   - `SVS`
   - `A4A`
   - `A4A_REMOTE_APPS`
   - `TERMINAL_UI`
   - `REMOTE_HMI`
7. Go back and tap **CODE** to save the changes to the car.

## Step 3 · Install CarPlay from the USB drive

1. Download the files in the [`CIC_Carplay`](CIC_Carplay) folder from this repository.
2. Copy them onto a **formatted USB drive**.
3. With the ignition **on**, plug the USB drive into the **glovebox USB port**.
4. Wait about **1 minute** while iDrive reads and loads the files.
5. The menu to install CarPlay will appear on the iDrive screen. Follow it to finish the installation.
6. When it is done, you should see a **CarPlay** option on the iDrive screen under **Multimedia**.
7. Remove the USB drive.

## Step 4 · Connect your iPhone

1. Plug your iPhone into the glovebox USB port with a **data cable**. The end that goes into the car must be a normal **USB-A** plug. Adapters do not work, so use a cable with a USB-A end (Lightning or USB-C on the phone side is fine).
2. Keep your phone **unlocked** and the screen **on**.
3. On iDrive, go to **Multimedia → CarPlay** and select **Connect**.
4. A message will appear on your phone asking whether to **Trust This Computer**. Tap **Trust** and enter your passcode. Face ID may also verify you.
5. The system may reboot. If it does not, it will take you into CarPlay after you tap **Connect**.

> **Be patient.** Older systems are slow and the first connection can take a few minutes. Do not tap buttons repeatedly. Let it finish and it will connect faster.

## Step 5 · Check everything works

- [ ] Music and calls work
- [ ] iDrive controls respond
- [ ] Factory menus and parking display work

If pairing fails, check that the cable is a data cable, the phone is unlocked, and you accepted the prompts on the phone. If the CarPlay menu is missing or the car behaves strangely, stop and ask your installer or a specialist for help.

---

[Reference video](https://www.youtube.com/watch?v=6_heBucvNBc)
