# Solar Cooker (Arduino)

An Arduino sketch that positions a **solar cooker** reflector with a servo to track or aim at the sun.

---

## What it does

Drives a servo (pin 9) to set and adjust the reflector/dish angle (0–180°, starting at 90°) so the cooker stays aimed at the sun.

## Tech stack

| | |
|---|---|
| MCU | Arduino |
| Actuation | Servo (`Servo.h`, pin 9) |

## Project structure

```
SolarCooker.ino   Servo-driven reflector positioning
```

## Getting started

1. Open in Arduino IDE; wire the servo to pin 9.
2. Upload; extend with light sensors for closed-loop sun tracking.

---

© MwarandusLab. All rights reserved.
