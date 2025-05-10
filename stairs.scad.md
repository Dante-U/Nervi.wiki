# LibFile: stairs.scad

A library for creating parametric staircases in OpenSCAD, designed for superstructure and interior design.
Provides modules for straight, L-shaped, U-shaped, and spiral staircases, with configurable steps, handrails,
and materials (wood, metal, masonry). Supports BOSL2 for geometry, attachments, and rendering. Includes
a standalone handrail module for custom configurations. Uses meters for large dimensions, millimeters for
small ones, with robust assertions for validation.

To use, add the following lines to the beginning of your file:

    include <stairs.scad>

## File Contents

- [`STANDARD_MOUNT`](#constant-standard_mount)
- [`FLUSH_MOUNT`](#constant-flush_mount)
- [`STRAIGHT`](#constant-straight)
- [`L_SHAPED`](#constant-l_shaped)
- [`U_SHAPED`](#constant-u_shaped)
- [`stairs()`](#module-stairs) – Creates a parametric staircase with customizable dimensions.
- [`spiralStairs()`](#module-spiralstairs) – Creates a parametric spiral staircase.
- [`handrail()`](#module-handrail) – Creates a parametric handrail for staircases.


### Constant: STANDARD\_MOUNT

**Description:** 

Stairs standard mount

---

### Constant: FLUSH\_MOUNT

**Description:** 

Stairs flush mount

---

### Constant: STRAIGHT

---

### Constant: L\_SHAPED

---

### Constant: U\_SHAPED

---

### Module: stairs()

**Synopsis:** Creates a parametric staircase with customizable dimensions.

**Topics:** [Architecture](Topics#architecture), [Stairs](Topics#stairs), [Interior Design](Topics#interior-design)

**Description:** 

Generates a staircase structure with configurable width, rise, run,
number of steps, and other properties. Supports different stair types
and optional handrails.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`type`               | Type of stairs (STRAIGHT, L_SHAPED, U_SHAPED) (default: STRAIGHT).
`w`                  | Total width of the staircase in meters (default: 0.9).
`total_rise`         | Total height of the staircase in meters (required or uses $space_height).
`steps`              | Number of steps (calculated from height/rise if not provided).
`rise`               | Theoretical Height of each step (default: 170).
`run`                | Depth of each step (default: 250).
`mount`              | The mount could be STANDARD_MOUNT or FLUSH_MOUNT
`family`             | Material family
`thickness`          | Thickness of each step (default: 40).
`slab_thickness`     | Slab thickness when family is "Masonry"
`handrails`          | Include handrails (default: no). Could be empty , [LEFT] or [RIGHT] or both [ LEFT , RIGHT ]
`rail_height`        | Height of handrail from step (default: 900).
`rail_width`         | Width of handrail (default: 40).
`landing_size`       | Size of landing for L or U shaped stairs (default: width).
`anchor`             | Attachment anchor point (default: BOTTOM).
`spin`               | Rotation in degrees (default: 0).

**Example 1:** Simple Straight Staircase

<img align="left" alt="stairs() Example 1" src="images/stairs/stairs.png" width="320" height="240">

    include <stairs.scad>
    stairs(w=1, total_rise=2.8, handrails=[RIGHT]);

<br clear="all" /><br/>

**Example 2:** L-Shaped Staircase with 15 steps

<img align="left" alt="stairs() Example 2" src="images/stairs/stairs_2.png" width="320" height="240">

    include <stairs.scad>
    stairs(w=.9, total_rise=2.6, type=L_SHAPED, steps=15);

<br clear="all" /><br/>

**Example 3:** U-Shaped Staircase without handrails

<img align="left" alt="stairs() Example 3" src="images/stairs/stairs_3.png" width="320" height="240">

    include <stairs.scad>
    stairs(w=1.2, total_rise=3, type=U_SHAPED);

<br clear="all" /><br/>

---

### Module: spiralStairs()

**Synopsis:** Creates a parametric spiral staircase.

**Topics:** [Architecture](Topics#architecture), [Stairs](Topics#stairs), [Interior Design](Topics#interior-design)

**Description:** 

Generates a spiral staircase with configurable dimensions, number of steps,
and rotation. Supports optional central column and handrails.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`radius`             | Outer radius of the staircase (default: 1000).
`inner_radius`       | Inner radius/column radius (default: 150).
`total_rise`         | Total height of the staircase (required or uses $room_height).
`steps`              | Number of steps for a full 360° rotation (default: 16).
`turns`              | Number of turns/rotations (default: 1).
`ccw`                | Counter-clockwise rotation if true (default: false).
`thickness`          | Thickness of each step (default: 40).
`handrail`           | Include handrails (default: true).
`rail_height`        | Height of handrail from step (default: 900).
`anchor`             | Attachment anchor point (default: BOTTOM).
`spin`               | Rotation in degrees (default: 0).

**Example 1:** Simple Spiral Staircase

<img align="left" alt="spiralStairs() Example 1" src="images/stairs/spiralstairs.png" width="320" height="240">

    include <stairs.scad>
    spiralStairs(radius=1200, total_rise=2800);

<br clear="all" /><br/>

**Example 2:** Tight Spiral With 1.5 Turns

<img align="left" alt="spiralStairs() Example 2" src="images/stairs/spiralstairs_2.png" width="320" height="240">

<br clear="all" />

    include <stairs.scad>
    spiralStairs(radius=800, total_rise=3000, turns=1.5, steps=12);

---

### Module: handrail()

**Synopsis:** Creates a parametric handrail for staircases.

**Topics:** [Architecture](Topics#architecture), [Stairs](Topics#stairs), [Safety](Topics#safety)

**See Also:** [stairs()](#module-stairs)

**Usage:** 

- handrail( w,total_rise,[l],[rise],[run],[sides],mount,[rail_height],[rail_diam],[post_diam],[post_interval],[material_rail],[material_post] );

**Description:** 

Generates a handrail structure with vertical posts and a horizontal rail,
configurable for one or both sides of a staircase. Designed to pair with
the stairs() module, supporting straight staircases with plans for L- and
U-shaped extensions.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`w`                  | Width of the staircase in meters (default: 0).
`total_rise`         | Total height of the staircase (required or uses $room_height).
`l`                  | Length of the rail when total_rise is 0 in meters.
`length`             | Total horizontal length of the staircase (required).
`steps`              | Number of steps (required).
`rise`               | Height of each step (default: 170).
`run`                | Depth of each step (default: 250).
`sides`              | Sides to place handrails ("LEFT", "RIGHT", or ["LEFT", "RIGHT"]) [default: ["RIGHT"]].
`rail_height`        | Height of handrail above steps (default: 900).
`rail_width`         | Width/thickness of handrail and posts (default: 40).
`post_interval`      | Max step interval for vertical posts (default: 200 mm ).
`anchor`             | Attachment anchor point (BOSL2 style) [default: BOTTOM].
`spin`               | Rotation angle in degrees around Z-axis (BOSL2 style) [default: 0].

**Example 1:** Handrail on both side

<img align="left" alt="handrail() Example 1" src="images/stairs/handrail.png" width="320" height="240">

<br clear="all" />

    include <stairs.scad>
    include <masonry-structure.scad>
    slab(l = 2.3, w = 1,anchor = TOP);
       handrail(w=1, total_rise=1.5, sides=[RIGHT,LEFT],debug = false);

**Example 2:** Handrails on left side

<img align="left" alt="handrail() Example 2" src="images/stairs/handrail_2.png" width="320" height="240">

    include <stairs.scad>
    include <masonry-structure.scad>

<br clear="all" /><br/>

**Example 3:** Flat Handrail

<img align="left" alt="handrail() Example 3" src="images/stairs/handrail_3.png" width="320" height="240">

    include <stairs.scad>
    handrail( l = 2 );

<br clear="all" /><br/>

---

