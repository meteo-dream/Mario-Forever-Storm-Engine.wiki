Let's start with checking your hardware compatibility.

## Pre-Requirements
**Minimum:**
1. OS: Windows 7 32-bit / Linux (any distro) X11 (or XWayland) 64-bit
1. CPU: AMD Athlon II X4 630
1. RAM: 3 GB
1. Graphics Card: NVIDIA GeForce 6200 (in GLES2 Renderer)

**Recommended:**
1. OS: Windows 10 64-bit / Linux (any distro) X11 (or XWayland) 64-bit
1. CPU: Intel Core i5-3470 / AMD FX-4350
1. RAM: 4 GB
1. Graphics Card: Any supporting OpenGL 3.3 with 2 GB of VRAM

Now that you've checked that your computer is fully supporting Godot and Storm Engine, let's move on to installing required tools and programs. This page is primarily made for Windows users and those who are moving from Clickteam Fusion, so we'll try to explain stuff as much as possible.

## Requirements
1. Download Godot Engine at <https://godotengine.org/download> or from Steam.
- Make sure that the major version you're downloading is 3 (e.g. 3.5.1), as the engine is not compatible with Godot 4 yet.
- Extract the EXE to a folder where you'll work in.
2. Install Git: <https://git-scm.com/download/win>.
- The external Git Command Line that comes with installer is not needed, just make sure that you are able to use `git` from any directory in your CMD or Windows Terminal.
- If you are using a Linux distro, git should come preinstalled, otherwise refer to the installation guide for your distro.

## Installing the Engine
First, create an account on GitHub if you don't have one and [fork the engine](https://github.com/Team-CE/Mario-Forever-Storm-Engine/fork).

Now, let's clone the fork to your computer. On your forked GitHub page of the Engine, click a big green Code button. In popup, click a button with copy icon on the right side. The repo link is now in your clipboard.

![image](https://user-images.githubusercontent.com/83157668/205422270-5b02a95a-767c-47c6-8029-41eb9b2510b6.png)

----
Open a command line: press `Win + R` and type `cmd`, then enter:

    cd "<path>"

where `<path>` is your work directory where Godot is located. If the work directory is on a different drive partition, you may need to enter the drive letter followed by a colon, e.g. `d:` . Now enter this to clone the Engine:

    git clone

followed by a space and a `Ctrl + V` hotkey. (This hotkey will not work in pre-Windows 10 command line; instead, you must right click the title bar and select Edit \> Paste.) Press Enter.

After a while, the Engine will be in your work directory in a separate folder.

Alternatively, you can use Github Desktop if you're not feeling comfortable with the command line.

----
You can now open Godot Engine. Click the import button shown in the screenshot and choose the **project.godot** file located in the root directory of the engine.
![image](https://user-images.githubusercontent.com/31435600/205281913-5a746b4f-eb15-405a-bd8c-7e8297ea9a65.png)

Now you can double-click the imported project to open it. You will be greeted with the default main menu scene.
![image](https://user-images.githubusercontent.com/31435600/205282745-f794da14-811d-457f-81e1-e84082fe8dbf.png)

Congratulations, you are ready to make levels now.
