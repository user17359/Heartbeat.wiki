# Gateway 👁️‍🗨️ 

Device for collecting and transmiting data from sensors. In terms of BLE gateway works both as server (for the app) and client (for the sensors)

Tested setup:
* Raspberry Pi Zero W running Raspberry Pi OS Lite
   * GPIO17 - LED for bluetooth
   * GPIO27 - LED for WiFi
   * GPIO22 - tact switch for connecting with app

App build with python3, using dependencies
* bleak
* bluez_peripheral
* typer
* gpiozero
* requests

Offered GATT profile:

* Connectivity Service (UUID: _a56f5e06-fd24-4ffe-906f-f82e916262bc_) - handles scanning for nearby sensors and remembering them
   * BLE Scan (UUID: _5fc4077d-e88f-4b5d-956b-955d30ec5899_) - read characteristic performing scan for BLE adverisments and returning resulting list in JSON
   * New Sensor (UUID: _1fe83b02-0788-4af7-9a69-af6b9e9782a7_) - write characteristic adding new sensor to the gateway connections
   * Connected Sensors (UUID: _9f03f5db-93ba-402b-951f-1c8e008b5adc_) - read characteristic providing list of connected devices
* Event Service **WIP** (UUID: _4f8ef7bf-fe20-437b-9320-89e6108c82e0_) - allows recording events and sending them to the server
* Sensor Service **WIP** (UUID: _a56f5e06-fd24-4ffe-906f-f82e916262bc_) - manages planning measurements, sending feedback to the app after they
launch
