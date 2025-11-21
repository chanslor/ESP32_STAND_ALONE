# ESP32 Stand Alone Project

## Overview
This project contains code and documentation for working with an ESP32 development board. The ESP32 is a powerful microcontroller with built-in WiFi and Bluetooth capabilities, making it ideal for IoT applications.

## Hardware Information

### Board Specifications

**Chip Details:**
- **Chip Model:** ESP32-D0WD-V3 (revision v3.1)
- **Processor:** Dual Core + LP Core (Low Power Core)
- **Clock Speed:** 240MHz
- **MAC Address:** 6c:c8:40:87:9e:24

**Connectivity:**
- **WiFi:** Built-in 802.11 b/g/n
- **Bluetooth:** Classic Bluetooth and BLE (Bluetooth Low Energy)

**Memory:**
- **Flash Size:** 4MB
- **RAM:** ~520KB (SRAM)
- **Features:** Vref calibration in eFuse

**Technical Specifications:**
- Crystal frequency: 26MHz
- Flash voltage: 3.3V
- Coding Scheme: None

### Features and Capabilities

The ESP32 supports a wide range of peripherals and interfaces:

- **GPIO:** Multiple general-purpose input/output pins
- **ADC:** Analog to Digital Converter for reading analog sensors
- **DAC:** Digital to Analog Converter for analog output
- **PWM:** Pulse Width Modulation for motor control and LED dimming
- **Communication Interfaces:**
  - SPI (Serial Peripheral Interface)
  - I2C (Inter-Integrated Circuit)
  - UART (Universal Asynchronous Receiver-Transmitter)
- **Built-in Sensors:**
  - Capacitive touch sensors
  - Hall effect sensor

## Hardware Pictures

### Amazon Order Reference

![Amazon Order 1](amazon.png)

![Amazon Order 2](amazon2.png)

### My Configuration

![My ESP32 Configuration](my_config.jpg)

## Connection Information

**Serial Port:** `/dev/ttyUSB0`
**USB-to-Serial Bridge:** Silicon Labs CP210x UART Bridge
**USB Device ID:** `10c4:ea60`

## Development Environment

### Tools Used
- **Arduino CLI:** Command-line tool for compiling and uploading code
- **ESP32 Core:** Arduino core for ESP32 boards
- **esptool:** Utility for communicating with ESP32 bootloader

### Arduino CLI Configuration

The ESP32 board manager and tools are installed at:
```
~/.arduino15/packages/esp32/
```

### Checking Board Connection

To verify the ESP32 is connected:
```bash
arduino-cli board list
```

To get detailed chip information:
```bash
~/.arduino15/packages/esp32/tools/esptool_py/5.1.0/esptool --port /dev/ttyUSB0 flash_id
```


## Getting Started

### Prerequisites

1. Ensure you're in the `dialout` group to access serial ports:
   ```bash
   groups
   ```
   (You should see `dialout` in the list)

2. Verify the board is connected:
   ```bash
   ls -la /dev/ttyUSB0
   ```

### Compiling and Uploading Code

1. Navigate to your project directory
2. Use Arduino CLI to compile and upload:
   ```bash
   arduino-cli compile --fqbn esp32:esp32:esp32 <project_name>
   arduino-cli upload -p /dev/ttyUSB0 --fqbn esp32:esp32:esp32 <project_name>
   ```

### Serial Monitor

To view serial output from the ESP32:
```bash
arduino-cli monitor -p /dev/ttyUSB0 -c baudrate=115200
```

## Common Use Cases

The ESP32 is perfect for:
- **IoT Sensors:** Temperature, humidity, motion sensors connected to cloud services
- **WiFi Projects:** Web servers, API clients, MQTT communication
- **Bluetooth Projects:** BLE beacons, wireless sensors
- **Home Automation:** Smart switches, environmental monitors
- **Data Logging:** Recording sensor data to SD card or cloud
- **Motor Control:** Robotics and RC projects
- **Display Projects:** OLED, TFT, and LED matrix displays

## Troubleshooting

### Permission Denied Error
If you get a permission denied error when accessing `/dev/ttyUSB0`:
```bash
sudo usermod -a -G dialout $USER
```
Then log out and log back in.

### Board Not Detected
1. Check USB connection
2. Verify board appears in `lsusb` output
3. Check for `/dev/ttyUSB0` device
4. Try different USB cable or port

### Upload Fails
1. Hold the BOOT button on the ESP32 while uploading
2. Press the EN (enable/reset) button after upload completes
3. Check baud rate matches your code

## Resources

- [ESP32 Official Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/)
- [Arduino ESP32 Core Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- [ESP32 Pinout Reference](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/)
- [Arduino CLI Documentation](https://arduino.github.io/arduino-cli/)

## License

This project is for personal use and learning purposes.

## Notes

- Board tested and working on Linux kernel 6.14.0-35-generic
- Development platform: Ubuntu/Debian-based Linux system
- Last board probe: November 21, 2025
