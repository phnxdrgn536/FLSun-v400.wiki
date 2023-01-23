Bed leveling (sometimes also referred to as "bed tramming") is critical to getting high quality prints. If a bed is not properly "leveled" it can lead to poor bed adhesion, "warping", and subtle problems throughout the print. This document serves as a guide to performing bed leveling in Klipper.

It's important to understand the goal of bed leveling. If the printer is commanded to a position X0 Y0 Z10 during a print, then the goal is for the printer's nozzle to be exactly 10mm from the printer's bed. Further, should the printer then be commanded to a position of X50 Z10 the goal is for the nozzle to maintain an exact distance of 10mm from the bed during that entire horizontal move.

In order to get good quality prints the printer should be calibrated so that Z distances are accurate to within about 25 microns (.025mm). This is a small distance - significantly smaller than the width of a typical human hair. This scale can not be measured "by eye". Subtle effects (such as heat expansion) impact measurements at this scale. The secret to getting high accuracy is to use a repeatable process and to use a leveling method that leverages the high accuracy of the printer's own motion system.

To perform the Bed leveling test on the V400 install the bed leveling probe on the hotend and connect the cable in the proper port at the top of the printer.<br>
![bed sensor](https://user-images.githubusercontent.com/120244371/214067906-c18f33f4-fa8a-44aa-a94d-08ef4cb2f4f5.jpg)
![bed sensor installed](https://user-images.githubusercontent.com/120244371/214067988-b423ef16-4dae-44d3-824a-b33fc89ffbf7.jpg)
![bed sensor cable](https://user-images.githubusercontent.com/120244371/214068135-4db6a2a6-546a-47b3-bd24-523fba2d6f43.jpg)

At this point you will want to press Configuration->Calibrations->Calibrate on your speeder pad to initiate bed level calibration.<br>
![Klipper Homescreen](https://user-images.githubusercontent.com/120244371/214081650-4d2340db-a46c-4c64-adbe-943ec7aa4557.JPG)
![Klipper Configs](https://user-images.githubusercontent.com/120244371/214081676-e3a5c3a1-0d81-417b-8160-d38cb2928ee3.JPG)
![calibrate](https://user-images.githubusercontent.com/120244371/214083253-9fcfde25-cffb-42ad-9bff-ade6688cfeaf.jpg)<br><br>

The printer will then ask you to verify the leveling switch is installed, Press continue<br>
<br>
![sensor plugin](https://user-images.githubusercontent.com/120244371/214083947-90643925-cf66-4d70-b241-e4d26f15b31f.jpg)<br>
<br>
After the first leveling is completed, the printer will restart and display the homepage. Data is automatically saved

## Continue to [Bed Mesh](https://github.com/phnxdrgn536/FLSun-v400/wiki/Bed-Mesh) calibration.

