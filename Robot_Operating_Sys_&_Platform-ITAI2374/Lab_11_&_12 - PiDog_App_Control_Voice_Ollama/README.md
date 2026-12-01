# Lab 11 & 12 - PiDog App Control, Voice Commands, and Ollama

**Course:** ITAI 2374 - Robot Operating Systems and Platforms  
**Reflection Date:** November 13, 2026  
**Robot:** SunFounder PiDog V2 with Raspberry Pi 5  
**Team:** Viktoriya Kurmisheva and Elham Timory

## Overview

In these labs, my teammate and I explored how to interact with PiDog V2 through the SunFounder Controller app, spoken commands, and Ollama. We tried moving the robot using smartphone controls and then experimented with voice interaction and a local language model. Unlike the earlier Python demonstrations that ran fixed behaviors, these activities showed us different ways to control the robot and ask it questions. My reflection describes what worked, the issues we encountered, and what I learned from testing the different interfaces.

## What We Worked On

- **Smartphone app control:** Connected to PiDog through the SunFounder Controller app and used its virtual joysticks and buttons to guide the robot on the classroom floor.
- **Voice commands:** Tested spoken instructions and observed that some commands did not trigger the expected action immediately.
- **Ollama conversation:** Opened the PiDog examples directory and ran the provided `19.voice_active_dog_ollama.py` program to experiment with conversational replies.
- **Audio troubleshooting:** Checked terminal output when ALSA audio warnings appeared and PiDog's responses were delayed or inconsistent.

## Demonstration Videos

The video folder contains four compressed recordings showing the controller app, voice-control experiments, and the Ollama example.

- [App Control](videos/app_control.mp4)
- [App Control Continued](videos/app_control_continued.mp4)
- [Voice Control](videos/voice_control.mp4)
- [Ollama Voice Interaction](videos/ollama_voice_interaction.mp4)

[View the video descriptions](videos/README.md).

**Documentation note:** These four recordings are identical to the videos in my Lab 9 & 10 portfolio entry. I reused them to accompany the separately written Lab 11 & 12 reflection. They do not represent four new demonstrations or additional performance trials.

## Results and Challenges

We controlled PiDog through the smartphone app and experimented with spoken commands. The voice interface was less predictable than pressing the movement buttons, and some commands took longer to produce a response. We also ran the provided Ollama voice example and eventually got PiDog to respond conversationally, although audio warnings and inconsistent timing made the setup more difficult. These were classroom demonstrations and observations, not formal tests of recognition accuracy or response speed.

## What I Learned

I learned how different interfaces change the way people interact with a robot. The app offered a direct way to guide PiDog, while voice control and Ollama depended on audio processing and software working together. Checking error messages also helped me understand why debugging matters when adding speech and language models to robotics. The experience gave me a clearer idea of what a more reliable voice-enabled robot would need.

## Project File

- [Lab 11 & 12 - App Control, Voice Commands, and Ollama Reflection (PDF)](L11_%26_L012_ITAI2374_Viktoriya_Kurmisheva.pdf)

## How to View and Reproduce

Open the PDF for my individual reflection and the video links for classroom demonstrations. These labs used the SunFounder Controller app and provided Python examples rather than an original standalone application, so this folder does not include newly authored Python scripts or a dataset. Repeating the work requires a configured PiDog V2, a compatible controller app, Raspberry Pi terminal access, and the software described in SunFounder's documentation.

## Reference

[SunFounder PiDog Documentation](https://docs.sunfounder.com/projects/pidog/en/latest/)
