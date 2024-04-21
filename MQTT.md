Yoto uses MQTT for certain data.  

A status update looks like:

`{"status":{"battery":4174,"powerCaps":"0x02","batteryLevel":100,"batteryTemp":0,"batteryData":"0:0:0","batteryLevelRaw":100,"free":3875896,"freeDMA":100298,"free32":100638,"upTime":130228,"utcTime":1713713466,"aliveTime":4103240,"qiOtp":0,"nightlightMode":"0x194a55","temp":"notSupported"}}`



Event update:

`{"repeatAll":false,"volume":8,"volumeMax":16,"cardId":"none","playbackStatus":"stopped","streaming":false,"playbackWait":false,"sleepTimerActive":false,"eventUtc":1713713613}`

Response update:

`{"status":{"status":"OK","req_body":"{\"\":\"\",\"requestId\":\"2089e62b-9603-466e-9e91-c05d435de954\"}"}}`