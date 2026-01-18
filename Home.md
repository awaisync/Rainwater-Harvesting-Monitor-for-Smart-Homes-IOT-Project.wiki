🗺️ Project Roadmap & Current Status

This page outlines the development status, completed milestones, and planned future work for the Rainwater Harvesting Monitor for Smart Homes project.

1. Project Goal

The goal of this project is to develop a low-power, solar-powered IoT node for monitoring domestic rainwater harvesting systems.
The device measures:

Water level (HC-SR04)

Temperature (SHT40)

Humidity (SHT40)

and provides:

Local access via Bluetooth Low Energy (BLE)

Long-range cloud connectivity via LoRaWAN

while operating autonomously from harvested solar energy.

2. Current Status (Implemented)

The following features are fully implemented and tested:

Firmware

STM32L412 HAL-based firmware

Interrupt-driven architecture

STOP2 low-power mode

RTC-based wake-up scheduling

External interrupt (PB0) for BLE updates

Cached sensor values for BLE

UART-based LoRaWAN control (Wio-E5)

OTAA join detection via UART parsing

6-byte encoded LoRaWAN payload

Sensors

SHT40 temperature & humidity (I²C)

HC-SR04 ultrasonic distance (GPIO, DWT timing)

Communication

BLE data transfer to XIAO nRF52840 (I²C)

LoRaWAN uplinks via Wio-E5 (UART)

TTN → Node-RED → InfluxDB → Grafana pipeline

Power Management

STOP2 duty cycling

RTC-triggered sensing + uplink

Joulescope-verified power reduction

Solar-powered operation (harvester + supercapacitor)

3. Verified Results

Reliable LoRaWAN OTAA join

Stable periodic uplinks

Correct BLE data reception

Consistent sensor measurements

Confirmed low-power behavior

Average current reduction after STOP2 optimization

4. Known Limitations

The following limitations are acknowledged in the current prototype:

No supercapacitor voltage sensing

No adaptive transmission scheduling

Sensors and radios remain powered during idle

No DMA for UART reception

No downlink command handling

These are firmware and hardware design trade-offs made for simplicity and rapid prototyping.

5. Roadmap (Planned Improvements)
Short-Term (Firmware)

Add ADC-based supercapacitor voltage measurement

Implement energy-state classification (high / normal / low)

Dynamically adjust RTC wake-up interval

Add LoRaWAN downlink command support

Medium-Term (Hardware)

Add MOSFET-based power gating for:

HC-SR04

BLE module

LoRaWAN module

Reduce idle current further

Improve EMI and power stability

Long-Term (System)

Outdoor enclosure & weatherproofing

Long-term field deployment

Battery-free operation validation

Smartphone app UI improvements

6. Development Principles

Energy-first design

Interrupt-driven execution

Minimal background activity

Hardware–software co-optimization

Measurement-driven decisions

7. How to Contribute

Report bugs via GitHub Issues

Propose enhancements

Fork and submit pull requests

Document changes in the Wiki

8. Versioning

Current stable version: v1.0 (Prototype)
Next planned version: v2.0 (Energy-Aware Firmware)