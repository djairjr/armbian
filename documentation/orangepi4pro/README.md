# Orange Pi 4 Pro (Allwinner A733) on Armbian

Documentation of the changes in this branch: boot from NVMe, HDMI on every TV, game controllers, and how the
image was verified. The open GPU driver, hardware video decoding and the SC Controller packages are separate software.
Their patches, build scripts and the full project are in
https://github.com/djairjr/Armbian_OrangePi4Pro_Full_Setup.

## What works

| Area | State |
|---|---|
| Boot from NVMe (M.2) | Works. Needs the PCIe reset patch ([details](boot-and-storage.md)). |
| HDMI picture from power-on | Works, including TVs that reject their preferred mode ([details](hdmi-and-cec.md)). |
| HDMI CEC | Works (`/dev/cec0`). |
| Wi-Fi and Bluetooth (AIC8800), Ethernet | Work. |
| Game controllers | Work ([details](game-controllers.md)). |
| Open GPU driver | Outside this branch ([details](gpu-open-driver.md)). |
| Hardware video decoding | Outside this branch ([details](video-decoding.md)). |
| eMMC, MIPI camera and display, NPU, audio jacks | Not tested by this project. |

## Read in this order

1. [Building the image](building-the-image.md)
2. [Boot chain and storage](boot-and-storage.md)
3. [HDMI and CEC](hdmi-and-cec.md)
4. [Game controllers](game-controllers.md)
5. [Video decoding](video-decoding.md)
6. [Open GPU driver](gpu-open-driver.md)
7. [Tests and results](testing.md)
8. [Status of the Armbian pull requests](armbian-upstream.md)
9. [Recovery](recovery.md)

## What this branch changes

Six commits on top of `armbian/build`, plus the commit that adds this documentation:

| Commit | Change |
|---|---|
| 1 | PCIe: reset the NVMe endpoint on every boot (kernel patch 0014) |
| 2 | HDMI: sync and aspect on the forced timing (kernel patch 0015) |
| 3 | U-Boot: prefer 1080p60 on HDMI (u-boot patch 0002) |
| 4 | Kernel config: game controller drivers |
| 5 | Kernel config of the working board |
| 6 | Board defaults: boot environment, initramfs and HDMI scripts, overlay `hdmi-1080p` |

