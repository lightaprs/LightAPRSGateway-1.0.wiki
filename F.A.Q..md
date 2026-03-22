# LightAPRS Gateway F.A.Q.

## Radio & Antenna

### What type of antenna connector does the board have?

The VHF radio uses an **SMA female** connector. The WiFi module uses an internal **IPEX 1.0** connector with a PCB antenna mounted inside the enclosure lid.

### Can I use a high-gain external antenna?

Yes! The board has a standard **SMA female** connector, so any VHF antenna with an SMA male connector will work — from a simple rubber duck to a high-gain base station antenna. For best performance, an external antenna is recommended.

![lightaprs_gateway_high_gain_antenna_connector](https://github.com/user-attachments/assets/ffd3e47e-7cd8-4af5-8474-a97ef9d1cbdf)

For example, the **Diamond SG-7900** dual-band mobile antenna (which I use at home QTH) works great with the LightAPRS Gateway, providing approximately **5.0 dBi gain on 144 MHz**.

### Can I change the operating frequency?

Yes. Although the SA818V transceiver module itself supports the 134–174 MHz VHF range, the LightAPRS Gateway board includes a **7-element low-pass filter (LPF)** designed for the **144–146 MHz** amateur band. You can change the TX and RX frequency within this range through the web interface (Radio Config page) or by editing `/home/pico/lightaprs_conf/radio.conf`. The default APRS frequency varies by region (e.g., 144.8000 MHz in Europe, 144.3900 MHz in North America).

### Can I adjust the transmit power?

Yes. The SA818V supports two power levels: **1W (high, default)** and **0.5W (low)**. To switch to low power, uncomment the following line in `/etc/rc.local`:

```bash
#echo 0 > /sys/class/gpio/gpio52/value 2>/dev/null # Radio Output 0.5 Watt (Default 1 Watt)
```

Remove the `#` at the beginning and reboot. To switch back to 1W, comment the line out again.

## Licensing & Operation Modes

### Do I need a ham radio license to use this board?

The LightAPRS Gateway operates on the **amateur 2-meter (VHF) band** and can transmit with up to **1W** output power. In most countries, transmitting on amateur radio frequencies requires a valid amateur radio license.

However, you can configure the board for **receive-only (RX) operation** through the Direwolf configuration — in this mode, the board will not transmit on RF and can be used to monitor local APRS traffic without a license (check your local regulations).

### What APRS modes does the board support?

The board supports three APRS operation modes, configurable via the web interface or `direwolf.conf`:

- **Digipeater only** — Receives APRS packets on RF and retransmits them to extend range
- **iGate only** — Receives APRS packets on RF and forwards them to the APRS-IS internet network (requires internet connection)
- **Digipeater + iGate** — Both functions simultaneously

You can also configure it for **RX-only iGate** operation (receive RF packets and forward to APRS-IS without transmitting on RF) or **two-way iGate** (also gate packets from APRS-IS back to RF).

## Power & Connectivity

### How do I power the board?

The board is powered via **USB Type-C** (5V). You can use any standard USB power adapter, a computer USB port, or a USB power bank.

### Does the board support Power over Ethernet (PoE)?

No. The Ethernet port provides network connectivity only. Power must be supplied via the USB-C connector.

### What happens after a power outage?

The board **automatically boots up and resumes operation** when power is restored — no manual intervention needed. All services (Direwolf, web interface, WiFi) start automatically on boot. This makes the LightAPRS Gateway ideal for **unattended remote installations** such as rooftops, hilltops, or mountain repeater sites where physical access is difficult.

The Luckfox platform is designed for always-on embedded applications (commonly used in security cameras), so reliable auto-recovery is built into the hardware and software.

### What happens when I run the shutdown command?

The board does not fully power off — `sudo shutdown` actually performs a **reboot**. This is by design for the Luckfox platform. The board will restart and all services will come back up automatically. To completely power off the board, disconnect the USB-C power cable.

### Can I use the board without WiFi, using Ethernet only?

Yes. The board supports **Ethernet (10/100M)**, **WiFi (2.4 GHz)**, and **USB RNDIS** connections independently. You can use Ethernet as your only network connection. WiFi is not required.

### Can I access the board without a computer?

Yes. You can access the web interface (http://lightaprs-gateway.local/) from any device with a web browser, including phones and tablets, as long as they are on the same network as the gateway (via WiFi or Ethernet).

## Hardware

### What processor does the board use?

The board uses the **Rockchip RV1106G3** processor (ARM Cortex-A7 @ 1.2 GHz) on a **Luckfox Core1106** compute module, with **256 MB DDR3L** RAM and **8 GB eMMC** storage.

### What is the SHTC3 sensor for?

The **SHTC3** is an environmental sensor that measures **temperature and humidity** inside the enclosure. Readings are displayed on the System Info page in the web interface. These values can also be included in your APRS beacon as weather data.

### What are the dimensions of the enclosure?

The ABS enclosure measures **88.5 x 63 x 27.5 mm**.

## Software

### Does the APRS Monitor work without an internet connection?

Yes and no. The **APRS monitoring itself works fully offline** — the board receives APRS packets over RF via Direwolf and displays them in the web interface (station list, signal levels, paths, distances) regardless of internet connectivity.

However, the **map tiles require an internet connection** to load. The map uses OpenStreetMap tiles fetched from the internet, so you need to be online at least once to load the map area you're interested in. Once loaded, **map tiles are cached** by your browser, so previously viewed areas will continue to display even if you go offline later.

The **iGate function** (forwarding packets to APRS-IS) also requires an internet connection. **Digipeater mode** works entirely offline over RF.

### Can I SSH into the board?

Yes. SSH is enabled by default. Connect via `ssh pico@lightaprs-gateway.local` with the default password `luckfox`. See [How to Connect for the First Time](how_to_connect_first_time.md) for details.

### What operating system does the board run?

**Ubuntu 22.04 (Jammy)** with Linux kernel 5.10.160, based on the Luckfox Pico Pi W eMMC image.

### What version of Direwolf is installed?

**Direwolf 1.9 (dev)** compiled from source on the device.

### Is there enough RAM and CPU for custom development?

Yes. The default firmware services consume only a small portion of system resources:

| Resource | Total | Used by Default Services | Available |
|----------|-------|--------------------------|-----------|
| **RAM** | 210 MB | ~35 MB | ~167 MB |
| **CPU** | 1.2 GHz ARM Cortex-A7 | Load avg ~0.10 (idle) | Mostly idle |
| **Storage** | 5.9 GB (usable) | ~2.4 GB | ~3.2 GB free |

The key services are lightweight:

| Service | RAM Usage | CPU Usage |
|---------|-----------|-----------|
| Direwolf | ~4 MB | ~9% (during active RX/TX) |
| lighttpd | ~3 MB | < 1% |
| NetworkManager | ~9 MB | < 1% |

<img width="500" height="359" alt="lightaprs_gateway_system_info" src="https://github.com/user-attachments/assets/83e8ef03-63f1-4f67-ba18-0129933d1000" />

For detailed system internals (services, permissions, GPIO mapping, ALSA configuration), see the [Firmware Repository](https://github.com/lightaprs/LightAPRSGateway-1.0-firmware).

### Can I install additional software packages?

Yes. The board runs an Ubuntu 22.04 installation with `apt` package manager. You can install additional packages as needed, keeping in mind the available storage space (~3.2 GB free by default).

### I messed up the operating system. Can I restore it?

Yes. You can re-flash the factory firmware image to restore everything to default. See [Firmware Image Update Guide](https://github.com/lightaprs/LightAPRSGateway-1.0/wiki/Firmware-Image-Update-Guide) for step-by-step instructions.
