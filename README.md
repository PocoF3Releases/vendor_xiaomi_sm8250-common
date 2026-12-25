# Xiaomi SM8250 common vendor files

Closed files that Xiaomi phones with the SM8250 platform share: graphics, video, sound, mobile network, Wi-Fi, location and content protection. We use them for the POCO F3, Redmi K40 and Mi 11X (`alioth`). There is no source code here, only finished files and the build rules that install them.

[Build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates) · [Project notes](https://github.com/PocoF3Releases/Agents.md)

## What is different here

- **Dolby.** The Dolby effects, service and codecs are added. They use the older media library they were built for, which fixes crashes and high processor load.
- **MiSound.** Xiaomi's headphone and equalizer effect is added, with a fix so that it applies the headphone calibration reliably.
- **Hardware video.** The older OMX video parts of the stock software are added again, including video post-processing.
- **Touch settings.** Xiaomi's TouchFeature service is added. The game touch controls of Xiaomi Parts use it.
- **Files from the POCO F3's own HyperOS.** The Bluetooth, sound calibration, voice detection, media and graphics firmware files are replaced with those of `alioth`. The thermal service is a newer one from HyperOS.
- **Wireless display on QPR2.** The Wi-Fi display library is linked to the audio libraries of Android 17 QPR2.
- **Cleaner start.** Start scripts no longer launch services or load modules that this phone does not have.
- **Removed:** pop-up camera sounds and other files that nothing uses.

## Use it

Run this at the top of your Synkaeon source tree. The folder must not exist yet.

```sh
git clone -b cnb https://github.com/Synkaeon-Devices/vendor_xiaomi_sm8250-common-alioth vendor/xiaomi/sm8250-common
```

Use it together with [device_xiaomi_sm8250-common-alioth](https://github.com/Synkaeon-Devices/device_xiaomi_sm8250-common-alioth) and [vendor_xiaomi_alioth](https://github.com/Synkaeon-Devices/vendor_xiaomi_alioth) from the same branch. [All steps](https://github.com/PocoF3Releases)

## What is in it

| Path | What it holds |
| --- | --- |
| `proprietary/vendor` | Services, libraries and firmware for the hardware |
| `proprietary/system_ext` | Calls over 4G and Wi-Fi, wireless display and the power-off alarm |
| `proprietary/system` | Two framework files and one settings file |
| `Android.bp`, `sm8250-common-vendor.mk` | Generated build rules |

## Change a file

Do not edit the build rules here. The list of files and every fix are in the common device tree: [`proprietary-files.txt`](https://github.com/Synkaeon-Devices/device_xiaomi_sm8250-common-alioth/blob/cnb/proprietary-files.txt) and [`extract-files.py`](https://github.com/Synkaeon-Devices/device_xiaomi_sm8250-common-alioth/blob/cnb/extract-files.py). Change them there and generate this tree again, otherwise the next extraction removes your change.

## Other phones

The base set comes from `munch`, a related Xiaomi phone, and the wireless display files come from `marvel`. Because several files now come from `alioth`, this tree is not tested on any other phone.

## Credits

Based on [TheMuppets/proprietary_vendor_xiaomi_sm8250-common](https://github.com/TheMuppets/proprietary_vendor_xiaomi_sm8250-common).

The files belong to Xiaomi, Qualcomm, Dolby and their suppliers. They are only for these phones. This repository contains no license that lets you use them elsewhere.
