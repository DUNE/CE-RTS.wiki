The RTS software currently includes software for manipulating the robot (with Epson's RC+ 7.0 software) and software for testing chips with the DAT and WIB (written in python). Your PC must have the RC+ 7.0 software and python installed. The current git repo includes the software to be used in the RC+ 7.0 application.

# Robot software
* Clone the git repo to the local computer
* Checkout the appropriate branch
    * For example, the branch XN_BNL: git checkout remotes/origin/XN_BNL
* Go to the Epson project folder in finder (C:\EPSONRC70\projects). Make a new folder, with the same name as the .sprj file. Using the same name is REQUIRED. 
    * For this example, for branch XN_BNL, the file is RTSatBNL.sprj, so our folder is called RTSatBNL
* Copy ALL files from the git repo folder with the robot code (whichever folder has the .sprj file to the folder you just created in the Epson directory
    * For this example, the folder with .sprj is within the RTSatBNL folder
* Open the RC software, click 'Open Existing Project', and select the project with the same name as the folder you created.
    * For this example, that is XN_BNL.
* Resolve Camera Configuration: for now, pick 'Copy project camera configuration to system camera configuration'.
* Connect to your RCU (USB or ethernet).
* Setup your cameras:
    * Go to Setup->System Configuration
    * Select the Vision tab on the left and then General
    * Click on 'Add' on the right, and select 'Search for a camera'
    * The 2 cameras for your setup should show up, and you should be able to add them. Then you can open the vision sequence to test, using the camera icon on the top bar of the RC software.

Once the project is built correctly, you will need to teach the points to the robot. Please see the 'Robot Program' page for teaching points. 

