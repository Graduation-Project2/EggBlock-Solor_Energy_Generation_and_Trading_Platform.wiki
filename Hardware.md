# IoT

> OVERVIEW
<img align="left" src="https://user-images.githubusercontent.com/8678595/85253836-f7e1fc80-b499-11ea-9ef1-c0e95beefa7d.PNG" width="50%" hspace="20"> 
<img align="left" src="https://user-images.githubusercontent.com/44596480/85291401-6c865c80-b4d5-11ea-8f3f-6723825204aa.png" width="200" height="225">
<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>



> COMPONENTS
  - Solar panel: SCM 5WA/300mA/18V/240x180x23(mm) (1EA)
  - Raspberrypi: 3B+ (3EA)
  - Light sensor: GY-30 (3EA)
  - Controller: ESC1206 (2EA)
  - Battery: KB 4.5Ah/12v (2EA), AA 1.5Vbattery (8EA)(optional)
  - Stepper Motor: NEMA17/ 12V/0.4A/1.8 degree/ 280mN.m holding torque (1EA)
  - Motor driver: L298N (1EA)
  - Converter: Boost-Buck Converter-LM2577,LM2596/ input voltage:3.5V-28V/ output voltage: 1.25V-26V (1EA)
  - etc) Holder, wires, somethings for balancing.


> TOP
<p align="center"><img src="https://user-images.githubusercontent.com/44596480/85285072-32b05880-b4cb-11ea-802e-c9309c7084a3.png" width="200" height="200"></p>

- Solar panel
  - Receive electronic power with rotatation.
  - Expected power generation: 5W(Solar panel)* 3.5h(average amount of Sunshine)=17.5Wh
> MIDDLE
<p align="center"><img src="https://user-images.githubusercontent.com/44596480/85286483-b408ea80-b4cd-11ea-95a0-0187cbcfc763.png" width="200" height="150"></p>

- 3 light sensor and 2 Raspberrypi
  - Each light sensor connect to each raspberrypi(another one is located at bottom)
  - Each light sensor receive light value and tranfer it to raspberrypi
  - Each raspberrypi receive the value and send it to Server
```python 
def readIlluminance():
    i2c = smbus.SMBus(I2C_CH)
    luxBytes = i2c.read_i2c_block_data(BH1750_DEV_ADDR, CONT_H_RES_MODE, 2)
    lux = int.from_bytes(luxBytes, byteorder='big')
    i2c.close()
    return lux
```
> BOTTOM
- Solar(Controller& Battery) and Learning System
  - Controller receive power from panel, store that in battery and run raspberrypi.
  - One raspberrypi do learn, run motor as angle learned and has role of switch to tranfer power to ‘House 2’ if transaction were happened through Blockchain system.
