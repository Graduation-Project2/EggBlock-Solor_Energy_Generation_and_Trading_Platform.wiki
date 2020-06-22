# WEB

## Trading Webpage

<pre><a href="https://graduation-project2.github.io/Energy-trading-platform/">https://graduation-project2.github.io/Energy-trading-platform/</a></pre>

## Get Trading Token API

<pre><a href="http://wiffy.io/graduation/SENInfo.php?address=0xa8973086e55536c26BF4380DD117303B86CfE5F5">http://wiffy.io/graduation/SENInfo.php?address=0x38a0D2f379943561038680b064d54d548a3B8041</a></pre>

<pre><a href="http://wiffy.io/graduation/SENInfo.php?address=0xa8973086e55536c26BF4380DD117303B86CfE5F5">http://wiffy.io/graduation/SENInfo.php?address=0xa8973086e55536c26BF4380DD117303B86CfE5F5</a></pre>

## ScreenShot
**Ethereum based energy token trading platform**<br>
<br>
<img alt="icon" src="https://user-images.githubusercontent.com/8678595/72259332-89c81c80-3653-11ea-9af8-35b51bcdfab4.png" width="45%">
<img alt="icon" src="https://user-images.githubusercontent.com/8678595/72259375-a401fa80-3653-11ea-8381-189df91cd62d.png" width="45%">
<img alt="icon" src="https://user-images.githubusercontent.com/8678595/72259396-b2e8ad00-3653-11ea-9ce6-d8d723745362.png" width="45%">

## Token Info
``` solidity
function SuperUltraPowerCoin() {
   balances[msg.sender] = 1000000000000000000000000000;       
   totalSupply = 1000000000000000000000000000;   
   name = "SolarEnergy";               
   decimals = 18;                     
   symbol = "SEN";                                
   unitsOneEthCanBuy = 10;                               
   fundsWallet = msg.sender;                         
}
```

# Android App

## ScreenShot
**Trading View App (except trading function)**<br>
<br>
빌드새로해야해서 후에 캡쳐

# Algorithm - Psudocode

## Training dataset in desktop
```
While <- no keyboard interrupt
   download server’s data.csv
   normalization dataset

   if first time of iteration:
      fix model with all data
   else
      fix model with added dataset

   predict angle with model and X[-1] value

   upload fixed data.csv to server
   sleep(900)  #15min
end while
```

## Move motor angle in raspberry
```
While <- no keyboard interrupt
   download server’s data.csv
   angle = data.csv[-1, -1]
        
   download server’s pre_angle.csv

   move_angle = angle - pre_angle[-1]
   pre_angle[len(pre)] = move_angle

   upload fixed pre_angle.csv to server
   sleep(900)  #15min
end while
```