# LibFile: metal.scad


To use, add the following lines to the beginning of your file:

    include <_materials/metal.scad>

## File Contents

- [`metalSpecs()`](#function-metalspecs) – Retrieves metal specifications by name and property.
- [`hssProfile()`](#function-hssprofile) – Generates a 2D path for a hollow structural section (HSS) profile.
- [`pipeProfile()`](#function-pipeprofile) – Generates a 2D path for a circular pipe profile.
- [`cornerProfile()`](#function-cornerprofile) – Generates a 2D path for an L-shaped corner (angle) profile with optional rounding.
- [`channelProfile()`](#function-channelprofile) – Generates a 2D path for a C-shaped channel profile.
- [`iBeamProfile()`](#function-ibeamprofile) – Generates a 2D path for an I-beam profile.
- [`tBeamProfile()`](#function-tbeamprofile) – Generates a 2D path for a T-beam profile.
- [`railProfile()`](#function-railprofile) – Generates a 2D path for a rail profile (T-shaped with wider head).
- [`resolveAnchor()`](#function-resolveanchor) – Converts named or numeric anchors to 2D/3D vectors.


### Function: metalSpecs()

**Synopsis:** Retrieves metal specifications by name and property.

**Topics:** [Materials](Topics#materials), [Metal Properties](Topics#metal-properties), [Construction](Topics#construction)

**Usage:** 

- specs = metalSpecs(metal_name, property);

**Description:** 

Provides access to metal specifications from the metal_specs structure by metal name.
Can return either the complete specification for a metal type or a specific property.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`metal_name`         | The name of the metal to look up in the metal_specs structure.
`property`           | Optional. Specific property index to retrieve (uses constants like MATERIAL_DENSITY).

**Returns:** 

If property is defined, returns the specific property value for the metal.
If property is not defined, returns the complete specification structure for the metal.

**Example 1:** 

    include <_materials/metal.scad>
    steel_density  = metalSpecs("Steel", MATERIAL_DENSITY);
    aluminum_specs = metalSpecs("Aluminum");

<br clear="all" /><br/>

---

### Function: hssProfile()

**Synopsis:** Generates a 2D path for a hollow structural section (HSS) profile.

**Topics:** [Materials](Topics#materials), [Structural](Topics#structural), [Metal Profiles](Topics#metal-profiles)

**Usage:** 

- path = hssProfile(width, height, thickness,rounding, anchor);

**Description:** 

Creates a closed 2D path for a rectangular or square hollow structural section (HSS).
The anchor point defines the path’s origin (e.g., center, corner).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | Section width in mm (default: 100).
`height`             | Section height in mm (default: 100).
`thickness`          | Wall thickness in mm (default: 5).
`rounding`           | Fillet radius for corners in mm (default: 0).
`anchor`             | Anchor point for the path origin (default: CENTER).

**Returns:** 

Closed list of 2D points forming the HSS’s cross-section.

**Example 1:** 

<img align="left" alt="hssProfile() Example 1" src="images/metal/hssprofile.png" width="640" height="480">

<br clear="all" />

    include <_materials/metal.scad>
    region(hssProfile(width = 50,height=50,thickness=3,rounding=1));

---

### Function: pipeProfile()

**Synopsis:** Generates a 2D path for a circular pipe profile.

**Topics:** [Materials](Topics#materials), [Structural](Topics#structural), [Metal Profiles](Topics#metal-profiles)

**Usage:** 

- path = pipeProfile(diameter, thickness,rounding, anchor);

**Description:** 

Creates a closed 2D path for a hollow circular pipe, defined by outer diameter and
wall thickness. The anchor point defines the path’s origin (e.g., center, edge).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`diameter`           | Outer diameter in mm.
`thickness`          | Wall thickness in mm.
`anchor`             | Anchor point for the path origin (default: CENTER).

**Returns:** 

Closed list of 2D points forming the pipe’s cross-section.

**Example 1:** 

<img align="left" alt="pipeProfile() Example 1" src="images/metal/pipeprofile.png" width="640" height="480">

<br clear="all" />

    include <_materials/metal.scad>
    region(pipeProfile(diameter=50, thickness=5, anchor=CENTER));

---

### Function: cornerProfile()

**Synopsis:** Generates a 2D path for an L-shaped corner (angle) profile with optional rounding.

**Topics:** [Materials](Topics#materials), [Structural](Topics#structural), [Metal Profiles](Topics#metal-profiles)

**Usage:** 

- path = cornerProfile(leg1, leg2, thickness, rounding, anchor);

**Description:** 

Creates a closed 2D path for an L-shaped corner profile with two legs, uniform thickness,
and optional corner rounding. The anchor point defines the path’s origin (e.g., inner corner).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`leg1`               | Length of first leg in mm (default: 50).
`leg2`               | Length of second leg in mm (default: 50).
`thickness`          | Profile thickness in mm (default: 5).
`rounding`           | Fillet radius for corners in mm (default: 0).
`anchor`             | Anchor point for the path origin (default: [0, 0]).

**Returns:** 

Closed list of 2D points forming the corner’s cross-section.

**Example 1:** 

<img align="left" alt="cornerProfile() Example 1" src="images/metal/cornerprofile.png" width="640" height="480">

<br clear="all" />

    include <_materials/metal.scad>
    region(cornerProfile(width = 100,height=100,thickness=10,rounding=3));

---

### Function: channelProfile()

**Synopsis:** Generates a 2D path for a C-shaped channel profile.

**Topics:** [Materials](Topics#materials), [Structural](Topics#structural), [Metal Profiles](Topics#metal-profiles)

**Usage:** 

- path = channelProfile(width, height, thickness,rounding, anchor);

**Description:** 

Creates a closed 2D path for a C-shaped channel with specified width, height, and thickness.
The anchor point defines the path’s origin (e.g., center, web center).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | Channel width (flange length) in mm (default: 100).
`height`             | Channel height (web height) in mm (default: 50).
`thickness`          | Profile thickness in mm (default: 5).
`rounding`           | Fillet radius for corners in mm (default: 0).
`anchor`             | Anchor point for the path origin (default: CENTER).

**Returns:** 

Closed list of 2D points forming the channel’s cross-section.

**Example 1:** 

<img align="left" alt="channelProfile() Example 1" src="images/metal/channelprofile.png" width="640" height="480">

<br clear="all" />

    include <_materials/metal.scad>
    region(channelProfile( width = 50, height = 50, thickness= 6,rounding = 1));

---

### Function: iBeamProfile()

**Synopsis:** Generates a 2D path for an I-beam profile.

**Topics:** [Materials](Topics#materials), [Structural](Topics#structural), [Metal Profiles](Topics#metal-profiles)

**Usage:** 

- path = iBeamProfile(width, height, web_thickness, flange_thickness,rounding, anchor);

**Description:** 

Creates a closed 2D path for an I-beam with specified flange width, web height, and thicknesses.
The anchor point defines the path’s origin (e.g., center, flange edge).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | Flange width in mm (default: 100).
`height`             | Web height in mm (default: 150).
`web_thickness`      | Web thickness in mm (default: 5).
`flange_thickness`   | Flange thickness in mm (default: 8).
`rounding`           | Fillet radius for corners in mm (default: 0).
`anchor`             | Anchor point for the path origin (default: CENTER).

**Returns:** 

Closed list of 2D points forming the I-beam’s cross-section.

**Example 1:** 

<img align="left" alt="iBeamProfile() Example 1" src="images/metal/ibeamprofile.png" width="640" height="480">

<br clear="all" />

    include <_materials/metal.scad>
    region(iBeamProfile(height=50,width=50,web_thickness =3,flange_thickness = 5 ,rounding=2));

---

### Function: tBeamProfile()

**Synopsis:** Generates a 2D path for a T-beam profile.

**Topics:** [Materials](Topics#materials), [Structural](Topics#structural), [Metal Profiles](Topics#metal-profiles)

**Usage:** 

- path = tBeamProfile(width, height, flange_thickness, web_thickness,rounding, anchor);

**Description:** 

Creates a closed 2D path for a T-beam with specified flange width, web height, and thicknesses.
The anchor point defines the path’s origin (e.g., center, flange top).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | Flange width in mm (default: 100).
`height`             | Web height in mm (default: 100).
`flange_thickness`   | Flange thickness in mm (default: 8).
`web_thickness`      | Web thickness in mm (default: 5).
`rounding`           | Fillet radius for corners in mm (default: 0).
`anchor`             | Anchor point for the path origin (default: CENTER).

**Returns:** 

Closed list of 2D points forming the T-beam’s cross-section.

**Example 1:** 

<img align="left" alt="tBeamProfile() Example 1" src="images/metal/tbeamprofile.png" width="640" height="480">

<br clear="all" />

    include <_materials/metal.scad>
    region(tBeamProfile(height=50,width=50,web_thickness =4,flange_thickness = 5 ,rounding=2));

---

### Function: railProfile()

**Synopsis:** Generates a 2D path for a rail profile (T-shaped with wider head).

**Topics:** [Materials](Topics#materials), [Structural](Topics#structural), [Metal Profiles](Topics#metal-profiles)

**Usage:** 

- path = railProfile(width, height, thickness, head_width, head_height, foot_width, rounding, anchor);

**Description:** 

Creates a closed 2D path for a standard rail profile with a wider head, narrower web,
and a foot at the bottom. The anchor point defines the path's origin (e.g., center, base).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | Overall base width in mm (default: 80).
`height`             | Total rail height in mm (default: 100).
`thickness`          | Web thickness in mm (default: 10).
`head_width`         | Width of the rail head in mm (default: 60).
`head_height`        | Height of the rail head in mm (default: 20).
`foot_width`         | Width of the rail foot in mm (default: 80).
`rounding`           | Fillet radius for corners in mm (default: 0).
`anchor`             | Anchor point for the path origin (default: CENTER).

**Returns:** 

Closed list of 2D points forming the rail's cross-section.

**Example 1:** 

<img align="left" alt="railProfile() Example 1" src="images/metal/railprofile.png" width="640" height="480">

<br clear="all" />

    include <_materials/metal.scad>
    region(railProfile(width=80, height=100, thickness=10, head_width=40, head_height=20, foot_width=80, rounding=3, anchor=CENTER));

---

### Function: resolveAnchor()

**Synopsis:** Converts named or numeric anchors to 2D/3D vectors.

**Topics:** [Utilities](Topics#utilities), [Anchoring](Topics#anchoring)

**Usage:** 

- vec = resolveAnchor(anchor, size);

**Description:** 

Converts a named anchor (e.g., CENTER, LEFT) or numeric vector to a 2D/3D vector,
scaled by the profile size [width, height].

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`anchor`             | Anchor point (vector or named anchor).
`size`               | Profile size [width, height] in mm.

**Returns:** 

2D vector for the anchor position.

---

