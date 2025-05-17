# LibFile: constants.scad

A library of constants and utility functions for unit conversions, physics,
rendering, view management, and material specifications in OpenSCAD, designed
for building information modeling (BIM) and structural engineering applications.
Provides a robust set of constants for units (e.g., INCH, MM3_TO_M3), physics
(e.g., GRAVITY), rendering levels (e.g., RENDER_SIMPLIFIED), view types (e.g.,
VIEW_3D), and material families (e.g., WOOD, METAL, MASONRY), alongside functions
for conversions (e.g., meters(), mm2_to_m2()), rendering control (e.g., rendering(),
valueByRendering()), and material validation (e.g., isValidMaterialFamilies()).
Leverages BOSL2 for vector operations, geometric utilities, and attachment mechanisms,
ensuring efficient and modular code. Supports consistent unit handling (meters for
large dimensions, millimeters for small ones) with assertions for validation.

To use, add the following lines to the beginning of your file:

    include <_core/constants.scad>

## File Contents

- [`X`](#constant-x) – X index for vectors
- [`Y`](#constant-y) – Y index for vectors
- [`Z`](#constant-z) – Z index for vectors
- [`HORIZONTAL`](#constant-horizontal) – Define a horizontal orientation
- [`VERTICAL`](#constant-vertical) – Define a vertical orientation
- [`SIDES`](#constant-sides) – All cardinals directions
- [`INCH`](#constant-inch) – A constant containing the  number of millimeters in an inch. `25.4`
- [`FEET`](#constant-feet) – Defines the length of one foot in millimeters.
- [`MM2_TO_M2`](#constant-mm2_to_m2) – Conversion factor from square millimeters to square meters.
- [`MM3_TO_M3`](#constant-mm3_to_m3) – Conversion factor from cubic millimeters to cubic meters.
- [`OFFSET`](#constant-offset) – Minimum offset
- [`CLEARANCE`](#constant-clearance) – Boolean operation clearance
- [`CR`](#constant-cr) – Carriage return
- [`EPSILON`](#constant-epsilon) – A tiny value to compare floating point values.  `1e-9`
- [`meters()`](#function-meters) – Converts lengths from meters to millimeters.
- [`asMeters()`](#function-asmeters) – Converts lengths from meters to millimeters.
- [`mm2_to_m2()`](#function-mm2_to_m2) – Converts an area from square millimeters to square meters.
- [`mm3_to_m3()`](#function-mm3_to_m3) – Converts volume from cubic millimeters to cubic meters.
- [`GRAVITY`](#constant-gravity) – Standard gravitational acceleration in meters per second squared.
- [`RENDER_SIMPLIFIED`](#constant-render_simplified) – Rendering detail simplified
- [`RENDER_STANDARD`](#constant-render_standard) – Rendering standard
- [`RENDER_DETAILED`](#constant-render_detailed) – Rendering detailed
- [`VIEW_3D`](#constant-view_3d) – Rendering view in 3D
- [`VIEW_PLAN`](#constant-view_plan) – Rendering view in plan
- [`VIEW_ELEVATION`](#constant-view_elevation) – Rendering view in elevation
- [`isViewPlan()`](#function-isviewplan) – Checks if the current view is a plan view.
- [`isViewElevation()`](#function-isviewelevation) – Checks if the current view is an elevation view.
- [`isView3D()`](#function-isview3d) – Checks if the current view is a 3D view.
- [`isHorizontal()`](#function-ishorizontal) – Checks if a direction vector is horizontal.
- [`isVertical()`](#function-isvertical) – Checks if a direction vector is vertical.
- [`rendering()`](#function-rendering) – Returns the current rendering detail level.
- [`valueByRendering()`](#function-valuebyrendering) – Returns a value based on the current rendering level.
- [`corners()`](#function-corners) – Returns the four corner anchors of a specified face.
- [`MATERIAL_DENSITY`](#constant-material_density) – Index for material density value (kg/m³)
- [`MATERIAL_COMPRESSIVE_STRENGTH`](#constant-material_compressive_strength) – Index for material compressive strength (MPa)
- [`MATERIAL_ELASTICITY`](#constant-material_elasticity) – Index for material elasticity/modulus of elasticity (GPa)
- [`MATERIAL_STRENGTH_CLASS`](#constant-material_strength_class) – Index for material strength classification
- [`MATERIAL_APPLICATION`](#constant-material_application) – Index for recommended applications
- [`MATERIAL_DESCRIPTION`](#constant-material_description) – Index for general description of the material
- [`WOOD`](#constant-wood) – Material type identifier for wood.
- [`METAL`](#constant-metal) – Material type identifier for metal.
- [`MASONRY`](#constant-masonry) – Material type identifier for masonry.
- [`STRUCTURE_MATERIAL_FAMILIES`](#constant-structure_material_families) – Defines the list of valid material families for staircase components.
- [`isValidMaterialFamilies()`](#function-isvalidmaterialfamilies) – Validates if a material family is defined and supported.
- [`materialFamilyToMaterial()`](#function-materialfamilytomaterial) – Maps a material family to a default material name.


### Constant: X

**Synopsis:** X index for vectors

**Example 1:** To get the X component of a vector

    include <_core/constants.scad>
    x = anchor[X];

<br clear="all" /><br/>

---

### Constant: Y

**Synopsis:** Y index for vectors

**Example 1:** To get the Y component of a vector

    include <_core/constants.scad>
    y = anchor[Y];

<br clear="all" /><br/>

---

### Constant: Z

**Synopsis:** Z index for vectors

**Example 1:** To get the Z component of a vector

    include <_core/constants.scad>
    z = anchor[Z];

<br clear="all" /><br/>

---

### Constant: HORIZONTAL

**Synopsis:** Define a horizontal orientation

---

### Constant: VERTICAL

**Synopsis:** Define a vertical orientation

---

### Constant: SIDES

**Synopsis:** All cardinals directions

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

### Constant: FEET

**Synopsis:** Defines the length of one foot in millimeters.

**Topics:** [Units](Topics#units), [Conversion](Topics#conversion)

**See Also:** [INCH](#constant-inch)

**Usage:** 

- length = FEET; // Use as a unit multiplier (e.g., 2 * FEET)

**Description:** 

Represents the length of one foot, defined as 12 inches, where each inch is 25.4 mm.
This constant facilitates unit conversions for dimensions in feet, ensuring consistency
in metric-based OpenSCAD designs.

**Example 1:** 

    include <_core/constants.scad>
    INCH = 25.4; // mm
    FEET = 12 * INCH; // 304.8 mm
    cube([FEET, FEET, FEET]); // 1x1x1 ft cube

<br clear="all" /><br/>

---

### Constant: MM2\_TO\_M2

**Synopsis:** Conversion factor from square millimeters to square meters.

**Topics:** [Units](Topics#units), [Conversion](Topics#conversion), [Area](Topics#area)

**See Also:** [MM3\_TO\_M3](#constant-mm3_to_m3)

**Usage:** 

- area_m2 = area_mm2 * MM2_TO_M2; // Convert mm² to m²

**Description:** 

Defines the conversion factor for transforming an area from square millimeters (mm²)
to square meters (m²). The value 1e-6 (0.000001) reflects that 1 mm² = 0.000001 m²,
facilitating accurate area calculations in metric-based OpenSCAD designs.

**Example 1:** 

    include <_core/constants.scad>
    MM2_TO_M2 = 1e-6;
    area_mm2 = 1000 * 1000; // 1 m² in mm²
    area_m2 = area_mm2 * MM2_TO_M2; // Convert to m²
    echo(area_m2); // Outputs: 1
    cube([1000, 1000, 1]); // 1x1 m base for visualization

<br clear="all" /><br/>

---

### Constant: MM3\_TO\_M3

**Synopsis:** Conversion factor from cubic millimeters to cubic meters.

**Topics:** [Units](Topics#units), [Conversion](Topics#conversion), [Volume](Topics#volume)

**See Also:** [MM2\_TO\_M2](#constant-mm2_to_m2)

**Usage:** 

- volume_m3 = volume_mm3 * MM3_TO_M3; // Convert mm³ to m³

**Description:** 

Defines the conversion factor for transforming a volume from cubic millimeters (mm³)
to cubic meters (m³). The value 1e-9 (0.000000001) reflects that 1 mm³ = 0.000000001 m³,
facilitating accurate volume calculations in metric-based OpenSCAD designs, such as
for concrete cost estimation.

**Example 1:** 

    include <_core/constants.scad>
    MM3_TO_M3 = 1e-9;
    volume_mm3 = 1000 * 1000 * 1000; // 1 m³ in mm³
    volume_m3 = volume_mm3 * MM3_TO_M3; // Convert to m³
    echo(volume_m3); // Outputs: 1

<br clear="all" /><br/>

---

### Constant: OFFSET

**Synopsis:** Minimum offset

---

### Constant: CLEARANCE

**Synopsis:** Boolean operation clearance

---

### Constant: CR

**Synopsis:** Carriage return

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

**See Also:** [asMeters()](#function-asmeters)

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

### Function: asMeters()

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
    scalar_m = asMeters(1500); // Returns 1.5

<br clear="all" /><br/>

---

### Function: mm2\_to\_m2()

**Synopsis:** Converts an area from square millimeters to square meters.

**Topics:** [Construction](Topics#construction), [Unit Conversion](Topics#unit-conversion)

**Description:** 

Converts a given area value from square millimeters (mm²) to square meters (m²).
Uses the conversion factor 1 mm² = 1e-6 m² for precision.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`mm2`                | Area in square millimeters (mm²).

**Example 1:** 

    include <_core/constants.scad>
    area_mm2 = 1645578.24;
    area_m2 = mm2_to_m2(area_mm2);
    echo(area_m2); // Outputs: 1.64557824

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

<img align="left" alt="mm3\_to\_m3() Example 1" src="images/constants/mm3_to_m3.png" width="240" height="180">

    include <_core/constants.scad>
    volume_mm3 = 3000 * 3000 * 200; // 3m x 3m x 200mm slab
    volume_m3 = mm3_to_m3(volume_mm3);
    echo("Volume:", volume_m3, "m³"); // Outputs: Volume: 1.8 m³
    highlight() cuboid([3000, 3000, 200]); // Visualize slab

<br clear="all" /><br/>

---

### Constant: GRAVITY

**Synopsis:** Standard gravitational acceleration in meters per second squared.

**Topics:** [Physics](Topics#physics), [Structural](Topics#structural), [Calculations](Topics#calculations)

**See Also:** [MM3\_TO\_M3](#constant-mm3_to_m3)

**Usage:** 

- force = mass * GRAVITY; // Calculate force in Newtons

**Description:** 

Defines the standard gravitational acceleration on Earth, 9.81 m/s², used for
physics-based calculations such as weight or structural load analysis.

**Example 1:** 

    include <_core/constants.scad>
    GRAVITY = 9.81; // m/s²
    MM3_TO_M3 = 1e-9; // m³/mm³
    volume_mm3 = 1000 * 1000 * 1000; // 1 m³ in mm³
    volume_m3 = volume_mm3 * MM3_TO_M3; // 1 m³
    density = 2400; // kg/m³ (concrete)
    mass = volume_m3 * density; // kg
    weight = mass * GRAVITY; // N
    echo(weight); // Outputs: 23544 N
    cube([1000, 1000, 1000]); // 1x1x1 m cube

<br clear="all" /><br/>

---

### Constant: RENDER\_SIMPLIFIED

**Synopsis:** Rendering detail simplified

**Topics:** [Constants](Topics#constants)

**See Also:** [RENDER\_STANDARD](#constant-render_standard), [RENDER\_DETAILED](#constant-render_detailed)

**Example 1:** Usage to define a simplified rendering:

    include <_core/constants.scad>
    $RD = RENDER_SIMPLIFIED;

<br clear="all" /><br/>

---

### Constant: RENDER\_STANDARD

**Synopsis:** Rendering standard

**Topics:** [Constants](Topics#constants)

**See Also:** [RENDER\_SIMPLIFIED](#constant-render_simplified), [RENDER\_DETAILED](#constant-render_detailed)

**Example 1:** Usage to define a standard rendering:

    include <_core/constants.scad>
    $RD = RENDER_STANDARD;

<br clear="all" /><br/>

---

### Constant: RENDER\_DETAILED

**Synopsis:** Rendering detailed

**Topics:** [Constants](Topics#constants)

**See Also:** [RENDER\_SIMPLIFIED](#constant-render_simplified), [RENDER\_STANDARD](#constant-render_standard)

**Example 1:** Usage to define a detailed rendering:

    include <_core/constants.scad>
    $RD = RENDER_DETAILED;

<br clear="all" /><br/>

---

### Constant: VIEW\_3D

**Synopsis:** Rendering view in 3D

**Topics:** [Constants](Topics#constants)

**See Also:** [VIEW\_ELEVATION](#constant-view_elevation), [VIEW\_PLAN](#constant-view_plan)

**Example 1:** Usage to define rendering in 3D

    include <_core/constants.scad>
    $viewType = RENDER_DETAILED;

<br clear="all" /><br/>

---

### Constant: VIEW\_PLAN

**Synopsis:** Rendering view in plan

**Topics:** [Constants](Topics#constants)

**See Also:** [VIEW\_3D](#constant-view_3d), [VIEW\_ELEVATION](#constant-view_elevation)

**Example 1:** Usage to define rendering in plan

    include <_core/constants.scad>
    $viewType = VIEW_PLAN;

<br clear="all" /><br/>

---

### Constant: VIEW\_ELEVATION

**Synopsis:** Rendering view in elevation

**Topics:** [Constants](Topics#constants)

**See Also:** [VIEW\_3D](#constant-view_3d), [VIEW\_PLAN](#constant-view_plan)

**Example 1:** Usage to define rendering in elevation

    include <_core/constants.scad>
    $viewType = VIEW_ELEVATION;

<br clear="all" /><br/>

---

### Function: isViewPlan()

**Synopsis:** Checks if the current view is a plan view.

**Topics:** [ViewManagement](Topics#viewmanagement)

**See Also:** [isViewElevation()](#function-isviewelevation), [isView3D()](#function-isview3d)

**Usage:** 

- bool = isViewPlan();

**Description:** 

Returns true if the special variable $viewType is defined and equals VIEW_PLAN,
indicating a 2D top-down view. Returns false otherwise.

**Context Variables:** 

Variables | Definition
--------- | ----------
$viewType | String indicating the view type (e.g., VIEW_PLAN, VIEW_ELEVATION, VIEW_3D).

**Example 1:** 

    include <_core/constants.scad>
    $viewType = VIEW_PLAN;
    if (isViewPlan()) {
        echo("Plan view active");
        square([1000, 1000]); // 1x1 m square for plan view
    }

<br clear="all" /><br/>

---

### Function: isViewElevation()

**Synopsis:** Checks if the current view is an elevation view.

**Topics:** [ViewManagement](Topics#viewmanagement)

**See Also:** [isViewPlan()](#function-isviewplan), [isView3D()](#function-isview3d)

**Usage:** 

- bool = isViewElevation();

**Description:** 

Returns true if the special variable $viewType is defined and equals VIEW_ELEVATION,
indicating a 2D side view. Returns false otherwise.

**Context Variables:** 

Variables | Definition
--------- | ----------
$viewType | String indicating the view type (e.g., VIEW_PLAN, VIEW_ELEVATION, VIEW_3D).

**Example 1:** 

    include <_core/constants.scad>
    $viewType = VIEW_ELEVATION;
    if (isViewElevation()) {
        echo("Elevation view active");
        square([1000, 100]); // 1 m wide, 100 mm tall for elevation
    }

<br clear="all" /><br/>

---

### Function: isView3D()

**Synopsis:** Checks if the current view is a 3D view.

**Topics:** [ViewManagement](Topics#viewmanagement)

**See Also:** [isViewPlan()](#function-isviewplan), [isViewElevation()](#function-isviewelevation)

**Usage:** 

- bool = isView3D();

**Description:** 

Returns true if the special variable $viewType is undefined (defaulting to 3D view)
or equals VIEW_3D, indicating a 3D perspective view. Returns false otherwise.

**Context Variables:** 

Variables | Definition
--------- | ----------
$viewType | String indicating the view type (e.g., VIEW_PLAN, VIEW_ELEVATION, VIEW_3D).

**Example 1:** 

    include <_core/constants.scad>
    $viewType = VIEW_3D;
    if (isView3D()) {
        echo("3D view active");
        cube([1000, 1000, 100]); // 1x1 m, 100 mm tall cube
    }

<br clear="all" /><br/>

---

### Function: isHorizontal()

**Synopsis:** Checks if a direction vector is horizontal.

**Topics:** [Geometry](Topics#geometry), [Orientation](Topics#orientation)

**See Also:** [isVertical()](#function-isvertical)

**Usage:** 

- bool = isHorizontal(dir);

**Description:** 

Returns true if the input direction vector has a zero y-component (dir.y == 0),
indicating it lies in the horizontal plane (e.g., along the x-axis in 2D or xz-plane
in 3D). Used for orientation checks in geometric designs.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`dir`                | 2D or 3D vector to check (e.g., [x, y] or [x, y, z]). No default.

**Example 1:** 

    include <_core/constants.scad>
    dir = [1, 0, 0]; // x-axis
    if (isHorizontal(dir)) {
        echo("Direction is horizontal");
        translate([0, 0, 500]) cube([1000, 10, 10]); // 1 m long along x
    }

<br clear="all" /><br/>

---

### Function: isVertical()

**Synopsis:** Checks if a direction vector is vertical.

**Topics:** [Geometry](Topics#geometry), [Orientation](Topics#orientation)

**See Also:** [isHorizontal()](#function-ishorizontal)

**Usage:** 

- bool = isVertical(dir);

**Description:** 

Returns true if the input direction vector has a zero x-component (dir.x == 0),
indicating it lies in the vertical plane (e.g., along the y-axis in 2D or yz-plane
in 3D). Used for orientation checks in geometric designs.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`dir`                | 2D or 3D vector to check (e.g., [x, y] or [x, y, z]). No default.

**Example 1:** 

    include <_core/constants.scad>
    dir = [0, 1, 0]; // y-axis
    if (isVertical(dir)) {
        echo("Direction is vertical");
        translate([500, 0, 0]) cube([10, 1000, 10]); // 1 m tall along y
    }

<br clear="all" /><br/>

---

### Function: rendering()

**Synopsis:** Returns the current rendering detail level.

**Topics:** [Rendering](Topics#rendering), [Functions](Topics#functions)

**See Also:** [RENDER\_SIMPLIFIED](#constant-render_simplified), [RENDER\_STANDARD](#constant-render_standard), [RENDER\_DETAILED](#constant-render_detailed), [valueByRendering()](#function-valuebyrendering)

**Usage:** 

- level = rendering(); // Get current rendering level

**Description:** 

Retrieves the rendering detail level from the $RD special variable, defaulting to
RENDER_STANDARD if undefined. Use this to control rendering behavior in modules.

**Example 1:** Conditional rendering based on level

    include <_core/constants.scad>
    ColorScheme=Tomorrow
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

### Function: valueByRendering()

**Synopsis:** Returns a value based on the current rendering level.

**Topics:** [Rendering](Topics#rendering), [Geometry](Topics#geometry)

**See Also:** [RENDER\_SIMPLIFIED](#constant-render_simplified), [RENDER\_STANDARD](#constant-render_standard), [RENDER\_DETAILED](#constant-render_detailed)

**Usage:** 

- value = valueByRendering(simple, standard, detailed);

**Description:** 

Selects a value based on the rendering level returned by rendering(), typically used to adjust geometric detail
(e.g., $fn for circular geometry or text). Returns 'simple' for RENDER_SIMPLIFIED, 'standard' for RENDER_STANDARD,
and 'detailed' (falling back to 'standard' if undefined) for RENDER_DETAILED. Assumes rendering() returns one of
RENDER_SIMPLIFIED, RENDER_STANDARD, or RENDER_DETAILED. Commonly used to balance rendering performance and quality
in modules like pillar() or beam().

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`simple`             | Value for simplified rendering (e.g., low $fn like 16).
`standard`           | Value for standard rendering (e.g., moderate $fn like 32).
`detailed`           | Value for detailed rendering (e.g., high $fn like 64). Default: undef (falls back to standard)

**Returns:** 

The selected value based on the rendering level.

**Example 1:** 

    include <_core/constants.scad>
    fn = valueByRendering(simple=16, standard=32, detailed=64); // Returns 16, 32, or 64 based on rendering()

<br clear="all" /><br/>

**Example 2:** Simplified rendered cylinder

<img align="left" alt="valueByRendering() Example 2" src="images/constants/valuebyrendering_2.png" width="240" height="180">

<br clear="all" />

    include <_core/constants.scad>
    $RD = RENDER_SIMPLIFIED;
    cyl(d=100,length=100,$fn=valueByRendering(simple=16, standard=32, detailed=64));

**Example 3:** Standard rendered cylinder

<img align="left" alt="valueByRendering() Example 3" src="images/constants/valuebyrendering_3.png" width="240" height="180">

<br clear="all" />

    include <_core/constants.scad>
    $RD = RENDER_STANDARD;
    cyl(d=100,length=100,$fn=valueByRendering(simple=16, standard=32, detailed=64));

**Example 4:** Detailes rendered cylinder

<img align="left" alt="valueByRendering() Example 4" src="images/constants/valuebyrendering_4.png" width="240" height="180">

<br clear="all" />

    include <_core/constants.scad>
    $RD = RENDER_DETAILED;
    cyl(d=100,length=100,$fn=valueByRendering(simple=16, standard=32, detailed=64));

---

### Function: corners()

**Synopsis:** Returns the four corner anchors of a specified face.

**Topics:** [Geometry](Topics#geometry), [Anchors](Topics#anchors), [Utilities](Topics#utilities)

**Usage:** 

- corners(face); // Returns bottom face corners

**Description:** 

Given a face anchor (e.g., BOT, TOP, FWD), returns a list of four corner anchors
combining directional vectors (e.g., BACK+LEFT). Useful for attaching objects to
the corners of a face on a 3D object. Returns undef for invalid faces.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`face`               | The face anchor (e.g., BOT, TOP, FWD, BACK, RIGHT, LEFT). No default.

**Example 1:** Attaching cuboid to top corners

<img align="left" alt="corners() Example 1" src="images/constants/corners.png" width="320" height="240">

<br clear="all" />

    include <_core/constants.scad>
    cuboid(50) attach(TOP, BOT,align=corners(TOP)) cuboid(10,$color="Blue");

**Example 2:** Attaching cuboid to right corners

<img align="left" alt="corners() Example 2" src="images/constants/corners_2.png" width="320" height="240">

<br clear="all" />

    include <_core/constants.scad>
    cuboid(50) attach(RIGHT,LEFT, align=corners(RIGHT)) cuboid(10,$color="Red");

**Example 3:** Attaching cuboid to front corners

<img align="left" alt="corners() Example 3" src="images/constants/corners_3.png" width="320" height="240">

<br clear="all" />

    include <_core/constants.scad>
    cuboid(50) attach(FRONT,BACK, align=corners(FRONT)) cuboid(10,$color="Green");

---

### Constant: MATERIAL\_DENSITY

**Synopsis:** Index for material density value (kg/m³)

---

### Constant: MATERIAL\_COMPRESSIVE\_STRENGTH

**Synopsis:** Index for material compressive strength (MPa)

---

### Constant: MATERIAL\_ELASTICITY

**Synopsis:** Index for material elasticity/modulus of elasticity (GPa)

---

### Constant: MATERIAL\_STRENGTH\_CLASS

**Synopsis:** Index for material strength classification

---

### Constant: MATERIAL\_APPLICATION

**Synopsis:** Index for recommended applications

---

### Constant: MATERIAL\_DESCRIPTION

**Synopsis:** Index for general description of the material

---

### Constant: WOOD

**Synopsis:** Material type identifier for wood.

**Topics:** [Materials](Topics#materials), [Structural](Topics#structural)

**See Also:** [METAL](#constant-metal), [MASONRY](#constant-masonry)

**Usage:** 

- material = WOOD; // Set material type to wood

**Description:** 

Defines the material type identifier for wood, assigned the value 1. Used in
structural or engineering designs to specify wood as a material, enabling material-specific
calculations such as density, cost, or weight.

---

### Constant: METAL

**Synopsis:** Material type identifier for metal.

**Topics:** [Materials](Topics#materials), [Structural](Topics#structural)

**See Also:** [WOOD](#constant-wood), [MASONRY](#constant-masonry)

**Usage:** 

- material = METAL; // Set material type to metal

**Description:** 

Defines the material type identifier for metal, assigned the value 2. Used in
structural or engineering designs to specify metal as a material, enabling material-specific
calculations such as density, cost, or weight.

---

### Constant: MASONRY

**Synopsis:** Material type identifier for masonry.

**Topics:** [Materials](Topics#materials), [Structural](Topics#structural)

**See Also:** [WOOD](#constant-wood), [METAL](#constant-metal)

**Usage:** 

- material = MASONRY; // Set material type to masonry

**Description:** 

Defines the material type identifier for masonry (e.g., concrete, brick), assigned the
value 3. Used in structural or engineering designs to specify masonry as a material,
enabling material-specific calculations such as density, cost, or weight.

---

### Constant: STRUCTURE\_MATERIAL\_FAMILIES

**Synopsis:** Defines the list of valid material families for staircase components.

**Topics:** [Materials](Topics#materials), [Validation](Topics#validation)

**See Also:** [isValidMaterialFamilies()](#function-isvalidmaterialfamilies), [materialFamilyToMaterial()](#function-materialfamilytomaterial), [stairs()](./stairs.scad#module-stairs), [handrail()](./stairs.scad#module-handrail)

**Description:** 

A list of strings representing the supported material families for staircase-related modules.
Includes WOOD, METAL, and MASONRY. Used by validation functions like
isValidMaterialFamilies() to ensure the `family` argument is valid, and by
materialFamilyToMaterial() to map families to specific materials (e.g., WOOD to "Pine").

**Example 1:** 

    include <_core/constants.scad>
    // Check if a material family is valid
    valid = isValidMaterialFamilies(WOOD);  // Returns true
    echo("Is Wood valid?", valid);
    // Map a family to a material
    material = materialFamilyToMaterial(METAL);  // Returns "Steel"
    echo("Material for Metal:", material);

<br clear="all" /><br/>

---

### Function: isValidMaterialFamilies()

**Synopsis:** Validates if a material family is defined and supported.

**Topics:** [Materials](Topics#materials), [Validation](Topics#validation)

**See Also:** [stairs()](./stairs.scad#module-stairs), [handrail()](./stairs.scad#module-handrail)

**Usage:** 

- valid = isValidMaterialFamilies(value);

**Description:** 

Checks if the provided value is a defined string and exists in the list of supported material families
(e.g., WOOD, METAL, MASONRY). Used to validate the `family` argument in staircase-related modules.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`value`              | The material family to validate (e.g., WOOD).

**Example 1:** 

    include <_core/constants.scad>
    valid = isValidMaterialFamilies(WOOD);  // Returns true
    valid = isValidMaterialFamilies("Plastic"); // Returns false
    echo("Is Wood valid?", valid);

<br clear="all" /><br/>

---

### Function: materialFamilyToMaterial()

**Synopsis:** Maps a material family to a default material name.

**Topics:** [Materials](Topics#materials), [Mapping](Topics#mapping)

**See Also:** [isValidMaterialFamilies()](#function-isvalidmaterialfamilies), [stairs()](./stairs.scad#module-stairs), [handrail()](./stairs.scad#module-handrail)

**Usage:** 

- material = materialFamilyToMaterial(family);

**Description:** 

Converts a material family (e.g., WOOD, METAL, MASONRY) to a specific default material name
(e.g., "Pine", "Steel", "Concrete"). Returns undef for invalid families. Used to set default materials
in staircase-related modules for rendering or metadata.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`family`             | The material family to map (e.g., WOOD).

**Example 1:** 

    include <_core/constants.scad>
    material = materialFamilyToMaterial(WOOD);  // Returns "Pine"
    material = materialFamilyToMaterial(METAL); // Returns "Steel"
    material = materialFamilyToMaterial("Plastic"); // Returns undef
    echo("Material for Wood:", material);

<br clear="all" /><br/>

---

