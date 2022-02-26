## Table of contents

 1. <b>Home (You are here)</b><br>
    - [Overview](#elevenclock)<br>
    - [How does it work (Nerd section)](#how-does-it-work-nerd-section)<br>
    - [Third-party libraries](#third-party-libraries)
 2. [Documentation](https://github.com/martinet101/ElevenClock/wiki/Documentation)<br>
    - [Overview](#documentation)<br>
    - [The actual clock](#the-actual-clock)<br>
    - [Time formats](#time-formats)<br>
    - [Clock UI](#clock-ui)<br>
    - [Notification counter and focus assistant](#notification-counter-and-focus-assistant)<br>
    - [Clock's context menu](#clocks-context-menu)<br>
 3. [Installation](https://github.com/martinet101/ElevenClock/wiki/Installation)<br>
    - [Overview](#elevenclock-installation)<br>
    - [Microsoft Store Installation](#microsoft-store-installation)<br>
    - [Legacy Installation](#legacy-installation)<br>
 4. [Running and building the source code](https://github.com/martinet101/ElevenClock/wiki/source-code)
    - [Cloning the source code](#cloning-the-source-code)
    - [Installing dependencies](#installing-dependencies)
    - [Running the source code](#running-the-source-code)
    - [Building ElevenClock from source](#building-elevenclock-from-source)
 5. [Translating ElevenClock](https://github.com/martinet101/ElevenClock/wiki/Translating-ElevenClock)
    - [Overview of the translation program](#translating-elevenclock)
    - [Adding a new language](#adding-a-new-language)
    - [Updating or improving an existing translation](#updating-or-improving-an-existing-translation)
    - [Rules](#rules)
    - [Supported languages](#supported-languages)
 6. [Troubleshooting](https://github.com/martinet101/ElevenClock/wiki/Troubleshooting)
    - [Overview](#troubleshooting)
    - [Known Issues](#known-issues)
    - [Common Problems](#common-problems)

# ElevenClock

**First of all... What is Elevenclock?** ElevenClock is an aplication whose whole point is to have a customizable clock on your Windows 11 taskbars. When Microsoft's engineers were creating Windows 11, they forgot to add a clock on the secondary screen taskbar. So I did that. ElevenClock was an app designed to return this functionality, but it has evolved and it can now replace your system clock also in order to let you customize it, like in the good old days.

In other words, ElevenClock is **A customization tool for your Windows 11 clocks**

## How does it work (Nerd Section)
Since Microsoft does not allow third-party programs to modify any taskbar section to prevent people from tweaking Windows 11, using an app like [T-Clock](https://github.com/White-Tiger/T-Clock) wouldn't have worked, because the taskbar has been entirely rewritten <b>without room for the modifications.</b>. But there are alternatives if we realize that the taskbar is nothing more than a <b>borderless frameless window set to stay on the top</b>: 

Basically, ElevenClock places a Frameless Borderless transparent window over the taskbar, and it raises the window continuously to prevent the taskbar from overlaying the clock. 

This is why Elevenclock can be customized and the system clock no, and also why every single function had to be reimplemented, like fullscreen hiding or following the taskbar on the top of the screen. And for positioning the clock, it is just maths. Calculating the coordinates taking in account other displays, monitor scaling variations and other stuff like that.

## Third-party libraries

ElevenClock has been completely made using [Python 3.9](https://www.python.org/), and it uses some open-source libraries in order to work:
 -  [Pynput](https://github.com/moses-palmer/pynput), to recreate <kbd>Win</kbd>+<kbd>N</kbd> and <kbd>Win</kbd>+<kbd>D</kbd> key presses
 -  [Win32mica](https://github.com/martinet101/pymica), to add the mica effect on the settings window. This module was made by me :)
 -  [PyWin32](https://github.com/mhammond/pywin32), bindings to the Win32 API, in order to detect full screen windows
 -  [PyQt5 (Qt)](https://www.qt.io/qt-for-python), to provide the Clock UI, the Settings Window UI and eventualy the First Run UI
 -  [Psutil](https://github.com/giampaolo/psutil), to monitor ElevenClock's memory usage and prevent memory leaks
 -  [PyInstaller](https://github.com/pyinstaller/pyinstaller), to build all this stuff in a signle .exe file
 -  [PythonBlurBehind](https://github.com/Peticali/PythonBlurBehind), to give a nice acrylic background to the clock context menu
 - [Frameless Window](https://github.com/mustafaahci/FramelessWindow): Have nice dislogs and a nice frameless Settings window
 - [WNFUN](https://github.com/ionescu007/wnfun): Read the Windows Notification Facility from the Win32 api