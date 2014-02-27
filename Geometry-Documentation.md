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

Vectors can be constructed in two ways:

**public Vector(Point tail , Point head)**
Defines a vector by its origin and destination (tail and head in fig 2).

**public Vector(Point origin, double length, double theta)**
Defines a vector by its origin and polar coordinates, its length r and the angle it forms with the x'x axis theta (? in fig3).
This constructor is particularly useful for constructing "step vectors", vectors of constant length along a specified direction (eg unit vectors).

**public boolean isParallel (Vector v)**
Is a predicate checking whether two vectors are parallel

**public boolean isColinear (Vector v)**
Is a predicate checking whether two vectors are on the same line.

**public boolean sameSegment (Vector v)**
Is a predicate checking whether two vectors define the same undirected line segment in 2D.

**public double angleFrom (Vector v)**
Is a method that calculates the angle between this vector and a vector v by rotating v in the positive direction until it's colinear with this vector.

**public Point intersectLong(Vector long)**
Given a perpendicular vector long this method returns the Point where this vector and long intersect.
**To be used for intercepting the ball**

**public Point intersectLat(Vector latitude)**
Given a horizontal vector latitude this method returns the Point where this vector and latitude intersect.

**public static double innerAngle(Vector v1 , Vector v2)**

Is a static method that calculates the inner (<PI) angle between two vectors.

***

Further to the **Point** and **Vector** Objects the geometry package also includes a number of helper classes for added functionality.

***

The **Angle** class is a library of helper methods for angle conversions to help with trigonometric calculations.

**public static double toRange2PI(double angle)**
Brings an angle to the range [0,2*Pi). 

**public static double toRangePI(double angle)**
Brings an angle to the range [0,Pi). It returns the supplementary angle of the input if its in the range [Pi,2*Pi)

**public static double toRangeMinusPI(double angle)**
Brings an angle to the range [-Pi,Pi)

**public static double to255(double angle)**
Converts an angle to a 256 degree circle for use in bitwise operations.

**public static boolean sameAngle(double a1, double a2)**
Checks that 2 angles are equals when in the same range, i.e if the have the same trigonometric values.


