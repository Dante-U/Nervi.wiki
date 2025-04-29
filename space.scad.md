# LibFile: space.scad


To use, add the following lines to the beginning of your file:

    include <Nervi/space.scad>

## File Contents

- [`WALL_DEFAULT`](#constant-wall_default)
- [`space()`](#module-space) – Creates a 3D architectural space with walls and optional metadata.
- [`attachWalls()`](#module-attachwalls) – Attaches geometry to walls of a space defined by the space module.
- [`wallAnchor()`](#function-wallanchor) – Generates a wall anchor name.
- [`wallGeometry()`](#function-wallgeometry) – Generates 2D points for a wall's surface in a space.
- [`spaceWrapper()`](#module-spacewrapper) – Wraps a space with attachment capabilities.
- [`placeOpening()`](#module-placeopening) – Places openings (e.g., doors, windows) on space walls.
- [`slab()`](#module-slab) – Creates a parametric slab with customizable dimensions
- [`hasSpaceParent()`](#function-hasspaceparent) – Checks if the space module is a direct parent in the call stack.
- [`divider()`](#module-divider) – Creates a divider wall within a space.
- [`roomBound()`](#function-roombound) – Calculates the bounding box of a room including wall thickness.
- [`graduatedWall()`](#module-graduatedwall) – Creates a wall with alternating colored segments.


### Constant: WALL\_DEFAULT

**Description:** 

Wall default thickness

---

### Module: space()

**Synopsis:** Creates a 3D architectural space with walls and optional metadata.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry), [IFC](Topics#ifc)

**See Also:** [wallGeometry()](#function-wallgeometry)

**Description:** 

Generates a rectangular space defined by length, width, height, and wall thickness.
Supports custom anchors, exclusions, and IFC metadata for architectural modeling.
Renders walls in 3D views or outlines in 2D plan views, with optional room name
and area text. Uses context variables for defaults and supports attachments.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | Length of the space (m) [default: $space_length].
`w`                  | Width of the space (m) [default: $space_width].
`h`                  | Height of the space (m) [default: $space_height].
`wall`               | Wall thickness (m) [default: $space_wall or 0.2].
`wall_material`      | Wall material name [default: "Plaster"].
`debug`              | Enable debug visualization [default: false].
`except`             | List of sides to exclude (e.g., ["FRONT"]) [default: []].
`anchor`             | Anchor point for positioning [default: BOTTOM].
`spin`               | Rotation angle (degrees) [default: 0].
`info`               | Enable metadata output [default: false].
`name`               | Room name for plan view [default: undef].
`ifc_guid`           | IFC global unique ID [default: auto-generated].

**Context Variables:** 

Variables | Definition
--------- | ----------
$space_length | Default length (m). Optional.
$space_width | Default width (m). Optional.
$space_height | Default height (m). Optional.
$space_wall | Default wall thickness (m). Optional.

**Example 1:** 

<img align="left" alt="space() Example 1" src="images/space/space.png" width="320" height="240">

<br clear="all" />

    include <Nervi/space.scad>
    space(l=3, w=2, h=2.5, wall=200, name="Room", except=["FRONT"],debug=true);

---

### Module: attachWalls()

**Synopsis:** Attaches geometry to walls of a space defined by the space module.

**Topics:** [Architecture](Topics#architecture), [Attachment](Topics#attachment), [Geometry](Topics#geometry)

**See Also:** [space()](#module-space), [wallAnchor()](#function-wallanchor)

**Description:** 

Attaches child geometry to specified walls of a space, using BOSL2 anchors
from the space module. Supports inside or outside placement, respecting
exclusions unless forced. Requires space module's context variables.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`faces`              | Wall sides to attach to (BACK, RIGHT, FORWARD, LEFT, or list) [default: SIDES].
`placement`          | Attachment placement ("inside", "outside", or "both") [default: "outside"].
`force`              | Ignore $space_except exclusions [default: false].

**Side Effects:** 

- `$wall_length` is set to the length of the wall
- `$wall_height` is set to the height of the wall
- `$wall_inside` is set to true if it's inside walls
- `$wall_orient` is set to define the wall orientation

**Context Variables:** 

Variables | Definition
--------- | ----------
$space_except | List of excluded sides from space module. Optional.
$space_length | Space length (m). Required.
$space_width | Space width (m). Required.
$space_height | Space height (m). Required.
$space_wall | Wall thickness (m). Required.

**Example 1:** 

<img align="left" alt="attachWalls() Example 1" src="images/space/attachwalls.png" width="320" height="240">

    include <Nervi/space.scad>
    space(3,2,2.5,debug=true)
       attachWalls(faces=[LEFT,FRONT], placement="outside")
          material("Brick") cuboid(500,anchor=DOWN);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="attachWalls() Example 2" src="images/space/attachwalls_2.png" width="320" height="240">

    include <Nervi/space.scad>
    space(3,2,2.5,debug=true,except=[FRONT,LEFT])
       attachWalls(faces=[BACK,RIGHT], placement="inside")
          material("Brick") cuboid(500,anchor=DOWN);

<br clear="all" /><br/>

---

### Function: wallAnchor()

**Synopsis:** Generates a wall anchor name.

**Topics:** [Geometry](Topics#geometry), [Helpers](Topics#helpers)

**Description:** 

Creates a string name for a wall anchor based on side and inside flag.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`anchor`             | Wall side (BACK, RIGHT, FORWARD, LEFT). No default.
`inside`             | Inside surface [default: false].

**Example 1:** 

    include <Nervi/space.scad>
    name = wallAnchor(BACK, true); // Returns "BACK_INSIDE"

<br clear="all" /><br/>

---

### Function: wallGeometry()

**Synopsis:** Generates 2D points for a wall's surface in a space.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry)

**See Also:** [space()](#module-space), [wallAnchor()](#function-wallanchor)

**Description:** 

Returns a list of 2D points defining the surface of a wall in a space, for use with
the space module. Points form a rectangle adjusted for wall thickness and exclusions.
Supports inside or outside surfaces, accounting for adjacent excluded walls.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`side`               | Wall side (BACK, RIGHT, FORWARD, LEFT). No default.
`inside`             | Inside surface [default: false].

**Context Variables:** 

Variables | Definition
--------- | ----------
$space_length | Space length (m). Required.
$space_width | Space width (m). Required.
$space_height | Space height (m). Required.
$space_wall | Wall thickness (m). Required.
$space_except | List of excluded sides [default: []].

---

### Module: spaceWrapper()

**Synopsis:** Wraps a space with attachment capabilities.

**Topics:** [Architecture](Topics#architecture), [Attachment](Topics#attachment), [Geometry](Topics#geometry)

**See Also:** [space()](#module-space), [attachWalls()](#module-attachwalls), [wallAnchor()](#function-wallanchor)

**Description:** 

Wraps a space defined by the space module, providing a bounding box for
attachments and passing children for further processing. Ensures context
variables are set and positions children at the space's center height.
Used to encapsulate architectural elements like walls, furniture, or openings.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`None.`             

**Context Variables:** 

Variables | Definition
--------- | ----------
$space_length | Space length (m). Required.
$space_width | Space width (m). Required.
$space_height | Space height (m). Required.

---

### Module: placeOpening()

**Synopsis:** Places openings (e.g., doors, windows) on space walls.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry), [Openings](Topics#openings)

**See Also:** [space()](#module-space), [attachWalls()](#module-attachwalls), [wallAnchor()](#function-wallanchor)

**Description:** 

Positions a cuboidal opening (e.g., for doors or windows) on specified wall anchors
of a space, with optional inset and debug visualization. Applies a boolean difference
to cut the opening from the wall and supports child geometry (e.g., door frames).
Requires space module's context variables and works with attachWalls.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`anchors`            | Wall anchor(s) for placement (LEFT, RIGHT, CENTER, or list). No default.
`w`                  | Opening width (m). No default.
`h`                  | Opening height (m). No default.
`inset`              | [x, y] inset from wall edge and bottom (m) [default: [0, 0]].
`debug`              | Enable debug visualization [default: false].
`opening`            | Opening thickness ratio [default: 1].

**Context Variables:** 

Variables | Definition
--------- | ----------
$wall_length | Wall length (m). Required.
$wall_height | Wall height (m). Required.
$wall_orient | Wall orientation vector. Required.

**Example 1:** 

<img align="left" alt="placeOpening() Example 1" src="images/space/placeopening.png" width="320" height="240">

<br clear="all" />

    include <Nervi/space.scad>
    space(3,3,2.3,debug=true)
       attachWalls(faces=[FRONT], placement="both")
          cuboid(meters([$wall_length,$wall_height,0.10]))
             placeOpening(anchors=[CENTER], w=1.2, h=1.8, opening=0.5);

---

### Module: slab()

**Synopsis:** Creates a parametric slab with customizable dimensions

**Topics:** [Architecture](Topics#architecture), [Rooms](Topics#rooms), [Ground](Topics#ground), [Slab](Topics#slab), [Interior Design](Topics#interior-design), [IFC](Topics#ifc)

**Usage:** 

- slab(length, width, wall, thickness, material, unit_price, anchor, spin, info, ifc_guid);

**Description:** 

Generates a concrete slab with dimensions matching the parent space’s footprint, auto-positioned
at the bottom (anchor=TOP) when a direct child of the space module. Calculates volume, weight,
and cost using material properties from masonrySpecs and unit_price (cost per m³). Stores
metadata in $meta for BIM integration. In IFC, maps to IfcSlab with PredefinedType=BASESLAB.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Length in meters (default: $space_length or 1).
`width`              | Width in meters (default: $space_width or 1).
`wall`               | Wall thickness in mm (default: $space_wall or 0).
`thickness`          | Slab thickness in mm (default: 180).
`material`           | Material name from masonry.scad (default: "Concrete").
`unit_price`         | Cost per cubic meter in currency units (default: 100).
`anchor`             | Anchor point (default: TOP if child of space, else BOTTOM).
`spin`               | Rotation around Z-axis in degrees (optional).
`info`               | If true, generates metadata (default: true).
`ifc_guid`           | IFC global unique identifier (optional).

**Example 1:** Automatic sizing slab with parent space

<img align="left" alt="slab() Example 1" src="images/space/slab.png" width="320" height="240">

    include <Nervi/space.scad>
    space(3,3,2,debug=true,except=[FRONT,RIGHT])
       color("IndianRed") slab();

<br clear="all" /><br/>

---

### Function: hasSpaceParent()

**Synopsis:** Checks if the space module is a direct parent in the call stack.

**Topics:** [Architecture](Topics#architecture), [Utilities](Topics#utilities)

**Description:** 

Returns true if the space module is the parent module 6 levels up in the call stack.
Useful for context-aware behavior in modules nested within a space.

**Returns:** 

Boolean indicating if space is the parent.

**Example 1:** 

<img align="left" alt="hasSpaceParent() Example 1" src="images/space/hasspaceparent.png" width="640" height="480">

<br clear="all" />

    include <Nervi/space.scad>
    space(l=3, w=3, h=2, debug=true, except=[FRONT, RIGHT]) {
      if (hasSpaceParent()) cuboid([1000, 1000, 100], anchor=BOT);
    }

---

### Module: divider()

**Synopsis:** Creates a divider wall within a space.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry), [Walls](Topics#walls)

**Description:** 

Generates a rectangular divider wall with specified length, thickness, and height,
typically used within a space to partition areas. Aligns with the space module's
context for wall thickness and supports BOSL2-style attachments. Applies a material
tag for rendering and positions the divider relative to a specified anchor.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | Divider length (mm).
`h`                  | Divider height (mm).
`wall`               | Divider thickness (mm) [default: $space_wall or WALL_DEFAULT].
`anchor`             | Anchor point for positioning [default: BOTTOM].
`spin`               | Rotation angle (degrees) [default: 0].

**Context Variables:** 

Variables | Definition
--------- | ----------
$space_wall | Wall thickness (mm) from space module. Optional.

**Example 1:** 

<img align="left" alt="divider() Example 1" src="images/space/divider.png" width="320" height="240">

<br clear="all" />

    include <Nervi/space.scad>
    space(4,3,2.2,debug=true,except=[FRONT,LEFT]){
       slab();
       align(BACK+BOT,inside=true)
          divider( l=2, h=1.5, wall=200,spin=-90,material="Brick" );
    }

---

### Function: roomBound()

**Synopsis:** Calculates the bounding box of a room including wall thickness.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry)

**See Also:** [space()](#module-space), [spaceWrapper()](#module-spacewrapper)

**Description:** 

Returns a 3D vector representing the bounding box dimensions of a room,
including the wall thickness added to length and width, based on the space
module's context variables. Used to define the external dimensions of a space
for positioning or attachment purposes.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Room length (m) [default: $space_length].
`width`              | Room width (m) [default: $space_width].
`height`             | Room height (m) [default: $space_height].
`wall`               | Wall thickness (m) [default: $space_wall].

**Context Variables:** 

Variables | Definition
--------- | ----------
$space_length | Default room length (m). Optional.
$space_width | Default room width (m). Optional.
$space_height | Default room height (m). Optional.
$space_wall | Default wall thickness (m). Optional.

**Example 1:** 

    include <Nervi/space.scad>
    $space_length = 3;
    $space_width  = 2;
    $space_height = 2.5;
    $space_wall   = 200;
    bounds = roomBound();
    echo(bounds); // Outputs: [3.2, 2.2, 2.5]

<br clear="all" /><br/>

---

### Module: graduatedWall()

**Synopsis:** Creates a wall with alternating colored segments.

**Topics:** [Architecture](Topics#architecture), [Geometry](Topics#geometry), [Visualization](Topics#visualization)

**Description:** 

Constructs a wall of specified length, height, and thickness, divided into segments of
a given mark height. Segments alternate between two colors (default: Black and White).
If the remaining height after full segments is non-zero, a final segment is added with
the remaining height, continuing the color alternation. All dimensions are in millimeters.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`h`                  | Height of the wall (m).
`l`                  | Length of the wall (m).
`mark`               | Height of each segment (mm) [default: 170].
`thickness`          | Thickness of the wall (mm) [default: 200].

**Example 1:** 

<img align="left" alt="graduatedWall() Example 1" src="images/space/graduatedwall.png" width="320" height="240">

    include <Nervi/space.scad>
    graduatedWall(h=1, l=0.8, mark=200, thickness=100);

<br clear="all" /><br/>

---

