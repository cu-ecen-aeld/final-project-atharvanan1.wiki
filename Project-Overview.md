# Overview
### Description
In this project, we will develop an IoT device which gathers temperature data from I2C Sensor. This project will be based on STM32MP1 Processor.

### Motivation
The motivation for this system is largely for our own education - we are excited to learn how Yocto build environment works, how we can utilize this development environment to develop applications - all the way from gathering sensor data to displaying it to the user. In addition, we will be developing a useful application which will allow the user to monitor temperature. Further, we will change the machine configuration for the processor using the Yocto build environment.

### High-level goals
1. Create an application to display temperature values using QT.
2. Develop a I2C library to get data from temperature sensor.
3. Build our custom Linux system using Yocto
4. Assign peripherals to different processor using Yocto


### Block Diagrams
![HW Block Diagram](https://github.com/cu-ecen-5013/final-project-atharvanan1/blob/master/block-diagrams/hw-block-diagram.png)

![SW Block Diagram](https://github.com/cu-ecen-5013/final-project-atharvanan1/blob/master/block-diagrams/sw-block-diagram.png)

# Target Build System

Yocto

# Hardware Platform

[STM32MP1 Support Package for Yocto](https://github.com/cu-ecen-5013/final-project-atharvanan1/wiki/STM32MP1-Board-Support-Package)

[Application Development for STM32MP1](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP1_boards/STM32MP157C-DK2)

[Starter Package for STM32MP1](https://www.st.com/en/embedded-software/stm32mp1starter.html)

[Distribution Package for STM32MP1](https://wiki.st.com/stm32mpu/wiki/STM32MP1_Distribution_Package)

[Developer Package for STM32MP1](https://wiki.st.com/stm32mpu/wiki/STM32MP1_Developer_Package)

[Hardware Platform Details - STM32MP157A-DK1](https://wiki.st.com/stm32mpu/wiki/STM32MP157X-DKX_-_hardware_description)

# Open Source Projects Used

[Open ST Linux](https://github.com/STMicroelectronics/meta-st-openstlinux) - OpenSTLinux project by STMicroelectronics  based on Yocto and OpenEmbedded framework.

# Previously Discussed Content

No previously discussed content used

# New Content

1. Setting up Yocto build environment for STM32MP1 Board
2. Custom peripheral assignment using machine configurations
3. Setting up custom recipes and modifying pre-existing recipes in Yocto
4. Linux Application leveraging QT APIs

# Shared Material

No shared material used from other courses.

# Source Code Organization

Yocto Repository will be hosted [here](https://github.com/atharvanan1/aesd_project_build).

Linux Application code will be hosted [here](https://github.com/atharvanan1/aesd_linux_app)

Application for M4 Core will be hosted [here](https://github.com/atharvanan1/aesd_m4_app)

# Group Overview


## Team project members:

1. Bryan Cisneros
2. Atharva Nandanwar

# Schedule Page

[Final Project Assignment Schedule Page](https://github.com/cu-ecen-5013/final-project-atharvanan1/wiki/Final-Project-Assignment-Schedule-Page)