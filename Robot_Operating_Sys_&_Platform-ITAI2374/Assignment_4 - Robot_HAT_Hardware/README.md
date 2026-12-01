# Assignment 04 - Robot HAT Hardware Components

**Course:** ITAI 2374 - Robot Operating Systems and Platforms  
**Completed:** September 26, 2026  
**Hardware:** SunFounder Robot HAT and Raspberry Pi 5  
**Presentation Team:** Viktoriya Kurmisheva and Elham Timory

## Overview

In this assignment, I explored how the SunFounder Robot HAT allows a Raspberry Pi to communicate with and control robotic hardware. I researched its main components, including motor drivers, servo connections, sensor inputs, audio output, communication ports, and power management. I also examined how the Robot HAT works with the Raspberry Pi 5 in PiDog V2. The assignment included a technical report and a group presentation explaining these components and their uses.

## What I Covered

- **Motor Control:** Two DC motor channels that support direction and PWM control.
- **Servo Control:** Twelve PWM channels that control PiDog's legs, head, and tail.
- **Sensor Connections:** Digital pins for devices such as the ultrasonic sensor and four 12-bit ADC channels for analog inputs.
- **Communication Interfaces:** I²C, UART, and SPI connections for additional sensors and modules.
- **Audio Output:** I2S digital audio and a mono speaker for sound.
- **Power Management:** A 6.0–8.4 V power input, USB-C charging, and power indicators.
- **Hardware Compatibility:** Differences between the Robot HAT versions used with the standard PiDog and PiDog V2.

## Robot HAT in PiDog V2

I explored how the Raspberry Pi 5 and Robot HAT work together to control PiDog. The Raspberry Pi processes information from connected sensors and runs the program, while the Robot HAT provides connections for controlling the robot's servos and other hardware. For example, the ultrasonic sensor can detect an obstacle, allowing the program to decide how PiDog should respond.

I included a labeled Robot HAT diagram and a simplified hardware flowchart showing how sensor input connects to processing and movement.

## Results and What I Learned

I completed a technical report describing the Robot HAT's main hardware components, connections, and practical uses. Our group presentation explained the hardware in more detail and included diagrams to make the connections easier to understand. This assignment helped me learn how the Raspberry Pi communicates with motors, servos, and sensors through additional control hardware. I also gained a better understanding of why correct wiring, stable power, and hardware compatibility matter when building a robot.

## Project Files

- [Assignment 4 - Robot HAT Technical Report (PDF)](Assignment_4_Viktoriya_Kurmisheva%283%29.pdf)
- [Assignment 4 - Robot HAT Presentation (PPTX)](Assignment_4_Robot_HAT_Presentation%285%29.pptx)

## How to View

Open the PDF to read the technical documentation and view the hardware diagrams. Download the PowerPoint presentation to review the Robot HAT components, connections, and PiDog V2 application example. This was a hardware research and documentation assignment, so it does not include original Python code or physical performance tests.

## References

The report and presentation use SunFounder's official Robot HAT and PiDog documentation. We also used draw.io to create the simplified hardware flowchart.

- [SunFounder Robot HAT Documentation](https://docs.sunfounder.com/projects/robot-hat/en/latest/hardware_introduction.html)
- [SunFounder PiDog Documentation](https://docs.sunfounder.com/projects/pidog/en/latest/)
- [draw.io](https://app.diagrams.net/)
