# pmaports for the Samsung Galaxy Tab A7 10.4 2020 (gta4l, SM-T500/T505)

postmarketOS packages for gta4l, one folder per package (the same layout as
[LinuxForGta4l/postmarketos-packages-gta4l](https://github.com/LinuxForGta4l/postmarketos-packages-gta4l)).

This fork adds the Himax HX83102E and FocalTech FT8201 touchscreen autoload
and calibration rules, camera support (Hynix Hi-846 rear and Hi-556 front
through CAMSS/CCI with libcamera), battery-drift corrections, zram swap and
a quieter debug console, and ships two prebuilt images: one with **KDE Plasma
Desktop** and one with **Phosh** for the 3 GB tablet.

## Install the prebuilt image

The [Releases](https://github.com/AeroCreep/gta4linux/releases) page has two
ready postmarketOS/Nura images for the SM-T500 (Wi-Fi):

| Release | Desktop | File |
|---|---|---|
| `v1.1-plasma` | KDE Plasma Desktop | `gta4l-pmos-plasma.tar.xz` |
| `v1.1-phosh` | Phosh (lightweight, mobile-friendly; tuned for 3 GB RAM) | `gta4l-pmos-phosh.tar.xz` |

Both images contain the Himax HX83102E touchscreen fix and zram swap (150% of
RAM). The Phosh image also has KDE Plasma and its bundled apps removed, the
Avahi and fwupd services masked, and GNOME Console installed as the terminal.
The `v1.1` images predate the battery-drift, balanced-profile and sysctl
changes from commit `bfdda2d`; rebuild the packages/boot image to pick them
up. Verify the download against the `SHA256SUMS` file attached to the release.

Each archive holds the whole system: U-Boot with the kernel, initramfs and
device tree (`boot`), `dtbo`, and postmarketOS on `userdata`. The `cache`
partition is not used.

**This erases everything on the tablet.** You need an unlocked bootloader:
Settings → Developer options → OEM unlocking, then in Download mode hold
Volume Up to unlock.

1. Download `gta4l-pmos-plasma.tar.xz` or `gta4l-pmos-phosh.tar.xz` and unpack
   it into a `.tar` file (7-Zip on Windows, `xz -dk gta4l-pmos-phosh.tar.xz`
   on Linux).
2. Power the tablet off, hold Volume Up + Volume Down and plug in the USB
   cable: Download mode.
3. In Odin, put the `.tar` file in **AP** and press Start.
4. The first boot takes a few minutes while the root filesystem grows to fill
   `userdata`.

Log in as **`user`**, password **`147147`**.

> ⚠️ SSH is **on** in these images, and `147147` is public: anyone on the same
> network can log in until you change it. Change the password first thing:
> open a terminal (Konsole on Plasma, Console on Phosh) and run `passwd`.

Over the USB cable the tablet is `user@172.16.42.1`.

Updates: `sudo apk add <package>` for new software. The kernel in use is the
one inside the `boot` image.

## Building

Copy the four package folders (`linux-postmarketos-qcom-sm6115`,
`device-samsung-gta4l`, `firmware-samsung-gta4l`, `hexagonrpcd-gta4l`) into
`device/testing/` of your pmaports checkout (`pmbootstrap config aports` shows
where it is), then:

```sh
pmbootstrap init        # vendor: samsung, device: gta4l, UI: plasma-desktop or phosh
pmbootstrap install
pmbootstrap export      # boot.img and the rootfs image
```

The `sha512sums` are filled in. If you change a file, regenerate them with
`pmbootstrap checksum <package>`.

The tablet boots through U-Boot: build it from `u-boot-gta4l/` (see its
README) and wrap the pmOS `boot.img` with `UBOOT-BOOTIMG.py`, which also
writes the Odin tar to flash as AP. The ready U-Boot source is
[limonabisi/u-boot-gta4l](https://github.com/limonabisi/u-boot-gta4l).

The `cache` partition is not needed: remove the `/boot` line from
`/etc/fstab` of the installed rootfs, the kernel comes from the boot image.

## Packages

| Package | What it is |
|---|---|
| `linux-postmarketos-qcom-sm6115` | Kernel 7.2: [LinuxForGta4l/linux](https://github.com/LinuxForGta4l/linux) `gta4l-7.2` at `c91d0e9` plus 20 patches (drivers, power/display fixes, camera support and the DTS). The camera patches add the third SM6115 CSIPHY to CAMSS, the CCI/CAMSS/sensor DTS nodes, an OF match for the Hynix Hi-556, a 25 MHz camera MCLK rate, the Samsung S5K4H7 driver and fixes for the Hynix Hi-846 (4-lane mode selection, control setup, OF match). The same series is the `gta4l-7.2-clean` branch of [limonabisi/linux-gta4l](https://github.com/limonabisi/linux-gta4l/tree/gta4l-7.2-clean). |
| `device-samsung-gta4l` | deviceinfo, firmware import from the tablet's own partitions (FAT partitions read with mtools; speaker tuning mounted read-only from the vendor partition in `super`), ALSA UCM, wake-up source rule, PAM fix for the systemd user manager, sanitized battery capacity restore, Himax HX83102E and FocalTech FT8201 autoload (`gta4l-touch-modules.conf`) and calibration rules, zram swap at 150% of RAM, balanced power profile default, quiet runtime console (`loglevel=5`), zram-friendly sysctls, 32 MB runtime journal, UPower critical action `PowerOff`, `pipewire-pulse.socket` masked; lighter defaults (no accessibility bus, KWallet or X11 tray bridges, 64 MB persistent journal, Wi-Fi power saving off, weekly TRIM). |
| `device-samsung-gta4l-sensors` | Accelerometer, light sensor and compass through the ADSP (hexagonrpcd + libssc + iio-sensor-proxy). |
| `hexagonrpcd-gta4l` | hexagonrpcd with one patch: it also serves `sns_reg_version` next to the sensor registry. |
| `firmware-samsung-gta4l` | Firmware packages. |
| `u-boot-gta4l/` | U-Boot patches (charging in U-Boot, charge symbol and percentage, ABL command line pass-through) and `UBOOT-BOOTIMG.py`. |

## Panels

Samsung fitted the SM-T500 with 15 different display panels from several
makers, each with its own touch controller. The bootloader names the fitted
panel on the kernel command line (`msm_drm.dsi_display0=qcom,mdss_dsi_<panel>`);
the panel driver (`panel-samsung-gta4l`) picks its power-on sequence and timings
from that name, and the touch driver of that controller loads the matching
touch firmware. The other two touch drivers stay off. Nothing has to be set by
hand: one image works on every variant.

| Panel (bootloader name) | Touch controller | Touch firmware |
|---|---|---|
| `nt36523_lide_hsd_video` ✅ tested | Novatek NT36523 | `novatek_ts_fw_lide_hsd.bin` |
| `nt36523_lce_panda_video` | Novatek NT36523 | `novatek_ts_fw_lce_panda.bin` |
| `nt36523_hlt_auo_video` | Novatek NT36523 | `novatek_ts_fw_hlt_auo.bin` |
| `nt36523_txd_inx_video` | Novatek NT36523 | `novatek_ts_fw_txd_inx.bin` |
| `ft8201ab_lide_hsd_video` | FocalTech FT8201 | `focal_ts_fw_lide_hsd.bin` |
| `ft8201ab_tianma_tianma_video` | FocalTech FT8201 | `focal_ts_fw_tianma_tianma.bin` |
| `hx83102_inx_fhd_video` | Himax HX83102 | `Himax_firmware_inx_fhd.bin` |
| `hx83102e_inx_fhd_video` ✅ tested | Himax HX83102E | `Himax_firmware_inx_fhd.bin` |
| `hx83102e_txd_inx_video` | Himax HX83102E | `Himax_firmware_txd_inx.bin` |
| `hx83102e_hlt_auo_video` | Himax HX83102E | `Himax_firmware_hlt_auo.bin` |
| `hx83102e_txd_auo_video` | Himax HX83102E | `Himax_firmware_txd_auo.bin` |
| `hx83102e_txd_auo_al_video` | Himax HX83102E | `Himax_firmware_txd_auo_al.bin` |
| `hx83102e_lide_hsd_video` | Himax HX83102E | `Himax_firmware_lide_hsd.bin` |
| `hx83102e_tianma_tianma_al_video` | Himax HX83102E | `Himax_firmware_tianma_tianma.bin` |
| `hx83102e_djn_jdi_video` | Himax HX83102E | `Himax_firmware_djn_jdi.bin` |

The touch firmware of every variant is in `firmware-samsung-gta4l-touch`. The
NT36523 lide-hsd and Himax HX83102E inx-fhd panels have been tested so far; if
your tablet has another one, `dmesg | grep -i -E "panel|touch"` shows which,
and a report is welcome. The SPI node's modalias is `spi:nt36523-spi` (Novatek
is first in the compatible list), so the device package loads
`himax_hx83102e_spi` and `focaltech_ft8201_spi` at boot and applies the same
calibration matrix to the Himax and FocalTech touchscreens. The FocalTech and
Himax touch drivers take `panel=<name>` as a module parameter; the Novatek
driver selects its firmware from the boot args only.

## Cameras

Both cameras work through the Qualcomm CAMSS/CCI pipeline and mainline
sensors (drivers are modules, loaded automatically by udev):

- **Rear:** Hynix Hi-846 at CCI master 0 address `0x20` on CSIPHY1
  (4 lanes, MCLK0 gpio20 at 25 MHz, reset gpio18, shutdown gpio28).
  Mode up to 1632x1224 RAW10 (`SGBRG10_1X10`). (Some Tab A7 batches use a
  Samsung S5K4H7 instead; its driver is included in the kernel, but this
  unit's hardware is a Hi-846 and the DT node is for it.)
- **Front:** Hynix Hi-556 at CCI master 0 address `0x28` on CSIPHY2
  (2 lanes, MCLK1 gpio21 at 19.2 MHz, reset gpio19, module enable gpio66),
  2592x1944 RAW10 (`SGRBG10_1X10`).

The camera rails (vio gpio83, vana gpio26, vdig gpio93) are fixed
regulators switched by GPIO. CAMSS exposes 8 video nodes (`/dev/video0`-`7`)
and 12 subdevs behind `/dev/media0`; the CCI driver creates `/dev/i2c-0`.

**Using the cameras:** [libcamera](https://libcamera.org) 0.8 sees both
cameras through its simple pipeline handler and software ISP:

```sh
sudo apk add libcamera-tools      # installs `cam`
cam -l                            # 1: Internal back camera, 2: 'hi556'
cam -c1 --capture=3 --file=/tmp/rear.ppm
cam -c2 --stream=width=1296,height=972,role=still --capture=20 --file=/tmp/front.ppm
```

For a camera application, install [Megapixels](https://gitlab.com/postmarketOS/megapixels)
with `apk add megapixels`. The first frames are
dark while the software ISP's auto-exposure ramps up, so capture a few
frames to get a properly exposed picture (`--capture=20`). The front sensor
is 5 MP, but the 32 MB CMA heap limits the software ISP output: request at
most 1296x972 for the front with `cam` (2584x1944 overflows the heap).
Libcamera has no tuning file for either sensor yet, so colour is uncalibrated
and the images look dark/green; RAW capture at full resolution works with
`v4l2-ctl`/`media-ctl`. There is no autofocus support: the rear DW9714 VCM
is not wired up (fixed focus). The front and rear sensors share the CCI
master 0 bus.

## Status

Working: display, touch (NT36523 lide-hsd and Himax HX83102E inx-fhd), Wi-Fi,
Bluetooth, speakers, microphone, headset jack switching, GPU (Adreno 610,
Turnip), battery, charging (the PMI632 charger watchdog is kept by the kernel),
offline charging (in U-Boot, with the percentage), Bluetooth RFCOMM/BNEP, sleep
(s2idle), accelerometer/light/compass, zram swap (150% of RAM), Venus video
decoding (1080p H.264 about 57-97 fps, HEVC about 64 fps, the same frames as
software decoding), USB OTG at 1.5 A, Ethernet over USB, U-Boot, cameras
(rear Hi-846 at 1632x1224, front Hi-556 at 1296x972 through libcamera and
the software ISP).

Both KDE Plasma Desktop and Phosh images are provided. The Phosh image is
switched from `plasmalogin` to `greetd` + `greetd-phrog`, has the KDE apps
removed, Avahi and fwupd services masked and GNOME Console installed.

Known problems:
- Venus encoding and VP9 decoding are off: the Samsung firmware (6.0.49) predates the fixes of 6.0.55. H.264 and HEVC decoding work.
- USB OTG and charging at the same time is not possible: the PMI632 has no
  USB PD PHY, so a hub cannot swap the power role.
- Headphones: only the left channel plays; the right channel's data does not
  reach the WCD937x (its HPHR PDM watchdog trips).
- The ADSP crashes on resume from s2idle while the sensor domain is in use;
  `gta4l-sensors-sleep.service` stops the sensor services around sleep.
- Battery level: the coulomb count is pulled towards the OCV estimate on
  battery at low load when it disagrees by more than 8 points (until within
  2), long sleeps re-anchor or drop trust in the count instead of guessing,
  saved counts are validated against the voltage, and a learned capacity is
  kept within 60-105% of design. The battery internal resistance is set to
  the measured 200 mΩ (was a guessed 80 mΩ), so OCV is right during charge and
  discharge. The userspace service restores only the learned `charge_full`,
  not a possibly stale `charge_now`. Rebuild and flash the kernel/U-Boot boot
  image to pick up the driver changes.
- The sensor configuration and registry come from a Galaxy Tab A7; other
  units may need their own calibration.
- Cameras: no autofocus (the rear DW9714 VCM is not wired up), no libcamera
  tuning file (generic uncalibrated software ISP; colours may look off), and
  the front sensor's full 2592x1944 resolution does not fit the 32 MB CMA
  heap with the software ISP — use 1296x972 or smaller with `cam`. The rear
  sensor module varies by manufacturing batch: this unit has a Hynix Hi-846;
  the S5K4H7 driver is included for units that use the Samsung sensor but the
  DT node must be changed for them (address 0x10, MCLK0 19.2 MHz).

| Feature | Status | Notes |
|---|:---:|---|
| Boot (U-Boot + kernel 7.2) | ✅ | Menu: Boot Linux, fastboot, recovery, reboot, power off |
| Display | ✅ | 1200x2000, brightness control |
| Touchscreen | ✅ | NT36523 (lide-hsd) and Himax HX83102E (inx-fhd) tested; firmware of every panel variant included |
| GPU acceleration | ✅ | Adreno 610: freedreno (OpenGL ES 3.2 / GL 4.6), Turnip (Vulkan) |
| Plasma (Wayland) | ✅ | On-screen keyboard: plasma-keyboard; `v1.1-plasma` image |
| Phosh (Wayland) | ✅ | On-screen keyboard: phosh-osk-stevia; `v1.1-phosh` image |
| Wi-Fi | ✅ | WCN3988, power saving off |
| Bluetooth | ✅ | RFCOMM and BNEP built |
| Speakers | ✅ | FS18xx amplifiers |
| Microphone | ✅ | |
| Headphones | ⚠️ | Only the left channel plays |
| Accelerometer / rotation | ✅ | Through the ADSP (libssc) |
| Ambient light | ✅ | |
| Magnetometer | ✅ | |
| Hall effect (cover) | ⚠️ | Not used for the lid yet |
| Battery level | ✅ | Kernel 0012 (gap handling, 8%/2% resync, validated restore) + measured 200 mΩ DTS; verified on the tablet |
| Charging | ✅ | Charger watchdog kept by the kernel |
| Offline charging | ✅ | In U-Boot, with the percentage |
| Suspend (s2idle) | ✅ | Sensor services stopped around sleep |
| zram swap | ✅ | 150% of RAM, zstd |
| USB networking | ✅ | Tablet at `172.16.42.1` |
| USB OTG (host) | ✅ | 1.5 A; keyboard, mouse, storage, Ethernet |
| USB OTG while charging | ❌ | No USB PD on the PMI632 |
| Hardware video decode | ⚠️ | H.264, HEVC; VP9 off (firmware crash) |
| Hardware video encode | ❌ | Samsung firmware 6.0.49 is too old |
| Camera | ✅ | Rear Hynix Hi-846 (1632x1224) and front Hynix Hi-556 (1296x972 via libcamera soft ISP; sensor 2592x1944) through CAMSS/CCI; see Cameras |
| GPS | ❌ | No position (NMEA times out) |
| Mobile data / calls | — | SM-T500 is Wi-Fi only; SM-T505 untested |
| `cache` partition | — | Not needed |

✅ works · ⚠️ partial · ❌ broken · — not applicable
