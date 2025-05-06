# LibFile: distribute.scad


To use, add the following lines to the beginning of your file:

    include <_core/distribute.scad>

## File Contents

- [`segmentsCrossing`](#function-segmentscrossing) – Generates line segments intersecting a 2D polygon at regular intervals.
- [`rectangularFrame`](#module-rectangularframe) – Creates a rectangular frame of beams for structural applications <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>


### Function: segmentsCrossing

**Synopsis:** Generates line segments intersecting a 2D polygon at regular intervals.

**Topics:** [Geometry](Topics#geometry), [Paths](Topics#paths), [Intersections](Topics#intersections)

**Description:** 

Computes a list of 2D line segments that intersect a given polygon (mask),
spaced at regular intervals along a specified direction (HORIZONTAL or
VERTICAL). The origin parameter determines the starting point of the lines:
- For HORIZONTAL, origin can be CENTER, BACK, or FWD.
- For VERTICAL, origin can be CENTER, LEFT, or RIGHT.
Each segment spans the polygon’s width (for HORIZONTAL) or height (for
VERTICAL), centered or offset based on origin. The mask is assumed to be a
2D path, which is centered internally for calculations. Only valid
intersections (non-empty, proper segments) are included in the output.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`origin`             | Starting point for lines: CENTER, BACK, FWD (for HORIZONTAL); CENTER, LEFT, RIGHT (for VERTICAL) [default: CENTER].
`mask`               | 2D polygon path to intersect.
`spacing`            | Distance between consecutive lines.
`dir`                | Direction of lines: HORIZONTAL or VERTICAL [default: HORIZONTAL].

**Example 1:** 

<img align="left" alt="segmentsCrossing Example 1" src="images/distribute/segmentscrossing.png" width="320" height="240">

    include <_core/distribute.scad>
    mask = circle(r=5, $fn=32);
    segs = segmentsCrossing(mask=mask, spacing=2, dir=HORIZONTAL);
    #stroke(segs, width=0.2);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="segmentsCrossing Example 2" src="images/distribute/segmentscrossing_2.png" width="320" height="240">

<br clear="all" />

    include <_core/distribute.scad>
    mask = square([10, 6], center=true);
    segs = segmentsCrossing(origin=LEFT, mask=mask, spacing=1.5, dir=VERTICAL);
    #stroke(segs, width=0.2);

---

### Module: rectangularFrame

**Synopsis:** Creates a rectangular frame of beams for structural applications <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

**Topics:** [Structural](Topics#structural), [Framing](Topics#framing), [Beams](Topics#beams)

**See Also:** [beam()](./structure.scad#module-beam)

**Usage:** 

- rectangularFrame(iSize,oSize,section,[prioritize],[material],[anchor],[spin],[debug],[info])

**Description:** 

Generates a perimeter frame composed of beams arranged along the X and Y axes,
suitable for roofing, flooring, or other structural frameworks. The frame’s outer
or inner dimensions are specified in meters, with beams distributed to form the
top, bottom, left, and right edges. Beams are oriented based on a prioritization
axis (X or Y), with Y-axis beams rotated 90 degrees. The module supports debugging
with a ghosted bounding box and provides metadata (volume, weight, cost, IFC class)
via the info argument. Special variables $frame_length and $frame_section pass beam
parameters to child modules.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`iSize`              | Inner dimensions [width, depth] in meters (optional; one of iSize or oSize required).
`oSize`              | Outer dimensions [width, depth] in meters (optional; takes precedence over iSize).
`section`            | Beam cross-section [width, height] in millimeters.
`prioritize`         | Axis to prioritize for beam length (X=[1,0,0] or Y=[0,1,0]) [default: X].
`material`           | Beam material (e.g., "Wood", "Steel") [default: "Wood"].
`anchor`             | Anchor point for positioning (used by attachable) [default: undef].
`spin`               | Rotation angle in degrees around Z-axis (used by attachable) [default: undef].
`debug`              | If true, renders a ghosted bounding box [default: true].
`info`               | If defined, returns metadata instead of geometry [default: undef].

**Context Variables:** 

Variables | Definition
--------- | ----------
$frame_length | Beam length in millimeters for the current child call.
$frame_section | Beam cross-section [width, height] in millimeters.

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"front-left" | front left assembly anchor for x prioritized
"front-right" | front right assembly anchor for x prioritized
"back-left" | back left assembly anchor for x prioritized
"back-right" | back right assembly anchor for x prioritized
"left-back" | left back assembly anchor for y prioritized
"left-fwd" | left forward assembly anchor for y prioritized
"right-back" | right back assembly anchor for y prioritized
"right-fwd" | right fordard assembly anchor for y prioritized

**Example 1:** Beam reactangular frame with default priorization on X axis

<img align="left" alt="rectangularFrame Example 1" src="images/distribute/rectangularframe.png" width="320" height="240">

<br clear="all" />

    include <_core/distribute.scad>
    include <structure.scad>
    rectangularFrame(oSize=[.4, .4], section=[50, 80])
        beam(l=$frame_length, section=$frame_section, family="Wood");

**Example 2:** Beam reactangular frame with priorization on Y axis

<img align="left" alt="rectangularFrame Example 2" src="images/distribute/rectangularframe_2.png" width="320" height="240">

<br clear="all" />

    include <_core/distribute.scad>
    include <structure.scad>
    rectangularFrame(oSize=[.4, .4], section=[50, 80],prioritize = Y)
        beam(l=$frame_length, section=$frame_section, family="Wood");

**Example 3:** Beam reactangular with assembly anchors

<img align="left" alt="rectangularFrame Example 3" src="images/distribute/rectangularframe_3.png" width="320" height="240">

<br clear="all" />

    include <_core/distribute.scad>
    include <structure.scad>
    diff() rectangularFrame(oSize=[.4, .4], section=[50, 80], prioritize = Y) {
       beam(l=$frame_length, section=$frame_section, family="Wood");
       attach(["left-back","left-fwd","right-back","right-fwd"],CTR,inside=true) cyl(d=20,l=15);
    }

---

