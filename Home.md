`On Going`

Welcome to the Bluetooth-DMM-For-Windows Wiki!

# What is Bluetooth-DMM-For-Windows?

It's a Windows Software to receive data from Bluetooth Digital-Multimeter (BT-DMM)<br> additional to the are official Software packages.

|WINDOWS|ANDROID|iOS|Python|
|--|--|--|--|
|Bluetooth-DMM-For-Windows|BT-DMM|e-Bull||

## Bluetooth-DMM-For-Windows is highly configurable.<br>

***

Here are a little Overview:


### Presets for
* Autostart
* Auto-Connect
* Start App allways on Top
* Save Window-Position
* Start with activated Data-Chart
* Start with activated Analog-Display

### Settings for
* Multiple Languages, first based on Windows System-Language [Details](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Language-Support)
* Log Raw Data (for Debug)
* Auto Reconnect 
* Run on Windows-Startup
* Set CSV as Default Export (CSV, DCD)
* Enable MQTT Client
* Minimize to Tray

### Views
* Digital-Display [Picture](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Standard-view)
* Analog-Display [Picture](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Standard-view---analog)
* Chart-Display [Picture](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Standard-Chart)
* Digital & Analog & Chart [Picture](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Standard-view---analog---chart) 
### Export Data (Menue: Wheel in Chart-Display)
* Chart as DCD - File
* Measurement as [CSV - File](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Export-CSV)
* Measurement as [MQTT(JSON)](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Settings-MQTT)
### Import Data (Menue: Wheel in Chart-Display)
* Chart as DCD - File


***

# [Main Menue](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Menu) ≡
  ## [Connect to Device Menue](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Device-Picker)
  ## [View Data Chart](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Standard-Chart)
  ## [View Analog Display](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Standard-view---analog)
  ## [View Always on Top](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Device-Picker)
# [Settings Menue](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Settings) ⚙️
# [MQTT Settings Menue](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Settings) ![image](https://user-images.githubusercontent.com/12202733/184493028-671d6437-debe-4072-afed-8225eb3750ec.png)
# [Manage Device Menue](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Manage-Known-Devices)

***









First Manual Old 
***

# Main Menu

|Picture|Description|
|--|--|
| <img width="283" alt="image" src="https://user-images.githubusercontent.com/12202733/182206099-95e1bdb6-ccac-48f5-aa45-85bc98fb0516.png"> | [Connect to device](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Device-Picker) (?) |
| <img width="282" alt="image" src="https://user-images.githubusercontent.com/12202733/182205680-2afc1efb-a7b6-429c-bf0a-0b2199209856.png"> | [Data Chart](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Standard-Chart) (activated with ✔) |
|<img width="282" alt="image" src="https://user-images.githubusercontent.com/12202733/182205762-fd8ac888-3108-48c2-9bf1-120d07f98844.png"> | [Analog Display](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Standard-view---analog) (activated with ✔) |
|<img width="279" alt="image" src="https://user-images.githubusercontent.com/12202733/182205818-6d1c3c52-e7fa-46a1-9741-93fedab0e8a8.png">| Always on Top (activated with ✔) |
|<img width="280" alt="image" src="https://user-images.githubusercontent.com/12202733/182205880-bbb98820-a51b-4bae-b033-50305b900597.png"> |[About](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/About)|
|<img width="280" alt="image" src="https://user-images.githubusercontent.com/12202733/182205952-79a11c5c-1f00-44ac-886b-e797be4471e9.png">| Maker and Versions-Number |

# Settings Menu ⚙

|Picture|Description|
|--|--|
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182218876-3d9384bb-1ffb-4f28-af24-fe7cc8a22e17.png">| |
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182211685-8a33cfae-e1a2-41e5-8bda-34667fc2da75.png">| Language selector (preselected by system-language, changeable) |
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182211888-cc284d13-16da-4f6a-8612-1d98eb185624.png">|Auto connect to known devices on startup (activated with ✔). If Selected App will try to connect devices which you connected.|
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182212564-60f8cb57-8c42-44eb-8b05-c28853d4d329.png">| If Auto Connect Startup option is selected you can manage recoded devices. [Manage-Known-Devices](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Manage-Known-Devices)|
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182212624-a272f059-fa93-481b-b4e2-ef3468ac9e18.png">|Ask before connect (activated with ✔). If Seleted App will ask to connect if there is a device that available for connection that you previously connect.|
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182212680-dcae444c-c08f-4bca-8b39-2e2c790e9755.png">|Start program with activated chart (activated with ✔)If selected Data Chart will enabled on app started.|
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182212800-d5c703dd-53e6-4b48-8cc3-9228f78f0304.png">|Show Program always on top (activated with ✔) If selected App will be on top of the most apps.|
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182213086-2a89093f-0560-4754-9c69-e64c0ca84f77.png">|Start program with activated analog display (activated with ✔)|
|<img width="597" alt="image" src="https://user-images.githubusercontent.com/12202733/182219597-a342901e-9bc5-4884-a5d7-26706b1910b2.png">| Save window-position (activated with ✔) If selected app wil recognize last position and size of main window on startup|
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182213152-0297ed4c-3792-4414-b9ee-8cccd1262349.png">| |
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182213214-d4a74013-cf10-4b4e-ba90-a432a8f7cd32.png">|Generates a file in working directory for debuging (activated with ✔)|
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182213250-5e1d82d9-eeed-4d52-b561-7676ad633028.png">|Auto reconnect (activated with ✔) If selected app will reconnect the last connected device on same sension|
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182213326-92f6a9b7-5145-488b-9d8a-5d43862d9dc1.png">|Program always minimized to tray (activated with ✔)|
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182213502-99f27809-d590-4bf6-b95f-71160f4c5de2.png">|Run program on windows start (activated with ✔)|
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182213603-fc32c093-a79f-4676-91f0-c8ed2765df0c.png">|Enable configured MQTT client (activated with ✔)|
|<img width="596" alt="image" src="https://user-images.githubusercontent.com/12202733/182213660-c9028196-3b9a-4531-8b86-d577245df57b.png">|[MQTT setting dialog](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Settings-MQTT)|

# Basic Settings 

## Connect to device
* Connect to device 
  * Rename device ( -> settings/manage known devices)

## Configure views
* [Standard view](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Standard-view)
* [Standard view with Chart](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Standard-Chart)
* [Standard view with analog bargraph](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Standard-view---analog)
* [Standard view with analog bargraph and chart](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Standard-view---analog---chart)

## Configure data chart and export-data
<img width="202" alt="image" src="https://user-images.githubusercontent.com/12202733/182229489-0a023340-0317-41fb-8ab2-ec0fdb3ba0e8.png">

* Reset View (Resets data scales to apps default)
* Zoom and Fit Data (All datas will fit in chart area until zoom. Zooming enables scrool to Last value if there is new reading from DMM) 
* Clear Chart ( Clears all values in chart)
* Import Data
  * .dcd (internal graphical chart)
* Export Data
  * .dcd (internal graphical chart)
  *  [.csv](https://github.com/webspiderteam/Bluetooth-DMM-For-Windows/wiki/Export-CSV)
    * Format: Time,CurrentType,Value,Symbol,BaseVal,BaseSym(values based on main range like V, Ohm, Farad)
    * Coding: UTF8, Seperator = ","
    
# Help
  * Disable timeout on BT-DMM's
  * ...










