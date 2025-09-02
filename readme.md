# Integrating Neato Botvac D75 (Non-WIFI) with Home Assistant via ESPHome

Inspired by the following repositories:
- Stefan Stadlberger - [botvac-wifi](https://github.com/sstadlberger/botvac-wifi)
- Guillaume Rischard - [Neato Non Wifi Series Connect to Home Assistant](https://github.com/grischard/NeatoNonWifiSeriesHomeAssistant)

I used ESP-12F module with ESP8266 NodeMCU, but any ESPHome-compatible module can be used.
Upload the [ESPHome](https://esphome.io/guides/getting_started_hassio/) firmware to the ESP module
and make sure it can connect to WiFi and Home Assistant before soldering module to Neato Botvac.

## ESP12-F pinout and Minimal Setup
![ESP-12F](img/ESP-12F_connection.png)

## Connection to Neato Botvac
- Location of Neato UART connector ![Neato Serial Connector Location](img/Neato_UART_connector_location.png)
- Pinout of Neato UART connector ![Neato Serial Connector Pinout](img/pins.jpg)

## Connection scheme
- TX Neato --> RXD0/GPIO3 pin NodeMCU
- RX Neato --> TXD0/GPIO1 pin NodeMCU
- 3,3V Neato --> EN, GPIO2, GPIO0, VCC pins NodeMCU
- GND Neato --> GPIO15, GND pins NodeMCU 

Example ESPHome YAML configuration - [Neato_D75.yaml](src/Neato_D75.yaml)

## Available Sensors and Controls
You will get following controls in Home Assistant:
- Clean House - Start cleaning
- Clean Spot - Start spot cleaning
- Stop - Stop cleaning
- Locate - The vacuum will emit a sound signal
- Set Time - Synchronize the vacuum's internal clock with Home Assistant

![Neato D75 Home Assistant](img/Neato_D75_Home_Assistant.png)

## Hibernate Mode Handling
Neato Botvac may not enter hibernate mode if the ESP module communicates with it periodically.
To address this, a hibernate timer is implemented in ESPHome, which puts the Neato into hibernate
mode after 2.5 minutes in the Idle/Docked state.

## Battery Error Workaround
A workaround is implemented for the error: "Please open my dirt bin & push switch down to ON."
This error may occur when Neato Botvac incorrectly marks the battery as failed.
It typically happens with older batteries when they are almost fully charged. During the charging cycle, 
the voltage on battery rises relatively quickly, which causes the charging controller to interpret this 
as a fault and stop the charging process.
The ESP microcontroller detects the battery failure status, sends command "SetFuelGauge 100"
indicating that the battery is fully charged, then restarts Neato Botvac to clear the error.
