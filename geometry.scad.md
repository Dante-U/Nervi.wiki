# LibFile: geometry.scad


To use, add the following lines to the beginning of your file:

    include <_core/geometry.scad>

## File Contents

- [`centerPath()`](#function-centerpath) – Centers a 2D or 3D path around the origin.
- [`midpoint()`](#function-midpoint) – Calculates the midpoint between two points.
- [`boundingSize()`](#function-boundingsize) – Computes the total bounding size of a given path in 3D space.
- [`circleArea()`](#function-circlearea) – Computes circle area using  radius or diameter
- [`line()`](#function-line) – Creates a line segment from two points.
- [`xLine()`](#function-xline) – Generates a 2D path for a horizontal line segment.
- [`yLine()`](#function-yline) – Generates a 2D path for a vertical line segment.
- [`lineLength()`](#function-linelength) – Computes the length of a line segment.
- [`lineIntersection()`](#function-lineintersection) – Computes the intersection point of two 2D line segments.
- [`linePolygonIntersection()`](#function-linepolygonintersection) – Finds all intersection points between a 2D line segment and a polygon.
- [`isLineIntersectsPolygon()`](#function-islineintersectspolygon) – Checks if a 2D line segment intersects a polygon.
- [`isLine()`](#function-isline) – Checks if a list represents a valid 2D line segment.
- [`isPoint()`](#function-ispoint) – Checks if a value is a valid 2D point.


### Function: centerPath()

**Synopsis:** Centers a 2D or 3D path around the origin.

**Topics:** [Geometry](Topics#geometry), [Path Manipulation](Topics#path-manipulation), [Transformation](Topics#transformation)

**See Also:** [boundingSize()](#function-boundingsize)

**Usage:** 

- centered_path = centerPath([[0, 0], [10, 0], [10, 10]]);  // Centers a 2D triangle

**Description:** 

Translates a path (list of 2D or 3D points) so its centroid—calculated as the
midpoint of its bounding box—is at the origin [0, 0] or [0, 0, 0]. This is
ideal for aligning paths symmetrically for subsequent operations like rotation
or scaling. Requires BOSL2 library for path validation and movement.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`path`               | List of 2D or 3D points (e.g., [[x1, y1], [x2, y2]] or [[x1, y1, z1], ...]).

**Example 1:** 2D path centering

    include <_core/geometry.scad>
    path = [[0, 0], [10, 0], [10, 10], [0, 10]];
    centered = centerPath(path);
    echo(centered);  // Outputs: [[-5, -5], [5, -5], [5, 5], [-5, 5]]

<br clear="all" /><br/>

**Example 2:** 3D path centering

    include <_core/geometry.scad>
    path = [[0, 0, 0], [10, 0, 0], [5, 10, 5]];
    centered = centerPath(path);
    echo(centered);  // Outputs: shifted to center at [0, 0, 0]

<br clear="all" /><br/>

**Example 3:** Centering red square and green triangle

<img align="left" alt="centerPath() Example 3" src="images/geometry/centerpath_3.png" width="320" height="240">

<br clear="all" />

    include <_core/geometry.scad>
    triangle_path 	= [[5, 5], [15, 5], [10, 15]];       // Green triangle offset
    triangle_centered 	= centerPath(triangle_path);
    %stroke(triangle_path, $color="red", $ls="--",closed=true);
    stroke(triangle_centered, $color="green", $lw=2,closed=true);

---

### Function: midpoint()

**Synopsis:** Calculates the midpoint between two points.

**Topics:** [Geometry](Topics#geometry), [Vectors](Topics#vectors)

**Description:** 

Computes the midpoint between two points by averaging their coordinates.
If only one argument (line) is provided, it is treated as a pre-formed
line (a list of two points), and the midpoint of that line is calculated.
The function validates that the points are 2D or 3D vectors with matching
dimensions and numeric coordinates.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`p1`                 | First point (or a pre-formed line if p2 is undefined).
`p2`                 | Second point [default: undef].

---

### Function: boundingSize()

**Synopsis:** Computes the total bounding size of a given path in 3D space.

**Topics:** [Geometry](Topics#geometry), [Bounding Box](Topics#bounding-box), [Size](Topics#size)

**Usage:** 

- size = boundingSize(path,z); // Total size

**Description:** 

This function takes a path consisting of points and calculates the
total size of the bounding box that encompasses the path. The size is
determined by finding the minimum and maximum coordinates for each axis
and calculating the dimensions in the X, Y, and Z directions.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`path`               | An array of points where each point is an array of coordinates [X, Y, Z](3D) or [X,Y](2D) .

**Returns:** 

An array where the first element is the width (X axis size), the
second element is the height (Y axis size), and the third element
is the depth (Z axis size) of the bounding box. If a 2D path is provided

**Example 1:** 

    include <_core/geometry.scad>
    path = [[1, 2, 3], [4, 5, 6], [-1, -2, -3]];
    size = boundingSize(path);
    echo("Bounding Size: ", size);

<br clear="all" /><br/>

**Example 2:** Centering triangle

<img align="left" alt="boundingSize() Example 2" src="images/geometry/boundingsize_2.png" width="320" height="240">

<br clear="all" />

    include <_core/geometry.scad>
    triangle_path 	= [[5, 5], [15, 5], [10, 15]];       // Green triangle offset
    triangle_centered 	= centerPath(triangle_path);
    %stroke(triangle_path, $color="red", $ls="--",closed=true);
    stroke(triangle_centered, $color="green", $lw=2,closed=true);

---

### Function: circleArea()

**Synopsis:** Computes circle area using  radius or diameter

**Example 1:** 

<img align="left" alt="circleArea() Example 1" src="images/geometry/circlearea.png" width="320" height="240">

    include <_core/geometry.scad>
    r=50;
    stroke(circle(r=r),closed=true);
    text(str(circleArea(r=r)," mm2"),halign ="center");

<br clear="all" /><br/>

---

### Function: line()

**Synopsis:** Creates a line segment from two points.

**Topics:** [Geometry](Topics#geometry), [Vectors](Topics#vectors)

**Description:** 

Constructs a line segment as a list of two points. If only one argument
(p1) is provided, it is treated as a pre-formed line (a list of two points).
If both p1 and p2 are provided, they are used as the endpoints of the line.
The function validates that the points are 2D or 3D vectors with matching
dimensions and numeric coordinates.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`p1`                 | First point (or a pre-formed line if p2 is undefined).
`p2`                 | Second point [default: undef].

---

### Function: xLine()

**Synopsis:** Generates a 2D path for a horizontal line segment.

**Topics:** [Geometry](Topics#geometry), [Paths](Topics#paths)

**Description:** 

Creates a 2D path representing a horizontal line segment centered at the origin,
extending along the X-axis from -length/2 to +length/2.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Total length of the line segment (in mm).

---

### Function: yLine()

**Synopsis:** Generates a 2D path for a vertical line segment.

**Topics:** [Geometry](Topics#geometry), [Paths](Topics#paths)

**Description:** 

Creates a 2D path representing a vertical line segment centered at the origin,
extending along the Y-axis from -length/2 to +length/2.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Total length of the line segment (in mm).

---

### Function: lineLength()

**Synopsis:** Computes the length of a line segment.

**Topics:** [Geometry](Topics#geometry), [Vectors](Topics#vectors)

**Description:** 

Calculates the Euclidean length of a line segment defined by two points.
The line segment must be a list of two 2D or 3D points, as produced by the
line() function. Returns the distance between the two points using the
Euclidean distance formula. Works for both 2D and 3D lines.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`line`               | Line segment as a list of two 2D or 3D points.

---

### Function: lineIntersection()

**Synopsis:** Computes the intersection point of two 2D line segments.

**Topics:** [Geometry](Topics#geometry), [Intersections](Topics#intersections)

**Description:** 

Calculates the intersection point of two finite line segments in 2D space.
Each line segment is defined by two points (e.g., [[x1, y1], [x2, y2]]).
Returns the intersection point if it exists within the bounds of both segments,
or undef if the segments do not intersect or are parallel.
The eps parameter handles numerical precision for parallel line checks.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l1`                 | First line segment as a list of two 2D points.
`l2`                 | Second line segment as a list of two 2D points.
`eps`                | Tolerance for parallel line checks [default: 1e-6].

---

### Function: linePolygonIntersection()

**Synopsis:** Finds all intersection points between a 2D line segment and a polygon.

**Topics:** [Geometry](Topics#geometry), [Intersections](Topics#intersections)

**Description:** 

Computes the intersection points between a finite 2D line segment and a closed
2D polygon defined by a path. The line segment is defined by two points, and the
path is a list of 2D points forming a closed polygon. Returns a list of intersection
points, with duplicates (e.g., at vertices) removed. Returns an empty list if there
are no intersections.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`line`               | Line segment as a list of two 2D points.
`path`               | List of 2D points defining a closed polygon.
`eps`                | Tolerance for point comparison to remove duplicates [default: 1e-6].

---

### Function: isLineIntersectsPolygon()

**Synopsis:** Checks if a 2D line segment intersects a polygon.

**Topics:** [Geometry](Topics#geometry), [Intersections](Topics#intersections)

**Description:** 

Determines whether a finite 2D line segment intersects a closed 2D polygon.
The line segment is defined by two points, and the polygon is defined by a path
(a list of 2D points). Returns true if there is at least one intersection, false
otherwise. Optimized to stop checking after the first intersection is found.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`line`               | Line segment as a list of two 2D points.
`path`               | List of 2D points defining a closed polygon.
`eps`                | Tolerance for point comparison in intersection checks [default: 1e-6].

---

### Function: isLine()

**Synopsis:** Checks if a list represents a valid 2D line segment.

**Topics:** [Geometry](Topics#geometry), [Validation](Topics#validation)

**Description:** 

Determines if the input is a valid 2D line segment, defined as a list of exactly two distinct points,
where each point is a valid 2D point (checked via isValidPoint).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | List representing a line segment, expected to contain two 2D points ([x1, y1], [x2, y2]).

---

### Function: isPoint()

**Synopsis:** Checks if a value is a valid 2D point.

**Topics:** [Geometry](Topics#geometry), [Validation](Topics#validation)

**Description:** 

Determines if the input is a valid 2D point, defined as a list of exactly two numeric coordinates [x, y].

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`pt`                 | Value to check, expected to be a list of two numbers representing a 2D point.

---

