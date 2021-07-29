#  1] Motor sizing
## 1.1 DC motor
Assuming 
Maximum load to be lifted : 0.1kg

Weight of the Robot : 2.2kg

Total weight (m): 2.3kg

**FORCE:**

***
W= m* g = 2.3* 9.8 = 22.54N

F= coefficient of friction* W = 0.5*19.6 = 11.27N
***

**TORQUE:**

***
Tl= F* r = 2.3* 4 = 9.2 kg-cm

Total Torque (T)= Tl* FOS/2 = 9.2* 1.5/2 = 6.9kg-cm
_(We have divided the torque by 2 as we are using 2 DC motors)_

###  We require 6.9kg-cm Torque which can be achieved by DC geared motor of 15 rpm.

***


## 1.2 SERVO MOTOR
> _We are using 4 servo motors:_

For servo motor 1:

***
m=0.25kg

W= m* g = 0.25* 9.8 = 2.45N

F= coefficient of friction*W = 0.3x2.45= 0.735N

T= F* r = 0.735* 0.74= 0.543867kg-cm

###  We require  0.543867 kg-cm Torque which can be achieved by Servo motor of 650mA stall current.

***

For servo motor 2:

***

m=0.2kg

W= m* g = 0.2* 9.8= 1.96N

F=coefficient of friction*W= 0.3x1.96 = 0.588N

T= F* r = 0.588* 0.74 = 0.43512 kg-cm

###  We require 0.43512 kg-cm Torque which can be achieved by Servo motor of  650mA stall current.

***

For servo motor 3:

***

m=0.083kg

W = m* g= 0.083* 9.8 = 0.813N

F=coefficient of friction*W=0.3x0.813=0.24402N

T= F* r = 0.24402* 0.74 = 0.1806 kg-cm

###  We require 0.1806 kg-cm Torque which can be achieved by Servo motor of  650mA stall current.

***

For servo motor 4:

***

m=0.083kg

W = m* g= 0.083* 9.8 = 0.813N

F=coefficient of friction*W=0.3x0.813=0.24402N

T= F* r = 0.24402* 0.74 = 0.1806 kg-cm

###  We require 0.1806 kg-cm Torque which can be achieved by Servo motor of  650mA stall current.


##   **_Therefore, we require two 12V 15rpm DC motors and four tower pro SG-90 servo motors of 650mA stall current._**

# 2] BATTERY SIZING

> ## 2.1 BATTERY FOR ROBOT: 

|SL.NO|COMPONENTS|CAPACITY|QUANTITY|TOTAL CAPACITY|
|-----|----------|--------|--------|--------------|
|1.|Arduino UNO|12V,100mA|1|100mA|
|2.|Ultrasonic sensor|5V,8mA|1|8mA|
|3.|L239D Driver|5V,600mA|1|600mA|
|4.|LCD|5V,50mA|1|50mA|
|5.|DC Motor|12V,300mA|2|600mA|
|6.|Servo Motor|5V,650mA|4|2600mA|
|7.|RF Receiver|5V,3.5mA|1|3.5mA|

### TOTAL RATING OF BATTERY REQUIRED FOR ROBOT:
|VOLTAGE RATING|CURRENT RATING|TOTAL CURRENT RATING|
|--------------|--------------|--------------------|
|12V|700mA|700*1.2=840mA|
|5V|2611.5mA|3961.5*1.2=3133.8mA|

## We require two batteries for Robot which should run for 3 hours:
1. 12V, 2.52 Ah
2. 5V, 9.399 Ah

> ## 2.2 BATTERY FOR CONTROLLER:

|SL.NO|COMPONENTS|CAPACITY|QUANTITY|TOTAL CAPACITY|
|-----|----------|--------|--------|--------------|
|1.|Arduino UNO|12V,100mA|1|100mA|
|2.|RF Transmitter|5V,40mA|1|40mA|
|3.|Accelerometer|5V,2mA|1|2mA|
|4.|Flex Sensor|5V,0.2mA|4|0.8mA|

### TOTAL RATING OF BATTERY REQUIRED FOR CONTROLLER:
|VOLTAGE RATING|CURRENT RATING|TOTAL CURRENT RATING|
|--------------|--------------|--------------------|
|5V|42.6mA|42.8*1.2=51.36mA|
|12V|100mA|100*1.2=120mA|

## We require two batteries for controller
1. A 5V, 1.5 Ah battery that can run the controller for 30hours.
2. A 12V alkaline cell.







