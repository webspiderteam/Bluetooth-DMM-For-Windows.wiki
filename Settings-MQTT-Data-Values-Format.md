# MQTT Data Selection ![image](https://user-images.githubusercontent.com/12202733/184493028-671d6437-debe-4072-afed-8225eb3750ec.png)

![image](https://user-images.githubusercontent.com/12202733/184499745-b6e20d20-83a3-41c5-bf7a-51317af40d09.png)

1. Logdata over MQTT  (implementation 12-08-2022)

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


Also you can select available datas for sending from app and you can data order rearange. <br>


MQTT Dataformat: JSON Key:Value Pairs

`{"Time":"08/12/2022 16:54:11","Device":"BTDMM118","ValueS":"11.57","ValueF":11.57,"Range":"MΩ","Current":"","BaseVal":11570000,"BaseSym":"Ω","Symbols":[]}`

Note: The format of the values are in international format.


[Back to Main Page](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki)