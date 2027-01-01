~~~

HVAC System Monitor, Serial Monitor output...

ESP-Now Inside Node  --Blower on/off run time, "On" caught,  Off alert 
flag received, cue to send LoRa wake on radio preamble:

16:25:30.981 -> HVAC System Monitor - ESP_NOW_Receiver + LoRa WOR
16:25:30.981 -> with SX1262 rxDutyCycle
16:25:30.981 -> 
16:25:30.981 -> 
16:25:30.981 -> Build: Jan  1 2027 16:25:10
16:25:30.981 -> 
16:25:31.060 -> Connecting to R2D2......
16:25:34.078 -> WiFi Infrastructure Connected | IP: 192.168.10.154 | CH: 11 | RSSI: -36 dBm
16:25:34.078 -> STA MAC: 1C:DB:D4:85:6E:9C
16:25:34.078 -> SoftAP MAC: 1E:DB:D4:85:6E:9C
16:25:35.567 -> [SX126x] Initializing Hub Tx... success!
16:25:35.695 -> Waiting for first valid NTP timestamp
16:25:35.695 -> NTP Synchronized.
16:25:35.695 -> Inside BME280 sensor initialized.
16:25:35.695 -> FS init: ok
16:25:35.727 -> Reset reason logged: 01/01/2027 16:25:25 , Unknown
16:25:35.727 -> LittleFS opened!
16:25:35.727 -> ESP-NOW init OK
16:25:35.727 -> sizeof(BlowerData)=10  sizeof(AlertFlag)=2  sizeof(BME280Data)=13
16:25:35.727 -> Blower node bound OK
16:25:35.727 -> BME280 node bound OK
16:25:35.727 -> Receiver listening... Setup complete.
17:04:01.460 -> 
17:04:01.460 -> >>> processIncomingPacket: len=10  type=2  sizeof(BlowerData)=10
17:04:01.460 -> 
17:04:01.460 -> [Radio Link] Blower Update Caught -> State: ON  Elapsed: 6.00 min  Daily(blower-side): 142.48 min
17:04:01.460 -> [Cycle] #1 started. Coast (hold) before this cycle: 0.0 min
17:05:36.858 -> 
17:05:36.858 -> >>> processIncomingPacket: len=10  type=2  sizeof(BlowerData)=10
17:05:36.858 -> 
17:05:36.858 -> [Radio Link] Blower Update Caught -> State: OFF  Elapsed: 1.58 min  Daily(blower-side): 144.07 min
17:05:36.858 -> [Cycle] #1 complete. ON: 1.58 min  Avg cycle today: 1.58 min
17:05:36.858 -> [LoRa] Sending 5200-symbol WOR preamble + 1-byte payload...
17:05:37.377 -> 
17:05:37.377 -> >>> processIncomingPacket: len=2  type=1  sizeof(BlowerData)=10
17:05:37.377 -> 
17:05:37.377 -> [Radio Link] AlertFlag received: TRUE
17:05:40.946 -> [Radio Link] BME280 Update -> Temp: 75.95 F  Hum: 35.7%  Pres: 30.1404 inHg
17:05:41.011 -> 
17:05:41.011 -> >>> processIncomingPacket: len=2  type=1  sizeof(BlowerData)=10
17:05:41.011 -> 
17:05:41.011 -> [Radio Link] AlertFlag received: TRUE
17:05:42.211 -> [LoRa] WOR packet sent OK
17:05:47.485 -> 
17:05:47.485 -> >>> processIncomingPacket: len=13  type=0  sizeof(BlowerData)=10
17:05:47.485 -> 
17:05:47.485 -> [Radio Link] BME280 Update -> Temp: 75.95 F  Hum: 35.7%  Pres: 30.1405 inHg
17:05:47.712 -> [BME280 Inside] Temp: 72.34 °F  Hum: 31.68 %  Pres: 29.2685 inHg
17:05:47.712 -> [Pressure] Outside: 31.0060 inHg | Inside: 30.1148 inHg | Diff(out-in): 0.8719 inHg
17:05:47.744 -> 
17:05:47.744 -> [HTTP] Target: https://script.google.com/macros/Deployment ID/exec?lastUpdate=01%2F01%2F2027+17%3A05%3A48&outsideTemp=75.95&insideTemp=72.34&insideHumidity=31.68&thermostat=75.00&elapsedMinutes=1.58&dailyTotalMinutes=1.58&outsidePressure=31.0060&insidePressure=30.1148&pressureDiff=0.8719&cyclesToday=1&coastMinutes=0.0&avgCycleMinutes=1.58
17:05:49.523 -> 
17:05:49.523 -> >>> processIncomingPacket: len=2  type=1  sizeof(BlowerData)=10
17:05:49.523 -> 
17:05:49.523 -> [Radio Link] AlertFlag received: TRUE
17:05:51.141 -> [HTTP] Status Code: 200
17:05:51.141 -> [HTTP] Response: ["01/01/2027 17:05:48",75.95,72.34,31.68,75,1.58,1.58,31.006,30.1148,0.8719,1,0,1.58]

_____________________________________________________________________

BME280 Outside Node  --LoRa Wake on Radio received:

17:05:40.106 -> HVAC System Monitor - BME280_Outside_Node + LoRa WOR
17:05:40.106 -> with SX1262 rxDutyCycle
17:05:40.106 -> 
17:05:40.106 -> 
17:05:40.106 -> [RESET] Reason: Deep sleep wake (normal WOR) (code 8)
17:05:40.106 -> [RESET] wakeCount at boot: 0, resetEventCount: 1
17:05:40.106 -> [WAKE] EXT0 Triggered by GPIO 16 (RTC Level: 1)
17:05:40.106 -> [WOR] Warm Boot active. SX1262 IRQ: 0x0004
17:05:40.915 -> BME280 -> Temp: 75.95 F  Hum: 35.69 %  Pres: 1020.6706 hPa
17:05:40.946 -> [ESP-NOW] Send to hub: OK
17:05:41.011 -> [ESP-NOW] Sent alertFlag: TRUE
17:05:41.078 -> Entering Deep Sleep with RxDutyCycle armed...

