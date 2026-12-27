# IoT-Based Intelligent Traffic Signal Optimization

Traffic signals that give green time to the lane that actually has traffic. IR sensors detect the
vehicles waiting on each approach, an Arduino/ESP32 controller compares those counts and sets the
green duration per lane, and the signal state goes out over MQTT to Blynk so it can be watched from
a phone.

## What it does

- An IR sensor on each approach detects vehicles waiting at the stop line.
- The controller compares vehicle density across the approaches and gives the green longer to the
  busier lane instead of running one fixed-time cycle for all of them.
- Red, yellow and green LEDs per approach are driven from the controller.
- The controller is on Wi-Fi and publishes over MQTT to Blynk, so the current signal state and the
  timings can be seen remotely.

## Hardware

- Arduino Uno and ESP32.
- IR sensors, one per monitored approach.
- Traffic LEDs, red/yellow/green per approach.

## How it works

1. Each IR sensor reads the vehicle queue on its approach, and the controller keeps a count per
   approach.
2. On a signal change the controller compares the per-approach counts and allocates the green time,
   so the busiest approach gets the longest green.
3. The LEDs for each approach are switched through red, green and yellow.
4. The same state is published over MQTT to Blynk, where it shows in the app.

## Interfaces and protocols

- **MQTT over Wi-Fi to Blynk** — the controller publishes the signal state to Blynk over the
  ESP32's Wi-Fi link.
- **IR sensors to controller** — each sensor's digital output on a controller input.
- **Controller to traffic LEDs** — GPIO outputs.

## What I built, and what came from elsewhere

This was my academic project: the wiring, the firmware and the Blynk setup were mine.

## Still to add

- The firmware sketch (`.ino`).
- A wiring diagram and a photo of the build.
- Build and setup steps that go with the code: board support, libraries, and the pin map.
- Measured results, such as the waiting-time reduction against a fixed-time cycle.
