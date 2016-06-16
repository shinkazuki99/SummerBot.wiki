# OI

The OI class controls operator inputs by using two controllers.
It uses Objects to represent each Controller, and Objects for each individual button.
The analog sticks are accessed by getting the axis tied to the analog stick.

[Link to OI Code page] (../blob/master/src/org/usfirst/frc/team6171/robot/OI.java)

## Joysticks

 ```java
 Joystick drive = new Joystick(0);
 ```
The Joystick object requires a port parameter which selects the controller that is plugged in.

### Joystick Buttons

 ```java 
JoystickButton a = new JoystickButton(drive,0);
A.get();
 ```

The Joystick button object can check if a button is pressed. The port selects a button from a controller.

### Methods associated with Joysticks

 ```java
 drive.
 ```