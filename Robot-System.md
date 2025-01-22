The RTS uses a 4-axis commercial robotic arm commonly used for automation in industry. This is programmed using the SPEL+ language which includes the basic instruction set for the robot. Computer vision tools are provided by EPSON and are integrated with the robot controller to allow the robot to inspect its environment and find objects.
The robot is equipped with custom end-of-arm tooling (EOAT) to pick and place chips, as well as manipulate sockets.
Services for the EOAT and part of the vision system are coiled around the 

## Robotic Arm
The EPSON GX8-A652SSTD SCARA robot has four axes of motion: Two joints allow motion in a horizontal 2D plane tracing a cardioid around the robot; a threaded shaft allows motion in the vertical direction; and rotation of the EOAT about the axis of the threaded shaft. 

## Vision System
The RTS is equipped with two cameras, an up-facing camera mounted to the frame, and a down-facing camera mounted to the robots

## End-of-Arm Tooling
Custom tooling is used to pick and place chips using a vacuum powered straw, and two pneumatic prongs can actuate the clamping mechanism on each of the sockets the chips are loaded into. A down facing camera is mounted to this tooling.

## Robot I/O pins
Robot has several I/O pins for control and sensing of the End-of-Arm Tooling
The I/O pins are labelled as following\
Outputs:\
```
9 - Vacuum pump relay\
10 - Vacuum solenoid valve\
11 - Socket actuator solenoid valve\
12 - Backlight for up-facing camera\
13 - Down-facing illuminator (not currently used)\
```
Inputs:\
```
8 & 9 - Complimentary outputs of the contact sensor.\
10 - Vacuum switch: 0 = Vacuum is OK, 1 = Vacuum is weak\
11 - Pressure switch: 0 = Pressure is not OK, 1 = Pressure is OK\
I/O are accessed in the code as follows\
```
These pins can be accessed as in the following examples
```
' Turn on and off the backlight
On 12
Off 12

' Check a vacuum has been made after contact and a chip can be picked up and set a boolean
If Sw(10) = 0 Then 
    isVacuumOk = True

' Alternatively robot motions can be controlled until a switch is turned on/off
Go Here -Z(23) Till Sw(8) = On Or Sw(9) = Off 'Move the hand down 23 mm until contact sensor is triggered (with redundancy)
```
 