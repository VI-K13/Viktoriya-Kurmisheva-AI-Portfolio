# Assignment 02 - Robotics Sensors

**Course:** ITAI 2374 - Robot Operating Systems and Platforms  
**Completed:** September 16, 2026  
**Type:** Individual research and documentation assignment  
**Robot:** SunFounder PiDog V2

## Overview

In this assignment, I explored how the SunFounder PiDog V2 uses sensors, actuators, and programmed behaviors to interact with its surroundings. I researched its main hardware components, including the camera, ultrasonic sensor, touch sensors, sound-direction sensor, and inertial measurement unit (IMU). I also examined how the robot processes information from these components and responds through movement, sound, and lights. The assignment helped me understand the relationship between sensing, decision-making, and physical actions in robotics.

## What I Covered

- **Camera:** Supports visual tasks such as color recognition and face detection.
- **Ultrasonic Sensor:** Measures distances and helps the robot detect nearby obstacles.
- **Touch Sensors:** Allow PiDog to respond when someone touches its head.
- **Sound-Direction Sensor:** Helps the robot identify the direction of sounds.
- **6-DOF IMU:** Measures acceleration and rotation to provide information about movement and orientation.
- **Servo Motors:** Control the legs, head, and tail through programmed movements.
- **Robot HAT and Raspberry Pi:** Support communication between the robot's hardware and software.

## Robot Behavior and Autonomy

I examined why PiDog V2 fits the semi-autonomous category rather than being fully autonomous. The robot supports direct human control through an application or Python commands, but it can also react automatically when its sensors detect certain conditions. For example, a program can tell PiDog to move backward when the ultrasonic sensor detects an obstacle at a short distance. These behaviors demonstrate how sensor information can guide actions while the programmer still controls the underlying rules.

## Safety Considerations

The assignment also helped me understand why sensor reliability and proper hardware setup matter. Incorrect distance readings can cause unexpected movements or possible collisions with nearby objects. Poor servo calibration may affect stability and place unnecessary stress on the robot's mechanical parts. I researched the importance of checking sensor placement, adjusting distance thresholds, calibrating servos, and maintaining sufficient battery power.

## Results and What I Learned

I completed a written overview of PiDog V2 that explains its main sensors, movement components, and level of autonomy. I also included a sensor-to-action diagram to show how the robot turns environmental information into physical responses. This research helped me understand how different hardware components work together rather than operating independently. It gave me a foundation for later hands-on labs involving PiDog assembly, software configuration, and sensor testing.

## Project File

- [Assignment 2 - Robotics Sensors (PDF)](Assignment_2_Viktoriya_Kurmisheva.pdf)

## How to View

Open the PDF in GitHub or download it to read the complete report, diagram, and references. This assignment focused on researching and explaining PiDog's hardware rather than writing or running code. No additional software, dataset, or installation is required to view the work.
