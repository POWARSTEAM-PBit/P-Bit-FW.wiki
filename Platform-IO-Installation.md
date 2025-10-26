# Installing Platform IO

## Linux Installation

To install Platform IO in the Linux OS, run the following command:

`curl -fsSL -o get-platformio.py https://raw.githubusercontent.com/platformio/platformio-core-installer/master/get-platformio.py
python3 get-platformio.py`

Following the installation of the tool, run the following command to install all the shell commands:

``` 
sudo ln -s ~/.platformio/penv/bin/platformio ~/.local/bin/platformio
sudo ln -s ~/.platformio/penv/bin/pio ~/.local/bin/pio
sudo ln -s ~/.platformio/penv/bin/piodebuggdb ~/.local/bin/piodebuggdb
```

To verify that the program was installed successfully run the following command:

`pio --version` 

## Windows Installation

Firstly, install Visual Studio Code:
1. Go to Visual Studio Code: https://code.visualstudio.com/Download
2. Download the Windows installer and install VS Code.
3. During installation, check: Add to PATH, Register Code as an editor for supported file types

Secondly, install the Platform IO extension: 
1. Open VS Code
2. Press Ctrl+Shift+X (Extensions panel).
3. Search for PlatformIO IDE.
4. Click Install.
5. Wait for installation (it may take a few minutes — PlatformIO downloads its own Python environment and tools).

To verify that the program was installed successfully run the following command in a CMD prompt:

`pio --version` 