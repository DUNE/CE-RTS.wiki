Here is documentation for the code used to pilot the robot, this includes the manipulator, the end-of-arm-tooling, and the vision system. 

# Robot Manager
The robot manager is a useful tool to get started working with the robot. You can find the robot manager in the top bar of the RC+ 7.0 software. Within the robot manager, you can turn the motors on and off, make manual movements to the robots positions, and teach robot points. Points are saved in the robot, such that it can return to the exact position from anywhere else. To use the RTS robot program, you will need to teach the robot a number of points. First, make a new points file in RC+ for your site called `points_{SITENAME}.pts`.

You can start by making a 'Park' or `P_Home` position to test the robots movement. You can open the robot manager by clicking the first small robot arm icon in the tool bar at the top of the screen, it should be next to the grayed out stop button. In the first tab for `Control Panel`, turn the motors on and make sure the robot is in low power mode. Then, go to the second tab named `Jog & Teach`. In the Jog & Teach panel there are buttons to drive the robot around either through world coordinates (X, Y, Z, U) or joint coordinates (J1, J2, J3, J4), or other user defined coordinates. The current position is also indicated in the top right in world, local or pulse coordinates, where the pulses are the pulses sent to the motors to move the different joints. Also note the arm handedness is displayed. The `Jog Distance` gives you control over whether the robot will move continuously or in small increments which is useful for precisely steering the arm around.

Set the robot speed to `Low` and move the arm to some point clear of any collisions, like above the camera or trays but where you can easily access the camera. At the bottom of the page use the Teach section to teach `P1` in `points_{SITENAME}.pts` and name it `P_Home`. Now move the robot elsewhere. Open the command window (The `>` in a box next to the robot manager on the tool bar), type `LoadPoints points_{SITENAME}.pts` and then type 'Jump P_Home'. The robot will lift the end of arm tooling up and then move to the park position. You can also use 'Move P_Home' which will not lift up the end of arm tooling, but Jump is safer so that it is away from any equipment while moving. The Z height of the jump can also be defined or limited.

The different motion commands are
* Jump - First ascends in Z before moving in (X, Y, U) and descending in Z to the defined point.
* Go - Move each of the joints simultaneously till to the defined points coordinates. Path is generally unpredictable.
* Move - Move in a straight line to the defined point with a constant tool velocity. More predictable than Go and so preferred, though cannot perform some motions.
* Arc/Arc3 - Moves in a circular motion to the defined point, interpolating with some midpoint.

For now we will be moving the robot at low speeds and accelerations, these can be set in the command window with
```
Accel 1, 1
Speed 1
```

# RTS points
You should define points based on where the camera is centered on point. There is an offset set within the RTS software to account for the offset of the camera and the end-of-arm tooling stinger. You may have to adjust this yourself. NOTE: The EOAT should be oriented such that the stinger is closer to the robot and camera farther away. Otherwise you may run into issues defining the farthest tray positions as it reaches the edge of the robots movement. 
* Chip trays: The RC+ 7.0 software has a useful tool called Palette, that allows you to define a chip tray such that the robot knows each position on a chip. You will need to teach each corner of the chip tray, these are named in ??? as ???. 
* Sockets: Define the socket positions. (what is the z offset supposed to be??)
* Camera up: This is where the upward-facing camera can take a picture of a chip held by the end-of-arm tooling. 

# I/0 Pins
There are many input and output pins used for the RTS. You can view their status by clicking on the I/0 tab of the RC+ software. Below is a list of the pins and their definitions.\
Outputs:
```
9 - Vacuum pump relay
10 - Vacuum solenoid valve
11 - Socket actuator solenoid valve
12 - Backlight for up-facing camera
13 - Down-facing illuminator (not currently used)
```
Inputs:
```
8 & 9 - Complimentary outputs of the contact sensor
10 - Vacuum switch: 0 = Vacuum is OK, 1 = Vacuum is weak
11 - Pressure switch: 0 = Pressure is not OK, 1 = Pressure is OK
I/O are accessed in the code as follows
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
 

# Helpful functions to get started
You may need to test certain functions to ensure the points are defined correctly before running a full test of the software. Here are a few key functions that you can use to test the functions of the RTS software.
* Jump/Move: Jump moves the robot safely by first pulling up the end of arm tooling. Move will not move the end of arm tooling up before moving.
* JumpToTray: after defining a tray, you can use JumpToTray to jump to a specific chip position
* PumpOn/Off: To start working with the endo-of-arm tooling, you need to do PumpOn first to get the pressure right, before using the vacuum or compressed air. you can use 
* VacuumValveOn/Off: Will turn the vacuum on/off to pickup/drop chips
* PlungerOn/Off: Will turn on/off the plunger that opens the sockets in order to pickup/place chips. Two rods will come out that can open/close the socket. 
* PlaceChipInSocket/PickupChipFromSocket: Start with chip in tray and pickup from socket. This requires the camera calibration to be working properly before you can place chips using this function. 
* Pickup: Moves down until there is contact, turns plunger on, turns vacuum on, moves up to take out chip, turns plunger off
* PickupFrom Tray/PlaceinTray

# Vision sequences and calibration
The RTS includes two cameras, the upward-facing camera located between the robot arm base and the chip trays, and the downward-facing camera connected to the EOAT. The upward-facing camera is used to adjust the position of chips for smooth placement in the trays and sockets, and to check the pins on the chips. The downward-facing camera is used to take pictures of chips which are then used to analyze the chip serial number. Vision sequences are defined for certain tasks for each robot, and identify different shapes and objects in the camera's field of view. For example, `Stinger_Find` is used with the upward-facing camera to find the position of the stinger on the EOAT. Calibrations are used to convert the camera pixels to millimeters in the robot units. 

In order to use the cameras, you will first need to calibrate each camera.
* Find the focal point of the camera: Move a chip with the EOAT above the upward-facing camera. Adjust the height and/or the camera focus until the chip and pins are in focus. Teach this height and position as `P_Camera`. Place the chip back down.
* Copy sequence and calibration: Copy the `Stinger_Find` sequence and `UF_Calib_Stinger` calibration, renaming them to something specific to your site. In your copy of `UF_Calib_Stinger`, in the sequence tab select the name of your copy of `Stinger_Find`.
* Calibrate the camera: Move the EOAT to the `P_Camera` position. In your copy of `Stinger_Find`, select 'reteach points' so that the model corresponds to the position of your camera and EOAT stinger. Do the same with your copy of `UF_Calib_Stinger`. Then run your copy of `UF_Calib_Stinger` calibration. This will move the EOAT small amounts, running your copy of `Stinger_Find` over and over again, to correlate the robot millimeter units to the camera pixels. 

If this is successful, you will be able to run vision sequences and receive results in millimeters rather than pixels. 

# Getting started teaching points - Work in Progress!
Before beginning this process, make a copy of the site_example.csv file in the repository and change the path defined as `SITE_FILE` in `SiteSelection.inc`. This should be the only hardcoded value but is unfortunately unavoidable if you want to properly set all of the correct site specific values from a file when running programs in RC+ not through the command line.

In the `site.csv` file put change the paths listed is REPO_DIR, PROJ_DIR and RTS_DATA to the directory where your repository where the site.csv lives, the path of the robot software project which should be something like `C:\EpsonRC70\Projects\...\RTS_Robot` (you could have directly cloned the repo here or copied the robot specific directory over), and the location you would like the files relating to the vision routines and chip operations to be stored.
Once this is done, you will need to run the SelectSite function in the RC+ command window, you will get a warning about the offsets not being correctly set as they are all 0. - we will do that now.

There are several helpful functions and vision sequences to use which can use to teach the points needed for the different functions. You will first need a points file in the project called `points_{SITE}.pts` (replacing `{SITE}` with your institution like MSU or BNL). In the robot manager you can use the jog and teach tab to steer the arm around and define known points.
There are two points we can use to determine the offsets between the defined points when the vacuum straw or `stinger` is in position at the point, and the position of the robot where the defined point is centered in the focal plane of the down facing camera. Note, we actually will define the points as 10 mm above the chip or features we are trying to find as to avoid collisions.
To do this, we can define two points in which the camera is focused on some static feature of the RTS in two orientations. A useful point for this is the screw in the center of the tray shelf, as this is also roughly the same diameter as the stinger which will become useful.
We can define points P10 and P11 as these are otherwise unused as `PScrewDFBack` and `PScrewDFFront` in which the screw is in the centre of the image for the orientation of the EOAT where the camera is (when viewed from the front of the system) at the back and front of the hand respectively at 180 degrees to eachother.

Once these two points are taught, the `SetSiteValues` function will use the midpoint of these points to find the position when the stinger is aligned above the screw, before moving the tool down in the Z direction until the contact sensor is engaged. This will then be used to find the difference in the EOAT height in Z between the point of focus and the point of contact. These values will automatically be stored in the `site.csv` file defined in `SiteSelection.inc`

Once this is done, this will make it easier for us to align and teach the other necessary points for the operation of the RTS, and make use of some helper functions which will keep track of the offsets of the camera image with respect to the stinger for different rotations of the EOAT.
`MoveFromPointToImage(Angle, RotateFirst)` and `MoveFromImageToPoint(Angle, RotateFirst)` will allow you to do these movements easily, as well as incorporating any rotation of the hand when moving to the camera focused position.
