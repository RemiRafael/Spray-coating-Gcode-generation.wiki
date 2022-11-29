# Gcode generation strategy
The objective of this page is to explain the strategy used in the python "[Gcode generation routine](https://github.com/RemiRafael/Spray-coating-Gcode-generation/blob/main/Gcode%20generation%20routine.py)" file

## Qualitative overview:
The routine uses variables to inputs the size and position of the area to spray and the parameters of the spray gun to produce a Gcode covering the whole area homogeneously. The itinerary generated is schematically illustrated by the following figure:
![Snap 2022-10-26 at 19 59 09](https://user-images.githubusercontent.com/87851652/198020539-5942bd4f-ccf3-4ac0-9618-0df75cabf7cc.png)

The area of interest is first scanned in one direction, then in the other direction at the following step. The spray head is only active when moving over the area (red lines) and inactive during pre-positioning (blue lines).

# Description of the routine
## Defining the area to spray:
The first part of the code is dedicated to the definition of the spraying area. In my experiments i used glass slides as substrates to spray ink so the variables are named accordingly. If you do not use glass slides just keep Number_Slides at 1 and use the parameter Dimention_Slide to define the dimensions of the target area. The use of each parameter is explained below, all dimensions are expressed in millimeter.
```python
# definition of the geometrical parameters. All dimentions are expressed in mm
Number_Slides = 1                  # number of slides to coat at once
Center_area = (100,125)             # Coordonates of the center of the sample
Tool_offset=(0,50,0)
Orientation_Slide = 0              # direction of the slide's major dimention. 0 for X, 1 for Y
Dimention_Slide = (75.5,25.5)       # dimention of one slide, major dimention first
Positioning_uncertainty = 2         # imprecision on the slides positioning
```
* Number_Slides indicates how many slides compose your target area
* Center_area indicate the coordinates of the center of the target area in the referential of the printer
* Tool_offset indicates the offset between the theoretical position of the printer head in the motherboard and the real position of the spray head given its dimentions
* Orientation_Slide indicates the orientation of the slides or the orientation of the major dimension of your target area
* Dimention_Slide indicates the dimention of your slides or the dimention of your target area
* Positioning_uncertainty Increase slightly the dimension of the target area to account for potential positioning errors

## Defining the characteristics of the spray:
To calculate the trajectory of the head, you need to define the size of the spray and the caracteristics of the layer you want to achieve. As i worked with very diluted inks, the code is designed for multiple layers separated by a pause to let the ink dry:
```python
# definition of the spraying parameter geometry
Spray_diameter = 23                # diameter of the spray
Hatch = 12                         # distance between two spraying lines
Spray_height = 100                 # distance between the sample and the spray head
Offest_Purging = 25                # distance from the coating area to begin spaying
Number_layers = 40                 # Number of layers (ie scans)
Temperature_stage = 100            # hotplate temperature in degree
Feedrate = 4800                    # feedrate, displacement speed during spraying
Time_delay = 20                    # Delay between two layers to let the water evaporate
```
* Spray_diameter is the diameter of the spray area at the distance you plan to use
* Hatch is the distance between to parallel spray lines. To achieve a uniform coating it should be between 50 to 80% of the spray diameter
* Spray_height is the working distance between the spray head and the printer bed. If you work with thick substrates, this parameter should be the sum of your working distance and the substrate thickness.
* Offest_Purging is the dimension of the extra distance the spray head will cover at the beginning of each layer to purge the head. It can be usefull as some inks form a drop on the tip during long resting times.
* Number_layers is the total number of layer you want to spray.
* Temperature_stage is the temperature of your printer bed in degrees. It can be use to fasten the ink drying time. Replace the lines 77 and 78 by "    File_handler.write(f'\n')" and comment line 88 if you don't want to use a hot bed.
* Feedrate is the speed of the spray head expressed in millimeter per minute
* Time_delay is the time left between each layer for the ink to dry expressed in seconds

## Saving the Gcode file:
The next part is also the last one you necessarily need to personalize to define where and under what name to save your file
```python
# definition of the file name and file
File_name = "Spray_scan.gcode"      
file_Path = "C:/Users/Remi/Desktop/"
```
* File_name is the name of the generated file. Keep the .gcode extension to be recognized by the motherboard.
* file_Path is the place in your computer where the file is saved. I use my desktop, to do the same just change Remi to your own computer session name.

# General indications on the routine functioning
Here i will give you a few general indications on the organization of the code. It is not a step by step description but is meant to give you some tips if you identify a bug you want to fix or to adapt it to your own uses:
1. lines 26 to 49 are used to convert the variables given by the user into the values required to directly calculate the path coordinates
1. lines 49 to 79 define functions that write Gcode lines directly into the open file. Look into this part of the code if you want to adapt the gcode to different control strategies
1. lines 79 to 96 define a few buffer variables and write the header of the Gcode file. Lines 94,95 and 96 can be used for debug to visualize the spray area
1. lines 98 to 103 check if the generated Gcode stays inside the available area but the test is incomplete, do not rely on it...
1. lines 105 to 140 contains two intricated loops. The first loop operates on the number of layers and the second on the number of lines required to cover the whole spray area. If you plan to change this you should probably re-write it from scratch...
1. lines 141 to 144 write the footer of the file