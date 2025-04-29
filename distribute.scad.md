# LibFile: distribute.scad


To use, add the following lines to the beginning of your file:

    include <_core/distribute.scad>

## File Contents

- [`segmentsCrossing`](#function-segmentscrossing) – Generates line segments intersecting a 2D polygon at regular intervals.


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

