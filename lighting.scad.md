# LibFile: lighting.scad

The Nervi lighting library provides modules for modeling interior lighting fixtures,
including spotlights, LED strips, and pendant lights, tailored for architectural and
interior design applications. It supports realistic lighting properties such as color
temperature (2700K–6500K), lumens, and wattage, with metadata for BIM workflows.
Modules leverage BOSL2 for geometry and attachment, and integrate with Nervi’s core
utilities for material rendering and structural calculations. All dimensions follow
standard units: meters for large dimensions (e.g., ray height), millimeters for smaller
dimensions (e.g., spacing, diameters).

To use, add the following lines to the beginning of your file:

    include <lighting.scad>

## File Contents

- [`spotTypes()`](#function-spottypes) – Returns a structure of predefined spotlight profiles.
- [`spotSpecs()`](#function-spotspecs) – Retrieves specifications for a spotlight type.
- [`lightColor()`](#module-lightcolor) – Applies a color to children based on a specified color temperature.
- [`spots()`](#module-spots) – Creates a series of conical spotlights with customizable dimensions.
- [`ledStrip()`](#module-ledstrip) – Creates a cylindrical LED strip for interior lighting with customizable lighting properties.
- [`pendantLight()`](#module-pendantlight) – Creates a pendant light with a cord and light-emitting shade for interior lighting.


### Function: spotTypes()

**Synopsis:** Returns a structure of predefined spotlight profiles.

**Topics:** [Lighting](Topics#lighting), [Specifications](Topics#specifications)

**Usage:** 

- types = spotTypes();

**Description:** 

Provides a structure mapping spotlight type names to their specifications,
including physical height, beam angle, lumens, wattage, color temperature,
and base diameter. Height is in meters; diameter is in millimeters.

**Example 1:** 

    include <lighting.scad>
    types = spotTypes();
    echo(types); // Outputs structure with Small recessed, Medium track, Large pendant

<br clear="all" /><br/>

---

### Function: spotSpecs()

**Synopsis:** Retrieves specifications for a spotlight type.

**Topics:** [Lighting](Topics#lighting), [Specifications](Topics#specifications)

**See Also:** [spots()](#module-spots), [spotTypes()](#function-spottypes)

**Usage:** 

- specs = spotSpecs(name, [property]);

**Description:** 

Returns the specifications for a given spotlight type, or a specific property
if specified. Properties include physical height, beam angle, lumens, wattage,
color temperature, and base diameter.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`name`               | Name of the spotlight type (e.g., "Small recessed").
`property`           | Specific property index (e.g., SPOT_HEIGHT) [default: undef].

**Example 1:** 

    include <lighting.scad>
    height = spotSpecs("Small recessed", SPOT_HEIGHT); // Returns 0.05
    specs = spotSpecs("Medium track"); // Returns full spec array

<br clear="all" /><br/>

---

### Module: lightColor()

**Synopsis:** Applies a color to children based on a specified color temperature.

**Topics:** [Lighting](Topics#lighting), [Materials](Topics#materials), [Rendering](Topics#rendering)

**See Also:** [spots()](#module-spots), [ledStrip()](#module-ledstrip), [pendantLight()](#module-pendantlight)

**Usage:** 

- lightColor(temp, [alpha]) { <children> }

**Description:** 

Colors its children with a hex color corresponding to the given color temperature
(in Kelvin), suitable for rendering light sources like spotlights or LED strips.
Uses a realistic color mapping for common lighting temperatures (2700K to 6500K),
with interpolation for intermediate values. Designed for interior lighting design
within the Nervi library, leveraging the tempToColor() function for consistency.
The color is applied with a specified opacity to simulate light emission.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`temp`               | Color temperature in Kelvin (e.g., 2700, 4000).
`alpha`              | Opacity of the color [default: 0.5].

**Example 1:** 

<img align="left" alt="lightColor() Example 1" src="images/lighting/lightcolor.png" width="320" height="240">

    include <lighting.scad>
    xdistribute(400) {
       lightColor(2700) cuboid(300);
       lightColor(2000) cuboid(300);
       lightColor(3000) cuboid(300);
       lightColor(4000) cuboid(300);
       lightColor(7000) cuboid(300);
    }

<br clear="all" /><br/>

---

### Module: spots()

**Synopsis:** Creates a series of conical spotlights with customizable dimensions.

**Topics:** [Architecture](Topics#architecture), [Lighting](Topics#lighting), [Interior Design](Topics#interior-design)

**See Also:** [ledStrip()](#module-ledstrip), [pendantLight()](#module-pendantlight)

**Usage:** 

- spots([height], [ang], [count], [spacing], [anchor], [spin], [info]);

**Description:** 

Generates a row of conical spotlights, each with a specified height and beam angle,
arranged along the X-axis with configurable spacing. Uses BOSL2 for geometry and
attachment, with a material system for rendering. Suitable for architectural lighting
designs within the Nervi library. All dimensions are in millimeters.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`type`               | Spotlight type ("Small recessed", "Medium track", "Large pendant") [default: "Small recessed"].
`h`                  | Physical height of each spotlight in mm [default: from type].

**Example 1:** Five spots separated by 300 mm

<img align="left" alt="spots() Example 1" src="images/lighting/spots.png" width="320" height="240">

    include <lighting.scad>
    spots(ray_h=2, angle=10, count=5, spacing=300);

<br clear="all" /><br/>

**Example 2:** Single top spot

<img align="left" alt="spots() Example 2" src="images/lighting/spots_2.png" width="320" height="240">

<br clear="all" />

    include <lighting.scad>
    include <space.scad>
    include <masonry-structure.scad>
    space(l=3, w=2, h=2.5, wall=200, name="Room", except=[FRONT,LEFT],debug=true) {
       slab($color="IndianRed");
       position(TOP)
          spots(type="Small recessed",angle=90,anchor=TOP);
    }

---

### Module: ledStrip()

**Synopsis:** Creates a cylindrical LED strip for interior lighting with customizable lighting properties.

**Topics:** [Lighting](Topics#lighting), [Interior Design](Topics#interior-design), [Rendering](Topics#rendering)

**See Also:** [spots()](#module-spots), [pendantLight()](#module-pendantlight), [lightColor()](#module-lightcolor)

**Usage:** 

- ledStrip(length, [radius], [color_temp], [lumens], [wattage], [anchor], [spin], [name], [info], [unit_price]);

**Description:** 

Generates a cylindrical LED strip along the X-axis, tailored for architectural lighting designs.
Supports realistic lighting properties, including color temperature (2700K–6500K) via lightColor(),
lumens, and wattage, with metadata for BIM workflows. Uses BOSL2 for geometry and attachment,
rendering a cylinder with the specified length and radius. All dimensions are in millimeters.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Length of the LED strip in millimeters.
`radius`             | Radius of the LED strip in millimeters [default: 75].
`color_temp`         | Color temperature in Kelvin (e.g., 2700, 4000) [default: 3000].
`lumens`             | Total luminous flux in lumens [default: calculated from length].
`wattage`            | Power consumption in watts [default: calculated from lumens].
`anchor`             | BOSL2 anchor point [default: undef].
`spin`               | Rotation angle in degrees around Z-axis [default: undef].
`name`               | Descriptive name for the LED strip (e.g., "Philips Hue") [default: undef].
`info`               | Metadata callback function for IFC export [default: undef].
`unit_price`         | Cost per LED strip in dollars [default: 0].

**Example 1:** Warm white LED strip

<img align="left" alt="ledStrip() Example 1" src="images/lighting/ledstrip.png" width="320" height="240">

    include <lighting.scad>
    ledStrip(length=1000, radius=75, color_temp=2700);

<br clear="all" /><br/>

**Example 2:** Neutral white LED strip with metadata

<img align="left" alt="ledStrip() Example 2" src="images/lighting/ledstrip_2.png" width="320" height="240">

<br clear="all" />

    include <lighting.scad>
    ledStrip(length=1500, radius=50, color_temp=4000, name="Osram Linear", info=true);

---

### Module: pendantLight()

**Synopsis:** Creates a pendant light with a cord and light-emitting shade for interior lighting.

**Topics:** [Lighting](Topics#lighting), [Interior Design](Topics#interior-design), [Rendering](Topics#rendering)

**See Also:** [spots()](#module-spots), [ledStrip()](#module-ledstrip), [lightColor()](#module-lightcolor)

**Usage:** 

- pendantLight([type], [cordLength], [height], [width], [color_temp], [lumens], [wattage], [anchor], [spin], [name], [info], [unit_price]);

**Description:** 

Generates a pendant light with a cord and a shade (cylindrical or conical), suspended from
the anchor point. The shade emits light based on the specified color temperature (2700K–6500K)
using lightColor(), with lumens and wattage for realistic lighting properties. Supports metadata
for BIM workflows, with an IfcLightFixture classification. Uses BOSL2 for geometry and attachment,
rendering a thin cord and a tubular shade. All dimensions are in millimeters.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`type`               | Shade type ("cylinder", "conic") [default: "cylinder"].
`cordLength`         | Length of the cord in millimeters [default: 1200].
`height`             | Height of the shade in millimeters [default: 250].
`width`              | Width (diameter) of the shade in millimeters [default: 400].
`color_temp`         | Color temperature in Kelvin (e.g., 2700, 4000) [default: 3000].
`lumens`             | Total luminous flux in lumens [default: calculated from width and height].
`wattage`            | Power consumption in watts [default: calculated from lumens].
`anchor`             | BOSL2 anchor point [default: TOP].
`spin`               | Rotation angle in degrees around Z-axis [default: undef].
`name`               | Descriptive name for the pendant light (e.g., "Artemide Tolomeo") [default: undef].
`info`               | Metadata callback function for IFC export [default: undef].
`unit_price`         | Cost per pendant light in dollars [default: 0].

**Example 1:** Warm white cylindrical pendant

<img align="left" alt="pendantLight() Example 1" src="images/lighting/pendantlight.png" width="320" height="240">

<br clear="all" />

    include <lighting.scad>
    pendantLight(type="cylinder", cordLength=1200, height=250, width=400, color_temp=2700);

**Example 2:** Conical pendant with neutral white and metadata

<img align="left" alt="pendantLight() Example 2" src="images/lighting/pendantlight_2.png" width="320" height="240">

<br clear="all" />

    include <lighting.scad>
    pendantLight(type="conic", cordLength=1000, height=300, width=350, color_temp=4000, name="Flos Skygarden", info=true);

---

