# desk-buddy-upgraded

ESP32-C3 desk clock and weather companion on a 128x64 SSD1306 OLED (`desk_buddy_c3.ino`).

Displays animated face moods based on OpenWeatherMap conditions, NTP time, and weather icons, with a touch sensor on GPIO 7 to interact or hold for 3 seconds to open the Wi-Fi setup portal (`DeskBuddy` AP).

## Wiring (ESP32-C3)

- OLED SDA -> GPIO 8
- OLED SCL -> GPIO 9
- Touch sensor -> GPIO 7

## Setup

1. Open `desk_buddy_c3.ino` in Arduino IDE with the required libraries: `Adafruit_GFX`, `Adafruit_SSD1306`, and `Arduino_JSON`.
2. Flash the board, then hold the touch input for 3 seconds to start the `DeskBuddy` hotspot (password `12345678`).
3. Enter your Wi-Fi credentials, city, and OpenWeatherMap API key in the local web form. Settings are saved in `Preferences`.
