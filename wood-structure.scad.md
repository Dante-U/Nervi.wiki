# LibFile: wood-structure.scad


To use, add the following lines to the beginning of your file:

    include <wood-structure.scad>

## File Contents

- [`studWallFrame()`](#module-studwallframe) – Generates a wood-framed wall with vertical studs.
- [`trunkPlatform()`](#module-trunkplatform) – Creates a foundational platform supported by vertical and horizontal logs.
- [`joist()`](#module-joist) – Creates a floor joist system with rim boards in a specified direction.
- [`deck()`](#module-deck) – Creates a deck with evenly spaced planks in a specified direction.
- [`cladding()`](#module-cladding) – Generates a cladding structure with battens and blades.
- [`vPanels()`](#module-vpanels) – Creates a grid of V-shaped panels between horizontal beams.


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

**Example 1:** Space with front cladding

<img align="left" alt="cladding() Example 1" src="images/wood-structure/cladding.png" width="320" height="240">

    include <wood-structure.scad>
    include <space.scad>
    space(3,2,2.4,debug=true)
    	attachWalls([FWD],placement="outside")
          cladding();
    include <space.scad>
    space(3,1,2.4,debug=true)
       attachWalls([FWD])
          studWallFrame()
             attach(CENTER)
                cladding();

<br clear="all" /><br/>

---

### Module: vPanels()

**Synopsis:** Creates a grid of V-shaped panels between horizontal beams.

**Topics:** [Structures](Topics#structures), [Patterns](Topics#patterns)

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

---

