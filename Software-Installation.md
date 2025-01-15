The RTS software currently includes software for manipulating the robot (with Epson's RC+ 7.0 software) and software for testing chips with the DAT and WIB (written in python). Your PC must have the RC+ 7.0 software and python installed. The current git repo includes the software to be used in the RC+ 7.0 application.

# Robot software
Download the repo. The project folders accessible by the EPSON software are protected such that you cannot set up a git repository in the folder, so you will need to make a new project and import the necessary files. Select new project, and make a new folder. Select 'empty project'. Select USB (if connected to RCU vis USB) or virtual robot (can be used if you are not yet connected, or for testing). Import the files named below into the new project from the git repo. Note that you need to change the file type to search for the .inc and .vis files for example.

Files to import:
* Main.prg
* RTS_tools.prg
* Calib_tools.prg (not sure)
* RTS_tools.inc
* RTSatBNL_v1.vis
* * Select all sequences to import and it will automatically create points (.pts) files used for calibration.
* robot1.pts
* * If it asks to choose a robot, select robot1.

Build the project. If you have errors related to the points files, they may be corrupt. Make a new points file within the RC+ 7.0 software and name the points by hand based on the git repo points file. 

Once the project is built correctly, you will need to teach the points to the robot. Please see the 'Robot Program' page for teaching points. 

