# Final Project - PiDog Interactive AI Companion

**Course:** ITAI 2374 - Robot Operating Systems and Platforms  
**Completed:** December 2026  
**Hardware:** SunFounder PiDog V2, Raspberry Pi 5, and Robot HAT  
**Team:** Viktoriya Kurmisheva and Elham Timory

## Overview

For our final Robotics project, my teammate and I developed two interactive applications using the same PiDog V2 robot. We wanted to go beyond the built-in demonstrations and create behaviors that respond to people. Our main application, **Traumatized Dog V2**, tells a fictional story through movement, voice commands, touch, lights, music, and computer vision. Our second application, **AI Tutor Dog**, uses a local language model to explain AI concepts and quiz students.

## Project 1 - Traumatized Dog V2

PiDog wakes up, stretches, and dances until someone says **"bad dog."** The voice command starts a frightened reaction, followed by short, controlled running movements, panting, and lying down. Three separate touches on its head help it calm down. In the final scene, PiDog uses its camera to follow a pink card.

We used **Vosk** for the voice command, **Picamera2 and OpenCV** for pink-card tracking, and the **PiDog SDK** for movement, sounds, and LED feedback. We originally tried to make PiDog hide behind a box, but unreliable detection and limited space made that difficult. We replaced the hiding scene with bounded movement and kept the robot under supervision because its ultrasonic readings were not always reliable.

[View Traumatized Dog V2 source code, setup instructions, and tests](https://github.com/ElhamTimory/PiDog-Final-Robotics-Project/tree/main/PiDog_Source_Code/Traumatized-V2)

## Project 2 - AI Tutor Dog

AI Tutor Dog listens to a question, explains an AI concept, asks quiz questions, and gives feedback. **Vosk** converts speech to text, **Ollama** runs the local **Llama 3.2 1B** model through its API, and **Piper** turns replies into speech. PiDog adds simple gestures while responding. We changed to a smaller language model and reduced noisy servo movements to improve the interaction.

[View AI Tutor Dog source code, setup instructions, and tests](https://github.com/ElhamTimory/PiDog-Final-Robotics-Project/tree/main/PiDog_Source_Code/AI-Tutor-Dog)

## Testing and Demonstrations

- **Traumatized Dog V2:** 21 automated Python software tests passed.
- **AI Tutor Dog:** 5 automated Python software tests passed.
- **Physical demonstration:** Two classroom recordings, about **4 minutes and 20 seconds** combined.

The automated tests used simulated inputs and checked program logic. They **did not measure physical PiDog accuracy, microphone reliability, response time, or long-term stability**. Our classroom demonstrations showed the applications running on the robot, while also revealing occasional delays and sensor problems.

- [View the offline test results](https://github.com/ElhamTimory/PiDog-Final-Robotics-Project/blob/main/PiDog_Source_Code/OFFLINE_TEST_RESULTS.txt)
- [Watch the demonstration videos on Google Drive](https://drive.google.com/drive/folders/15S8Vujhs6GdncQ2U0sQ4MGkKo-EDVmaU?usp=sharing)

## My Contributions

This was a two-person project, so we worked together on ideas, testing, recording demonstrations, and the technical report. My contributions included organizing both applications, developing and improving Python code, participating in physical testing, helping film the demonstrations, and preparing slides **1-6** of the final presentation. Elham contributed to the project ideas and code, testing, filming, the report, and slides **7-12**.

## Project Files

- [Final Technical Report (PDF)](PiDog_Technical_Report_Viktoriya_&_Elham.pdf) - System design, implementation, challenges, testing, team contributions, references, and ethical reflection.
- [Final Presentation (PPTX)](Pidog_Final_Presentation.pptx) - Twelve slides explaining both applications, including two embedded demonstration videos.
- [Complete Project Repository](https://github.com/ElhamTimory/PiDog-Final-Robotics-Project) - Python source code, tests, documentation, and project files.

## How to Run

Both programs require a configured **PiDog V2 with Raspberry Pi 5 and Robot HAT**, plus the required software and models. The source repository contains each project's README with setup information, the launch commands, and the offline test instructions. These programs control physical hardware, so movement tests require a clear floor and direct supervision.

The repository does not include Raspberry Pi firmware, system packages, speech-recognition models, or Ollama model weights. No separate training dataset was used for these two applications. Traumatized Dog V2 uses live camera input and a pink card, while AI Tutor Dog uses questions and answers from the user.

## What I Learned

This project helped me connect Python programming with the practical limits of real hardware. I learned how to coordinate speech recognition, servos, touch sensors, and camera tracking in a single interactive story. Working on the tutor showed me how a local language model communicates with a robot through an API. I also learned to change designs when they did not work consistently, test features separately, and distinguish software test results from physical performance.

## References

The technical report includes our Works Cited section. The [main project repository](https://github.com/ElhamTimory/PiDog-Final-Robotics-Project#references) also lists the documentation for SunFounder PiDog, OpenCV, Picamera2, Vosk, Piper, and Ollama.
