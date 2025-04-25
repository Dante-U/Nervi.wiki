# LibFile: geometry.scad


To use, add the following lines to the beginning of your file:

    include <Nervi/_core/geometry.scad>

## File Contents

- [`centerPath()`](#function-centerpath) – Centers a 2D or 3D path around the origin.
- [`boundingSize()`](#function-boundingsize) – Computes the total bounding size of a given path in 3D space.
- [`circleArea()`](#function-circlearea) – Computes circle area using  radius or diameter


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

    include <Nervi/_core/geometry.scad>
    path = [[0, 0], [10, 0], [10, 10], [0, 10]];
    centered = centerPath(path);
    echo(centered);  // Outputs: [[-5, -5], [5, -5], [5, 5], [-5, 5]]

<br clear="all" /><br/>

**Example 2:** 3D path centering

    include <Nervi/_core/geometry.scad>
    path = [[0, 0, 0], [10, 0, 0], [5, 10, 5]];
    centered = centerPath(path);
    echo(centered);  // Outputs: shifted to center at [0, 0, 0]

<br clear="all" /><br/>

**Example 3:** Centering red square and green triangle

<img align="left" alt="centerPath() Example 3" src="images/geometry/centerpath_3.png" width="320" height="240">

<br clear="all" />

    include <Nervi/_core/geometry.scad>
    triangle_path 	= [[5, 5], [15, 5], [10, 15]];       // Green triangle offset
    triangle_centered 	= centerPath(triangle_path);
    %stroke(triangle_path, $color="red", $ls="--",closed=true);
    stroke(triangle_centered, $color="green", $lw=2,closed=true);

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

    include <Nervi/_core/geometry.scad>
    path = [[1, 2, 3], [4, 5, 6], [-1, -2, -3]];
    size = boundingSize(path);
    echo("Bounding Size: ", size);

<br clear="all" /><br/>

**Example 2:** Centering red square and green triangle

<img align="left" alt="boundingSize() Example 2" src="images/geometry/boundingsize_2.png" width="320" height="240">

<br clear="all" />

    include <Nervi/_core/geometry.scad>
    triangle_path 	= [[5, 5], [15, 5], [10, 15]];       // Green triangle offset
    triangle_centered 	= centerPath(triangle_path);
    %stroke(triangle_path, $color="red", $ls="--",closed=true);
    stroke(triangle_centered, $color="green", $lw=2,closed=true);

---

### Function: circleArea()

**Synopsis:** Computes circle area using  radius or diameter

---

