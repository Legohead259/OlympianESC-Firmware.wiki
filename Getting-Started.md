# Introduction
This project is aimed at those moderately experienced with embedded electronics and programming.
Though, I will attempt to walk through everything in simple terms so that a skilled beginner could attempt to replicate this work.
The programming environment will be predominately Microsoft Visual Studio Code (VS Code) running on Windows PC.
VS Code will be running a remote Windows Subsystem for Linux 2 (WSL2) session where the code will be written and deployed onto the hardware.
This is necessary because Micro-ROS requires the ROS2 toolchain to be installed on the system and we need to run a ROS2 agent to connect to the hardware.
This is best done in Ubuntu, but I personally run a Windows machine.
As we will see, this will introduce some complication, but nothing that cannot be overcome thanks to an amazing community of developers behind WSL2.

## Installing the Development Environment
As previously stated, this project extensively uses Visual Studio Code for the programming enviornment.
To compile and upload code for the hardware, we will also be using the PlatformIO extension.
To automatically install and initialize the environment, download the [initialization scripts](https://github.com/Legohead259/Thetis-Firmware/blob/master/scripts/) and execute `1-dev_environment_setup.bat` as an administrator, following the on-screen prompts.
It will go through the steps discussed in the following sections.

### Step 1: Install VS Code and git VCS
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

### Step Two: Install Extensions for VSCode
If all the software has been installed correctly, we can now install the required extensions.[PlatformIO](https://platformio.org/) is an advanced development environment for embedded systems.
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