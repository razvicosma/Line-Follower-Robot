# Line Follower Robot

An Arduino robot that follows a line and turns around when something blocks its way.

- **Line:** a 16-sensor array read through a multiplexer. Two of the sensors, one on each side, do the steering.
- **Obstacles:** an ultrasonic sensor stops the robot when something is closer than 10 cm, then it turns.
- **Speed:** set with a potentiometer.
- **Lights:** the LED strip is blue when driving forward, red when turning left and green when turning right.

## Pins

| Part | Pin |
|---|---|
| Sensor array, select lines | 7, 8, 12, 13 |
| Sensor array, output | A0 |
| Left motor | 5, 6 |
| Right motor | 3, 11 |
| Ultrasonic sensor, trigger and echo | 4, 2 |
| Potentiometer | A2 |
| LED strip | 10 |

## Run

1. In the Arduino IDE, install **Adafruit NeoPixel**.
2. Open `project.ino`, choose your board and upload.

The code changes the timers of an ATmega328P, so use an Uno or Nano. The turn is timed, so adjust the delay in `turn180` to your motors.
