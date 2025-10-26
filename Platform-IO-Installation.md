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

## Windows Installation
