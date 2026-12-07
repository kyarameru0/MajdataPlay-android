# MajdataPlay Android — USB Controller & External Display

## Overview

This repository is a fork of [TeamMajdata/MajdataPlay](https://github.com/TeamMajdata/MajdataPlay) that lets you **play on Android with a USB controller and an external display**.

- Based on the upstream `dev` branch (**v2.1.4**).
- The same changes are proposed upstream as [PR #331](https://github.com/TeamMajdata/MajdataPlay/pull/331).
- The feature is **off by default**. Until you turn it on in the settings, the game behaves exactly like stock MajdataPlay.

Features:

- **USB controller support**: uses the buttons, touch panel and LEDs of a controller connected through USB OTG. Controllers are recognized automatically.
- **External display output**: shows the game on an HDMI / USB-C monitor (`90°` / `270°` rotation).
- **Phone dashboard**: while you play on the external display, the phone shows the song cover, live stats and a note density graph. Includes a layout editor.
- **Easy screen switching**: switch between the external display and the phone screen in one tap, with a fade transition.

## Supported Controllers

| Controller | Controller Type | USB ID (VID:PID) | Notes |
| --- | --- | --- | --- |
| onii-mai | `General` | `0CA3:0021` | SEGA serial touch + IO4 buttons + LED board |
| mai_pico | `General` | `0CA3:0021` | SEGA serial touch + IO4 buttons + LED board |
| Maimoller | `Dao` | `0E8F:1224` | Buttons and sensors in a single HID report |

## Download & Installation

1. Download the latest APK from the [Releases page](https://github.com/kyarameru0/MajdataPlay-android/releases).
2. Pick the APK for your device:

   | File | Device |
   | --- | --- |
   | `MajdataPlay.arm64-v8a.apk` | **Most modern Android devices (64-bit).** If you are not sure, use this one. |
   | `MajdataPlay.armeabi-v7a.apk` | Older 32-bit ARM devices |

3. Install the APK. On first install you may need to allow "Install unknown apps".
4. For chart data and general usage, see the [MajdataPlay documentation](https://docs.majdata.net).

## How to Use

1. In the game, open **Settings → IO** and turn **USB Controller** **ON**.
2. Connect the controller with a USB OTG adapter (or hub) and tap **Allow** on the USB permission prompt.
3. *(Optional)* Adjust if needed:
   - **Controller Type**: the default `Auto` recognizes the controller automatically. You can also lock it to one type (`General` / `Dao`).
   - **Controller Input Mode**: choose `IO4` / `Key1` (1P keyboard) / `Key2` (2P keyboard) to match the mode set on the controller.
4. *(Optional)* To play on an external monitor:
   1. Connect an HDMI / USB-C display.
   2. Turn **External Display Output** **ON**.
   3. Choose the **External Display Rotation** (`90°` / `270°`) that matches your monitor.
5. While you play on the external display, the phone shows the **dashboard**.
   - Tap **Show game on phone** on the dashboard to bring the game to the phone screen.
   - Tap the **floating button** on the phone screen to switch back to the external display.

> **Maimoller note:** After plugging in the controller, wait briefly until the USB permission popup appears and allow it for the controller to connect properly.

## Android IO Settings

| Setting | Options (**Default**) | Description |
| --- | --- | --- |
| USB Controller | ON / **OFF** | Enables USB controller input, LEDs and external display output. The settings below are only shown while this is on. |
| Controller Type | **Auto** / General / Dao | Recognizes the controller automatically, or locks it to one type. Applies immediately. |
| Controller Input Mode | **IO4** / Key1 / Key2 | Where the buttons are read from (IO4 board, 1P keyboard or 2P keyboard). Applies immediately. |
| External Display Output | ON / **OFF** | Shows the game on the external display and the dashboard on the phone. |
| External Display Rotation | **90°** / 270° | The rotation of the game on the external display. |

## Verified Hardware

| Device | Controller / Feature | Result |
| --- | --- | --- |
| Xiaomi 17 Pro Max | onii-mai | Working (buttons, touch, ring LEDs, cabinet LEDs) |
| Xiaomi 17 Pro Max | mai_pico | Working (buttons, touch, ring LEDs) |
| Redmi Kpad2 (30 fps) | Maimoller | Working (buttons, touch, 8 ring RGB LEDs, white body cabinet LED) |
| Xiaomi 17 Pro Max, Redmi Kpad2 | External display switching | Smooth phone ↔ external display switching (no frozen frame on return, fade transition, floating button) |

Other device and controller combinations have not been tested yet. If something does not work, please open an [issue](https://github.com/kyarameru0/MajdataPlay-android/issues) with your device and controller.

## Adding a New Controller

No Java changes are needed: all controller-specific logic lives in C#.

1. Add a profile (`IAndroidUsbControllerProfile`) and a factory (`IAndroidUsbControllerProfileFactory`) under `Assets/Scripts/IO/Devices/<YourDevice>/`. The profile finds the controller by VID/PID and interfaces.
2. Register the factory with `[assembly: AndroidUsbProfile(typeof(MyControllerProfileFactory), 300)]`. Lower numbers are matched first (General = 100, Dao = 200). Mark the factory with `[UnityEngine.Scripting.Preserve]` so IL2CPP does not strip it.
3. In the binding the profile returns (`AndroidUsbControllerBinding`), list the HID/CDC interfaces to open in `CreateOpenPlan()`, and implement report decoding and LED frame encoding in `CreateDriver()` (`IAndroidUsbDriver`).
4. *(Optional)* Add the decimal VID/PID to `Assets/Plugins/Android/AndroidControllerDashboard.androidlib/src/main/res/xml/device_filter.xml` so Android offers to open the app when the controller is plugged in.

Examples: `Assets/Scripts/IO/Devices/Dao/DaoAndroidUsbProfile.cs` (HID) and `Assets/Scripts/IO/Devices/General/GeneralAndroidUsbProfile.cs` (composite HID + CDC).

## Credits & License

- Original project: [TeamMajdata/MajdataPlay](https://github.com/TeamMajdata/MajdataPlay). Thanks to the MajdataPlay developers and contributors.
- This fork is licensed under the same **[GNU GPL v3.0](LICENSE)** as the original.
- maimai is a trademark of SEGA. This project is not affiliated with SEGA or any controller maker.
