# LibFile: pillar.scad


To use, add the following lines to the beginning of your file:

    include <pillar.scad>

## File Contents

- [`rectPillar()`](#module-rectpillar) – Creates a rectangular pillar with customizable section and material.
- [`obliquePillar()`](#module-obliquepillar) – Creates an oblique pillar with customizable sections and tilt.


### Module: rectPillar()

**Synopsis:** Creates a rectangular pillar with customizable section and material.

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

<img align="left" alt="rectPillar() Example 1" src="images/pillar/rectpillar.png" width="320" height="240">

    include <pillar.scad>
    rectPillar(l=1, section=[150, 200], rounding=5);

<br clear="all" /><br/>

---

### Module: obliquePillar()

**Synopsis:** Creates an oblique pillar with customizable sections and tilt.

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

<img align="left" alt="obliquePillar() Example 1" src="images/pillar/obliquepillar.png" width="320" height="240">

    include <pillar.scad>
    obliquePillar(l=1, section1=[100, 100], angleX=20);

<br clear="all" /><br/>

**Example 2:** Oblique pillar using offsetX

<img align="left" alt="obliquePillar() Example 2" src="images/pillar/obliquepillar_2.png" width="320" height="240">

    include <pillar.scad>
    obliquePillar(l=1, section1=[100, 100], offsetX=300);

<br clear="all" /><br/>

**Example 3:** Oblique pillar using angleY and different sections

<img align="left" alt="obliquePillar() Example 3" src="images/pillar/obliquepillar_3.png" width="320" height="240">

<br clear="all" />

    include <pillar.scad>
    obliquePillar(l=1, section1=[200, 200], section2=[150, 150],angleY=25);

**Example 4:** Test with TOP attachments

<img align="left" alt="obliquePillar() Example 4" src="images/pillar/obliquepillar_4.png" width="320" height="240">

    include <pillar.scad>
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

<img align="left" alt="obliquePillar() Example 5" src="images/pillar/obliquepillar_5.png" width="320" height="240">

    include <pillar.scad>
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

