The geometry package includes a number of objects and methods that extend the build in Math methods to add functionality and abstraction to the project. The design goal for creating this class was to "hide away" all the mathematical operations needed by AI and to ensure consistency and debuggability in our calculations.

There are two main objects in the geometry package, **Point** and **Vector**.

***


Point works similarly to the built in Point2D and it should offer sufficient functionality to model any stationary object or position in our world:

It's constructor **public Point(double x, double y)** just stores the x,y coordinates of a point in 2D.
What makes the Point Object interesting is the number of helping methods for extracting useful information about position that it includes.

**public boolean equals(Point p)**
Checks that two Points are the same.

**public static boolean colinear(Point a, Point b, Point c)**
Is a static method that checks that 3 points are on the same line in 2D

**public boolean isColinear(Vector v)**
is a predicate method that checks that a point is on the line defined by some Vector v

**public Vector latitude()**
Returns a unit vector (originating at this point) in the direction of the latitude, that is parallel to the x'x axis.

**public Vector longtitude()**
Returns a unit vector (originating at this point) in the direction of the longitude, that is vertical to the x'x axis.

**public static double pointDistance(Point a , Point b)**
Is a static method that returns the Euclidean distance between to Points.

***

The Vector Object is quite different from the built in vector Object in java or indeed any common programming language. The primary difference being that our Vector Object models a free vector as opposed to a position vector as is the convention. (Fig 1)

![](http://www.regentsprep.org/Regents/math/geometry/GT2/vectorgraph3.gif)![Free Vector](http://www.regentsprep.org/Regents/math/geometry/GT2/vectorgraph.gif)![Frre vector with angle theta](http://www.regentsprep.org/Regents/math/geometry/GT2/vectorgraph4.gif)![Polar Coordinates](http://upload.wikimedia.org/wikipedia/commons/thumb/7/78/Polar_to_cartesian.svg/250px-Polar_to_cartesian.svg.png)

The Vector class is meant to be used to track trajectories.The Vector Objects stores the starting and ending point of the vector,the angle it forms with the x'x axis, its magnitude and the coordinates x,y
of the equivalent position vector (the coordinates x,y of the ending point of an equal vector starting at (0,0) ).
Take note of the fact that the vector object can essentially be used to define a new coordinate system (similar to the main one) but centered around the origin point of the vector (in our case the robot or the ball) and it should offer sufficient functionality to model any moving object or position in our world.

***


