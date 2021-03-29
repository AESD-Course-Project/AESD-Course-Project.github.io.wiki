---
layout: default
title: AESD Course Project
---

# AESD 5713 Final Course Project

## Block Diagrams

### Hardware Block Diagrams
![HW Block Diag](http://interactive.blockdiag.com/image?compression=deflate&encoding=base64&src=eJxLyslPzk7JTExXqOZSUEgvyi8tALMUFHISk1JzFGwVlByLUkoz8_KVrMHCzom5qUWJCrp2CkrO-bm5Cv6lJUoK0QjFnkqxIIW1QIykAK7cMw9ZNUgoMS8FogWr5SGp6UWJUKsRJoCM88_TTcpPLEpR8HF1QTbTNz-lNCcVYqQCmjKIy2oBSKdD0g)  

### Software Block Diagrams 
![SW Block Diag](https://mermaid.ink/svg/eyJjb2RlIjoic3RhdGVEaWFncmFtLXYyXG4gICAgc3RhdGUgXCJDYW1lcmEgRGF0YSBGZWVkXCIgYXMgQ2FtZXJhXG5cbiAgICBzdGF0ZSBBcmR1aW5vIHtcbiAgICAgICAgQ2FtZXJhIC0tPiBBcmR1aW5vQUlcbiAgICAgICAgc3RhdGUgQXJkdWlub0FJIHtcbiAgICAgICAgICAgIFByb2Nlc3NGZWVkIC0tPiBJc0h1bWFuXG4gICAgICAgICAgICBJc0h1bWFuIC0tPiBQcm9jZXNzRmVlZCA6IE5vXG4gICAgICAgICAgICBJc0h1bWFuIC0tPiBTZW5kQ01EIDogWWVzXG4gICAgICAgIH1cbiAgICAgICAgU2VuZENNRCAtLT4gTm9kZVxuXG4gICAgfVxuICAgIHN0YXRlIFRlZ3JhIHtcbiAgICAgICAgTm9kZSAtLT4gU2Nyb2xsTG9ja09mZlxuICAgIH1cbiIsIm1lcm1haWQiOnt9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)

### Functional Block Diagrams
See Software Block Diagram

## Target Build System 
We intend to use Yocto as the bring up tool to generate Linux image on NVIDIA Jetson Nano.

## Hardware Platform
Intended hardware platforms for this project:

- [Jetson Nano](https://developer.nvidia.com/embedded/jetson-nano-2gb-developer-kit)
- [Arduino Nano 33 BLE](https://store.arduino.cc/usa/tiny-machine-learning-kit)
- [OV7675 Camera](https://www.arducam.com/docs/camera-breakout-board/0-3mp-ov7675/)

## Open Source Projects 
- [Open Soruce Projects](https://github.com/cu-ecen-5013/final-project-arpit6232/blob/main/docs/open_source_projects.md)

## Previously Used Content
- Yocto
- Signal handlers
- Clocks
- Init Scripts and Rootfs Overlays

## New Content 
- [Yocto Image for Jetson Nano](docs/install_jetson_yocto.md) 
- Creating Modules and scripts for Arduino BLE 33 
- [Interface for Jetson and Arduino](docs/arduino_setup.md)
- Deplying Tiny Machine Learning (TinyML)
- [Case study for TinyML](https://github.com/AESD-Course-Project/AESD-Course-Project.github.io/tree/gh-pages/docs/TinyML.md)

## Shared Material 
- [Flashing Image to SD Card](https://github.com/OE4T/meta-tegra/wiki/Flashing-the-Jetson-Dev-Kit)

## Source Code Organization 
- [Project Webpage](https://github.com/AESD-Course-Project/AESD-Course-Project.github.io): Dynamically Generated Documentation
- [Project Overview](https://github.com/AESD-Course-Project/AESD-Course-Project.github.io/blob/gh-pages/README.md): Project Synopsis
- [Project Schedule](https://github.com/AESD-Course-Project/AESD-Course-Project.github.io/wiki/Final-Project-Assignment-Schedule-Page)
- [Caleb's Repository](https://github.com/cu-ecen-5013/final-project-CalebProvost): One-click-build script Focused
- [Arpit's Repository](https://github.com/cu-ecen-5013/final-project-arpit6232): Image Development Focused
- [Zach's Repository](https://github.com/cu-ecen-5013/final-project-ZachTurner07): Driver & Module Code Focused

## Group's Overview 
### Team Project Members 
- Caleb: Yocto Image Setup and build for Jetson Tegra
- Zach: Communication Between Subsystems (Serial/I2C/USB/Bluetooth)
  - serial communication between subsystems
  - GPIO communication to show successful inferencing
  - Trigger on board LED for demonstration purposes
- Arpit: Machine Learning Framework and TinyML Setup for setup
  - Tiny Machine Learning deploying framework
  - Integrate Micro-controller peripheral and Jetson to detect Person in frame. 
  - Yocto dev for peripheral analysis 


## Schedule Page

- [Project Schedule](https://github.com/AESD-Course-Project/AESD-Course-Project.github.io/wiki/Project-Schedule)

