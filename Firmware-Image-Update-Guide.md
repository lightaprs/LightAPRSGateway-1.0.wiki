# Firmware Image Update Guide

This guide explains how to re-flash the LightAPRS Gateway firmware image if you need to restore the factory operating system or apply a new firmware update.

> **Warning:** Flashing a new image will erase all data on the eMMC storage, including your Direwolf configuration, WiFi settings, and APRS logs. Make sure to back up any important settings before proceeding.

## Download the Firmware Image

Download the latest LightAPRS Gateway firmware image from:

**[LightAPRS Gateway Firmware Image (update.img.zip)](https://github.com/lightaprs/LightAPRSGateway-1.0-firmware/releases/download/v1.0/update.img.zip)**

Extract the downloaded archive. You will need the `update.img` file for flashing.

## Prerequisites

### Windows

1. Download and extract **[SocToolKit](https://files.luckfox.com/wiki/Luckfox-Pico/Software/SocToolKit_v1.98_20240705_01_win.zip)**
2. Download and install **[DriverAssistant](https://files.luckfox.com/wiki/Omni3576/TOOLS/DriverAssitant_v5.13.zip)** — this installs the Rockchip USB drivers required for your PC to recognize the board in flash mode

> **Tip:** If links above are broken, you can use [this link](https://wiki.luckfox.com/Luckfox-Pico-Pi/Flash-image/) to download those programs.

### Linux

Download and install **upgrade_tool**:

```bash
sudo unzip upgrade_tool_v2.17.zip
cd upgrade_tool_v2.17_for_linux/
sudo cp upgrade_tool /usr/local/bin
sudo chmod +x /usr/local/bin/upgrade_tool
```

Download: [upgrade_tool v2.17 for Linux](https://wiki.luckfox.com/assets/files/upgrade_tool_v2.17-bfd48dcdba9fd8013872ca2abff19a8d.zip)

### macOS

Download the appropriate **upgrade_tool** version for your macOS:

- [upgrade_tool v2.25 for macOS 12.7+](https://wiki.luckfox.com/assets/files/upgrade_tool_v2.25_for_mac-be4af178e48d6a55755c118d1d3c2f7e.zip)
- [upgrade_tool v2.44 for macOS 15.1+](https://wiki.luckfox.com/assets/files/upgrade_tool_v2.44_for_mac-d34c9648a1c9bd0e965d598dc3183b67.zip)

Extract and make it executable:

```bash
chmod +x upgrade_tool
```

## Step 1: Open the Enclosure

The BOOT and RESET buttons are located on the PCB inside the enclosure. You need to open it to access them.

1. Remove the 4 screws from the bottom of the ABS enclosure
2. Carefully separate the top and bottom halves
3. Locate the **BOOT** and **RESET** buttons on the Luckfox Core1106 module

> **Tip:** Be careful with the WiFi antenna cable (IPEX connector) attached to the enclosure lid. Gently lay the lid to the side without pulling the cable.

## Step 2: Enter Boot (MaskRom) Mode

1. **Disconnect** the USB-C cable from the board if connected
2. **Press and hold** the **BOOT** button on the Luckfox Core1106 module
3. While holding BOOT, **connect the USB-C cable** from the board to your computer
4. **Release** the BOOT button after 2-3 seconds

Your computer should now detect a Rockchip device in MaskRom mode.

## Step 3: Flash the Firmware Image

### Windows (SocToolKit)

1. Run **SocToolKit** as Administrator
2. Select **RV1106** as the board type
3. Click **"Firmware"**, then select the directory containing `update.img`
4. Click **"Upgrade"** and wait for the process to complete
5. You should see a success message when flashing is done

### Linux

```bash
sudo upgrade_tool uf /path/to/update.img
```

Wait for the process to complete. You should see output indicating successful flashing.

### macOS

```bash
sudo ./upgrade_tool uf /path/to/update.img
```

Wait for the process to complete. You should see output indicating successful flashing.

## Step 4: First Boot After Flashing

1. Disconnect the USB-C cable from your computer
2. Reassemble the enclosure (reverse of Step 1)
3. Connect the USB-C cable to a power source (5V USB adapter or computer)
4. The board will boot into the fresh firmware — this may take 1-2 minutes on first boot as the filesystem is resized
5. Once booted, the gateway will be accessible at:
   - **Web UI:** `http://lightaprs-gateway.local`
   - **SSH:** `ssh pico@lightaprs-gateway.local`
   - **USB RNDIS:** `172.32.0.70` or `lightaprs-gateway.local`(if connected via USB-C to a computer)

## Default Credentials (After Fresh Flash)

| Interface | Username | Password |
|-----------|----------|----------|
| SSH | `pico` | `luckfox` |
| Web UI | `admin` | `admin123` |

> **Important:** Change both passwords after first login. See [How to Change Passwords](https://github.com/lightaprs/LightAPRSGateway-1.0/wiki/How-to-Change-Passwords).

## Troubleshooting

### Board is not detected in MaskRom mode

- Make sure you are holding the **BOOT** button _before_ connecting the USB cable
- Try a different USB-C cable (some cables are charge-only and do not support data)
- On Windows, verify that DriverAssistant was installed successfully
- On Linux/macOS, check `dmesg` or `lsusb` output for a Rockchip device

### Flashing fails or gets stuck

- Try pressing the **RESET** button on the board while still connected, then re-enter Boot mode
- Make sure you are using the correct `update.img` file from the LightAPRS Gateway firmware package — do not use generic Luckfox images
- On Linux/macOS, ensure you are running the command with `sudo`

### Board does not boot after flashing

- Wait at least 2 minutes — first boot takes longer due to filesystem resize
- Try disconnecting and reconnecting the USB-C power cable
- If it still does not boot, repeat the flashing process

### Cannot access lightaprs-gateway.local after flashing

- The mDNS name requires Bonjour/Avahi on your computer (built-in on macOS, install Bonjour on Windows)
- Try connecting via USB RNDIS at `172.32.0.70` instead
- Try connecting via Ethernet with a direct cable — check your router's DHCP leases for the assigned IP
