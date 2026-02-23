# Desk-Posture-Monitoring-System-Arduino-Embedded-Systems-
University project using an Arduino board to help people with bad posture. It uses a distance sensor and vibration monitor to trigger the alarm when the device is turned on.
Desk Posture Monitoring System (Arduino)

This project is a simple embedded system designed to help reduce poor sitting posture during prolonged desk and screen use. Using an ultrasonic distance sensor, the system continuously monitors the user’s sitting position and provides immediate feedback when slouching is detected.

The system allows the user to calibrate their own “correct posture” baseline using a push button. Once calibrated, the Arduino compares the current distance from the sensor to the baseline distance. If the difference exceeds a predefined threshold (e.g. 10 cm), the system identifies this as poor posture and activates a vibration motor as a subtle physical alert. A red LED is also triggered as a visual indicator, while a green LED confirms that the system is powered and running correctly.

Key Features

- User-calibrated baseline posture using a push button
- Real-time posture monitoring with an HC-SR04 ultrasonic distance sensor
- Vibration motor feedback for non-intrusive posture correction
- Visual indicators using red and green LEDs
- Adjustable posture threshold via code
- 
Hardware Components
- Arduino Uno R3
- HC-SR04 Ultrasonic Distance Sensor
- Vibration Motor (driven via NPN transistor)
- Push Button (with pull-down resistor)
- Red & Green LEDs (with current-limiting resistors)
- Breadboard and jumper wires

How It Works
The user sits in their correct posture and presses the calibration button
The current distance is saved as the baseline posture
The system continuously measures the distance to the user
If the distance deviates beyond the defined threshold, poor posture is detected
The vibration motor and red LED activate until posture is corrected

🎥 Demo Video: https://youtu.be/0eaKjx6HzbU

🛠 Circuit Design: Built and simulated using Tinkercad
