>  ###  Line class:creats a line equastion between two points.ax-b or Y(if y=a) or X (if x=a).MMX/MMY the range of y or x. calcuated by pixels.

# **_Main Functions_** 
## public Line(Point3D inPixel1,Point3D inPixel2)
Constructor.
<br/>
**calculates one of the following equations:**
<br/>
1. y=a. (If its a line parallel to Y axis). 
<br/>
2. x=a. (If its a line parallel to X axis).
<br/>
3.y=ax-b (general equation). 

## isCutting(Line line)
We equalise an two equations of a line, if we find out that does two line cut inside the range we want to check, we say they are cutting each other. 

## MinMax(double a,double b) 
saves the range of 2 points. (y and x)

## LineEquasion(Point3D inPixel1,Point3D inPixel2) 
Generates the general eqution.