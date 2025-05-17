# LibFile: wood-structure.scad

A library for creating parametric wood-based structural components in OpenSCAD, designed for
superstructure and architectural applications. Provides modules for wood-framed walls, platforms,
joist systems, decking, cladding, V-shaped panel grids, sheathing, and pillars (rectangular and oblique).
Supports customizable materials, BIM metadata, and BOSL2 for geometry, attachments, and rendering.
Uses meters for large dimensions, millimeters for small ones, with robust assertions for validation.

To use, add the following lines to the beginning of your file:

    include <wood-structure.scad>

## File Contents

- [`studWallFrame()`](#module-studwallframe) – Generates a wood-framed wall with vertical studs.
- [`trunkPlatform()`](#module-trunkplatform) – Creates a foundational platform supported by vertical and horizontal logs.
- [`joist()`](#module-joist) – Creates a floor joist system with rim boards in a specified direction.
- [`deck()`](#module-deck) – Creates a deck with evenly spaced planks in a specified direction.
- [`cladding()`](#module-cladding) – Generates a cladding structure with battens and blades.
- [`vPanels()`](#module-vpanels) – Creates a grid of V-shaped panels between horizontal beams.
- [`woodSheathing()`](#module-woodsheathing) – Creates a wall sheathing with oriented panels and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`plank()`](#module-plank) – Creates a rounded cuboid plank with optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`rectPillar()`](#module-rectpillar) – Creates a rectangular pillar with customizable section and material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`obliquePillar()`](#module-obliquepillar) – Creates an oblique pillar with customizable sections and tilt. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>


### Module: studWallFrame()

**Synopsis:** Generates a wood-framed wall with vertical studs.

**Topics:** [Construction](Topics#construction), [Framing](Topics#framing), [Geometry](Topics#geometry)

**See Also:** [stack()](./_core/utils.scad#module-stack)

**Description:** 

Creates a parametric wall frame with top and bottom plates and vertical studs,
spaced according to standard construction practices (e.g., 16" or 24" on-center).
Studs are placed starting from one end, with the last space adjusted to fit the
wall length. Uses 2x4 lumber dimensions by default, with options for customization.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | Wall length in m.
`h`                  | Wall height in m .
`stud_spacing`       | Spacing between studs in mm [default: 406.4 mm (16")].
`stud_size`          | Stud dimensions [width, depth] in mm [default: [38.1, 88.9] (2x4)].
`plate_size`         | Plate dimensions [width, depth] in mm [default: [38.1, 88.9] (2x4)].

**Example 1:** 

<img align="left" alt="studWallFrame() Example 1" src="images/wood-structure/studwallframe.png" width="320" height="240">

    include <wood-structure.scad>
    studWallFrame(l=4, h=2.438, stud_spacing=16*INCH);

<br clear="all" /><br/>

**Example 2:** Wood framed attached to space wall

<img align="left" alt="studWallFrame() Example 2" src="images/wood-structure/studwallframe_2.png" width="320" height="240">

    include <wood-structure.scad>
    include <space.scad>
    space (3,1,2,debug=true)
       attachWalls([FWD],placement="outside")
           studWallFrame();

<br clear="all" /><br/>

---

### Module: trunkPlatform()

**Synopsis:** Creates a foundational platform supported by vertical and horizontal logs.

**Topics:** [Furniture](Topics#furniture), [Architecture](Topics#architecture), [Foundations](Topics#foundations)

**Description:** 

Generates a customizable platform for a terrace or timber house floor, supported by vertical logs (trunks)
and horizontal beams made of logs. The vertical logs are placed at regular intervals defined by spacing,
and horizontal logs span between them to support the deck.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | Platform length in meters (default: 2 m).
`w`                  | Platform width in meters (default: 3 m).
`h`                  | Platform height in meters (elevation from ground, default: 0.5m).
`spacing`            | [x_spacing, y_spacing] Distance between vertical logs in X and Y directions in meters (default: [1, 1] m).
`log_diam`           | Diameter of the logs (default: 200 mm).
`anchor`             | Anchor point for the module (default: BOT).
`spin`               | Rotation around the Z-axis (optional).

**Side Effects:** 

- `$floor_length` is set to the floor length in meters.
- `$floor_width` is set to the floor width in meters.

**Example 1:** Simple 3x2 trunk platform

<img align="left" alt="trunkPlatform() Example 1" src="images/wood-structure/trunkplatform.png" width="640" height="480">

<br clear="all" />

    include <wood-structure.scad>
    trunkPlatform( l=2, w =3 , h = 0.5, spacing= [1,1], log_diam = 200 );

---

### Module: joist()

**Synopsis:** Creates a floor joist system with rim boards in a specified direction.

**Topics:** [Geometry](Topics#geometry), [Construction](Topics#construction), [Flooring](Topics#flooring)

**Usage:** 

- joist(l=2, w=1, spacing=400, dir=BACK);

**Description:** 

Generates a joist system consisting of evenly spaced joists and rim boards,
aligned along a specified direction (BACK or RIGHT). Joist spacing, section
size, and material are customizable, with optional anchoring and coloring.
Uses BOSL2 for efficient replication and attachment. Default dimensions can
be inherited from global variables `$floor_length` and `$floor_width`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | Length of the joist system in meters(X-axis if dir=BACK) [default: $floor_length].
`w`                  | Width of the joist system in meteres (Y-axis if dir=BACK) [default: $floor_width].
`section`            | [height, width] of each joist and rim board in mm [default: [150, 50]].
`spacing`            | Minimum Center-to-center spacing between joists in mm [default: 400].
`dir`                | Direction of joist alignment (BACK or RIGHT) [default: BACK].
`material`           | Material name [default: "Wood"].
`anchor`             | Anchor point for positioning (BOSL2 style) [default: BOT].
`spin`               | Rotation angle in degrees around Z-axis (BOSL2 style) [default: undef].

**Example 1:** Joists along length

<img align="left" alt="joist() Example 1" src="images/wood-structure/joist.png" width="320" height="240">

    include <wood-structure.scad>
    joist(l=2, w=1, spacing=400, section=[120, 40], dir=BACK);

<br clear="all" /><br/>

**Example 2:** Joists along width

<img align="left" alt="joist() Example 2" src="images/wood-structure/joist_2.png" width="320" height="240">

    include <wood-structure.scad>
    joist(l=2, w=1, spacing=400, section=[150, 50], dir=RIGHT);

<br clear="all" /><br/>

---

### Module: deck()

**Synopsis:** Creates a deck with evenly spaced planks in a specified direction.

**Topics:** [Geometry](Topics#geometry), [Construction](Topics#construction), [Flooring](Topics#flooring)

**See Also:** [trunkPlatform()](#module-trunkplatform)

**Usage:** 

- deck(l=1, w=1.5, section=[100, 10], gap=10, dir=BACK);

**Description:** 

Generates a deck surface composed of rectangular planks (sections) arranged
along a specified direction (BACK or RIGHT). Plank spacing and size are
customizable, with optional anchoring and coloring. Uses BOSL2 for efficient
attachment and replication of planks. Default dimensions can be inherited
from global variables `$floor_length` and `$floor_width` if defined.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Length of the deck in meters (X-axis if dir=BACK, Y-axis if dir=RIGHT) [default: $floor_length].
`width`              | Width of the deck in meters (Y-axis if dir=BACK, X-axis if dir=RIGHT) [default: $floor_width].
`section`            | [width, height] of each plank in mm [default: [150, 20]].
`material`           | Material name [default: "Wood"].
`gap`                | Spacing between planks in mm [default: 20].
`dir`                | Direction of plank alignment (BACK or RIGHT) [default: BACK].
`anchor`             | Anchor point for positioning (BOSL2 style) [default: BOT].
`color`              | Color of the planks (name or RGB 0-1) [default: "Burlywood"].
`spin`               | Rotation angle in degrees around Z-axis (BOSL2 style) [default: undef].

**Example 1:** Deck with planks along length

<img align="left" alt="deck() Example 1" src="images/wood-structure/deck.png" width="320" height="240">

<br clear="all" />

    include <wood-structure.scad>
    deck(l=0.6, w=0.3, section=[120, 15], gap=25, dir=BACK, material="Wood");

**Example 2:** Deck with planks along width

<img align="left" alt="deck() Example 2" src="images/wood-structure/deck_2.png" width="320" height="240">

    include <wood-structure.scad>
    deck(l=0.6, w=0.3, section=[150, 20], gap=20, dir=RIGHT);

<br clear="all" /><br/>

---

### Module: cladding()

**Synopsis:** Generates a cladding structure with battens and blades.

**Topics:** [Construction](Topics#construction), [Cladding](Topics#cladding), [Geometry](Topics#geometry)

**See Also:** [stack()](./_core/utils.scad#module-stack)

**Description:** 

Creates a cladding system with horizontal or vertical battens and blades,
supporting rectangular or custom blade sections. Utilizes BOSL2 for
efficient copying and positioning.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | Total length of the cladding in mm [default: 3100].
`h`                  | Total height of the cladding in mm [default: 2200].
`section`            | [width, depth] or list of 2D points for blade cross-section [default: [60, 15]].
`spacing`            | Gap between blades in mm [default: 15].
`batten`             | [width, depth] of battens in mm [default: [50, 30]].
`battens_spacing`    | Spacing between battens in mm [default: 600].
`direction`          | Cladding direction (RIGHT or UP) [default: RIGHT].
`anchor`             | Anchor point (BOSL2 style) [default: BOT].
`spin`               | Rotation angle in degrees (BOSL2 style) [default: undef].
`debug`              | If true, renders ghost geometry [default: false].

---

### Module: vPanels()

**Synopsis:** Creates a grid of V-shaped panels between horizontal beams.

**Topics:** [Structures](Topics#structures), [Patterns](Topics#patterns), [Decorative](Topics#decorative)

**Usage:** 

- vPanels( l, h, beam_section, cross_section, grid );

**Description:** 

Constructs a series of horizontal beams with V-shaped cross-braces between them,
arranged in a grid pattern. Each V is formed by two slanted parallelepipeds.
The structure is customizable in size, grid density, and material.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | The total length of the panel structure (in meters). [default: 6]
`height`             | The total height of the panel structure (in meters). [default: 3]
`beam_section`       | The cross-section [width, depth] of the horizontal beams. [default: [100, 100]]
`cross_section`      | The cross-section [width, depth] of the V-shaped cross-braces. [default: [120, 30]]
`grid`               | The number of V units in [x, y] directions. [default: [5, 3]]
`beam_material`      | Material for the horizontal beams. [default: "Wood2"]
`blade_material`     | Material for the V-shaped cross-braces. [default: "Wood"]
`direction`          | Direction to orient the structure. [default: RIGHT]
`anchor`             | Anchor point for positioning. [default: BOT]
`orient`             | Orientation of the structure. [default: UP]
`spin`               | Rotation around the orientation axis. [default: 0]

**Example 1:** 

<img align="left" alt="vPanels() Example 1" src="images/wood-structure/vpanels.png" width="320" height="240">

    include <wood-structure.scad>
    vPanels(l=6, h=4, grid=[5,3]);

<br clear="all" /><br/>

---

### Module: woodSheathing()

**Synopsis:** Creates a wall sheathing with oriented panels and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

**Topics:** [Geometry](Topics#geometry), [Construction](Topics#construction), [Costing](Topics#costing)

**See Also:** [plank()](#module-plank), [isSheetOrientedBest()](./_core/2D.scad#function-issheetorientedbest)

**Usage:** 

- woodSheathing([l], [h], [wall], [panel], [thickness], [direction], [material], [info], [square_price], [unit_price], [anchor], [numbering], [indexed], [orient], [spin]);

**Description:** 

Generates a wall sheathing composed of oriented panels (e.g., 4x8 ft) arranged to cover a wall of
specified length and height. Panels are created using the plank module, with optional numbering or
indexing. The material color is applied via applyColor, falling back to $color or the default color.
Supports metadata output (e.g., cost, volume, weight) if info is true. Length, height, and thickness
default to $wall_length, $wall_height, and $plank_thickness if defined. All dimensions must be positive
numbers, and panel must be a valid [width, height] pair. Spacing between panels is configurable.
Orientation of panels is optimized to reduce material waste

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | Wall length (meters). Default: $wall_length or 2.440
`h`                  | Wall height (meters). Default: $wall_height or 1.220
`wall`               | Wall identifier or spacing. Default: $space_wall or 0
`panel`              | Panel dimensions [width, height] (mm). Default: [2440, 1220] (8x4 ft)
`thickness`          | Panel thickness (mm). Default: 18
`direction`          | Panel orientation direction (e.g., LEFT). Default: LEFT
`material`           | Material or color name (e.g., "OSB"). Default: "OSB"
`info`               | If true, outputs metadata (cost, volume, etc.). Default: false
`square_price`       | Price per square meter ($/m²). Default: undef
`unit_price`         | Price per panel ($/unit). Default: undef
`anchor`             | Anchor point for positioning. Default: BOT
`numbering`          | If true, numbers panels sequentially. Default: true
`indexed`            | If true, uses unique indices for panels. Default: false
`orient`             | Orientation of the sheathing. Default: undef
`spin`               | Rotation of the sheathing. Default: undef

**Info for a 10x5m wall with panels of (8x4 feet) in OSB  for unit price of 50$:** 

```log

****************************************
                  Info                  
****************************************
                Name: Wood Sheating 
         Orientation: N/A 
              Volume: 1.44 m³ 
              Weight: 939 Kg 
   Planks:
          Unit Price: $50.00 
            Quantity: 27 Unit
                Cost: $1,350.00 
            Material: OSB 
               Units: Planks 
   Nails:
          Unit Price: $0.10 
            Quantity: 263 Unit
                Cost: $26.30 
****************************************

```

**Info for a 10x5m wall with panels of (8x4 feet) in OSB  for square price of 30$:** 

```log

****************************************
                  Info                  
****************************************
                Name: Wood Sheating 
         Orientation: N/A 
              Volume: 1.44 m³ 
              Weight: 939 Kg 
   Planks:
          Unit Price: $30.00 
            Quantity: 80.2682 Unit
                Cost: $2,408.05 
            Material: OSB 
               Units: m2 
   Nails:
          Unit Price: $0.10 
            Quantity: 263 Unit
                Cost: $26.30 
****************************************

```

**Example 1:** Sheathing with indexed panels

<img align="left" alt="woodSheathing() Example 1" src="images/wood-structure/woodsheathing.png" width="320" height="240">

    include <wood-structure.scad>
    woodSheathing(l=3, h=2, indexed=true);

<br clear="all" /><br/>

**Example 2:** Plywood with panels of 1x1m

<img align="left" alt="woodSheathing() Example 2" src="images/wood-structure/woodsheathing_2.png" width="320" height="240">

<br clear="all" />

    include <wood-structure.scad>
    woodSheathing(l=2, h=1.220,panel=[1000,1000], material="Plywood");

---

### Module: plank()

**Synopsis:** Creates a rounded cuboid plank with optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

**Topics:** [Geometry](Topics#geometry), [Text](Topics#text), [Construction](Topics#construction), [IFC](Topics#ifc)

**Usage:** 

- plank(length, width, thickness, index, rounding, material, textSize, textDepth, textColor, info, anchor, spin, orient);

**Description:** 

Generates a cuboid plank with specified dimensions and optional rounded edges using BOSL2's cuboid().
If index is provided, centered text is extruded on the top face. The plank's color is set by material,
falling back to $color or "SaddleBrown". Text color is set by textColor. Dimensions default to special
variables ($plank_length, $plank_width, $plank_thickness, $plank_rounding) if not provided. All
dimensions must be positive, and rounding must be non-negative and less than half the smallest dimension.
Metadata is stored in $meta for BIM integration, mapping to IfcMember with PredefinedType=USERDEFINED
and ObjectType=Plank.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Length of the plank (x-axis) in mm. Default: $plank_length or 1000
`width`              | Width of the plank (y-axis) in mm. Default: $plank_width or 200
`thickness`          | Thickness of the plank (z-axis) in mm. Default: $plank_thickness or 20
`index`              | Index number or string to display as text. Default: undef (no text)
`rounding`           | Radius for edge rounding in mm. Default: $plank_rounding or 5
`material`           | Color or material name (e.g., "Pine").
`textSize`           | Size of the text in mm. Default: 0.75 * width
`textDepth`          | Extrusion depth of the text in mm. Default: 1
`textColor`          | Color of the text. Default: "White"
`info`               | If true, generates metadata. Default: false
`anchor`             | Anchor point for positioning. Default: BOTTOM
`spin`               | Rotation around Z-axis in degrees. Default: 0
`orient`             | Orientation vector. Default: UP

**Example 1:** 

<img align="left" alt="plank() Example 1" src="images/wood-structure/plank.png" width="320" height="240">

    include <wood-structure.scad>
    plank(length=1000, width=200, thickness=30, material="Pine");

<br clear="all" /><br/>

**Example 2:** Plank with index number

<img align="left" alt="plank() Example 2" src="images/wood-structure/plank_2.png" width="320" height="240">

    include <wood-structure.scad>
    plank(length=1000, width=200, thickness=20, index = 20 );

<br clear="all" /><br/>

---

### Module: rectPillar()

**Status:** DEPRECATED use pillar


**Synopsis:** Creates a rectangular pillar with customizable section and material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

**Topics:** [Structures](Topics#structures), [Superstructure](Topics#superstructure)

**See Also:** [obliquePillar()](#module-obliquepillar)

**Usage:** 

- rectPillar(l,section);

**Description:** 

Generates a vertical rectangular pillar with a specified length and cross-section.
Supports material assignment, corner rounding, and attachment of child geometry.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | Length of the pillar (in meters). No default.
`section`            | [width, depth] of the pillar’s cross-section. No default.
`material`           | Material name for rendering. [default: "Wood"]
`rounding`           | Corner rounding radius. [default: 0]
`anchor`             | Anchor point for attachment. [default: CENTER]
`spin`               | Rotation around Z-axis (degrees). [default: 0]

**Example 1:** Simple pillar with rounding

<img align="left" alt="rectPillar() Example 1" src="images/wood-structure/rectpillar.png" width="320" height="240">

    include <wood-structure.scad>
    rectPillar(l=1, section=[150, 200], rounding=5);

<br clear="all" /><br/>

---

### Module: obliquePillar()

**Synopsis:** Creates an oblique pillar with customizable sections and tilt. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

**Topics:** [Pillars](Topics#pillars), [Superstructure](Topics#superstructure)

**See Also:** [rectPillar()](#module-rectpillar)

**Usage:** 

- obliquePillar(l, section1,section2,angle,offset);

**Description:** 

Generates a slanted pillar connecting two rectangular sections over a specified length,
with optional rounding, material, and offset. The pillar tilts at an angle, adjustable via
explicit offset or derived from the angle and length. Supports attachment of children.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | Length of the pillar along its vertical axis (in meters). No default.
`section1`           | [width, depth] of the bottom section. No default.
`section2`           | [width, depth] of the top section. [default: section1]
`angle`              | Angle of slant (degrees) from vertical. No default.
`offset`             | Horizontal offset between sections. [default: derived from l and angle]
`spin`               | Rotation around Z-axis (degrees). [default: 0]
`material`           | Material name for rendering. [default: "Wood"]
`rounding`           | Corner rounding radius. [default: 0]
`anchor`             | Anchor point for attachment. [default: CENTER]
`debug`              | If true, shows bounding box as ghost. [default: false]

**Example 1:** Oblique pillar using angleX

<img align="left" alt="obliquePillar() Example 1" src="images/wood-structure/obliquepillar.png" width="320" height="240">

    include <wood-structure.scad>
    obliquePillar(l=1, section1=[100, 100], angleX=20);

<br clear="all" /><br/>

**Example 2:** Oblique pillar using offsetX

<img align="left" alt="obliquePillar() Example 2" src="images/wood-structure/obliquepillar_2.png" width="320" height="240">

    include <wood-structure.scad>
    obliquePillar(l=1, section1=[100, 100], offsetX=300);

<br clear="all" /><br/>

**Example 3:** Oblique pillar using angleY and different sections

<img align="left" alt="obliquePillar() Example 3" src="images/wood-structure/obliquepillar_3.png" width="320" height="240">

<br clear="all" />

    include <wood-structure.scad>
    obliquePillar(l=1, section1=[200, 200], section2=[150, 150],angleY=25);

**Example 4:** Test with TOP attachments

<img align="left" alt="obliquePillar() Example 4" src="images/wood-structure/obliquepillar_4.png" width="320" height="240">

    include <wood-structure.scad>
    cuboid([800,800,100])
       attach(TOP,BOT,align=corners(BOT))
          obliquePillar(
             l=1.5,
             section1=[100,100],
             offsetX=$align[X] * 300,
             offsetY=$align[Y] * 300,
             anchor=BOT+$align
          );

<br clear="all" /><br/>

**Example 5:** Test with BOTTOM attachments

<img align="left" alt="obliquePillar() Example 5" src="images/wood-structure/obliquepillar_5.png" width="320" height="240">

    include <wood-structure.scad>
    cuboid([800,800,100])
       attach(BOT,TOP,align=corners(BOT))
          obliquePillar(
             l=1.5,
             section1=[100,100],
             offsetX=$align[X] * 300,
             offsetY=$align[Y] * 300,
             anchor=TOP+$align
          );

<br clear="all" /><br/>

---

