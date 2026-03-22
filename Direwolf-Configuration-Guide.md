# Direwolf Configuration Guide

This guide covers the most common Direwolf configuration tasks for the LightAPRS Gateway. You can edit the configuration through the **web interface** (Direwolf Config page) or by editing `/home/pico/direwolf.conf` via SSH.

<img width="500" height="268" alt="image" src="https://github.com/user-attachments/assets/57373f2b-3746-4ef0-a7b1-a338486cdd0b" />

> **Note:** After saving changes, Direwolf will automatically restart to apply the new configuration. A backup of your previous config is created in `/home/pico/direwolf_backups/`.

## Setting Your Callsign

The first thing you must configure is your amateur radio callsign with an SSID:

```
MYCALL YOURCALL-10
```

Common APRS SSIDs:
| SSID | Typical Use |
|------|-------------|
| -1 | Digipeater (wide area) |
| -2 | Digipeater (local) |
| -5 | iGate / Internet gateway |
| -6 | Digipeater + iGate |
| -10 | iGate (alternative) |

## Setting Your Location

Your latitude and longitude appear in the `PBEACON` line. Use this format:

```
lat=DD^MM.mmN long=DDD^MM.mmE
```

For example, for a location at 40°54.62'N, 29°14.18'E:

```
lat=40^54.62N long=029^14.18E
```

> **Tip:** You can find your coordinates on [Google Maps](https://maps.google.com) — right-click your location and copy the coordinates, then convert decimal degrees to degrees and decimal minutes.

## Mode 1: Digipeater Only

A digipeater receives APRS packets over RF and retransmits them to extend coverage. No internet connection is required.

```
MYCALL YOURCALL-1

DIGIPEAT 0 0 ^WIDE1-1$ ^WIDE1-1$ TRACE
PBEACON delay=0:30 every=30 via=WIDE1-1 symbol="/#" lat=40^54.62N long=029^14.18E comment="LightAPRS Gateway Digipeater"
```

**Key settings:**
- `DIGIPEAT 0 0 ^WIDE1-1$ ^WIDE1-1$ TRACE` — Repeat packets addressed to WIDE1-1
- `PBEACON every=30` — Send a position beacon every 30 minutes
- `symbol="/#"` — Digipeater symbol on the map

## Mode 2: iGate Only (Receive-Only)

An RX-only iGate receives APRS packets over RF and forwards them to the APRS-IS internet network. It does **not** transmit on RF. Requires an internet connection.

```
MYCALL YOURCALL-10

IGSERVER euro.aprs2.net:14580
IGLOGIN YOURCALL 12345
PBEACON sendto=IG delay=0:30 every=60:00 symbol="igate" overlay=R lat=40^54.62N long=029^14.18E comment="LightAPRS Gateway RX iGate"
```

**Key settings:**
- `IGSERVER` — APRS-IS server (choose the closest to your region, see table below)
- `IGLOGIN` — Your callsign (without SSID) and APRS-IS passcode
- `sendto=IG` — Send the beacon to APRS-IS only (not over RF)
- `overlay=R` — Overlay letter shown on the map symbol (R for Receive-only)

### APRS-IS Server List

| Region | Server |
|--------|--------|
| North America | `noam.aprs2.net:14580` |
| South America | `soam.aprs2.net:14580` |
| Europe | `euro.aprs2.net:14580` |
| Asia | `asia.aprs2.net:14580` |
| Oceania | `aunz.aprs2.net:14580` |
| Worldwide (rotate) | `rotate.aprs2.net:14580` |

### Getting Your APRS-IS Passcode

Your APRS-IS passcode is a number derived from your callsign. You can generate it at:

- [https://apps.magicbug.co.uk/passcode/](https://apps.magicbug.co.uk/passcode/)

Enter your callsign (without SSID) to get your passcode.

## Mode 3: Two-Way iGate

A two-way iGate forwards RF packets to APRS-IS **and** gates selected packets from APRS-IS back to RF. Requires an internet connection.

```
MYCALL YOURCALL-5

IGSERVER euro.aprs2.net:14580
IGLOGIN YOURCALL 12345
IGTXVIA 0 WIDE1-1
IGTXLIMIT 6 10
PBEACON sendto=IG delay=0:30 every=60:00 symbol="igate" overlay=T lat=40^54.62N long=029^14.18E comment="LightAPRS Gateway iGate"
```

**Additional settings:**
- `IGTXVIA 0 WIDE1-1` — Gate internet packets to RF via WIDE1-1 path
- `IGTXLIMIT 6 10` — Limit RF transmissions to 6 packets in 10 minutes (to avoid channel congestion)
- `overlay=T` — Overlay letter (T for Two-way)

## Mode 4: Digipeater + iGate

Combines both functions — digipeats RF packets and forwards them to APRS-IS.

```
MYCALL YOURCALL-6

IGSERVER euro.aprs2.net:14580
IGLOGIN YOURCALL 12345
IGTXVIA 0 WIDE1-1
IGTXLIMIT 6 10
PBEACON sendto=IG delay=0:30 every=60:00 symbol="igate" overlay=T lat=40^54.62N long=029^14.18E comment="LightAPRS Gateway Digi+iGate"

DIGIPEAT 0 0 ^WIDE1-1$ ^WIDE1-1$ TRACE
PBEACON delay=0:30 every=30 via=WIDE1-1 symbol="/#" lat=40^54.62N long=029^14.18E comment="LightAPRS Gateway Digipeater"
```

> **Note:** This mode sends two beacons — one to APRS-IS (iGate identity) and one over RF (Digipeater identity).

## Adding Temperature & Humidity to Your Beacon

The LightAPRS Gateway has a built-in SHTC3 sensor that measures temperature and humidity inside the enclosure. You can include these readings in your beacon comment using the `commentcmd` option.

Direwolf's `commentcmd` runs a shell command each time a beacon is sent and appends the output to the comment field.

### Digipeater with Sensor Data

```
PBEACON delay=0:30 every=30 via=WIDE1-1 symbol="/#" lat=40^54.62N long=029^14.18E comment="LightAPRS GW " commentcmd="sh -c '/home/pico/shtc3/shtc3_read | tr \"\n\" \" \"'"
```

This will produce a beacon comment like:

```
LightAPRS GW Temp: 31.67°C Humidity: 25.47%
```

### iGate with Sensor Data

```
PBEACON sendto=IG delay=0:30 every=60:00 symbol="igate" overlay=T lat=40^54.62N long=029^14.18E comment="LightAPRS GW " commentcmd="sh -c '/home/pico/shtc3/shtc3_read | tr \"\n\" \" \"'"
```

> **Note:** The `commentcmd` output is appended after the static `comment` text. The sensor reads the temperature inside the enclosure, which may be a few degrees warmer than ambient due to heat from the electronics.

## Common Settings Reference

### Beacon Interval

The `every` parameter controls how often a beacon is sent (in minutes):

```
PBEACON every=30 ...    # Every 30 minutes (recommended for digipeater)
PBEACON every=60:00 ... # Every 60 minutes (recommended for iGate)
```

### Beacon Symbol

Common APRS symbols for the `symbol` parameter:

| Symbol Code | Description |
|-------------|-------------|
| `"/#"` | Digipeater (star) |
| `"igate"` | iGate |
| `"/-"` | House |
| `"/_"` | Weather station |

### TXDELAY

The `TXDELAY` parameter sets the delay (in 10ms units) between keying the transmitter and sending data:

```
TXDELAY 70    # 700ms (default, safe for most radios)
```

If you experience cut-off packets, increase this value. If your digipeater is working reliably, you can try lowering it for faster response.

## Applying Changes

### Via Web Interface

1. Navigate to `http://lightaprs-gateway.local/direwolf.html`
2. Edit the configuration in the text editor
3. Click **Save & Restart** — Direwolf will restart automatically

### Via SSH

1. Edit the configuration file:
   ```bash
   nano /home/pico/direwolf.conf
   ```
2. Save the file (Ctrl+O, then Ctrl+X)
3. Restart Direwolf:
   ```bash
   sudo systemctl restart direwolf
   ```

### Checking Direwolf Status

```bash
sudo systemctl status direwolf
```

To view Direwolf logs in real-time:

```bash
journalctl -u direwolf -f
```
