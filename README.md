# IoT Based Fingerprint Biometric Attendance System (ESP8266 + OLED)

This project is an **IoT-based biometric attendance system** using:
- **NodeMCU ESP8266** for Wi-Fi connectivity
- **Fingerprint Sensor** for authentication
- **OLED Display** for status updates
- **MySQL + PHP backend** for storing attendance data

---


##  Features
- Fingerprint enrollment and matching
- OLED display messages (WiFi, Fingerprint status, Attendance logged)
- Sends attendance data to server (`getdata.php`) via HTTP POST
- Works with MySQL + PHP backend

---

## 🛠️ Hardware Required
- NodeMCU ESP8266
- Fingerprint Sensor (R305/GT-511C3)
- 0.96" I2C OLED Display
- Jumper wires + breadboard

---

## 🔌 Circuit Connections
| Fingerprint | NodeMCU (ESP8266) |
|-------------|-------------------|
| VCC         | 3.3V / 5V         |
| GND         | GND               |
| RX          | D2 (GPIO4)        |
| TX          | D1 (GPIO5)        |

| OLED Display | NodeMCU |
|--------------|---------|
| VCC          | 3.3V    |
| GND          | GND     |
| SDA          | D6      |
| SCL          | D5      |

---

## 💻 Software Setup
1. Install **Arduino IDE** with ESP8266 board support
2. Install libraries:
   - `Adafruit Fingerprint Sensor Library`
   - `Adafruit SSD1306`
   - `Adafruit GFX`
3. Upload the code from `Fingerprint_Attendance.ino`
4. Set up backend:
   - Copy `server/getdata.php` to your PHP server
   - Import `server/db_config.sql` to MySQL
   - Update WiFi SSID, Password, and server IP in the `.ino` file

---


