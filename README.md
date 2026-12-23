# AQIX ESP32-C6 SCD40 SCD41 BME280 (Air Quality Monitor IoT Weather Station) SDK

<!-- ditronix-project-overview -->
AQIX combines CO₂, temperature, humidity, pressure and light sensing in a compact ESP32-C6 environmental-monitoring board.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/aqix/) · [Code docs](https://docs.ditronix.net/code/AQIX-Air-Quality-Monitor-IoT-Weather-Station/) · [FAQ](https://docs.ditronix.net/projects/aqix/FAQ) · [Board devices](https://docs.ditronix.net/projects/aqix/Board-Devices-and-Functions) · [Board updates](https://docs.ditronix.net/projects/aqix/Updates) · [Discussions](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Air quality | SCD40 or SCD41 CO₂ sensor variants. |
| Weather | BME280 temperature, humidity and pressure sensor. |
| Light | Ambient light sensor. |
| Connectivity | ESP32-C6 wireless MCU and USB-C development interface. |
| Expansion | OneWire, I²C display/sensor connections and a FET output. |
<!-- /ditronix-project-at-a-glance -->

**Supporting STEM Electronic Internet of Things & Home Automation Technology for Smart Energy Monitoring**



**New updated STEM Board for March 2026**


**New version of AQIX released**

![AQIX ESP32-C6](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/blob/main/Datasheets%20and%20Information/AQIX%20Features.png)

## **Purchase**

Check the DitroniX website for AQIX boards, kit options and compatible accessories. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

or this board will be added to eBay once in stock.

## Updates

-   26-03-08 - Preproduction boards test complete.  Production in process.  
-   26-03-02 - Preproduction boards in test.
-   26-02-15 - AQIX ESP32-C6 In Beta Development 
-   26-02-15 - Project Update Launched
-   24-09-24 - Original AQIX ESP32-C3 Version


**High Precision Digital Environmental Monitor Sensors.**

The board has TWO Variants

-   AQIX SCD40
-   AQIX SCD41

**Features**


High Precision Digital Environmental Monitor Sensors.

The **AQIX** board offers the following main features:

-   **Espressif ESP32-C6**
    -   WiFi, Bluetooth, Zigbee and Thread
-   **Sensirion SCD40 or SCD41**
    -   High Accuracy CO2 Sensor
    -   [SCD40](https://sensirion.com/products/catalog/SCD40)  – 400 to 2000 ppm, Accuracy ±50.0 ppm ±5.0 %m.v (Home)
    -   [SCD41](https://sensirion.com/products/catalog/SCD41)  – 400 to 5000 ppm, Accuracy ±50.0 ppm ±2.5 %m.v (Home, Office, Industry)
-   **Bosch BME280**
    -   High Precision Barometric Pressure, Relative Humidity and Temperature
    -   **Barometric Pressure** 300…1100 hPa (millibar)
        – Accuracy ±0.25%
        – which is equivalent to 1m at 400m height change
        – RMS Noise 0.2 Pa
        – which is equivalent to 1.7 cm
        – **Temperature** -40 to 85°C
        – Temperature coefficient offset ±1.5Pa/K.
        – which is equivalent to ±12.6cm at 1 °C temperature change
        – **Humidity**
        – 0 to 100 %
        – Accuracy tolerance ±3% relative humidity
        – Hysteresis ≤2% relative humidity
-   **Ambient Light Sensor**
    -   SFH2440, providing spectral sensitivity adapted to human eye sensitivity
    -   Std. Light A; T = 2856 K Minimum 7 nA/lx
    -   Spectral range of sensitivity λ10% typically 400 to 690 nm
    -   Wavelength of max sensitivity λS max typically 620 nm
    -   ESP32-C6 ADC provides light voltage reading
-   **EEPROM P24C64C**
    -   64Kbit storage
    -   AT24C64 64Kbit
    -   On-board Data Logging
    -   On-board Parameters
    -   Firmware setup user parameters and configuration
-   **USB C**
    -   With UART for easy programming and development
    -   Board powering during development or use.
    -   Type C USB Connector
    -   CH340K USB UART 2Mbps Transceiver
    -   Easy programming. Select ‘ESP32C3 Dev Module’
    -   BAUD rate up to 921600 to speed up Flashing
    -   Serial Monitoring Debug and Remote Logging
    -   Power Can Be Taken from USB 5V (when Flashing).
-   **FET Output**
    -   External Relay or Sounder.
    -   GPIO or PWM
-   **OneWire (Dallas) Interface**
    -   External Sensors such as Soil Temperature Probe (DS18S20)
    -   Dallas OneWire Interface for External Temperatures
-   **I2C Interface Display**
    -   OLED Display
    -   PCB 4 Pin Header Connector
-   **I2C Interface Sensors**
    -   External Sensors such as Soil Monitoring
    -   PCB 4 Pin Header Connector
-   **Buttons**
    -   Reset
    -   User (Program or GP9 Detect)
-   **Battery Voltage Monitor**
    -   ESP32-C6 ADC provides battery voltage reading
-   **3V3 LDO**
    -   AMS1117 LDO allowing use of external DC input 4.5V to 15V
-   **LED**
    -   RGB, Ext DC LED
-   **Compact Design and Easy to Use**
    -   Board Size63 x 51mm
    -   4 x M3 mounting holes
    -   Operating Ambient Temperature -10 to +60 °
    -   Optional Conformal Coating – on request.
    -   Designed to fit into a Waterproof Clear Cover Enclosure

Power can be via external 5 to 15V DC, or using a CR123A 3V Lithium battery. CR123A Battery is not a rechargeable.

This board could also be powered from a Solar Panel.


**AQIX Flexibility:**

AQIX is a compact, self-contained CO2 Air Quality Sensor with the addition of a range of Barometric Weather Sensors.

Based on the new Espressif ESP32-C6 Mini, which has both Wi-Fi and BT, the AQIX SDK board is provided with onboard Battery Holder or External DC Input.

Interface for programming, and development, is thought a standard Type C USB, into the onboard UART and ESP32-C6, so making development and use, completely self-contained.

Using the provided I2C interface, an OLED display can be plugged directly into the board, if required, for local monitoring and status information.

Opensource AQIX Firmware is provided on our GitHub, using the standard PlatformIO platform. This monitors Barometric Pressure, Temperature, Humidity, Light Level and CO2 Air Quality information, which can then be sent to your Home Automation, or cloud service, via provided MQTT or Domoticz etc., as standard.

**Original AQIX ESP32-C3**

The AQIX SDK is a natural iteration of the original popular [CWX (Compact Weather Station).](https://github.com/DitroniX/CWX-Compact-Weather-Station)

Compare the New CO2 Air Quality and Compact Weather Monitor SDK
![Display-Type-B](https://github.com/DitroniX/DitroniX/blob/main/Files/DitroniX.net%20AQIX%20Air%20Quality%20CO2%20%20and%20CWX%20Weather%20Monitors%20Overview.png?raw=true)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/wiki) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

<!-- codex-root-tree -->
## Firmware and code tree

```text
Code/
├── Archived/
├── Arduino/
```

See `Code/` for the complete firmware and example sources.
<!-- /codex-root-tree -->
