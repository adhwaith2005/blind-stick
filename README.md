# Smart Safety and Health Monitoring System using Arduino

This project is an Arduino-based smart safety and health monitoring system designed to assist in real-time monitoring of human activity and health conditions. The system detects falls, nearby obstacles, and heart rate, and provides alerts through visual, audio, and wireless communication.

---

## Features

- Fall detection using ADXL345 accelerometer  
- Obstacle detection using ultrasonic sensor  
- Heart rate monitoring using pulse sensor  
- Visual alerts using RGB NeoPixel LEDs  
- Audio alerts using buzzer  
- Real-time status display on OLED screen  
- Bluetooth communication for remote monitoring  
- Displays owner information during idle state  

---

## Hardware Requirements

- Arduino Uno / Nano  
- ADXL345 Accelerometer  
- Ultrasonic Sensor (HC-SR04)  
- Pulse Sensor  
- OLED Display (SSD1306 – 128×32)  
- NeoPixel RGB LEDs (8 LEDs)  
- Buzzer  
- Bluetooth Module (HC-05 / HC-06)  
- Jumper wires  
- Breadboard or PCB  
- 5V Power Supply  

---

## Software Requirements

- Arduino IDE (version 1.8 or later)  
- USB drivers for Arduino board  
- Bluetooth terminal application (mobile or PC)  

---

## Libraries Required

Install the following libraries using the Arduino Library Manager:

- Adafruit ADXL345 Unified  
- Adafruit Unified Sensor  
- Adafruit NeoPixel  
- PulseSensor Playground  
- Adafruit GFX Library  
- Adafruit SSD1306  

Built-in Arduino libraries:
- Wire  
- SoftwareSerial  

---

## Pin Configuration

| Component | Arduino Pin |
|---------|-------------|
| Ultrasonic TRIG | D6 |
| Ultrasonic ECHO | D7 |
| RGB LEDs | D5 |
| Buzzer | D8 |
| Pulse Sensor | A0 |
| Bluetooth RX | D10 |
| Bluetooth TX | D11 |

---

## How It Works

1. The accelerometer continuously monitors motion and detects falls based on acceleration magnitude.  
2. The ultrasonic sensor measures distance to detect nearby obstacles.  
3. The pulse sensor measures heart rate and calculates BPM.  
4. Alerts are generated using buzzer and RGB LEDs based on detected events.  
5. Sensor data and alerts are transmitted via Bluetooth.  
6. The OLED display shows real-time system status and alerts.  

---

## Output Examples

- `DIST: 45cm | BPM: 72 | G: 1.03`  
- `ALERT: FALL DETECTED`  
- `Obstacle detected: 30cm`

---

## Applications

- Elderly care monitoring  
- Wearable safety devices  
- Healthcare monitoring systems  
- Assistive technology  

---

## Future Enhancements

- GPS-based location tracking  
- Mobile application integration  
- Machine learning-based fall detection  
- Cloud data logging  
- Battery health monitoring  

---

## Author

**Adhwaith KG**

---

## License

This project is open-source and available for educational and academic use.
