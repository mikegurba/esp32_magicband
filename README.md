# ESP32 MagicBand+ BLE Broadcaster

A small ESP32 project that broadcasts MagicBand+ BLE manufacturer packets and exposes a web interface to trigger light/vibration presets from a browser or scripts.

**Quick summary:** Configure your WiFi credentials, boot the device, connect to the web UI from any device on your network, and send preset or custom commands to broadcast MagicBand+ packets over BLE.

## Features
- **BLE broadcaster:** Sends MagicBand+ style manufacturer data to nearby devices.
- **WiFi Station Mode:** Connects to your existing WiFi network for easy access from any device.
- **Web UI + API:** A small frontend is served from LittleFS; POST to `/command` to trigger effects.
- **Network Accessible:** Control MagicBands from phones, tablets, computers, or scripts on your network.

## Hardware
- Any ESP32 board that supports BLE and LittleFS (ESP32 WROOM and ESP32-S3 are supported).
- Make sure you have the appropriate board selected in `platformio.ini`.

## Setup Instructions

### 1. Configure WiFi Credentials
Open `src/main.cpp` and update these lines with your network information:
```cpp
const char* wifi_ssid = "YOUR_WIFI_SSID";
const char* wifi_password = "YOUR_WIFI_PASSWORD";
```

### 2. Build and Upload
Using PlatformIO in VS Code:

**Upload Firmware:**
```bash
pio run -e esp32wroom --target upload
# or for ESP32-S3:
pio run -e esp32s3 --target upload
```

**Upload Web Files to Filesystem:**
```bash
pio run -e esp32wroom --target uploadfs
# or for ESP32-S3:
pio run -e esp32s3 --target uploadfs
```

Or use the PlatformIO tasks in VS Code:
- `Upload` - Uploads the firmware
- `Upload Filesystem Image` - Uploads the web UI files

### 3. Connect and Use
1. Open the serial monitor to see the device connect to WiFi
2. Note the IP address displayed (e.g., `192.168.1.100`)
3. Access the web interface from any device on your network: `http://192.168.1.100`
4. Control your MagicBand+ devices through the web interface

## Files of Interest
- `src/main.cpp`: Main firmware — BLE initialization, WiFi connection, web server routes and packet broadcast logic.
- `frontend/src/`: Source files for the web UI (HTML, JS, CSS).
- `data/`: Built web files that are uploaded to LittleFS and served by the ESP.
- `platformio.ini`: PlatformIO project configuration (build/flash settings).
- `partition_map.csv`: Describes how to divide up flash to support LittleFS.

## How It Works
- The ESP32 connects to your WiFi network in station mode.
- The web server serves files from LittleFS.
- The UI sends POST requests to `/command` with parameters to build manufacturer data packets.
- The firmware creates BLE advertisement manufacturer data and broadcasts color/effect commands for up to ~10 seconds. Ping commands remain at ~5 seconds.

## Web API

**Endpoint:** `POST /command`

**Parameters** (form-data / x-www-form-urlencoded):
- `action` (required): one of `ping`, `preset`, `rainbow`, `dual`, `circle`, `crossfade`
- `color`: named color for presets (e.g., `red`, `blue`, `green`, `purple`, `white`, `orange`, `cyan`, `pink`)
- `c1`..`c5`: numeric color codes (0-31) for multi-color effects
- `vib`: vibration intensity (0–15)

## Example curl Commands

Replace `192.168.1.100` with your ESP32's IP address:

**Ping:**
```bash
curl -X POST http://192.168.1.100/command -F 'action=ping'
```

**Send a red preset with vibration level 3:**
```bash
curl -X POST http://192.168.1.100/command -F 'action=preset' -F 'color=red' -F 'vib=3'
```

**Send a 5-color rainbow (use numeric color codes for c1..c5):**
```bash
curl -X POST http://192.168.1.100/command -F 'action=rainbow' -F 'c1=15' -F 'c2=21' -F 'c3=25' -F 'c4=2' -F 'c5=1' -F 'vib=2'
```

**Send dual color effect:**
```bash
curl -X POST http://192.168.1.100/command -F 'action=dual' -F 'c1=15' -F 'c2=2' -F 'vib=3'
```

## Troubleshooting

**Device won't connect to WiFi:**
- Verify your SSID and password are correct in `src/main.cpp`
- Check that your network is 2.4GHz (ESP32 doesn't support 5GHz)
- Ensure your router is powered on and in range

**Can't access web interface:**
- Check the serial monitor for the assigned IP address
- Ensure your device is on the same network as the ESP32
- Some networks isolate devices - check router settings for "AP Isolation" or "Client Isolation"

**Buttons don't work:**
- Make sure you uploaded the filesystem image (`uploadfs` target)
- Try clearing your browser cache and reloading the page

## Color Codes Reference

Common color palette codes (0-31):
- `0x00` (0) - Cyan
- `0x01` (1) - Purple
- `0x02` (2) - Blue
- `0x05` (5) - Bright Purple
- `0x08` (8) - Pink
- `0x0F` (15) - Yellow Orange
- `0x12` (18) - Lime
- `0x13` (19) - Orange
- `0x15` (21) - Red
- `0x19` (25) - Green
- `0x1B` (27) - White

## Notes & Safety
- The firmware broadcasts manufacturer data as advertisements; no BLE connections are required.
- The device must remain powered and connected to WiFi to function.
- BLE range is typically 10-30 feet depending on environment.

## Credits & References
- Based on information from: https://emcot.world/Disney_MagicBand%2B_Bluetooth_Codes
- See code comments in `src/main.cpp` for packet structure details.

## License
This is a fork of the original project. Please refer to the original repository for licensing information.
