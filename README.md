# TinkerELEC

This is a fork[^fork] of the popular [LibreELEC.tv](https://github.com/LibreELEC/LibreELEC.tv) distribution, optimized for the **ASUS Tinker Board S** (Rockchip RK3288).

> [!CAUTION]
> Not tested on any other device than the **Tinker Board S**!
> Debian 12 (Bookworm) is used currently to build images from this source code.

## Reason

I have the **ASUS Tinker Board S**, which has an integrated Wireless LAN and Bluetooth chip (RTL8723BS), but the driver support isn't as good as expected. The Rockchip RK3288 SoC has some regressions with current Linux kernels. The goal is to get a better working device with some minor changes.

> [!NOTE]
> More information about my use-case, some useful scripts and configurations to use after the installation can be found in the [Project Repository](https://github.com/s7a7ic/TinkerELEC-Project).

## Features and Changes

**Kodi 22 (Piers)**
* Patches for Kodi
  * [sleep timer (shutdown/suspend)](packages/mediacenter/kodi/patches/2002-default-shutdown-timer.patch) defaults to 30 minutes; prevents instant sleep action, when accidentialy pressing OK twice
  * [reduced cpu load on idle](packages/mediacenter/kodi/patches/2004-gbm-reduce-cpu-idle-load.patch)

**Kernel 7.4**
* Enabled rtw88_8723bs wifi driver that replaced the staging driver
* Enabled BFQ I/O scheduler for testing (not set as default scheduler)
* Disabled XFS / BTRFS support

**System / Image changes**
* Additional packages included in image: btop, emmctool, evtest, rsync

**Tinker Board S specific**
* Added alsa [config file](projects/Rockchip/devices/TinkerBoard/filesystem/usr/share/alsa/cards/USB-Audio.conf) for working audio over the 3.5mm audio jack
* Enabled Bluetooth: [dts-rk3288-tinker-bt-rtl8723bs](projects/Rockchip/devices/TinkerBoard/patches/linux/default/dts-rk3288-tinker-bt-rtl8723bs.patch)
* Enabled 500 Mhz GPU frequency: [dts-rk3288-gpu-500mhz-opp](projects/Rockchip/devices/TinkerBoard/patches/linux/default/dts-rk3288-gpu-500mhz-opp.patch)
* Enable HVEC and RGA node: [dts-rk3288-tinker-hevc-rga](projects/Rockchip/devices/TinkerBoard/patches/linux/default/dts-rk3288-tinker-hevc-rga.patch)
* USB device detection on running system: [disable autosuspend udev rule](projects/Rockchip/devices/TinkerBoard/filesystem/usr/lib/udev/rules.d/99-disable-usb-autosuspend.rules)
* Added [dts-rockchip-rk3288-disable-VPU-iommu](projects/Rockchip/devices/TinkerBoard/patches/linux/default/rockchip-0281-WIP-ARM-dts-rockchip-rk3288-disable-VPU-iommu.patch)

## Known Problems

**Kodi**
* Shadertoy visualization for music playback causes graphical glitches on menu icons and text
* Libretro: Setting the "stretch" mode to "original" for games causes an extremly zoomed in Kodi UI and a restart is required (has to be changed back blindly)

**System**
* Splash screen won't show (on shutdown or reboot) after the system was resumed from suspend

## Resolved Problems

**Bluetooth (internal)**
* On mainline kernel version below 6.16 it connects only to one device; every secondary device gets a timeout on connect
* Large error message in kodi.log after resume from suspend (bluetooth still works)
  * SETTINGS: bluetooth.init_adapter # DBusError('org.bluez.Error.Busy -- ')
  * Fixed with [patch for LibreELEC-settings](packages/mediacenter/LibreELEC-settings/patches/libreelec-settings-handle-bt-adapter-busy.patch)

**USB Device detection when system is running**
* System didn't detect USB devices plugged in when fully booted and running
* Fixed with the [udev rule](projects/Rockchip/devices/TinkerBoard/filesystem/usr/lib/udev/rules.d/99-disable-usb-autosuspend.rules), which disables USB autosuspend
* Previously fixed (on kernel 6.12) by [general-dwc2-fix-rk3288-reset-on-wake-quirk.patch](https://github.com/s7a7ic/TinkerELEC-Project/blob/main/patches/linux-6.12/general-dwc2-fix-rk3288-reset-on-wake-quirk.patch)
  * but this patch is causing the system to automatically wake up from suspend on newer kernels

**Audio over 3.5mm Jack**
* Added required [config file](projects/Rockchip/devices/TinkerBoard/filesystem/usr/share/alsa/cards/USB-Audio.conf)
* The output source in Kodi and pipewire is called "USB Audio ..."

## Install to eMMC

To install the image from SDCARD onto the internal eMMC storage, you can use the [`emmctool` script](packages/tools/emmctool/scripts/emmctool).

> [!CAUTION]
> Use `emmctool` with care. Do a backup first to prevent losing data.

## Credits

Like any Linux distribution, this project is not the work of one person. It is the work of many persons all over the world who have developed the open source bits without which this project could not exist. Special thanks to [Armbian](https://github.com/armbian/build), [CoreELEC](https://github.com/CoreELEC/CoreELEC), [Lakka](https://github.com/libretro/Lakka-LibreELEC), [LibreELEC](https://github.com/LibreELEC/LibreELEC.tv), [ROCKNIX](https://github.com/ROCKNIX/distribution), [SupervisedThinking](https://github.com/SupervisedThinking/LibreELEC-RR) and to developers and contributors across the open source community.

## License

TinkerELEC original code is released under [GPLv2](https://www.gnu.org/licenses/gpl-2.0.html).

[^fork]: this branch is based on the libreelec-12.2 branch commit 71b3d24c2177c0c6833734e021e4b98ac581f6fc from Feb 27, 2026.
