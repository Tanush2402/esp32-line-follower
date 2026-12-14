# ESP32 line follower

A two-wheel line follower using five analog IR sensors. The idea is to determine where the line is under the sensor array and adjust the speed of the two motors accordingly.

## Connections

| Signal | GPIO |
| --- | --- |
| IR sensors (left to right) | 34, 36, 35, 39, 32 |
| Left motor PWM, IN1, IN2 | 23, 21, 22 |
| Right motor PWM, IN3, IN4 | 33, 26, 27 |

## Code

- [original/arm](original/arm) — original nested if-else implementation.
- [sensor_test](sensor_test) — sensor readings for threshold calibration.
- [line_follower](line_follower) — shorter switch-case version, still to be tested on hardware.

The original threshold is 2000. A reading above the threshold is treated as black. When the line is centered, both motors move forward. For a small deviation, one motor slows down; for a sharp turn, the inner wheel reverses. The shorter version stops when it loses the line or encounters an unknown pattern or intersection.

## Testing

Use Arduino IDE with the ESP32 2.x core (the sketches use ledcSetup and ledcAttachPin). Upload one sketch at a time. Read the sensors at 115200 baud and adjust the threshold using black and white surfaces. Check sensor voltage is safe for 3.3 V ESP32 inputs.

Check motor direction with the wheels raised, start at low PWM and keep a motor power cutoff available. The controller is rule-based, not PID.

Original code also in [Arduino](https://github.com/Pranav-710/Arduino/blob/main/arduino%20codes/arm.ino).
