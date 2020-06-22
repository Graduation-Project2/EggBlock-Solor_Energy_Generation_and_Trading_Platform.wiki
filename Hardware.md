# IOT

> OVERVIEW
<img alt="icon" src="https://user-images.githubusercontent.com/8678595/85253836-f7e1fc80-b499-11ea-9ef1-c0e95beefa7d.PNG" width="50%">

> COMPONENTS
  
> TOP
- Solar panel
  - Receive electronic power with rotatation.
  - Module: SCM 5WA/300mA/18V/240x180x23(mm)

> MIDDLE
- 3 light sensor and 2 Raspberrypi
  - Each light sensor connect to each raspberrypi(another one is located at bottom)
  - Each light sensor receive light value and tranfer it to raspberrypi
  - Each raspberrypi receive the value and send it to Server
  - Module: Raspberrypi 3B+, light sensor(GY-30)

> BOTTOM
- Solar(Controller& Battery) and Learning System
  - Controller receive power from panel, store that in battery and run raspberrypi.
  - One raspberrypi do learn, run motor as angle learned and has role of switch to tranfer power to ‘House 2’ if transaction were happened through Blockchain system.
