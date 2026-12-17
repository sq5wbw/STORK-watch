# Third-party notices

The STORK° Watch firmware is built with the open-source components below. Each one keeps its own license, and the STORK° Watch Firmware License does not limit the rights it gives you.

| Component | Used for | License |
|---|---|---|
| [Arduino core for the ESP32](https://github.com/espressif/arduino-esp32), including the WiFi, WebServer, DNSServer, ESPmDNS, HTTPClient and Preferences libraries | Hardware support, Wi-Fi, setup page, settings storage | GNU LGPL 2.1 |
| [ESP-IDF](https://github.com/espressif/esp-idf), with the components it includes (for example FreeRTOS and lwIP) | Low-level system software underneath the Arduino core | Apache 2.0, with the licenses of the included components |
| [M5Unified](https://github.com/m5stack/M5Unified) and [M5GFX](https://github.com/m5stack/M5GFX) | Screen, touch, buttons, power, vibration | MIT |
| [WebSockets](https://github.com/Links2004/arduinoWebSockets) (Markus Sattler) | Link to STORK° | GNU LGPL 2.1 |
| [ArduinoJson](https://github.com/bblanchon/ArduinoJson) | Reading STORK°'s status | MIT |
| [Inter](https://rsms.me/inter/) typeface (Rasmus Andersson) | Text on the screen | SIL Open Font License 1.1 |

The full license texts are available at the links above.

## LGPL components: replacing them with your own versions

Under the GNU LGPL you may use a modified version of the LGPL components in the STORK° Watch firmware. On request, you can get the material needed to rebuild a given firmware version with your own versions of these components: the compiled object files of the STORK° Watch code, the exact library versions used and build instructions. To ask for it, open an issue in this repository and include the firmware version (shown on the watch's setup page under Firmware).
