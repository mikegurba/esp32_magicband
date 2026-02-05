# MagicBand+ Controller - Station Mode Setup

This branch configures the ESP32 to connect to your existing WiFi network instead of creating its own access point.

## Setup Instructions

1. **Update WiFi Credentials**
   - Open `src/main.cpp`
   - Replace `YOUR_WIFI_SSID` with your WiFi network name
   - Replace `YOUR_WIFI_PASSWORD` with your WiFi password

2. **Build and Upload**
   ```bash
   # Build and upload firmware
   pio run -e esp32wroom --target upload
   
   # Upload web files to filesystem
   pio run -e esp32wroom --target uploadfs
   ```

3. **Connect and Use**
   - Open serial monitor to see the assigned IP address
   - Access the web interface from any device on your network using that IP
   - Control your MagicBand+ devices through the web interface

## Key Changes from AP Mode

- **WiFi Connection**: Connects to existing network instead of creating hotspot
- **No DNS Server**: Removed captive portal functionality
- **Relative URLs**: JavaScript uses relative paths for API calls
- **Network Access**: Accessible from any device on the same network

## Troubleshooting

- If connection fails, check WiFi credentials and network availability
- Ensure your network allows device-to-device communication
- Check serial output for connection status and IP address