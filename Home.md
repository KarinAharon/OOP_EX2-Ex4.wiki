Planning automatic system which plays against the server:

For this purpose we create some classes: Line, Edge and Algo.
In class Line we create line which contains 2 points. In addition there is a function which checks if 2 lines are intersect.
If they not we create from them a edge.
Edge is a line that not intersect with any other line.
we create edges from the boxes that we read from the csv file and if there is a point which founded in some box we didnt create a line from this point and grom other point.
The purpose of those classes is to help us to create a graph that contain player (packmen), fruit and path between them.
The path composed of lines that are not intersect (edges).
After we create graph for each fruit, we used the dijkstra, (an algorithm which solves the problem of finding the shortest path) in order to find the minmum distance from our player to its closet fruit - this is the class Algo.
This scenario occurs until the array list of the fruits is empty or until the time for the game is over.
