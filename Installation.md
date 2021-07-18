## Installation

### Windows

1. Install npcap from https://nmap.org/npcap/dist/npcap-1.00.exe
2. Run the latest windows installer from the [releases page](https://github.com/Edgar-Allan-Ohms-5276/radio-programmer/releases)

### Linux

(the below instructions are written for Ubuntu, but should be similar for most distros)

1. Install libpcap with `sudo apt install libpcap-dev`
2. Download the latest AppImage from the [releases page](https://github.com/Edgar-Allan-Ohms-5276/radio-programmer/releases)
3. Give the executable permissions, e.g. `chmod +x ./EAO-Radio-Programmer.AppImage`
4. If flashing, run the AppImage with `sudo` and the `--no-sandbox-` flag, e.g. `sudo ./EAO-Radio-Programmer.AppImage --no-sandbox`