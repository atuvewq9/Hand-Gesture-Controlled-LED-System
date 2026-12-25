# Hand Gesture Controlled LED System

## Overview
A computer-vision-based project that uses a webcam to detect hand gestures and aims to control LEDs through an Arduino microcontroller.

## Technologies Used
- Python
- OpenCV
- MediaPipe
- Arduino UNO
- Serial Communication

## Working Principle
1. Captures real-time video through a webcam.
2. Uses MediaPipe to detect hand landmarks.
3. Processes finger positions to identify the number of raised fingers.
4. Uses the detected gesture as input for LED control through Arduino.

## Current Progress
- Implemented real-time hand detection using OpenCV and MediaPipe.
- Implemented finger counting based on detected hand landmarks.
- Arduino UNO and LED hardware setup prepared.
- LED triggering through gesture recognition is still under development.

## Hardware
- Arduino UNO
- LEDs
- USB cable
- Computer with webcam

## Future Improvements
- Complete reliable gesture-to-LED communication.
- Add support for multiple hand gestures.
- Improve recognition accuracy and response time.
