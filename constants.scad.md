# LibFile: constants.scad


To use, add the following lines to the beginning of your file:

    include <_core/constants.scad>

## File Contents

- [`X`](#constant-x)
- [`Y`](#constant-y)
- [`Z`](#constant-z)
- [`SIDES`](#constant-sides)
- [`INCH`](#constant-inch) – A constant containing the  number of millimeters in an inch. `25.4`
- [`OFFSET`](#constant-offset)
- [`CLEARANCE`](#constant-clearance)
- [`EPSILON`](#constant-epsilon) – A tiny value to compare floating point values.  `1e-9`
- [`meters()`](#function-meters) – Converts lengths from meters to millimeters.
- [`millimeters()`](#function-millimeters) – Converts lengths from meters to millimeters.
- [`mm3_to_m3()`](#function-mm3_to_m3) – Converts volume from cubic millimeters to cubic meters.
- [`RENDER_SIMPLIFIED`](#constant-render_simplified)
- [`RENDER_STANDARD`](#constant-render_standard)
- [`RENDER_DETAILED`](#constant-render_detailed)
- [`VIEW_3D`](#constant-view_3d)
- [`VIEW_PLAN`](#constant-view_plan)
- [`VIEW_ELEVATION`](#constant-view_elevation)
- [`rendering()`](#function-rendering) – Returns the current rendering detail level.


### Constant: X

**Description:** 

X index for vectors

**Example 1:** To get the X component of a vector

    include <_core/constants.scad>
    x = anchor[X];

<br clear="all" /><br/>

---

### Constant: Y

**Description:** 

Y index for vectors

**Example 1:** To get the Y component of a vector

    include <_core/constants.scad>
    y = anchor[Y];

<br clear="all" /><br/>

---

### Constant: Z

**Description:** 

Z index for vectors

**Example 1:** To get the Z component of a vector

    include <_core/constants.scad>
    z = anchor[Z];

<br clear="all" /><br/>

---

### Constant: SIDES

**Description:** 

All cardinals directions

---

### Constant: INCH

**Synopsis:** A constant containing the  number of millimeters in an inch. `25.4`

**Topics:** [Constants](Topics#constants)

**Description:** 

The number of millimeters in an inch.

**Example 1:** 

<img align="left" alt="INCH Example 1" src="images/constants/inch.png" width="320" height="240">

    include <_core/constants.scad>
    square(2*INCH, center=true);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="INCH Example 2" src="images/constants/inch_2.png" width="320" height="240">

    include <_core/constants.scad>
    cube([4,3,2.5]*INCH, center=true);

<br clear="all" /><br/>

---

### Constant: OFFSET

**Description:** 

Minimum offset

---

### Constant: CLEARANCE

**Description:** 

Boolean operation clearance

---

### Constant: EPSILON

**Synopsis:** A tiny value to compare floating point values.  `1e-9`

**Topics:** [Constants](Topics#constants), [Math](Topics#math)

**Description:** 

A really small value useful in comparing floating point numbers.  ie: abs(a-b)<EPSILON  `1e-9`

---

### Function: meters()

**Synopsis:** Converts lengths from meters to millimeters.

**Topics:** [Units](Topics#units), [Geometry](Topics#geometry)

**See Also:** [millimeters()](#function-millimeters)

**Description:** 

Converts a scalar or list of lengths from meters to millimeters by multiplying
by 1000, for use with the space module's geometry calculations. Returns undef
for undefined inputs. Essential for aligning space module's meter-based inputs
with OpenSCAD's millimeter-based rendering.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`value`              | Scalar or list of lengths in meters. No default.

**Example 1:** 

    include <_core/constants.scad>
    $space_length = 3;
    $space_width  = 2;
    mm = meters([$space_length, $space_width]); // Returns [3000, 2000]
    scalar_mm = meters(1.5); // Returns 1500

<br clear="all" /><br/>

---

### Function: millimeters()

**Synopsis:** Converts lengths from meters to millimeters.

**Topics:** [Units](Topics#units), [Geometry](Topics#geometry)

**See Also:** [meters()](#function-meters)

**Description:** 

Converts a scalar or list of lengths from meters to millimeters by multiplying
by 1000, for use with the space module's meter-based context variables.
Returns undef for undefined inputs. Useful for converting OpenSCAD's
millimeter-based geometry to meter-based inputs for space module parameters.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`value`              | Scalar or list of lengths in millimeters. No default.

**Example 1:** 

    include <_core/constants.scad>
    scalar_m = millimeters(1.500); // Returns 1500

<br clear="all" /><br/>

---

### Function: mm3\_to\_m3()

**Synopsis:** Converts volume from cubic millimeters to cubic meters.

**Topics:** [Utilities](Topics#utilities), [Units](Topics#units), [Volume](Topics#volume)

**Usage:** 

- volume_m3 = mm3_to_m3(volume_mm3);

**Description:** 

Converts a volume from cubic millimeters (mm³) to cubic meters (m³) by dividing by 1,000,000,000.
Useful for calculating material volumes in cost and weight estimations.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`volume_mm3`         | Volume in cubic millimeters (scalar).

**Returns:** 

Volume in cubic meters.

**Example 1:** 

<img align="left" alt="mm3\_to\_m3() Example 1" src="images/constants/mm3_to_m3.png" width="640" height="480">

<br clear="all" />

    include <_core/constants.scad>
    volume_mm3 = 3000 * 3000 * 200; // 3m x 3m x 200mm slab
    volume_m3 = mm3_to_m3(volume_mm3);
    echo("Volume:", volume_m3, "m³"); // Outputs: Volume: 1.8 m³
    cuboid([3000, 3000, 200]); // Visualize slab

---

### Constant: RENDER\_SIMPLIFIED

**Topics:** [Constants](Topics#constants)

**See Also:** [RENDER\_STANDARD](#constant-render_standard), [RENDER\_DETAILED](#constant-render_detailed)

**Description:** 

Rendering detail simplified

**Example 1:** Usage to define a simplified rendering:

    include <_core/constants.scad>
    $RD = RENDER_SIMPLIFIED;

<br clear="all" /><br/>

---

### Constant: RENDER\_STANDARD

**Topics:** [Constants](Topics#constants)

**See Also:** [RENDER\_SIMPLIFIED](#constant-render_simplified), [RENDER\_DETAILED](#constant-render_detailed)

**Description:** 

Rendering standard

**Example 1:** Usage to define a standard rendering:

    include <_core/constants.scad>
    $RD = RENDER_STANDARD;

<br clear="all" /><br/>

---

### Constant: RENDER\_DETAILED

**Topics:** [Constants](Topics#constants)

**See Also:** [RENDER\_SIMPLIFIED](#constant-render_simplified), [RENDER\_STANDARD](#constant-render_standard)

**Description:** 

Rendering detailed

**Example 1:** Usage to define a detailed rendering:

    include <_core/constants.scad>
    $RD = RENDER_DETAILED;

<br clear="all" /><br/>

---

### Constant: VIEW\_3D

**Topics:** [Constants](Topics#constants)

**See Also:** [VIEW\_ELEVATION](#constant-view_elevation), [VIEW\_PLAN](#constant-view_plan)

**Description:** 

Rendering view in 3D

**Example 1:** Usage to define rendering in 3D

    include <_core/constants.scad>
    $viewType = RENDER_DETAILED;

<br clear="all" /><br/>

---

### Constant: VIEW\_PLAN

**Topics:** [Constants](Topics#constants)

**See Also:** [VIEW\_3D](#constant-view_3d), [VIEW\_ELEVATION](#constant-view_elevation)

**Description:** 

Rendering view in plan

**Example 1:** Usage to define rendering in plan

    include <_core/constants.scad>
    $viewType = VIEW_PLAN;

<br clear="all" /><br/>

---

### Constant: VIEW\_ELEVATION

**Topics:** [Constants](Topics#constants)

**See Also:** [VIEW\_3D](#constant-view_3d), [VIEW\_PLAN](#constant-view_plan)

**Description:** 

Rendering view in elevation

**Example 1:** Usage to define rendering in elevation

    include <_core/constants.scad>
    $viewType = VIEW_ELEVATION;

<br clear="all" /><br/>

---

### Function: rendering()

**Synopsis:** Returns the current rendering detail level.

**Topics:** [Rendering](Topics#rendering), [Functions](Topics#functions)

**See Also:** [RENDER\_SIMPLIFIED](#constant-render_simplified), [RENDER\_STANDARD](#constant-render_standard), [RENDER\_DETAILED](#constant-render_detailed)

**Usage:** 

- level = rendering(); // Get current rendering level

**Description:** 

Retrieves the rendering detail level from the $RD special variable, defaulting to
RENDER_STANDARD if undefined. Use this to control rendering behavior in modules.

**Example 1:** Conditional rendering based on level

    include <_core/constants.scad>
    ColorScheme=Nature
    level = rendering();
    if (level == RENDER_SIMPLIFIED) {
        cube(10, center=true);
    } else if (level == RENDER_STANDARD) {
        cylinder(r=5, h=10, center=true);
    } else {
        sphere(r=5, $fn=100);
    }

<br clear="all" /><br/>

---

