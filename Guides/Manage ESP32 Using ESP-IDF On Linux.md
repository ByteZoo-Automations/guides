# Manage ESP32 Using ESP-IDF On Linux

This article describes the basic operations for managing ESP32 microcontrollers with ESP-IDF (Espressif IoT Development Framework) on Linux.

> [!NOTE]
> The scripts in this article assume Debian 13 Linux.

## Prerequisites

The installation script in the next section uses `curl` to download the package signing key and the repository definition:

```
sudo apt-get install curl -y
```

> [!NOTE]
> All other ESP-IDF prerequisites (Git, CMake, Python and so on) are installed automatically as dependencies of the EIM package.

## ESP-IDF Installation

Use the following to install EIM, the ESP-IDF Installation Manager:

```
sudo usermod -aG dialout $USER
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://dl.espressif.com/dl/eim/eim.gpg -o /etc/apt/keyrings/eim.gpg
sudo chmod 0644 /etc/apt/keyrings/eim.gpg
sudo curl -fsSL https://dl.espressif.com/dl/eim/eim.sources -o /etc/apt/sources.list.d/espressif.sources
sudo apt-get update
sudo apt-get install eim-cli -y
```

> [!NOTE]
> The script above adds your user to the `dialout` group, which grants access to the serial ports, and installs the EIM CLI. The group membership takes effect at your next login, so log out and back in (or run `newgrp dialout`) before flashing. You can install the EIM GUI (which includes the EIM CLI) using `sudo apt-get install eim -y`.

Once EIM is installed, run the following and follow the prompts to install and configure ESP-IDF:

```
eim wizard
```

> [!NOTE]
> The default ESP-IDF deployment path is `~/.espressif/<version>/esp-idf` where `<version>` is the ESP-IDF version, for example `~/.espressif/v6.1/esp-idf`.

## ESP32 Operations

### Hello World Project

To copy the Hello World example project out of the ESP-IDF tree and change to its directory, use the following:

```
mkdir -p ~/esp
cp -r ~/.espressif/v6.1/esp-idf/examples/get-started/hello_world ~/esp/
cd ~/esp/hello_world
```

> [!NOTE]
> Building inside the ESP-IDF tree works too, but it leaves the build output and `sdkconfig` inside `~/.espressif`.

### Activate ESP-IDF

To activate the ESP-IDF environment in the current shell, use the following:

```
source ~/.espressif/tools/activate_idf_v6.1.sh
```

### Set Project Target

To set the target SoC, use the following:

```
idf.py set-target esp32c6
```

### Build Project

To build an ESP-IDF project, use:

```
idf.py build
```

### Flash Firmware

To flash the firmware to an ESP32, use:

```
idf.py flash
```

> [!NOTE]
> Boards that use the SoC's built-in USB Serial/JTAG controller (e.g. most ESP32-C6 development kits) appear as `/dev/ttyACM0`, while boards with an external USB-to-UART bridge appear as `/dev/ttyUSB0`. Without `--port`, `idf.py` tries the available serial ports automatically.

### Display Device Serial Log

To connect to the ESP32 and view its serial log, use:

```
idf.py monitor --port /dev/ttyACM0
```

### Erase ESP32 Flash Memory

To erase the ESP32 flash, use the following:

```
idf.py erase-flash --port /dev/ttyACM0
```

> [!NOTE]
> ESP-IDF also provides `esptool` directly, e.g. `esptool -c esp32c6 -p /dev/ttyACM0 erase-flash`.

## References

* [ESP32](https://www.espressif.com/en/products/socs/esp32)
* [ESP-IDF](https://developer.espressif.com/tags/esp-idf/)
* [ESP-IDF Installation Manager](https://docs.espressif.com/projects/idf-im-ui/en/latest/)

<!--- Category: Devices, Tags: ESP32, ESP-IDF --->