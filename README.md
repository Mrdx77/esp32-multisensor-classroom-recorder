# ESP32-Based Multisensor Classroom Discussion Documentation System

ESP32 firmware for classroom discussion recording: tap an RFID card to start recording, throw the device to automatically stop it. Audio, RFID, and motion sensing coordinated through a finite-state machine.

## Features

- RFID tap-to-start (PN532), with eligible/banned lists loaded from microSD
- Voice activity detection to catch the start of speech
- MPU6050-based throw-gesture detection to stop recording
- 16kHz/16-bit I2S audio capture (INMP441) with DMA, high-pass filter, AGC
- 1.5s pre-record buffer so speech isn't clipped at the start
- FreeRTOS tasks across both cores: audio capture, SD writes, throw detection, MQTT, buttons all run concurrently
- MQTT over TLS for status, RFID events, and remote sync commands
- WiFi captive portal for setup (regular WiFi + WPA2-Enterprise)
- LCD/buzzer feedback, battery monitoring (MAX17048)

## Scope

This repo is the ESP32 firmware, one part of a 3-person capstone project. It owns sensor integration, audio capture, and on-device logic, and integrates a teammate-built MQTT module to talk to the backend/database (built separately). Server and hardware/casing aren't in this repo.

## Hardware

ESP32, PN532 (I2C), INMP441 (I2S), MPU6050 (I2C), microSD (SPI), 16x2 I2C LCD, buzzer, MAX17048 (I2C), push button.

## Dependencies

Arduino IDE + ESP32 board support, plus:
[Adafruit PN532](https://github.com/adafruit/Adafruit-PN532), [Adafruit MPU6050](https://github.com/adafruit/Adafruit_MPU6050), [ArduinoJson](https://github.com/bblanchon/ArduinoJson), [PubSubClient](https://github.com/knolleary/pubsubclient), [LiquidCrystal_I2C](https://github.com/johnrickman/LiquidCrystal_I2C)

## Setup

1. Install Arduino IDE + ESP32 board package
2. Install the libraries above
3. Copy `Secrets.h.example` to `Secrets.h`, fill in your MQTT broker credentials (gitignored, won't be committed)
4. Open `Main.ino`, select your board/port, upload
5. On first boot, connect to the `CatchNote` WiFi AP to configure WiFi via the on-device setup page