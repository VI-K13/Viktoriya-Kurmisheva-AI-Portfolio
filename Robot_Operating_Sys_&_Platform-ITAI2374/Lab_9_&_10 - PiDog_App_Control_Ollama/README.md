# Lab 09 & 10 - PiDog App Control and Ollama Voice Interaction

**Course:** ITAI 2374 - Robot Operating Systems and Platforms  
**Date:** October 28, 2026  
**Robot:** SunFounder PiDog V2 with Raspberry Pi 5  
**Team:** Viktoriya Kurmisheva and Elham Timory

## Overview

In these labs, my teammate and I explored new ways to interact with our PiDog V2 after completing its assembly and basic movement tests. We connected PiDog to the SunFounder Controller app, used the app to control its movements, and looked at its camera features. We then worked with Ollama and a voice interaction example to see how a local language model could help PiDog respond to spoken questions. I documented the experiments and the problems we encountered in my lab reflection.

## What We Worked On

- **App control:** Connected PiDog to the SunFounder Controller app and used on-screen controls to move the robot across the classroom carpet.
- **Camera features:** Viewed a face-detection demonstration on a laptop, where the program displayed blue boxes around faces.
- **Voice commands:** Explored the app's voice-control features, including an initial message that no voice command was available.
- **Ollama interaction:** Followed SunFounder's setup instructions, explored the local chatbot and voice examples, and tried speaking to PiDog through an LLM-powered program.
- **Troubleshooting:** Investigated audio warnings and cases where PiDog spoke once but did not continue responding as expected.

## Demonstration Videos

These recordings show the hands-on experiments rather than a finished custom AI application.

- [App Control](videos/app_control.mp4) - Controlling PiDog's movement through the app.
- [App Control Continued](videos/app_control_continued.mp4) - Additional app and camera-related demonstrations.
- [Voice Control](videos/voice_control.mp4) - Testing the app's voice-interaction controls.
- [Ollama Voice Interaction](videos/ollama_voice_interaction.mp4) - Running and troubleshooting the Ollama-based voice example.

[View descriptions of all four videos](videos/README.md).

## Results and Challenges

We managed to control PiDog through the app and explore its camera features. The voice-control setup took more work because the app initially did not recognize an available voice command. During the Ollama experiment, PiDog began speaking but did not always continue the conversation. After checking the terminal and working through the setup problems, we got PiDog to respond to spoken questions and statements. These were classroom demonstrations, so we did not collect formal accuracy or response-time measurements.

## What I Learned

This lab helped me understand how an app, a Raspberry Pi, and a robot can work together. It also showed me that voice interaction depends on several parts working correctly, including audio input, software configuration, and the language model. Troubleshooting these connections gave me a better idea of what would be involved in building a more reliable conversational robot later in the course.

## Project File

- [Lab 9 & 10 - App Control and Ollama Voice Interaction Reflection (PDF)](L09_L10_ITAI2374_Viktoriya_Kurmisheva.pdf)

## How to View and Reproduce

Open the PDF to read my individual reflection and use the `videos` folder to watch our demonstrations. We ran existing SunFounder app and Python examples rather than developing a separate application for these labs, so there is no original source-code package or dataset in this folder. Repeating the experiments requires a configured PiDog V2, the SunFounder Controller app, Raspberry Pi access, and the appropriate SunFounder Ollama setup instructions.

## Reference

[SunFounder PiDog Documentation](https://docs.sunfounder.com/projects/pidog/en/latest/)
