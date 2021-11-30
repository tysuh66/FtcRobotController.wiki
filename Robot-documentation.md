# Robot documentation
This is the documentation for the robot

Our robot is a mecanum drive design. We used this design so we could easily move in all directions without having to turn as much as other robots. We have an arm the uses a linear slide and chains to pull it up and down. To get game pieces inside our linear slide arm we have built an intake. We also have a wheel that can turn the duck carousel. We are currently using the brand new Control Hub on our robot along with a Driver Hub as their more reliable and easy to mount. We have one camera which is plugged into the Control Hub's integrated USB ports. 

HOW TO CONNECT: 
```
connect to {TEAMNUMBER}-RC via wifi

open command prompt and run the following commands:

cd desktop

cd platform-tools

adb tcpip 5555
```


## Robot 1 (Bigboi)
![](https://gyazo.com/eb5c5741b6a9a16c692170a41a49c858.png | width=100)
![](https://media.discordapp.net/attachments/891812021203525675/910581067449249792/IMG_3231.jpg | width=100)
![](https://media.discordapp.net/attachments/891812021203525675/910581067101110343/IMG_3233.jpg)
![](https://media.discordapp.net/attachments/891812021203525675/910581066627174460/IMG_3234.jpg)
### Harwaremap
Controler hub:
Port Num | Motor
----- | ----------------
1 (Motor) | Front Left Motor
2 (Motor) | Back Left Motor
3 (Motor) | Front Right Motor
4 (Motor) | Back Right Motor
1 (Servo) | Arm elbow
2 (Servo) | Arm wrist

Expansion hub:
Port Num | Motor
----- | ----------------
1 (Motor) | Spin Wheel
2 (Motor) | Intake 1
3 (Motor) | Intake 2
4 (Motor) | Arm motor

### Parts list:
Amount | Part | Price | Link
----- | ----- | ----- | -----
1 | Control hub | $300.00 | [link](https://www.revrobotics.com/rev-31-1595/)
1 | Driver hub | $200.00 | [link](https://www.revrobotics.com/rev-31-1596/)
4 | NeveRest Orbital 20 Gearmotor | $33.00 | [link](https://www.andymark.com/products/neverest-orbital-20-gearmotor?quantity=1&Power%20Connector=JST-VH-2%20(am-3637b))
4 | NeveRest Classic 60 Gearmotor | $31.50 | [link](https://www.andymark.com/products/neverest-classic-60-gearmotor?quantity=1&Power%20Connector=Anderson%20Powerpole%2015A%20(am-3103))