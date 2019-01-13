## Welcome to the OOP_EX2-EX4-1 wiki!
* Authors: Liron Arad, Maoz Grossman & Michael Lemberger

![Diagram](https://i.imgur.com/GyUdqHe.jpg)

# **Planning the automatic system for Ex4-**
#  Algorithms:
##  1.Connected graph Class
### Idea formation
First we understood that in order to find the shortest path to the next fruit,
we needed to avoid the walls of the blocks.
So we translated the blocks to 4 different vertexes.
Know all we had to do is formatting a path for the player through those vertexes.

### Practical Stage
So we built a concept, a graph connected by neighbors. while considering the walls.

##  2.DijakstraAlgo Class
We had an Dijkstra algorithm by "Boaz ben-moshe", but we needed a class that finds the neighbors
of every fruit (not part of the Dijakstra Algorithm) and after that saving the information about the closest fruit.
<br/>

# Thread:
##  Ex4_Auto
A thread based on "Boaz ben-moshe"'s thread.
We added a rotate function to generate the general direction of the player in any given time.
<br/>
# Various:
##  1.GIS.Node
A node representing a vertex with metadata.
contains the neighbors.

##  2.Geom.Line
Represents an edge between two vertexes.

![Pacman](http://www.classicgaming.cc/classics/pac-man/images/web/web-lisnovski-pac-man.gif)
 