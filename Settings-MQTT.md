# Settings MQTT
Basic MQTT client settings. You can set broker adress, port, SSL Encryption and other settings in here.

![MQTT Settings](https://user-images.githubusercontent.com/85828505/183925542-5ea1eb78-cb96-43e6-a584-139faa35528b.png)

1. Logadata over MQTT  (implementation 12-08-2022)

|Key|Examp.Value|Values|
|--|--|--|
|Time:|"8/1/2022 9:36:41"|--|
|Device:|"Aneng V05B"|DeviceName, myDeviceName|
|Value(string):|"11.56"|Numbers, "Auto", ".OL", "EF"|
|Range:|"MΩ"|mV, V, µA, mA, A, Ω, kΩ, MΩ, nF, µF, mF , Hz, kHz, MHz, °C, °F|
|Current:|""|null, AC, DC|
|BaseValue(double):|"11560000"|Numbers|
|BaseSym:|"Ω"|SI-Base Units: V, A, Ω, F, °C, °F|
|Symbols:|""|AutoRange, BUZZ(er), DIODE, HV(HighVoltageArrow), INRUSH, MAX, MIN, REL, PEEK, TrueRMS|

[]}
Also you can select available datas for sending from app and <br>
data you can data order rearange. <br>
_Button "Values" _
![image](https://user-images.githubusercontent.com/12202733/184378132-95563efc-c672-4998-bfc6-04cc09c17844.png)

![image](https://user-images.githubusercontent.com/12202733/184377621-22334788-389a-46e8-b1a0-c73bc9008f13.png)


MQTT Dataformat: JSON Key:Value Pairs

`{"Time":"08/12/2022 16:54:11","Device":"BTDMM118","ValueS":"11.57","ValueF":11.57,"Range":"MΩ","Current":"","BaseVal":11570000,"BaseSym":"Ω","Symbols":[]}`

Note: The format of the values are in international format.

[Back to Main Page](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki)
