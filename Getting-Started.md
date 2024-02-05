# Introduction
This project is aimed at those moderately experienced with embedded electronics and programming.
Though, I will attempt to walk through everything in simple terms so that a skilled beginner could attempt to replicate this work.
The programming environment will be predominately Microsoft Visual Studio Code (VS Code) running on Windows PC.
VS Code will be running a remote Windows Subsystem for Linux 2 (WSL2) session where the code will be written and deployed onto the hardware.
This is necessary because Micro-ROS requires the ROS2 toolchain to be installed on the system and we need to run a ROS2 agent to connect to the hardware.
This is best done in Ubuntu, but I personally run a Windows machine.
As we will see, this will introduce some complication, but nothing that cannot be overcome thanks to an amazing community of developers behind WSL2.

# What is Micro-ROS?
[Micro-ROS](https://micro.ros.org/) (Belsare, 2023) is a project that puts [Robot Operating System 2 (ROS2)](https://www.ros.org/) onto microcontrollers for embedded applications. 
It uses an optimized client API that can directly interface with a ROS2 application through an Agent node.
The Micro-ROS client can be loaded onto a microcontroller running a Real-Time Operating System (RTOS) and interact directly with hardware more reliably and faster than a ROS2 application running on a general purpose operating system like Windows or Ubuntu.
This access to low-level hardware and interfaces means Micro-ROS can more reliably control equipment like motors, sensors, and actuators while maintaining the same architecture as a native ROS2 system.

## What is ROS2
Briefly, ROS2 (Macenski, 2022) is a distributed architecture for general robotics that acts as a middleware between "nodes" on a network.
Each node functions independently of others and can share data or commands through three different data distribution service (DDS) methods: publisher/subscriber, client/server, or action client/action server.
This architecture allows a ROS2 system to be largely hardware and platform agnostic, which makes implementing an open architecture system easier.

The system diagram below shows an example ROS2 application concerning a turntable for calibrating an inertial measurement unit.
Data flows between nodes through topics that nodes can publish to and others can subscribe.
Other nodes are running services that trigger an action or return data when a client connects to the service and makes a request.
Sensors are connected to drivers running inside the node that bridge the real-world to the digital one.

![CalibrationMachine ROS Architecture](https://github.com/Legohead259/MicroROS-ESC-Firmware/assets/8077426/bb95b818-9bcf-475f-86ab-d19bf7b424d4)

# Installing the Development Environment
As previously stated, this project extensively uses Visual Studio Code for the programming environment.
We will also be using [PlatformIO](https://platformio.org/) for code compilation and uploading.

## Install VS Code and git VCS
[Download VisualStudio Code](https://code.visualstudio.com/download) from Microsoft and install it following the on-screen prompts.
Alternatively, it can be installed from the command prompt as an administrative user via:

```
winget install -e -id Microsoft.VisualStudioCode
```

Then, [download git](https://git-scm.com/downloads) and install it using the on-screen prompts.
You should keep everything to the default value except for the text editor.
I would recommend Nano over Vim (unless you know how to exit Vim).
This can also be installed from the command prompt via:

```
winget install -id Git.Git -e --source winget
```

Finally, **for developers only** [download the GitHub CLI client](https://cli.github.com/) and install it.
This can be done from the command prompt via:

```
winget install --id=GitHub.cli -e
```

Close and reopen any command prompt windows and test your installations with the following command:

```
code --version && git  --version && gh --version
```

If all the software has been installed correctly, you should see a short output similar to this:

```
1.83.1
f1b07bd25dfad64b0167beb15359ae573aecd2cc
x64
git version 2.42.0.windows.2
gh version 2.36.0 (2023-10-03)
https://github.com/cli/cli/releases/tag/v2.36.0
```

## Install Extensions for VSCode
If all the software has been installed correctly, we can now install the required extensions.
[PlatformIO](https://platformio.org/) is an advanced development environment for embedded systems.
It has excellent integration with VSCode that allows for large projects to be more easily managed and programmed.
To install PlatformIO through the VSCode GUI, open the application and look for the "Extensions" tab on the left-hand side (in red).
Select it, then search for PlatformIO in the marketplace (green).
Do the same for CPP Tools (blue) and WSL (orange) if not already installed.

![vscode_extension_platformio](https://github.com/Legohead259/Thetis-Firmware/assets/8077426/b968ce42-4609-4e99-baf6-2b7141576d35)
![vscode_extension_cpptools](https://github.com/Legohead259/Thetis-Firmware/assets/8077426/0227449c-285a-4520-aa28-f5f537a7c062)
![vs_code_extension_wsl](https://github.com/Legohead259/MicroROS-ESC-Firmware/assets/8077426/5b8e2702-e489-4743-8fff-5382059c45b9)

Alternatively, these can be installed in the command prompt with:

```
code --install-extension platformio.platformio-ide
code --install-extension ms-vscode.cpptools
code --install-extension ms-vscode-remote.remote-wsl
```

## Setting up WSL2
First, ensure that your machine has enabled the WSL2 service.
Go to the start menu and search for "Turn Windows features on or off".
Find the "Windows Subsystem for Linux" (red) and the "Virtual Machine Platform" (orange) options and check the box next to it.
Your PC will have to reset after this change is made.

![windows_features](https://github.com/Legohead259/MicroROS-ESC-Firmware/assets/8077426/b31650ab-57a6-4969-ad84-fad36516d353)

Next run the command prompt as an administrator and execute the following commands:

```
wsl --set-default-version 2
```
and
```
wsl --install -d ubuntu-22.04
```

This version of Ubuntu is in Long Term Support (LTS) and is recommended by the the Open Source Robotics Foundation (OSRF) for running ROS2.
WSL2 will install Ubuntu automatically as a lightweight virtual machine.
Follow the on-screen prompts for the installation.

Once the image is downloaded, restart your PC and launch Ubuntu from the start menu.
It will take a moment to install, then you will be prompted for a UNIX username and password.
Set your username and password and the set up will be complete!

![image](https://github.com/Legohead259/MicroROS-ESC-Firmware/assets/8077426/1e38f64c-d97f-4b68-a6c4-cb02518b02f9)

## Setting Up ROS
Once you have the Ubuntu WSL2 environment set up, we need to install ROS2.
The [guide](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debians.html) walks you through the process, but I have already created an installation script to automate most of the process.
Clone this repository into the home directory of your WSL2 installation with:

```
git clone https://github.com/Legohead259/MicroROS-ESC-Firmware
```

Navigate to the `scripts/` directory within the repository and execute the following command:

```
chmod +x ws-initialize-linux.sh && ./ws-initialize-linux.sh
```

This script will install ROS2 and MicroROS automatically and clone the other repositories used for this project.

> [!NOTE]
> Once this script completes, it will automatically restart your WSL2 instance once complete.

## Install PuTTY
For debugging, it may be necessary to have a terminal application on the host PC.
It is strongly recommended to install to install [PuTTY](https://putty.org/) and use it to connect to a serial converter.

# Hardware
This project uses the [SparkFun IOT BLDC development board](https://www.sparkfun.com/products/22132) as the main hardware.
It connects to the host PC via a USB-C cable which delivers data and power to the board.
Typical USB ports on PCs are limited to 1A current draws, so running the motor in a high-performance or high-torque mode is not possible.
This is merely for demonstration and proof of concept purposes.
For higher power applications, refer to a custom ESC or modify a VESC.

![SparkFun IOT Brushless Motor Driver](https://cdn.sparkfun.com/assets/parts/2/1/9/9/5/22132-_01.jpg)

## Connect to WSL2 Through USBIPD
Follow the guide [here](https://learn.microsoft.com/en-us/windows/wsl/connect-usb).

## Debugging
It is desirable for the board to have debug print statements when the code is not performing as expected.
Since the main USB bus will be occupied handling the Micro-ROS agent connection, we need a secondary bus.
The `Serial1` bus is broken out to pins 12 and 15 according to the table below. 
An off-the-shelf UART to USB converter can be used to read in debug data through PuTTY.

| Pin | Name | Purpose        |
|-----|------|----------------|
| 15  | TXD  | Data transmit  |
| 12  | RXD  | Data Receive   | 
| GND | GND  | Digital ground |

## Hardware Block Diagram
![Hardware Block Diagram](https://github.com/Legohead259/MicroROS-ESC-Firmware/assets/8077426/cdc4fc38-679a-441d-a1af-f9b9f4cec946)