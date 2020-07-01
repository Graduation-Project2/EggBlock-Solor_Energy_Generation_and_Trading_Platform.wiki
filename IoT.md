
> OVERVIEW
<img align="left" src="https://user-images.githubusercontent.com/8678595/85253836-f7e1fc80-b499-11ea-9ef1-c0e95beefa7d.PNG" width="50%" hspace="20"> 
<img align="left" src="https://user-images.githubusercontent.com/44596480/85291401-6c865c80-b4d5-11ea-8f3f-6723825204aa.png" width="200" height="225">
<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>



> COMPONENTS
  - Solar panel: SCM 5WA/300mA/18V/240x180x23(mm) (1EA)
  - Raspberrypi: 3B+ (3EA)
  - Light sensor: GY-30 (3EA)
  - Controller: ESC1206 (2EA)
  - Battery: KB 4.5Ah/12v (2EA), AA 1.5Vbattery (8EA)(optional)
  - Stepper Motor: NEMA17/ 12V/0.4A/1.8 degree/ 280mN.m holding torque (1EA)
  - Motor driver: L298N (1EA)
  - Converter: Boost-Buck Converter-LM2577,LM2596/ input voltage:3.5V-28V/ output voltage: 1.25V-26V (1EA)
  - etc) Holder, wires, somethings for balancing.<br/><br/><br/>


> TOP
<img align="left" src="https://user-images.githubusercontent.com/44596480/85285072-32b05880-b4cb-11ea-802e-c9309c7084a3.png" width="40%" height="180" hspace="20"> 
<img align="left" src="https://user-images.githubusercontent.com/44596480/85372829-5e841a80-b56d-11ea-9271-7a3b2c6fdf9a.png" width="200" height="180">
<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>


- Solar panel
  - Receive electronic power with rotatation.
  - Expected power generation: 5W(Solar panel)* 3.5h(average amount of Sunshine)=17.5Wh<br/><br/><br/>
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
<br/><br/><br/>
> BOTTOM(Main part)
<p align="center"><img src="https://user-images.githubusercontent.com/44596480/85307448-e2e18980-b4ea-11ea-8bac-9021a1699881.png" width="350" height="200"></p>

- There are 3 parts as function.
  - Solar system: controller receive solar energy from solar panel, store it to battery and tranfer energy to raspberrypi( it is neccessary to step-down voltage using converter because output voltage (12V) lead to burn off the raspberrypi)
  - Transaction system: if provider confirm to transaction with consumer, raspberrypi start to transfer energy to consumer until time(calculated as amount of token) in our blockchain

  - Learning & motor control system: raspberrypi read each of light sensor and do reinforcement learning, then result angle value is transferred to stepper motor through motor driver. 
```python
def fit_model():
    read_data()
    X = df.iloc[:,0:-1]
    Y = df["Angle"]

    lm.fit(X, Y)
        
    accuracy = lm.score(X, Y)
    print(accuracy)
    
    return lm

def angle(value):
    lm = fit_model()
    
    X = df.iloc[-1 ,0:-1]
    predict = lm.predict([X])
    if (predict - value >= 45 || value - predict >= 45):
        df.iloc[-1, -1] = lm.predict([X])
    else:
        df.iloc[-1, -1] = value
```

 
