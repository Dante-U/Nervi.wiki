# LibFile: utils.scad

Utility core libraries

To use, add the following lines to the beginning of your file:

    include <_core/utils.scad>

## File Contents

- [`extrude()`](#module-extrude) – Extrudes a 2D path along a specified BOSL2 direction.
- [`dirAsName()`](#function-dirasname) – Converts a direction vector or constant to its string name.
- [`booleanDiff()`](#module-booleandiff) – Performs a boolean difference with tagged geometry.
- [`unMutable()`](#functionmodule-unmutable) – Checks if rendering is in single-pass mode for immutable objects.
- [`anchorInfo()`](#function-anchorinfo) – Retrieves a property or sub-property from $attach\_anchor.
- [`stack()`](#module-stack) – Stacks a child geometry on top of a parent, centered in x-y.
- [`miterCut()`](#module-mitercut) – Creates a miter cut for profiles,tubes or any geometry using BOSL2 attach
- [`alignWith`](#module-alignwith) – Aligns child geometry along a line segment between two 3D points.


### Module: extrude()

**Synopsis:** Extrudes a 2D path along a specified BOSL2 direction.

**Topics:** [Geometry](Topics#geometry), [Extrusion](Topics#extrusion)

**Usage:** 

- extrude(length,[dir],[path],[center]);

**Description:** 

Extrudes a 2D path along a specified direction (using BOSL2 direction constants like RIGHT, LEFT, FWD, BACK, UP, DOWN)
by a given length. The path is assumed to lie in a plane perpendicular to the extrusion direction.
The module aligns the 2D path appropriately based on the direction and performs a linear extrusion along the specified axis.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Length of the extrusion (in mm).
`dir`                | BOSL2 direction vector (e.g., RIGHT, LEFT, FWD, BACK, UP, DOWN). Default: UP.
`path`               | Optional 2D path (list of [x, y] points). If not provided, the children() geometry is used.
`center`             | Center the geometry Default : false

**Example 1:** Extrudes a 10x5 square 20 mm along the X-axis

<img align="left" alt="extrude() Example 1" src="images/utils/extrude.png" width="320" height="240">

    include <_core/utils.scad>
    path 		= square([10, 5], center=true);
    extrude(height=20, dir=RIGHT, path=path);

<br clear="all" /><br/>

**Example 2:** Extrudes a circle 15 mm along the negative Y-axis

<img align="left" alt="extrude() Example 2" src="images/utils/extrude_2.png" width="320" height="240">

    include <_core/utils.scad>
    extrude(height=15, dir=FWD)
      circle(r=5, $fn=32);

<br clear="all" /><br/>

---

### Function: dirAsName()

**Synopsis:** Converts a direction vector or constant to its string name.

**Topics:** [Utilities](Topics#utilities), [Directions](Topics#directions), [Geometry](Topics#geometry)

**Description:** 

Takes a BOSL2 direction vector or constant (e.g., RIGHT, LEFT, FWD) and returns
its corresponding string name (e.g., "RIGHT", "LEFT", "FORWARD"). Returns
"Unknown" for unrecognized inputs. Useful for debugging, labeling, or
generating human-readable output in architectural models.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`dir`                | Direction vector or constant (e.g., RIGHT, [1,0,0]) [required].

**Example 1:** 

    include <_core/utils.scad>
    echo(dirAsName(TOP));

<br clear="all" /><br/>

---

### Module: booleanDiff()

**Synopsis:** Performs a boolean difference with tagged geometry.

**Topics:** [Geometry](Topics#geometry), [Boolean Operations](Topics#boolean-operations)

**Description:** 

Executes a boolean difference operation between tagged geometry, using BOSL2's
tagging system, for use with the space module. The 'keep' tagged geometry is
retained, while 'remove' tagged geometry is subtracted. Sets $multi_pass to true
to indicate a multi-pass operation for blocks executed once, such as in space
module's wall and opening configurations. Requires at least one child.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`remove`             | Tag for geometry to subtract [default: "remove"].
`keep`               | Tag for geometry to retain [default: "keep"].

**Context Variables:** 

Variables | Definition
--------- | ----------
$multi_pass | Indicates multi-pass operation (set to true).

---

### Function/Module: unMutable()

**Synopsis:** Checks if rendering is in single-pass mode for immutable objects.

**Topics:** [Rendering](Topics#rendering), [Tagging](Topics#tagging)

**Usage:** As a Module

- unMutable() { ...  };

**Usage:** As a Function

- if (unMutable) { ...};

**Description:** 

When called as function returns true if the rendering context is in single-pass mode (i.e., `$multi_pass` is
undefined or false). Identical to `singlePass()` but semantically distinct for objects
that are explicitly immutable (not subject to boolean operations).
When called as function renders children only if the rendering context is in single-pass mode, as determined
by the `unMutable()` function. Designed for objects that should remain unaffected by
boolean operations, ensuring they are rendered as-is.

---

### Function: anchorInfo()

**Synopsis:** Retrieves a property or sub-property from $attach\_anchor.

**Topics:** [Data Structures](Topics#data-structures), [Geometry](Topics#geometry), [Metadata](Topics#metadata)

**Description:** 

Queries the global $attach_anchor structure to retrieve a specified property
or a sub-property within it. If only property is provided, returns its value
(e.g., a geometry path for "geom"). If sub_property is provided, treats the
property’s value as a struct and retrieves the sub_property value. Returns
undef if $attach_anchor, property, or sub_property is undefined or not found.
Used in structural modules like roofFrame to access contextual data such as
mask geometry or anchor metadata.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`property`           | Key to query in $attach_anchor (e.g., "geom").
`sub_property`       | Optional sub-key to query within property’s value [default: undef].

**Example 1:** 

    include <_core/utils.scad>
    $attach_anchor = [["geom", circle(100)], ["meta", [["type", "roof"]]]];
    geom = anchorInfo("geom"); // Returns square(100, center=true)
    type = anchorInfo("meta", "type"); // Returns "roof"

<br clear="all" /><br/>

---

### Module: stack()

**Synopsis:** Stacks a child geometry on top of a parent, centered in x-y.

**Topics:** [Geometry](Topics#geometry), [Alignment](Topics#alignment), [Architecture](Topics#architecture)

**Usage:** 

- parent_geometry() stack() child_geometry();

**Description:** 

Positions a child geometry on top of a parent geometry, aligning the
child’s center to the parent’s top face center. This is useful for
stacking layers, such as cladding or additional wall sections, in
architectural models. The module relies on BOSL2’s alignment system
and requires a parent geometry to be defined.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`No arguments are required; the module operates on the parent and child`
`geometries directly.`

**Example 1:** 

<img align="left" alt="stack() Example 1" src="images/utils/stack.png" width="320" height="240">

    include <_core/utils.scad>
    cuboid([20, 20, 10], anchor=CENTER)
       stack() cuboid([10, 10, 5], anchor=CENTER);

<br clear="all" /><br/>

---

### Module: miterCut()

**Synopsis:** Creates a miter cut for profiles,tubes or any geometry using BOSL2 attach

**Topics:** [Geometry](Topics#geometry)

**Description:** 

Generates a miter cut at a specified angle for use in profiles or tubes.
Positive angle start the cut from the bottom while negative start by the top


**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`section`            | Height and depth of the profile/tube
`angle`              | Miter angle in degrees clock wize (default: 45).

**Example 1:** Top angle clockwise

<img align="left" alt="miterCut() Example 1" src="images/utils/mitercut.png" width="240" height="180">

    include <_core/utils.scad>
    diff() cuboid([50,20,80]) attach(TOP) miterCut([20,50],angle=+20);

<br clear="all" /><br/>

**Example 2:** Top angle counter clockwise

<img align="left" alt="miterCut() Example 2" src="images/utils/mitercut_2.png" width="240" height="180">

    include <_core/utils.scad>
    diff() cuboid([50,20,80]) attach(TOP) miterCut([20,50],angle=-20);

<br clear="all" /><br/>

**Example 3:** Bottom angle clockwise

<img align="left" alt="miterCut() Example 3" src="images/utils/mitercut_3.png" width="240" height="180">

    include <_core/utils.scad>
    diff() cuboid([50,20,80]) attach(BOT) miterCut([20,50],angle=+20);

<br clear="all" /><br/>

**Example 4:** Bottom angle counter clockwise

<img align="left" alt="miterCut() Example 4" src="images/utils/mitercut_4.png" width="240" height="180">

    include <_core/utils.scad>
    diff() cuboid([50,20,80]) attach(BOT) miterCut([20,50],angle=-20);

<br clear="all" /><br/>

**Example 5:** Right angle clockwise

<img align="left" alt="miterCut() Example 5" src="images/utils/mitercut_5.png" width="240" height="180">

    include <_core/utils.scad>
    diff() cuboid([80,20,50]) attach(RIGHT) miterCut([20,50],angle=+20);

<br clear="all" /><br/>

**Example 6:** Right angle counter clockwise

<img align="left" alt="miterCut() Example 6" src="images/utils/mitercut_6.png" width="240" height="180">

    include <_core/utils.scad>
    diff() cuboid([80,20,50]) attach(RIGHT) miterCut([20,50],angle=-20);

<br clear="all" /><br/>

**Example 7:** Left angle clockwise

<img align="left" alt="miterCut() Example 7" src="images/utils/mitercut_7.png" width="240" height="180">

    include <_core/utils.scad>
    diff() cuboid([80,20,50]) attach(LEFT) miterCut([20,50],angle=+20);

<br clear="all" /><br/>

**Example 8:** Left angle counter clockwise

<img align="left" alt="miterCut() Example 8" src="images/utils/mitercut_8.png" width="240" height="180">

    include <_core/utils.scad>
    diff() cuboid([80,20,50]) attach(LEFT) miterCut([20,50],angle=-20);

<br clear="all" /><br/>

**Example 9:** Front angle clockwise

<img align="left" alt="miterCut() Example 9" src="images/utils/mitercut_9.png" width="240" height="180">

    include <_core/utils.scad>
    diff() cuboid([20,80,50]) attach(FRONT) miterCut([20,50],angle=+20);

<br clear="all" /><br/>

**Example 10:** Front angle counter clockwise

<img align="left" alt="miterCut() Example 10" src="images/utils/mitercut_10.png" width="240" height="180">

    include <_core/utils.scad>
    diff() cuboid([20,80,50]) attach(FRONT) miterCut([20,50],angle=-20);

<br clear="all" /><br/>

**Example 11:** Back angle clockwise

<img align="left" alt="miterCut() Example 11" src="images/utils/mitercut_11.png" width="240" height="180">

    include <_core/utils.scad>
    diff() cuboid([20,80,50]) attach(BACK) miterCut([20,50],angle=+20);

<br clear="all" /><br/>

**Example 12:** Back angle counter clockwise

<img align="left" alt="miterCut() Example 12" src="images/utils/mitercut_12.png" width="240" height="180">

    include <_core/utils.scad>
    diff() cuboid([20,80,50]) attach(BACK) miterCut([20,50],angle=-20);

<br clear="all" /><br/>

---

### Module: alignWith

**Synopsis:** Aligns child geometry along a line segment between two 3D points.

**Topics:** [Transformations](Topics#transformations), [Geometry](Topics#geometry), [Alignment](Topics#alignment)

**Usage:** 

- alignWith( segment, twist ) { ...  };

**Description:** 

Positions and orients child geometry along the line from p1 to p2, with the
geometry’s local X-axis aligned to the line direction. The length of the line
is stored in $align_length for use by children (e.g., to set a cuboid’s length).
The twist parameter controls the cross-section’s orientation:
- twist=true: Applies minimal rotation, which may result in arbitrary rotation
  of the Y-Z plane (twist).
- twist=false: Orients the local Z-axis toward the global up direction [0,0,1],
  preventing twist in the cross-section.
The module translates the geometry to p1, ensuring the start of the line is at
the geometry’s local origin (e.g., LEFT anchor for cuboids).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`p1`                 | Starting point of the line segment [x, y, z].
`p2`                 | Ending point of the line segment [x, y, z].
`twist`              | Boolean to allow cross-section twist [default: false].

**Example 1:** 

<img align="left" alt="alignWith Example 1" src="images/utils/alignwith.png" width="320" height="240">

    include <_core/utils.scad>
    alignWith([[0,0,0], [10,5,5]], twist=false)
        cuboid([$align_length, 2, 3], anchor=LEFT);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="alignWith Example 2" src="images/utils/alignwith_2.png" width="320" height="240">

    include <_core/utils.scad>
    alignWith([[0,0,0], [0,10,0]], twist=true)
        cylinder(h=$align_length, r=1);

<br clear="all" /><br/>

---

