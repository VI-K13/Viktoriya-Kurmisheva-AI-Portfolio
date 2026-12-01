# Lab 01 - PiDog Software Setup and Testing

**Course:** ITAI 2374 - Robot Operating Systems and Platforms  
**Reflection dated:** October 16, 2026  
**Robot:** SunFounder PiDog V2 with Raspberry Pi  
**Team:** Viktoriya Kurmisheva and Elham Timory

## Overview

In this lab, my teammate and I worked on preparing PiDog for programming and basic hardware testing after its assembly. We connected to the Raspberry Pi through SSH using Windows PowerShell, followed the software setup instructions, and tested the speaker and servos. We also encountered connection, audio, and power issues that made us troubleshoot rather than simply follow the setup steps. The PDF is my individual reflection on the work we completed together.

## What We Worked On

- **Remote access:** Connected to the Raspberry Pi through SSH using its IP address and username.
- **Software setup:** Checked the PiDog Python library and worked through the Robot HAT installation instructions after Python initially could not find the module.
- **Audio testing:** Configured the speaker, heard the left and right audio-channel test, and investigated volume-control errors.
- **Servo checks:** Reviewed PWM connections and tested movement of the robot's body parts, including its head.
- **Troubleshooting:** Investigated SSH timeout problems, a Raspberry Pi status-light change, and unexpected shutdowns when external power was removed.

## Results and Challenges

We successfully connected to the Raspberry Pi and heard sound from PiDog's speaker. We also tested servo movement, although the head sometimes struggled to move upward after lowering. The SSH connection stopped responding during the session, but we were able to continue after restarting the Raspberry Pi. We could not finish a walking test because the robot shut down when we disconnected external power and its battery needed charging.

## What I Learned

This lab showed me that a robot needs working hardware, software, and power before it can perform a full task. I gained practice with SSH, troubleshooting Python dependencies, audio configuration, and servo connections. I also learned to pay attention to calibration limits and hardware status indicators when a command does not produce the expected result. Most importantly, I learned not to describe an unfinished walking test as a successful one.

## Project File

- [Lab 1 - PiDog Software Setup and Testing (PDF)](Lab_1_Viktoriya_Kurmisheva.pdf)

## How to View

Open the PDF to read my lab reflection. This folder does not contain original Python scripts because the submitted work documents software setup and hardware testing rather than a separate coding project. Repeating the hardware steps requires a configured PiDog, Raspberry Pi access, and the relevant SunFounder installation instructions.
