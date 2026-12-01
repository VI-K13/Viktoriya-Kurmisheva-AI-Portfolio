# Labs 07 and 08 - PiDog Function Demonstrations and Testing

**Course:** ITAI 2374 - Robot Operating Systems and Platforms  
**Reflection date:** October 22, 2026  
**Robot:** SunFounder PiDog V2 with Raspberry Pi 5  
**Team:** Viktoriya Kurmisheva and Elham Timory

## Overview

In Labs 7 and 8, my teammate and I tested different functions of our assembled PiDog V2 using the demonstration programs available in its Python examples folder. We connected to the Raspberry Pi through SSH in Windows PowerShell and ran the examples to see how PiDog moved, reacted to commands, and used its camera. We recorded the results so we could review the robot's behavior after class. Both labs share the same reflection and recordings, so I combined them into one portfolio entry rather than uploading identical work twice.

## What We Tested

- **Movement and interaction:** We explored the robot's preset actions, including resting, patrolling, balancing, and a pick-up interaction.
- **Face tracking:** We ran a camera-based example and watched PiDog move its head while following a person's face.
- **Color tracking:** We used a small red keychain as the tracking target and moved it in front of the robot's camera.
- **Demonstration program:** We recorded PiDog performing a sequence of built-in actions.
- **Remote control and troubleshooting:** We used SSH to access the Raspberry Pi, inspected example files with `ls -ltr`, and checked network connections after SSH timeouts.

## Demonstration Videos

The recordings show actual classroom demonstrations on the physical robot. The titles describe the examples we explored, not separate performance benchmarks.

- [Patrol](videos/Patrol.mp4)
- [Rest](videos/rest.mp4)
- [Balance](videos/Balance.mp4)
- [Be Picked Up](videos/Be_picked_up.mp4)
- [Following a Red Object](videos/Following_the_red_object.mp4)
- [Face Tracking](videos/Face_Track.mp4)
- Built-in action demonstration (full recording split into three parts for GitHub browser uploads)
  - [Part 1](videos/27_actions_demo_part_00.mp4)
  - [Part 2](videos/27_actions_demo_part_01.mp4)
  - [Part 3](videos/27_actions_demo_part_02.mp4)

[Read more about the recordings](videos/README.md)

## Results and Challenges

We successfully ran several example programs and watched PiDog respond through movement and camera tracking. The face-tracking and red-object demonstrations were especially interesting because we could interact with the robot while it adjusted its head. We experienced SSH connection timeouts during the lab, so we checked the Raspberry Pi's IP address and used commands such as `ping` and `ipconfig` to troubleshoot the connection. We had not started the Ollama or GPT examples at this stage.

## What I Learned

These labs helped me understand how the same robot can perform different tasks depending on the Python example we run. I learned more about using SSH, finding example scripts, recognizing changes in servo movement, and seeing how camera input affects a robot's behavior. I also learned to record what we actually observed rather than assume every demonstration will run perfectly. These activities used available PiDog demonstration scripts, not a new Python application written from scratch.

## Files and How to View

- [Labs 7 and 8 Reflection (PDF)](L07_L08_ITAI2374.pdf) - My reflection on the shared lab work
- [Video folder](videos/README.md) - Seven classroom recordings, with the longest recording divided into three smaller files

You can open the PDF and videos directly from GitHub. To repeat these demonstrations on hardware, you need a configured PiDog V2, access to its Raspberry Pi, and the example programs supplied with the PiDog software. No separate dataset or original source-code package accompanies this lab entry.

## Reference

[SunFounder PiDog Documentation](https://docs.sunfounder.com/projects/pidog/en/latest/)
