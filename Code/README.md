<!-- ditronix-code-index -->
## Example index

Read the chosen example’s README, configuration and source header before building or flashing. Match its board or hardware revision, dependencies, upload port and serial settings to your setup.

<!-- ditronix-code-introduction -->
Use this folder to explore the code and firmware for **AQIX**. The available folders include `Arduino`. Choose an example for your hardware, read its README, and check its dependencies and configuration before building or uploading.
<!-- /ditronix-code-introduction -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/aqix/) · [FAQ](https://docs.ditronix.net/projects/aqix/FAQ) · [Board devices](https://docs.ditronix.net/projects/aqix/Board-Devices-and-Functions) · [Board updates](https://docs.ditronix.net/projects/aqix/Updates) · [Discussions](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/discussions)
<!-- /ditronix-guide-links -->

### Getting started

| Example or folder | What it provides |
| --- | --- |
| [Arduino](Arduino/) | Standalone Arduino sketches. Open a sketch from its own folder and follow its board and library settings. |

### Firmware and reference

| Example or folder | What it provides |
| --- | --- |
| [Archived](Archived/) | Earlier examples for the named board revision. Match the hardware before flashing. |
<!-- /ditronix-code-index -->

**Board: AQIX ESP32-C6 (Air Quality Monitor IoT Weather Station) SDK**

------------

This folder contains AQIX Example Source Code.

  The purpose of the test code is to cycle through the various main functions of the board, as shown below, as part of board bring up testing.

  PlatformIO code will automatically load required libraries and configure board.   See platformio.ini for information,

  Remember!
  - Set the BOARD to ESP32-C6 DEV MODULE (or similar).
  - You may set the BAUD rate to 921600 to speed up flashing.
  - The SDK does NOT need external power to flash and will take Power from the USB 5V.
  
  This test code is OPEN SOURCE and formatted for easier viewing.  Although is is not intended for real world use, it may be freely used, or modified as needed.
  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

   Compilation Warnings
  Please ignore any compilation warnings as these currently relate to ESP32 v ESP32C3 library shortlfalls.  All should compile fine.

Other Information
[Arduino SCD4x Library](https://github.com/Sensirion/arduino-i2c-scd4x)
[Arduino Snippets](https://github.com/Sensirion/arduino-snippets)
[Sensitron BLE Gadget](https://github.com/Sensirion/arduino-ble-gadget/tree/master)
[Sensirion Embedded I2C SCD4x Driver](https://github.com/Sensirion/embedded-i2c-scd4x)

Further information can be found:

-    github.com/DitroniX
-    github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor
-    github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki
-    hackster.io/DitroniX/ibem-esp32c3-iot-battery-energy-monitor-solar-inverters-0342b1

Dave Williams | G8PUO | DitroniX 1981-2024 | ditronix.net

[Project README](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/tree/main/Code) for firmware and sketches | [Discussions](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/discussions) for questions and feedback |
| [Datasheets and information](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/tree/main/Datasheets%20and%20Information) for hardware documentation | [Issues](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/issues) for bug reports and fixes |
| [Certification](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/tree/main/Certification) for project and component records | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Project documentation](https://ditronix.github.io/projects/aqix/brochure/) · [Product brochure](https://ditronix.github.io/projects/aqix/brochure/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

<!-- codex-code-tree -->
## Code tree

```text
Code/
├── Archived/
├── Arduino/
```

This tree lists the firmware and example areas in this repository.
<!-- /codex-code-tree -->


## Firmware tree

```text
Code/
├── Archived/
├── Arduino/
```

## Reference documents

- [Board devices and functions](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/wiki/Board-Devices-and-Functions)
