# 08 — Booting Files (U-Boot SPL → U-Boot → Linux Kernel)

This section documents the **early boot chain** on the Avnet MaaXBoard that I captured from the serial console (Minicom, `115200 8N1`). The screenshots below show the system progressing from **U-Boot SPL**, to **U-Boot main**, and finally to **Linux kernel startup**.

## 1. U-Boot SPL (Secondary Program Loader)

U-Boot SPL performs the earliest platform initialization (notably **DDR init / calibration**) and then attempts to load the next boot stage from storage (e.g., MMC).

<p align="center">
  <img src="gallery/u-boot spl.png" width="650">
  <br>
  <em>Figure 8.1: U-Boot SPL output showing early DRAM initialization and boot attempt from MMC.</em>
</p>

## 2. U-Boot Main Stage

After SPL hands off control, **U-Boot proper** loads environment variables, initializes peripherals, and prepares the **device tree / overlays** used for Linux boot.

<p align="center">
  <img src="gallery/u-boot.png" width="650">
  <br>
  <em>Figure 8.2: U-Boot main stage output, including environment load and boot preparation.</em>
</p>

## 3. Linux Kernel Start

Once U-Boot launches the kernel, the serial console shows the kernel banner and early boot logs (hardware discovery, drivers, and init/systemd bringing the system to multi-user).

<p align="center">
  <img src="gallery/starting_kernel.png" width="650">
  <br>
  <em>Figure 8.3: Linux kernel startup messages captured over the serial console.</em>
</p>
