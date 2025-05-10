# LibFile: constants.scad


To use, add the following lines to the beginning of your file:

    include <_core/constants.scad>

## File Contents

- [`X`](#constant-x)
- [`Y`](#constant-y)
- [`Z`](#constant-z)
- [`HORIZONTAL`](#constant-horizontal)
- [`VERTICAL`](#constant-vertical)
- [`SIDES`](#constant-sides)
- [`INCH`](#constant-inch) – A constant containing the  number of millimeters in an inch. `25.4`
- [`OFFSET`](#constant-offset)
- [`CLEARANCE`](#constant-clearance)
- [`CR`](#constant-cr)
- [`EPSILON`](#constant-epsilon) – A tiny value to compare floating point values.  `1e-9`
- [`meters()`](#function-meters) – Converts lengths from meters to millimeters.
- [`asMeters()`](#function-asmeters) – Converts lengths from meters to millimeters.
- [`mm2_to_m2()`](#function-mm2_to_m2) – Converts an area from square millimeters to square meters.
- [`mm3_to_m3()`](#function-mm3_to_m3) – Converts volume from cubic millimeters to cubic meters.
- [`GRAVITY`](#constant-gravity)
- [`RENDER_SIMPLIFIED`](#constant-render_simplified)
- [`RENDER_STANDARD`](#constant-render_standard)
- [`RENDER_DETAILED`](#constant-render_detailed)
- [`VIEW_3D`](#constant-view_3d)
- [`VIEW_PLAN`](#constant-view_plan)
- [`VIEW_ELEVATION`](#constant-view_elevation)
- [`rendering()`](#function-rendering) – Returns the current rendering detail level.
- [`valueByRendering()`](#function-valuebyrendering) – Returns a value based on the current rendering level.
- [`corners()`](#function-corners) – Returns the four corner anchors of a specified face.
- [`MATERIAL_DENSITY`](#constant-material_density)
- [`MATERIAL_COMPRESSIVE_STRENGTH`](#constant-material_compressive_strength)
- [`MATERIAL_ELASTICITY`](#constant-material_elasticity)
- [`MATERIAL_STRENGTH_CLASS`](#constant-material_strength_class)
- [`MATERIAL_APPLICATION`](#constant-material_application)
- [`MATERIAL_DESCRIPTION`](#constant-material_description)
- [`STRUCTURE_MATERIAL_FAMILIES`](#constant-structure_material_families) – Defines the list of valid material families for staircase components.
- [`isValidMaterialFamilies()`](#function-isvalidmaterialfamilies) – Validates if a material family is defined and supported.
- [`materialFamilyToMaterial()`](#function-materialfamilytomaterial) – Maps a material family to a default material name.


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

### Constant: HORIZONTAL

**Description:** 

Define a horizontal orientation

---

### Constant: VERTICAL

**Description:** 

Define a vertical orientation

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

### Constant: CR

**Description:** 

Carriage return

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

**Description:** 

Gravity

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

**Description:** 

Index for material density value (kg/m³)

---

### Constant: MATERIAL\_COMPRESSIVE\_STRENGTH

**Description:** 

Index for material compressive strength (MPa)

---

### Constant: MATERIAL\_ELASTICITY

**Description:** 

Index for material elasticity/modulus of elasticity (GPa)

---

### Constant: MATERIAL\_STRENGTH\_CLASS

**Description:** 

Index for material strength classification

---

### Constant: MATERIAL\_APPLICATION

**Description:** 

Index for recommended applications

---

### Constant: MATERIAL\_DESCRIPTION

**Description:** 

Index for general description of the material

---

### Constant: STRUCTURE\_MATERIAL\_FAMILIES

**Synopsis:** Defines the list of valid material families for staircase components.

**Topics:** [Materials](Topics#materials), [Validation](Topics#validation)

**See Also:** [isValidMaterialFamilies()](#function-isvalidmaterialfamilies), [materialFamilyToMaterial()](#function-materialfamilytomaterial), [stairs()](./stairs.scad#module-stairs), [handrail()](./stairs.scad#module-handrail)

**Description:** 

A list of strings representing the supported material families for staircase-related modules.
Includes "Wood", "Metal", and "Masonry". Used by validation functions like
isValidMaterialFamilies() to ensure the `family` argument is valid, and by
materialFamilyToMaterial() to map families to specific materials (e.g., "Wood" to "Pine").

**Example 1:** 

    include <_core/constants.scad>
    // Check if a material family is valid
    valid = isValidMaterialFamilies("Wood");  // Returns true
    echo("Is Wood valid?", valid);
    // Map a family to a material
    material = materialFamilyToMaterial("Metal");  // Returns "Steel"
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
(e.g., "Wood", "Metal", "Masonry"). Used to validate the `family` argument in staircase-related modules.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`value`              | The material family to validate (e.g., "Wood").

**Example 1:** 

    include <_core/constants.scad>
    valid = isValidMaterialFamilies("Wood");  // Returns true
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

Converts a material family (e.g., "Wood", "Metal", "Masonry") to a specific default material name
(e.g., "Pine", "Steel", "Concrete"). Returns undef for invalid families. Used to set default materials
in staircase-related modules for rendering or metadata.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`family`             | The material family to map (e.g., "Wood").

**Example 1:** 

    include <_core/constants.scad>
    material = materialFamilyToMaterial("Wood");  // Returns "Pine"
    material = materialFamilyToMaterial("Metal"); // Returns "Steel"
    material = materialFamilyToMaterial("Plastic"); // Returns undef
    echo("Material for Wood:", material);

<br clear="all" /><br/>

---

