## Table of contents
 - [Home](https://github.com/martinet101/ElevenClock/wiki/)
 - [Documentations](https://github.com/martinet101/ElevenClock/wiki/Documentation)</b>
 - [Installation](https://github.com/martinet101/ElevenClock/wiki/Installation)
 - <b>Running and building the source code (You are here)</b>
   - [Cloning the source code](#cloning-the-source-code)
   - [Installing dependencies](#installing-dependencies)
   - [Running the source code](#running-the-source-code)
   - [Building ElevenClock from source](#building-elevenclock-from-source)
 - [Translating ElevenClock](https://github.com/martinet101/ElevenClock/wiki/Translating-ElevenClock)


# Running and building the source code
Cloning the source code is useful to be able to test ElevenClock's source code, to debug it, to modify it, and even to build your custom ElevenClock version with your custom features or fixes. Though this steps are really intuitive and are the same that most software use, here are the detailed steps required to achieve that.

If you want to clone a specific version, you can download the source code in a zip file from [Github Releases](https://github.com/martinet101/ElevenClock/releases)

## Cloning the source code

### Clone using git
1. Open a **Command Prompt** on a folder
2. Run the following command to clone the repository and access it:
```cmd
git clone https://github.com/martinet101/ElevenClock && cd elevenclock
```
**NOTE:** If you _want_ to use **powershell**, the command would be the following:
```powershell
git clone https://github.com/martinet101/ElevenClock; cd elevenclock
```
![image](https://user-images.githubusercontent.com/53119851/147467203-a23485ff-35e4-45df-bbad-63fba8395c5a.png)
<br><br>

### Clone manually
1. Open a browser and download the [source code](https://github.com/martinet101/ElevenClock/archive/refs/heads/main.zip).
2. Extract the files into a new folder. To do this, you can use any zip extractor, such as 7-zip, Winzip, etc... Or even [SomePythonThings Zip Manager](https://somepythonthings-zip-manager-64bit.uptodown.com/windows) (haha little spam for you)
<br><br>

## Installing dependencies
Python 3.9 is required to run ElevenClock. Other versions of python are **NOT** supported. You can download python from [here](https://www.python.org/downloads/windows/)

**NOTE:** The Microsoft Store Python _should_ work, but you **won't** be able to build ElevenClock.

When Python 3.9 is installed:
1. Open the folder where the ElevenClock source is located. Open the **ROOT** folder of the repo, **NOT** the folder where __init__.py is placed
2. Make sure you have `pip` installed. You can see how to install pip here: https://pip.pypa.io/en/stable/installation/
2. Open a Command Prompt or Powershell window and run:
```powershell
pip install -r ./requirements.txt
```
3. Wait for it to finish
<br><br>

## Running the source code
1. Open the local repository folder and navigate to a subfolder named ElevenClock
2. Open a Command Prompt or Powershell Window on that folder
3. Run the following command:
```powershell
python __init__.py
```
4. If everything works fine, ElevenClock should launch. Nothing will be printed on-screen, to see the logs you'll need to right-click any clock -> <kbd>ElevenClock settings</kbd> -> **Debugging information** -> <kbd>Open log</kbd> 
<br><br>
## Building ElevenClock from source
1. Open the ElevenClock local folder and navigate to the root folder of the repository
2. Run `build.bat` to build a standalone executable file. If the process finishes successfully, a file named `ElevenClock.exe` will be generated on the same folder.
2. Run `build_debugging.bat` to build a debuggable executable. If the process finishes successfully, a folder named `__init__` will be generated on the same folder. Access this folder and run the file named `__init__.exe`. A console will appear and ElevenClock will run in debugging mode