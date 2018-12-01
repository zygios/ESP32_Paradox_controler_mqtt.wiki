# Paradox serial pinout:    
![Paradox serial pinout](https://github.com/zygios/ESP32_Paradox_controler_mqtt/blob/master/Paradox_serial_pinout.JPG)    
`[-------|    `    
`| TX  |  RX2 of ESP`    
`| RX  |  TX2 of ESP`     
`| GRD |  GRD of ESP32`     
`| VCC |  `     
`[-------| `     
`I have used a cross connection to the ESP32`

# Using MQTT Topics are:
* domoticz/in - sending mqtt messages to Domoticz
* domoticz/out - getting mqtt messages form Domoticz (will work later on this feature)
* paradox/status - (will work later on this feature)

# Domoticz configuration
## Paradox status selector switch
![Domoticz_switch](https://github.com/zygios/ESP32_Paradox_controler_mqtt/blob/master/domoticz_paradox_status_switch.JPG)
## Paradox sensors in Domoticz
![Domoticz_sensors/switches](https://github.com/zygios/ESP32_Paradox_controler_mqtt/blob/master/domoticz_config_1.JPG)

## Domoticz lua script for sending message to Paradox controller
[Script Domoticz_lua_script_Paradox_status.lua](https://github.com/zygios/ESP32_Paradox_controler_mqtt/blob/master/Domoticz_lua_script_Paradox_status.lua)


