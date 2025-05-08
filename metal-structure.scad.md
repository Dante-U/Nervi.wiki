# LibFile: metal-structure.scad

A library for creating parametric metal structural components in OpenSCAD, designed for superstructure
and architectural applications.
Provides a module to extrude 2D metal profiles (e.g., HSS, angle, pipe, channel, I-beam, T-beam) to specified lengths.
Supports customizable dimensions and BOSL2 for geometry, attachments, and rendering. Uses millimeters for dimensions,
with robust assertions for validation.

To use, add the following lines to the beginning of your file:

    include <metal-structure.scad>

## File Contents

- [`extrudeMetalProfile()`](#module-extrudemetalprofile) – Extrudes a named metal profile to a specified length


### Module: extrudeMetalProfile()

**Synopsis:** Extrudes a named metal profile to a specified length

**Topics:** [Metal](Topics#metal), [Profiles](Topics#profiles)

**Usage:** 

- extrudeMetalProfile(section_name, length, args, [anchor], [spin], [orient])

**Description:** 

Extrudes a 2D metal profile (e.g., HSS, angle, pipe) identified by name to a specified length.
The profile is defined by the metalSection function, and arguments are passed as an array.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`section_name`       | Name of the profile (e.g., "square", "pipe", "corne")
`length`             | Extrusion length
`args`               | Array of arguments for the profile function (e.g., [width, height, thickness, rounding])
`anchor`             | Anchor point (default: CENTER)
`spin`               | Rotation around z-axis (default: 0)
`orient`             | Orientation (default: UP)

**Example 1:** Square profile

<img align="left" alt="extrudeMetalProfile() Example 1" src="images/metal-structure/extrudemetalprofile.png" width="240" height="180">

<br clear="all" />

    include <metal-structure.scad>
    extrudeMetalProfile("square", length= 60,width= 50,height= 100,thickness = 3,);

**Example 2:** Pipe profile

<img align="left" alt="extrudeMetalProfile() Example 2" src="images/metal-structure/extrudemetalprofile_2.png" width="240" height="180">

    include <metal-structure.scad>
    extrudeMetalProfile("pipe",length= 60,diameter= 50,thickness = 3);

<br clear="all" /><br/>

**Example 3:** Corner profile

<img align="left" alt="extrudeMetalProfile() Example 3" src="images/metal-structure/extrudemetalprofile_3.png" width="240" height="180">

<br clear="all" />

    include <metal-structure.scad>
    extrudeMetalProfile("corner",length= 60,width= 50,height= 100,thickness = 3);

**Example 4:** Channel profile

<img align="left" alt="extrudeMetalProfile() Example 4" src="images/metal-structure/extrudemetalprofile_4.png" width="240" height="180">

<br clear="all" />

    include <metal-structure.scad>
    extrudeMetalProfile("channel",length= 60,width= 50,height= 100,thickness = 3);

**Example 5:** iBeam

<img align="left" alt="extrudeMetalProfile() Example 5" src="images/metal-structure/extrudemetalprofile_5.png" width="240" height="180">

<br clear="all" />

    include <metal-structure.scad>
    extrudeMetalProfile("ibeam",length= 60,width= 50,height= 100,web_thickness = 3,flange_thickness = 3);

**Example 6:** tBeam

<img align="left" alt="extrudeMetalProfile() Example 6" src="images/metal-structure/extrudemetalprofile_6.png" width="240" height="180">

<br clear="all" />

    include <metal-structure.scad>
    extrudeMetalProfile("tbeam",length= 60,width= 50,height= 100,web_thickness = 3,flange_thickness = 3);

---

