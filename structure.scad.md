# LibFile: structure.scad

A library for creating parametric structural components in OpenSCAD, designed for BIM and superstructure design.
Provides modules to generate beams and pillars with configurable materials (wood, metal, concrete), cross-sections
(rectangular or circular for pillars), and optional indexed text. Leverages BOSL2 for geometry, attachments, and
rendering. Supports IFC metadata for BIM integration, with material-specific properties and cost calculations.
Uses meters for lengths and millimeters for cross-sectional dimensions, with robust assertions for validation.

To use, add the following lines to the beginning of your file:

    include <structure.scad>

## File Contents

- [`beam()`](#module-beam) – Creates a parametric beam with configurable material (wood, metal, or concrete) and optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`pillar()`](#module-pillar) – Creates a parametric pillar with rectangular or circular cross-section and configurable material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`rectangularFrame`](#module-rectangularframe) – Creates a rectangular frame of beams for structural applications <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>


### Module: beam()

**Synopsis:** Creates a parametric beam with configurable material (wood, metal, or concrete) and optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

**Topics:** [Geometry](Topics#geometry), [Superstructure](Topics#superstructure)

**Usage:** 

- beam(l, section, family, material, index, rounding, textSize, textDepth, textColor, info, cubic_price, anchor, spin, orient);

**Description:** 

Generates a cuboid beam with specified length and cross-sectional dimensions, with optional rounded edges using BOSL2's cuboid().
The beam can be made of wood, metal, or concrete, set via family, with material-specific colors, density, and IFC metadata.
If index is provided, centered text is extruded on the top face. The beam's color is set by material, falling back to $color
or material-specific defaults ("BurlyWood" for wood, "Silver" for metal, "Gray" for concrete). Length defaults to $beam_l,
and section defaults to $beam_section. Length (l) is in meters; section dimensions (width, thickness), rounding, textSize, and
textDepth are in millimeters. Length and section dimensions must be positive, and rounding must be between 0 and half the
smallest section dimension (inclusive). Metadata is stored in $meta for BIM integration, mapping to IfcMember with
material-specific ifc_type (BEAM for wood/metal, CONCRETE for concrete).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | Length of the beam (x-axis) in meters. Default: $beam_l or 2
`section`            | Cross-sectional dimensions [width, thickness] in millimeters. Default: $beam_section or [100, 100]
`family`             | Material type ("Wood", "Metal", "Masonry"). Default: "wood"
`material`           | Specific material name (e.g., "Oak", "Steel", "Concrete")
`index`              | Index number or string to display as text. Default: undef (no text)
`rounding`           | Radius for edge rounding in millimeters. Default: $beam_rounding or 5
`textSize`           | Size of the text in millimeters. Default: 0.75// section[0]
`textDepth`          | Extrusion depth of the text in millimeters. Default: 1
`textColor`          | Color of the text. Default: "White"
`info`               | If true, generates metadata. Default: false
`cubic_price`        | Price per cubic meter for cost calculation (currency/m³). Default: undef
`anchor`             | Anchor point for positioning. Default: BOTTOM
`spin`               | Rotation around Z-axis in degrees. Default: 0
`orient`             | Orientation vector. Default: UP

**Example 1:** 

<img align="left" alt="beam() Example 1" src="images/structure/beam.png" width="240" height="180">

    include <structure.scad>
    beam(l=2, section=[50, 100], family="Wood", material="Oak");

<br clear="all" /><br/>

**Example 2:** Metal Beam with Text

<img align="left" alt="beam() Example 2" src="images/structure/beam_2.png" width="240" height="180">

<br clear="all" />

    include <structure.scad>
    beam(l=2, section=[100, 100], family="Metal", material="Steel", index="B1");

**Example 3:** Concrete Beam with Info

<img align="left" alt="beam() Example 3" src="images/structure/beam_3.png" width="240" height="180">

<br clear="all" />

    include <structure.scad>
    beam(l=2, section=[100, 100], family="Masonry", material="Concrete", info=true, cubic_price=300);

---

### Module: pillar()

**Synopsis:** Creates a parametric pillar with rectangular or circular cross-section and configurable material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

**Topics:** [Architecture](Topics#architecture), [Structural](Topics#structural), [IFC](Topics#ifc)

**See Also:** [beam()](#module-beam)

**Usage:** 

- pillar(l, section, diameter, family, material, index, rounding, textSize, textDepth, textColor, info, cubic_price, anchor, spin, orient);

**Description:** 

Generates a pillar with a rectangular or circular cross-section, defined by length (l) and either section or diameter.
Supports wood, metal, or concrete materials, set via family, with material-specific colors, density, and IFC metadata.
If index is provided, centered text is extruded on the top face. The pillar's color is set by material, falling back to $color
or material-specific defaults ("BurlyWood" for wood, "Silver" for metal, "Gray" for concrete). Length defaults to $pillar_l,
section to $pillar_section, and diameter to $pillar_diameter. Length (l) is in meters; section dimensions (width, thickness),
diameter, rounding, textSize, and textDepth are in millimeters. Length and section/diameter must be positive, and rounding
must be between 0 and half the smallest section dimension or diameter (inclusive). Metadata is stored in $meta for BIM
integration, mapping to IfcColumn with material-specific ifc_type (COLUMN for wood/metal, CONCRETE for concrete).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | Length of the pillar (z-axis) in meters. Default: $pillar_l or 3
`section`            | Cross-sectional dimensions [width, thickness] in millimeters for rectangular pillars. Default: $pillar_section or undef
`diameter`           | Diameter in millimeters for circular pillars. Default: $pillar_diameter or undef
`family`             | Material type ("Wood", "Metal", "Masonry"). Default: "Wood"
`material`           | Specific material name (e.g., "Oak", "Steel", "Concrete")
`index`              | Index number or string to display as text. Default: undef (no text)
`rounding`           | Radius for edge rounding in millimeters. Default: $pillar_rounding or 5
`textSize`           | Size of the text in millimeters. Default: 0.75// (section.x or diameter)
`textDepth`          | Extrusion depth of the text in millimeters. Default: 1
`textColor`          | Color of the text. Default: "White"
`info`               | If true, generates metadata. Default: false
`cubic_price`        | Price per cubic meter for cost calculation (currency/m³). Default: undef
`anchor`             | Anchor point for positioning. Default: BOTTOM
`spin`               | Rotation around Z-axis in degrees. Default: 0
`orient`             | Orientation vector. Default: UP

**Example 1:** 

<img align="left" alt="pillar() Example 1" src="images/structure/pillar.png" width="640" height="480">

<br clear="all" />

    include <structure.scad>
    pillar(l=3, section=[200, 200], family="Wood", material="Oak", info=true, cubic_price=600);

**Example 2:** Circular Pillar with Text

<img align="left" alt="pillar() Example 2" src="images/structure/pillar_2.png" width="640" height="480">

<br clear="all" />

    include <structure.scad>
    pillar(l=3, diameter=200, family="Metal", material="Steel", index="P1", info=true, cubic_price=2000);

**Example 3:** Concrete Pillar

<img align="left" alt="pillar() Example 3" src="images/structure/pillar_3.png" width="640" height="480">

<br clear="all" />

    include <structure.scad>
    pillar(l=3, section=[200, 300], family="Masonry", material="Concrete", info=true, cubic_price=300);

---

### Module: rectangularFrame

**Synopsis:** Creates a rectangular frame of beams for structural applications <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

**Topics:** [Structural](Topics#structural), [Framing](Topics#framing), [Beams](Topics#beams)

**See Also:** [beam()](#module-beam)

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

<img align="left" alt="rectangularFrame Example 1" src="images/structure/rectangularframe.png" width="320" height="240">

<br clear="all" />

    include <structure.scad>
    include <structure.scad>
    rectangularFrame(oSize=[.4, .4], section=[50, 80])
        beam(l=$frame_length, section=$frame_section, family="Wood");

**Example 2:** Beam reactangular frame with priorization on Y axis

<img align="left" alt="rectangularFrame Example 2" src="images/structure/rectangularframe_2.png" width="320" height="240">

<br clear="all" />

    include <structure.scad>
    include <structure.scad>
    rectangularFrame(oSize=[.4, .4], section=[50, 80],prioritize = Y)
        beam(l=$frame_length, section=$frame_section, family="Wood");

**Example 3:** Beam reactangular with assembly anchors

<img align="left" alt="rectangularFrame Example 3" src="images/structure/rectangularframe_3.png" width="320" height="240">

<br clear="all" />

    include <structure.scad>
    include <structure.scad>
    diff() rectangularFrame(oSize=[.4, .4], section=[50, 80], prioritize = Y) {
       beam(l=$frame_length, section=$frame_section, family="Wood");
       attach(["left-back","left-fwd","right-back","right-fwd"],CTR,inside=true) cyl(d=20,l=15);
    }

---

