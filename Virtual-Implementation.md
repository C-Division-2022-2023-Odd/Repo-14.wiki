# **_Bill of Materials:_**

### ELECTRICAL COMPONENTS:-

|Sl No|Part Name|Materials with which the part is made up|Description about the part|Quantity Required|Fabrication (if needed)|
|---|--------|---------|--------|------|-----|
|1|Piezoes|Quartz Crystal|Diameter = 2cm|5|---|
|2|Arduino Mega|-----|45*18 mm|1|---|
|3|Jumper Wires|-----|OD = 1.4mm|10|---|
|4|Speaker|-----|Arduino Bug|1|---|
|5|Servo Motor|------|SG 90 Pro|4|---|
|6|Transistor|---------|---------|4|---|
|7|Bread Board|--------|Diameter = 2cm|5|---|
|8|Piezoes|-----------|---------|1|---|
|9|LEDs|---------|Lamp Type|8|---|
|10|USB cable A to B|------|-----|1|---|
|11|Bluetooth serial module|-----|HC-05|1|---|
|12|IR Line track follower sensor|----|----|1|----|
|13|Resistor|----|1.0M ohm|4|---|
|14|Piezo speaker|----|----|1|----|
|15|Transistor|----|NPN BC337|1|---|
|16|Resistor|----|1K ohm|1|---|
|17|Wall adaptor power supply|----|12VDC 2A|1|----|
|18|Voltage regulator|----|5V|1|---|
|19|Capacitor ceramic|----|100 nF|1|----|
|20|Electrolytic capacitor|---|1uF/50V|1|----|
|21|Continuous rotation micro servo|----|FS90R|4|----|
|22|Breadboard half size|----|----|1|----|
|23|Heatsink|----|TO-220|1|----|
|24|Jumper wires pack|----|M/M|3|----|

### NON-ELECTRICAL COMPONENTS:-

|Sl No|Part Name|Materials with which the part is made up|Description about the part|Quantity Required|Fabrication (if needed)|
|---|--------|---------|--------|------|-----|
|1|Box|Wood|30*20 *7 cm|1|---|
|2|Sheet|Foam|8*8 *0.5 cm|4|---|
|3|Drum Sticks|-----|30cm|4|---|
|4|Tape|-----|-----|2|---|
|5|Rods|Metal|8*20 cm|6|---|
|6|Nuts and Bolts|Metal|High Load Carrying Capacity|20|---|
|7|Screw|Metal|High Load Carrying Capacity|10|---|
|8|Glue|-----------|---------|2|---|
|9|Paint|---------|Any|500 ml|---|
|9|Sound Net|---------| 30*20 *7 cm  |1|---|


# **_Circuit Diagram:_**

![WhatsApp Image 2023-01-31 at 21 20 13](https://user-images.githubusercontent.com/119618935/215818169-2105af69-7a3a-464d-9fbf-150050809904.jpg)
![WhatsApp Image 2023-02-02 at 1 26 42 PM](https://user-images.githubusercontent.com/119550033/216266691-e9fe7f9f-eec5-4f18-bdd4-ad9b87af4404.jpeg)
![WhatsApp Image 2023-02-02 at 1 26 41 PM](https://user-images.githubusercontent.com/119550033/216266839-ade47428-eac3-4ab3-b33f-4238cf5211f3.jpeg)



# **_Flowchart:_**

![Start (3)](https://user-images.githubusercontent.com/119618935/215833556-b0304a37-1274-409a-b228-4f92146ff701.jpg)
![Servo Flowchart](https://user-images.githubusercontent.com/119550033/216262053-143eb346-4726-4dfe-9f7b-22c5d3c2ef08.png)
![Piezoe Flowchart](https://user-images.githubusercontent.com/119550033/216263145-a07912fa-78a0-4c73-935e-efcfcde43e54.png)
![WhatsApp Image 2023-02-02 at 1 26 44 PM](https://user-images.githubusercontent.com/119550033/216266917-78d10ae5-e799-49a4-b255-fefc61252ed0.jpeg)





# **_3D Modeling:_**
|Sl.No.| Name | Part | Part Name |
|---|----------------------|--------------------------------------|-----------------------------|
|1| Mithun Yadav |![WhatsApp Image 2023-02-01 at 21 46 04](https://user-images.githubusercontent.com/119618935/216261432-0bf66bbc-e859-4115-aa01-62efd61f00e6.jpg)| Circuits |
|2| Kamlaksh Desai |![Screenshot (7)](https://user-images.githubusercontent.com/119618935/216261173-1f7fe0b6-6d37-4366-b0dd-8e27d49c7e68.png)| Assembly |
|3| Goli Bam |![WhatsApp Image 2023-02-01 at 21 46 05](https://user-images.githubusercontent.com/119618935/216261605-0eebcd0a-c173-4f0c-a7b0-bdc852893489.jpg)| Drum sticks |
|4| Vaibhav V.D. |![WhatsApp Image 2023-02-01 at 21 46 05](https://user-images.githubusercontent.com/119618935/216261852-9192327d-e108-4b85-8f9a-e688282fee7b.jpg)| Box |



# **_Battery Sizing:_**




Sl No. | Components | Quantity | Load Current| 
-- | -- | -- | -- | 
1 | Servo motor | 4 | 650x4 mA|
2 | Bluetooth module| 1|50 mA|
3 | Arduino Mega| 1  | 50 mA|

Total Current = Current of Servo motor + Current of bluetooth Module + Current of Arduino Mega
=2600+50+50
=2700mA

Total Current = 2700mA

Multiply by safety factor = 2700x1.2
Total current = 3120
=3.12A

Therefore we will use 5A Adapter



# **_Motor sizing:_**

ρ= 2.7 g/cm^3
r= 0.5 cm
h= 20 cm
v= πr^2h

## Volume:
v= 15.7 cm^3

## Mass:
m= v x ρ
 = 15.7 x 2.7
 = 42.39 g

## Force:
F= m x g
 = 42.39 x 9.8
 = 415.4 N

## Torque:
T= F x r
 = 415.4 x 3
 = 1246.2 N cm
 = 1.246 N m

Motor specification= Tower Pro SG90


