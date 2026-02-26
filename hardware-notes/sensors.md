# Hardware Concept – OvaCheck

## Core Components
- ESP32 microcontroller (Bluetooth + low power)
- Near-Infrared LED (850–940nm)
- Photodiode light sensor
- Optional H2S gas sensor (MQ-136)
- Rechargeable LiPo battery

## Function
Emit NIR light through egg shell and measure reflected and transmitted spectrum.

## Data Output
- NIR intensity value
- Gas concentration estimate
- Proximity distance
- Timestamp

## Communication
Bluetooth Low Energy (BLE) to phone app.

## Challenges
- Shell thickness variation
- Ambient light interference
- Calibration per egg type
