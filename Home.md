Paradox serial pinout:    
`[------|`    
`| TX |  TX2 of ESP32`    
`| RX |  RX2 of ESP32`    
`| GRD|  GRD of ESP32`    
`| 13V|  -> 7805 IC -> ESP32 Vin`    
`|------| `    

Using MQTT Topics are:
* domoticz/in - sending mqtt messages to Domoticz
* domoticz/out - getting mqtt messages form Domoticz (will work later on this feature)
* paradox/status - (will work later on this feature)




