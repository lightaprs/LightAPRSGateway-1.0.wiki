# How to Connect for the First Time

This guide walks you through powering up your LightAPRS Gateway and accessing it for the first time.

## What You Need

- LightAPRS Gateway board (with or without enclosure)
- USB-C cable
- A 5V USB power source (wall adapter, power bank, or computer USB port)
- A computer, phone, or tablet with a web browser (for accessing the web interface) or a computer with a terminal/console (for SSH connection)

## Step 1: Power Up

Connect the USB-C cable between the LightAPRS Gateway and any 5V USB power source. The board will boot automatically — there is no power button.

> **Tip:** You can power the board from a USB wall adapter or power bank — a computer is not required. However, if you want to use USB RNDIS networking (Method A), you must connect the USB-C cable to a computer.

> **Note:** First boot after a fresh flash may take 1-2 minutes as the filesystem is resized. Subsequent boots take about 30 seconds.

## Step 2: Choose a Connection Method

The LightAPRS Gateway offers three ways to connect. Use whichever suits your setup:

| Method | Address | Platform | Best For |
|--------|---------|----------|----------|
| **USB (RNDIS)** | `lightaprs-gateway.local` or `172.32.0.70` | Windows, Linux | First-time setup, no network needed |
| **Ethernet** | `lightaprs-gateway.local` | All | Wired setups |
| **WiFi** | `lightaprs-gateway.local` | All | Normal operation after WiFi is configured |

> **Note:** The `lightaprs-gateway.local` mDNS address works over all connection methods (USB, Ethernet, and WiFi).

### Method A: USB Direct Connection (Recommended for First Time)

When you plug the USB-C cable into your computer, the gateway creates a virtual USB network adapter (RNDIS) on your computer. This gives you instant network access without any WiFi or Ethernet setup.

> **Important:** USB RNDIS networking is supported on **Windows** and **Linux** only. It is **not supported on macOS**. If you are on a Mac, use [Method B (Ethernet)](#method-b-ethernet-cable) instead.

#### Windows

1. After plugging in the USB-C cable, Windows should automatically install RNDIS drivers and create a new network adapter
2. Wait about 30 seconds for the board to boot
3. Open a browser and go to **`http://lightaprs-gateway.local`**
4. If the RNDIS adapter is not recognized automatically, you may need to install the [RNDIS driver](https://files.luckfox.com/wiki/Luckfox-Pico/Software/RNDIS_drivers_20230906.zip)
5. You can also use the IP address directly: **`http://172.32.0.70`**

#### Linux

1. The RNDIS interface should appear automatically (check with `ip link`)
2. Your system should receive an IP address via DHCP (in the `172.32.0.x` range)
3. Wait about 30 seconds for the board to boot
4. Open a browser and go to **`http://lightaprs-gateway.local`**
5. You can also use the IP address directly: **`http://172.32.0.70`**

### Method B: Ethernet Cable

1. Connect an Ethernet cable between the gateway and your router/switch
2. Power the board via USB-C (wall adapter, power bank, or computer — any 5V source)
3. Wait about 30 seconds for the board to boot
4. The gateway will get an IP address via DHCP from your router
5. From any device on the same network (computer, phone, tablet), open a browser and go to **`http://lightaprs-gateway.local`**

> **Note:** If `lightaprs-gateway.local` does not resolve, check your router's DHCP lease table for the assigned IP address. On Windows, you may need [Bonjour Print Services](https://support.apple.com/kb/DL999) installed for `.local` addresses to work.

### Method C: WiFi

WiFi is not configured out of the box, so you need to use Method A (USB) or Method B (Ethernet) first to set up WiFi through the web interface. See [Step 4](#step-4-configure-wifi-optional) below.

> **macOS users:** Since USB RNDIS is not supported, use Method B (Ethernet) for initial setup and WiFi configuration.

## Step 3: Access the Web Interface

1. Open a web browser and navigate to **`http://lightaprs-gateway.local`**

2. You will be prompted for credentials:

   | | |
   |---|---|
   | **Username** | `admin` |
   | **Password** | `admin123` |

3. You should see the **APRS Monitor** page with a map and station list

## Step 4: Configure WiFi (Optional)

If you want to connect the gateway to your WiFi network:

1. In the web interface, click **"Wireless Config"** in the sidebar
2. Click **"Scan"** to find available WiFi networks
3. Select your network and enter the password
4. Click **"Connect"**
5. Once connected, you can access the gateway via **`http://lightaprs-gateway.local`** over WiFi

> **Note:** The gateway supports 2.4 GHz WiFi 6 only (no 5 GHz). Make sure your WiFi network is on the 2.4 GHz band.

## Step 5: Access via SSH (Optional)

For advanced configuration, you can access the Linux command line via SSH:

```bash
ssh pico@lightaprs-gateway.local
```

On Windows/Linux with USB connection, you can also use the IP address directly:

```bash
ssh pico@172.32.0.70
```

Default SSH credentials:

| | |
|---|---|
| **Username** | `pico` |
| **Password** | `luckfox` |

## Step 6: Change Default Passwords

> **Important:** Change both default passwords before putting your gateway on a network. See the [How to Change Passwords](https://github.com/lightaprs/LightAPRSGateway-1.0/wiki/How-to-Change-Passwords) guide.

## Next Steps

- **Configure your callsign and location** — Click "Direwolf Config" in the web interface to set your callsign (MYCALL), position coordinates, and enable iGate/Digipeater mode
- **Set the radio frequency** — Click "Radio Config" to set the correct APRS frequency for your region (e.g., 144.800 MHz for Europe, 144.390 MHz for North America)
- **Check system status** — Click "System Info" to verify CPU, memory, temperature, and service status

## Troubleshooting

### Web interface not loading via USB

- **macOS:** USB RNDIS networking is not supported on macOS. Use an Ethernet cable instead
- Make sure your USB-C cable supports data (not charge-only)
- Wait at least 30 seconds after plugging in for the board to fully boot
- On Windows, check Device Manager for an RNDIS network adapter. If it shows with a warning icon, install the [RNDIS driver](https://files.luckfox.com/wiki/Luckfox-Pico/Software/RNDIS_drivers_20230906.zip)
- Try `ping 172.32.0.70` from a terminal to check connectivity

### `lightaprs-gateway.local` not resolving

- **Windows:** Install [Bonjour Print Services](https://support.apple.com/kb/DL999) for mDNS support
- **macOS:** mDNS works out of the box — try restarting your browser
- **Linux:** Make sure `avahi-daemon` is installed and running on your computer (`sudo apt install avahi-daemon`)
- As a fallback (Windows/Linux only), use the USB IP address `172.32.0.70`, or find the device IP in your router's DHCP lease table

### SSH connection refused

- Wait for the board to fully boot (30-60 seconds)
- Verify you can reach the board by pinging it first
- Make sure you are using the correct username (`pico`, not `root`)