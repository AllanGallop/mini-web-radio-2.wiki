# Uploading firmware

## Prerequisite

* Download and Install Visual Studio Code: [https://code.visualstudio.com/download](https://code.visualstudio.com/download)
* Download and Install Platform.IO: [https://platformio.org/install/ide?install=vscode](https://platformio.org/install/ide?install=vscode)
* Install Git: [https://github.com/git-guides/install-git](https://github.com/git-guides/install-git)

## Prepare files

1. Clone the firmware files to your computer
``` git clone https://github.com/AllanGallop/mini-web-radio-2.git ```
2. Open VScode
3. Select the PlatformIO extension
4. Select "Pick a folder" and locate the firmware folder (```mini-web-radio-2/firmware/platformIO```)

## Check USB connection

1. Connect MWR2 to usb port
2. Open command palette (F1) and type ```platformio set project port``` then select appropiate port

## Prepare data files

1. Switch to explorer (Ctrl + Shift + E) 
2. Locate the "Data" folder
3. Modify the "host","ssid","pass" and "url" files as needed
4. Select "PlatformIO" icon from the left sidebar 
5. Under "Project Tasks" select "Lolin32_lite" > "Platform" > "Build Filesystem Image"

## Upload
1. Under "Project Tasks" select "Lolin32_lite" > "General" > "Build"
2. Under "Project Tasks" select "Lolin32_lite" > "General" > "Upload"
3. Under "Project Tasks" select "Lolin32_lite" > "Platform" > "Upload Filesystem Image"
