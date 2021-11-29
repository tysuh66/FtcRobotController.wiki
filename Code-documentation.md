# Documentation:
This is the coding documentation for the Truckee Robotics Team.


## Bruteforce:
The brute force scripts, BruteforceRed.java and BruteforceBlue.java, use a move by time method to achieve goals. The reason why it’s called bruteforce is because it has no idea where it is or what it’s doing so it can easily go wrong.

[BruteforceBlue code](https://github.com/truckeerobotics/FtcRobotController/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/BruteforceBlue.java)

[BruteforceRed code](https://github.com/truckeerobotics/FtcRobotController/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/BruteforceRed.java)

### Functions:
calcPower
Sets the wheels on the robot to the correct power calculations for a mecanum wheel robot.
The parameters are based on a controller layout. For example, y is the left joystick y if you were driving this robot with a controller.
Parameters: double y, double x, double rx.
Usage: 
```java
//move forward
calcPower(1, 0, 0);
//move backwords
calcPower(-1, 0, 0);
//strafe left
calcPower(0, -1, 0);
//spin right
calcPower(0, 0, 1);
```

### What do these scripts do:
BruteforceRed.java will drive backwards for 0.3 seconds, strafe to the right for 2.5 seconds, turn on the spinning wheel for 3 seconds, drive backwards into the storage box for 1.5 seconds, finally all motors will be turned off. All movements are done with motors at half speed.

BruteforceBlue.java will strafe to the left  for 0.5 seconds, drive forward for 2.6 seconds, turn on the spinning wheel for 3 seconds, pause for 0.5 seconds, strafe to the left into the storage box for 1.5 seconds, and finally all motors will have power set to 0.


## Bigboi:
The big boi script: bigboi.java uses a controller to control a mecanum wheel robot. 

[Bigboi github code](https://github.com/truckeerobotics/FtcRobotController/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/Bigboi.java)

The controls are:
Left joystick y: move forward/backwards
Left joystick x: strafe left/right
Right joystick x: rotate left/right
Hold X: intake take in
Hold B: intake outputs
Left bumper: spin wheel
Right bumper: spin wheel opposite way

Control | Direction moved
----- | ----------------
Left joystick y | move forward/backwards
Left joystick x | strafe left/right
Right joystick x | rotate left/right
Hold X | intake take in
Hold B | intake outputs
Left bumper | spin wheel
Right bumper | spin wheel opposite way

There are no functions defined in this script.
