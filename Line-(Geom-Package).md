>  ###  Line class:creats a line equastion between two points.ax-b or Y(if y=a) or X (if x=a).MMX/MMY the range of y or x.

# **_Main Functions_** 
## public Line(Point3D inPixel1,Point3D inPixel2)
Adds all the block points and the player point to an ArrayList<Node> representing all the 
graph vertexes.

## isCutting(Line line)
Adds all the walls to an ArrayList. Every wall is a Geom.Line object.
We do this in order to check if two points edge goes inside the borders of a block.

## MinMax(double a,double b) 
Builds A line between two vertexes, than Iterates over the walls and check if the line is cutting one of the walls line equation. (x=a or y=b).
If we find a vertex* that the line to him is not cutting any wall, we add to our node "vertex" neighbors list ,the node vertex*.

## LineEquasion(Point3D inPixel1,Point3D inPixel2) 
y-y0=ax(x-x0)=>y=(ax*x)-(ax*x0)+y0