Welcome to the SummerBot wiki!
Information regarding robot, including controls.
****
#Controllers

## Drive Controller

Controls the robot Drivetrain, used by the Driver position.

### Drive Controller Input 

| Control input | Robot output |
| ------------- | ------------ |
|        A      | Switches Drive mode between Tank and Arcade. |
|    RB + LB    | Activates slow mode when both pressed. |
|    RT + LT    | Activates boost mode |
| Left Joystick | Controls left side in Tank, forward/backwards in Arcade |
| Right Joystick  | Controls right side in Tank, turning in Arcade |

### Drive Controller Output
 The Controller vibrates when switching between modes, using a long vibrate when switching to Tank, and a short vibration when switching to Arcade.

### Drive Modes

| Mode | Style |
| ---- | ----- |
| Tank |   Control of both axis    |
| Arcade |   Video Game style contollers  |

## Manipulator Controller

Controls the shooter, used by the Gunner.

### Manipulator Controller input.

| Control input | Robot output |
| ------------- | ------------ |
|        A      |  __Emergency Stop__ Stops the Flywheels immediately |
|        X      | Sets the Flywheel to Intake mode |
|        B      | Sets the Flywheel to Shooting mode |
|        Y      | Sets the Manipulator to on/off     |
|     LB    | Activates manual control of Winch |
| Left Joystick | Controls winch position in Manual mode |
|      D - PAD  | Sets Winch to Set points               | 

### Manipulator Controller output.

The Controller vibrates while the Piston is Extended.

### Shooter Modes

| Mode | Action |
| ---- | ------ |
| Intake | Sets the flywheels to bring balls in |
| Shooting | Sets the flywheel to project balls out |

### D - PAD Setpoints

| D - PAD angle | Robot Setpoint | 
| ------------- | -------------- |
|   UP Degrees   | Sets Winch to 30 degrees |
|  Right Degrees | Sets Winch to 0 degrees |
|  Down Degrees  | Sets Winch to -15 degrees |
|  Left Degrees  | Sets Winch to  47 degrees |

