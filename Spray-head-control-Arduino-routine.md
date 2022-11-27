# Spray head control Arduino routine
This code is pretty simple but some evidence go better when said so here is how it works:

## Header section:

```arduino
# definition of the geometrical parameters. All dimentions are expressed in mm
Number_Slides = 1                  # number of slides to coat at once
Center_area = (100,125)             # Coordonates of the center of the sample
Tool_offset=(0,50,0)
Orientation_Slide = 0              # direction of the slide's major dimention. 0 for X, 1 for Y
Dimention_Slide = (75.5,25.5)       # dimention of one slide, major dimention first
Positioning_uncertainty = 2         # imprecision on the slides positioning
```