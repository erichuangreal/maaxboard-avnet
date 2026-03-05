# Setting up my linux image build

This repo is my practical documentation for building and debugging a custom **Yocto Linux image** for the **Avnet MaaXBoard** from scratch inside an **Ubuntu 22.04 VirtualBox VM**. It covers environment setup, BitBake builds, SD flashing, and the most common bring-up issues (serial console, HDMI, Weston/terminal debugging). I put it together so I could reproduce the build later and so anyone doing a first MaaXBoard bring-up has a single place to follow.

## What is the MaaXBoard?
The **Avnet MaaXBoard** is an **embedded development board**. It is commonly used for:
- embedded Linux development
- Yocto/Buildroot workflows
- hardware bring-up and debugging
- serial/UART and display pipeline debugging
- learning real boot chains (U-Boot → kernel → userspace)

This repo treats the MaaXBoard as a real embedded target, not a desktop Linux system.
## What’s in here
- **00_index.md**: start here (table of contents and summary)
- **01_environment_setup.md**: VM setup, dependencies, and swap
- **02_building_bitbake.md**: Yocto build environment and BitBake workflow
- **03_flashing_sdcard.md**: writing the `.wic` image to an SD card
- **04_serial_connection.md**: UART serial connection and troubleshooting
- **05_hdmi_and_display_fix.md**: display and overlay fixes
- **06_weston_and_terminal_debug.md**: disabling Weston and console boot
- **07_testing_common_issues.md**: common failures and fixes (quick reference)
- **08_booting_files.md**: boot chain (U-Boot SPL, U-Boot, kernel) with serial screenshots

Gallery photos (setup, hardware, flashed SD) are in this README below.

## Photos / Gallery

<p align="center">
  <img src="gallery/setup.jpg" width="400">
  <br>
  <em>Figure 1: Complete MaaXBoard development setup including HDMI display, USB peripherals, serial connection, and host machine.</em>
</p>

<p align="center">
  <img src="gallery/hardware.jpg" width="200">
  <br>
  <em>Figure 2: Avnet MaaXBoard hardware showing HDMI, Ethernet, USB ports, microSD slot, and serial header.</em>
</p>

## How to use this repo
Start with **00_index.md**, then follow the sections in order. Each file is written as a “do this → expect this → if it breaks, try this” checklist.

**Author:** Eric Huang
