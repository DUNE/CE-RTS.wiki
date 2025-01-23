Software defines position of DAT board sockets for chip testing.
Each board has 18 positions for chips
* 8 LArASIC
* 8 ColdADC
* 2 ColDATA

The numbering of the sockets in the robot software is consistent with the electronics testing software. Looking at a board with the two larger ColDATA boards at the top, the LArASICs and ColdADC are numbered 1-8 from left to right and the ColDATA 1-2 in the same direction.
In the robot software, the socket positions are defined uniquely on each board, such that the LArASICs occupy sockets 01-08; the ColdADCs occupy sockets 11-18; and the ColDATAs occupy sockets 21 and 22.
Some other global points are also defined, such as the "parked" position, the camera focal point, and the four corners of the two chip tray positions used to define pallets of 90 (15x6) chips each.
<img width="766" alt="DAT_Point_Layout_20250123" src="https://github.com/user-attachments/assets/f8da9384-d2bb-4ef4-bae3-f7edbae8abf7" />


The global point positions are as followed
0 - Camera
1 - Home
2-5 - Left tray corners
6-9 - Right tray corners
10 Is currently left empty (may be used for a recovery position TBD)


101-200 are reserved for the Left DAT board sockets
201-300 are reserved for the right DAT board sockets

Global point positions for the sockets can be calculated by adding 100 (200) for the Left (Right) DAT board, then 0, 10 or 20 for LArASIC, ColdADC and ColDATA chips respectively.

### Handedness
To reach different points on each DAT board, the handedness must be set correctly. The DAT boards are defined relative to the robot (Left is the left side of the robot from the robot's perspective) and so are reversed from the direction as viewed from the chip tray side. To place chips in the left board the robot should make Right Handed movements, to place chips in the right board it should make Left Handed movements.

