# LibFile: roof.scad


To use, add the following lines to the beginning of your file:

    include <roof.scad>

## File Contents

- [`gableRoof()`](#module-gableroof) – Creates a gabled roof structure with adjustable pitch and dimensions.
- [`roofCut()`](#module-roofcut) – Creates a slanted roof cutout with configurable rotation and dimensions.
- [`hippedRoof()`](#module-hippedroof) – Creates a hipped roof structure with adjustable dimensions and pitch.
- [`ridgeBeam()`](#module-ridgebeam) – Places a rafter along the ridge line of a roof structure.
- [`hipsBeam()`](#module-hipsbeam) – Places rafters along hip edges of a roof structure.
- [`roofFrame()`](#module-roofframe) – Generates a roof frame with rafters along a 2D mask.
- [`rafter()`](#module-rafter) – Creates a 3D rafter with optional pitched ends.


### Module: gableRoof()

**Synopsis:** Creates a gabled roof structure with adjustable pitch and dimensions.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry), [Roofing](Topics#roofing)

**Usage:** 

- gableRoof(pitch,axis,l,w,h,wall,thickness);

**Description:** 

Generates a gabled roof by forming a triangular prism atop a base structure.
The module uses global variables ($space_length, $space_width, $space_height, $space_wall)
for defaults, supporting flexible architectural prototyping. The gable can be oriented
along the X or Y axis with a specified pitch angle.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`pitch`              | Roof pitch angle in degrees [default: 30].
`axis`               | Gable orientation axis (RIGHT for X, BACK for Y) [default: RIGHT].
`l`                  | Length of the roof base [default: $space_length].
`w`                  | Width of the roof base [default: $space_width].
`h`                  | Height of the base structure [default: $space_height].
`wall`               | Wall thickness [default: $space_wall].
`debug`              | Enable debug mode for visualization [default: false].

**Example 1:** Gable along Y-axis

<img align="left" alt="gableRoof() Example 1" src="images/roof/gableroof.png" width="320" height="240">

    include <roof.scad>
    include <space.scad>
    space(10,8,5,debug=true)
       gableRoof(pitch=30, axis=RIGHT, debug=true);

<br clear="all" /><br/>

**Example 2:** Gable along X-axis

<img align="left" alt="gableRoof() Example 2" src="images/roof/gableroof_2.png" width="320" height="240">

    include <roof.scad>
    include <space.scad>
    space(2,2,1.7,except=[LEFT,RIGHT],debug=true)
       gableRoof(pitch=25,axis=BACK, closed = false);

<br clear="all" /><br/>

**Example 3:** Gable roof closed

<img align="left" alt="gableRoof() Example 3" src="images/roof/gableroof_3.png" width="320" height="240">

    include <roof.scad>
    include <space.scad>
    space(2,2,1.7,except=[LEFT,RIGHT],debug=true)
       gableRoof( axis=BACK, pitch=25, closed = true);

<br clear="all" /><br/>

---

### Module: roofCut()

**Synopsis:** Creates a slanted roof cutout with configurable rotation and dimensions.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry), [Modification](Topics#modification)

**Usage:** 

- roofCut(angle,rot_axis,rot_anchor,axis,[height_cut]);

**Description:** 

Generates a roof cutout by applying a wedge-shaped subtraction along a specified axis.
The module supports rotation around X or Y axes, with adjustable angles and anchor points.
It uses global variables ($space_length, $space_width, $space_wall, $space_height) as defaults,
ensuring flexibility in architectural designs.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`angle`              | Roof slant angle in degrees [default: 0].
`rot_axis`           | Axis of rotation (e.g., RIGHT for X, UP for Y) [default: RIGHT].
`rot_anchor`         | Anchor point for rotation (-1, 0, 1 for left/center/right) [default: CENTER].
`axis`               | Unused parameter (reserved for future expansion).
`height_cut`         | Vertical height to subtract from $space_height [default: 0].
`l`                  | Length of the roof base [default: $space_length].
`w`                  | Width of the roof base [default: $space_width].
`wall`               | Wall thickness [default: $space_wall].

**Example 1:** 

<img align="left" alt="roofCut() Example 1" src="images/roof/roofcut.png" width="320" height="240">

<br clear="all" />

    include <roof.scad>
    include <space.scad>
    space(l=2,w=2,h=3,debug=true)
        roofCut(angle=45, rot_axis=RIGHT) cuboid([10, 8, 5], chamfer=0.5);

**Example 2:** 

<img align="left" alt="roofCut() Example 2" src="images/roof/roofcut_2.png" width="320" height="240">

<br clear="all" />

    include <roof.scad>
    include <space.scad>
    space(l=2,w=2,h=3,debug=true) roofCut( angle = 20, rot_axis = FWD,rot_anchor = RIGHT ) simpleRoof();

**Example 3:** Axis FWD and Anchor LEFT

<img align="left" alt="roofCut() Example 3" src="images/roof/roofcut_3.png" width="320" height="240">

<br clear="all" />

    include <roof.scad>
    include <space.scad>
    space(l=2,w=2,h=3,debug=true) {
       roofCut( angle = 20, rot_axis = FWD,rot_anchor = LEFT ) simpleRoof();
    };

**Example 4:** Axis LEFT and Anchor BACK

<img align="left" alt="roofCut() Example 4" src="images/roof/roofcut_4.png" width="320" height="240">

<br clear="all" />

    include <roof.scad>
    include <space.scad>
    space(l=2,w=2,h=3,debug=true) {
       roofCut( angle = 20, rot_axis = LEFT,rot_anchor = BACK ) simpleRoof();
    };

---

### Module: hippedRoof()

**Synopsis:** Creates a hipped roof structure with adjustable dimensions and pitch.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry), [Roofing](Topics#roofing)

**Usage:** 

- hippedRoof(pitch, l, w, h, wall, extension, debug, anchor, spin, orient);

**Description:** 

Generates a hipped roof with four sloping faces, formed as a prismoid. Supports global variables
($space_length, $space_width, $space_height, $space_wall) for defaults. Named anchors allow
attachment to slopes (front-slope, back-slope, left-slope, right-slope) and standard positions
(CENTER, TOP, BOTTOM, etc.). Stores metadata in $meta for BIM integration, mapping to IfcRoof
with PredefinedType=HIP_ROOF.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`pitch`              | Roof pitch angle in degrees (default: 30).
`l`                  | Length of the roof base in meters (default: $space_length).
`w`                  | Width of the roof base in meters (default: $space_width).
`h`                  | Height of the base structure in meters (default: $space_height).
`wall`               | Wall thickness in mm (default: $space_wall).
`extension`          | Overhang extension in mm (default: 0).
`debug`              | Enable debug mode for wireframe visualization (default: false).
`anchor`             | Anchor point for attachment (default: BOTTOM).
`spin`               | Spin angle for orientation in degrees (default: 0).
`orient`             | Orientation direction (default: UP).

**Side Effects:** 

- $roof_type = Set to "hipped".
- $roof_pitch = Set to pitch value.
- $roof_edges = Stores ridge and hip edges for external use.

**Example 1:** 

<img align="left" alt="hippedRoof() Example 1" src="images/roof/hippedroof.png" width="320" height="240">

    include <roof.scad>
    include <space.scad>
    space(3,2,2.4,200,debug=true)
       attach(TOP) highlight()
          hippedRoof(pitch=30, debug=true);

<br clear="all" /><br/>

**Example 2:** Attach to a named anchor

<img align="left" alt="hippedRoof() Example 2" src="images/roof/hippedroof_2.png" width="320" height="240">

    include <roof.scad>
    include <space.scad>
    space(3,2,2.4,200,debug=true)
       attach(TOP) highlight_this()
          hippedRoof(pitch=30, debug=true)
                attach("front-slope")
                    cuboid([500,500,800],anchor=BOT);

<br clear="all" /><br/>

---

### Module: ridgeBeam()

**Synopsis:** Places a rafter along the ridge line of a roof structure.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry), [Structures](Topics#structures)

**See Also:** [rafter()](#module-rafter), [hipsBeam()](#module-hipsbeam), [roofFrame()](#module-roofframe)

**Description:** 

Generates a ridge beam by placing a rafter along a 3D line segment defined
in the $roof_edges structure under the "ridge" key. The rafter is aligned
using alignWith, with its length set to $align_length, cross-section defined
by section, and material properties applied via material(). The module is
designed for roof designs, complementing modules like hipsBeam and roofFrame.
If $roof_edges is undefined or lacks a ridge, no geometry is generated.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`section`            | 2D vector [x, y] for rafter cross-section width (Y) and height (Z) [default: [3*INCH, 4*INCH]].
`material`           | Material name for properties (e.g., "Wood2") [default: "Wood2"].

---

### Module: hipsBeam()

**Synopsis:** Places rafters along hip edges of a roof structure.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry), [Structures](Topics#structures)

**See Also:** [rafter()](#module-rafter), [roofFrame()](#module-roofframe)

**Description:** 

Generates hip beams by placing rafters along 3D line segments (hips) defined
in the $roof_edges structure under the "hips" key. Each rafter is aligned
using alignWith, with its length set to $align_length, cross-section defined
by section, and material properties applied via material(). The module is
designed for roof designs, complementing modules like roofFrame for complete
structural assemblies. If $roof_edges is undefined or lacks hips, no geometry
is generated.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`section`            | 2D vector [x, y] for rafter cross-section width (Y) and height (Z) [default: [3*INCH, 4*INCH]].
`material`           | Material name for properties (e.g., "Wood2") [default: "Wood2"].

---

### Module: roofFrame()

**Synopsis:** Generates a roof frame with rafters along a 2D mask.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry), [Structures](Topics#structures)

**See Also:** [rafter()](#module-rafter)

**Description:** 

Creates a roof frame by placing rafters along line segments that intersect
a 2D mask polygon, defined by anchorInfo("geom"). Rafters are spaced at
regular intervals (spacing) in the specified direction (VERTICAL or
HORIZONTAL). Each rafter uses the given section dimensions and material
properties (e.g., Pine). If info is true, computes metadata including total
length, volume, weight, and cost, stored in $meta. If debug is true,
visualizes the 2D mask polygon instead of the frame. The module supports
architectural designs with customizable rafter placement and cost estimation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`rafter_section`     | 2D vector [x, y] for rafter cross-section width (Y) and height (Z) [default: [2*INCH, 4*INCH]].
`spacing`            | Distance between rafter centerlines [default: 400].
`material`           | Material name (e.g., "Pine") for density and properties [default: "Pine"].
`debug`              | If true, shows 2D mask polygon instead of frame [default: false].
`dir`                | Direction of rafter alignment: VERTICAL or HORIZONTAL [default: VERTICAL].
`info`               | If true, computes and stores metadata in $meta [default: true].
`unit_price`         | Cost per linear meter of rafter [default: 100].

**Example 1:** 

<img align="left" alt="roofFrame() Example 1" src="images/roof/roofframe.png" width="800" height="600">

<br clear="all" />

    include <roof.scad>
    include <space.scad>
    space(2,3,2,200,debug=true)
       attach(TOP)
          hippedRoof(pitch=30, extension=400, debug=false) {
               attach("front-slope")	roofFrame();
               attach("back-slope"	) 	roofFrame();
               attach("left-slope"	) 	roofFrame();
               attach("right-slope") 	roofFrame();
               ridgeBeam();
               hipsBeam();
          }

---

### Module: rafter()

**Synopsis:** Creates a 3D rafter with optional pitched ends.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry), [Extrusion](Topics#extrusion)

**See Also:** [hipsBeam()](#module-hipsbeam), [ridgeBeam()](#module-ridgebeam)

**Description:** 

Generates a rafter by extruding a 2D trapezoidal or rectangular profile
along the Y-axis. The profile’s length (X-axis) is defined by length,
with optional pitches (angles in degrees) at both ends to create sloped
edges. The cross-section’s width (Y) and height (Z) are set by section.x
and section.y. Supports anchoring, rotation, and corner rounding for
smooth edges. The debug parameter visualizes the 2D profile for inspection.
The rafter is centered by default, with BOT anchor aligning the bottom face.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`section`            | 2D vector or struct [x, y] for cross-section width (Y) and height (Z).
`length`             | Length of the rafter along X-axis.
`pitch1`             | Pitch angle (degrees) at left end (X=-length/2) [default: 0].
`pitch2`             | Pitch angle (degrees) at right end (X=length/2) [default: 0].
`anchor`             | Anchor point for positioning [default: BOT].
`spin`               | Rotation angle (degrees) around Z-axis [default: 0].
`rounding`           | Corner radius for smoothing edges [default: 0].
`debug`              | If true, shows 2D profile instead of 3D extrusion [default: false].

**Example 1:** Simple rafter

<img align="left" alt="rafter() Example 1" src="images/roof/rafter.png" width="320" height="240">

<br clear="all" />

    include <roof.scad>
    rafter(section=[60, 120], length=1200, anchor=CENTER, debug=true);

**Example 2:** Pitch 1 and 2 of 30°

<img align="left" alt="rafter() Example 2" src="images/roof/rafter_2.png" width="320" height="240">

<br clear="all" />

    include <roof.scad>
    rafter(section=[60, 120], length=1200, pitch1=30, pitch2=30, rounding=0.5);

**Example 3:** Pitch 1 of -45° and spin of 45°

<img align="left" alt="rafter() Example 3" src="images/roof/rafter_3.png" width="320" height="240">

    include <roof.scad>
    rafter(section=[60, 120], length=1200, pitch1=-45, spin=45);

<br clear="all" /><br/>

---

