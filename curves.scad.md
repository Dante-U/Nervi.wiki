# LibFile: curves.scad


To use, add the following lines to the beginning of your file:

    include <_core/curves.scad>;

## File Contents

- [`sineWave()`](#function-sinewave) – Generates a 2D path for a sinusoidal wave.
- [`sine_formula()`](#function-sine_formula) – Calculates the y-value for a specific sine curve formula.
- [`sawtoothWave()`](#function-sawtoothwave) – Generates a sawtooth wave path with specified parameters.
- [`fibonacciSpiral()`](#function-fibonaccispiral) – Generates a Fibonacci (golden) spiral path with optional bounds and centering.
- [`dropletWave()`](#function-dropletwave) – Calculates the height of a damped sinusoidal wave emanating from a point.
- [`clothoid()`](#function-clothoid) – Generates a point on a clothoid (Euler spiral) curve.
- [`generalizedClothoid()`](#function-generalizedclothoid) – Generates a 2D path for a generalized clothoid curve.
- [`goldenRectangle()`](#module-goldenrectangle) – Creates a golden rectangle with an inscribed Fibonacci spiral.


### Function: sineWave()

**Synopsis:** Generates a 2D path for a sinusoidal wave.

**Topics:** [Geometry](Topics#geometry), [Parametric Curves](Topics#parametric-curves)

**Description:** 

Creates a series of 2D points representing a sinusoidal wave with specified length,
amplitude, wavelength, and period. The wave can be shifted along the Y-axis or phase-shifted.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Total length of the wave along the X-axis (in mm). Must be provided.
`amplitude`          | Height of the wave from the centerline (in mm).
`wavelength`         | Distance between consecutive peaks of the wave (in mm). If undefined, calculated as length / period.
`period`             | Number of wave cycles over the total length. Required if wavelength is undefined.
`resolution`         | Distance between consecutive points along the X-axis (in mm). Default: 1.
`phase_shift`        | Horizontal shift of the wave (in mm). Default: 0.
`y_move`             | Vertical shift of the wave (in mm). Default: 0.

**Example 1:** Renders a sinusoidal wave

<img align="left" alt="sineWave() Example 1" src="images/curves/sinewave.png" width="320" height="240">

<br clear="all" />

    include <_core/curves.scad>;
    path = sineWave( length=100, amplitude=10, wavelength=25, period=5 );
    stroke(path);

---

### Function: sine\_formula()

**Synopsis:** Calculates the y-value for a specific sine curve formula.

**Topics:** [Math](Topics#math), [Trigonometry](Topics#trigonometry), [Curves](Topics#curves)

**Description:** 

Implements the mathematical formula `m * sin(x * (2 * PI * p - PI))`
which defines a sine wave. The parameters control the amplitude (`m`)
and influence the frequency/period (`p`) over the normalized domain `x` [0, 1].

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`x`                  | The input value, expected to be in the range [0, 1].
`m`                  | The multiplier (amplitude) of the sine wave.
`p`                  | The period control parameter. Affects the frequency within the x range.

---

### Function: sawtoothWave()

**Synopsis:** Generates a sawtooth wave path with specified parameters.

**Topics:** [Geometry](Topics#geometry), [Waves](Topics#waves), [Mathematics](Topics#mathematics)

**Usage:** 

- points = sawtoothWave(total_length=100, amplitude=10, wavelength=20);
- sawtoothWave(total_length=50, amplitude=5, wavelength=15, render=true);

**Description:** 

Creates a sawtooth wave as a list of 2D points or a rendered 3D object, defined
by total length, amplitude, wavelength, and optional phase shift and vertical
offset. The wave rises linearly from -amplitude to +amplitude over half the
wavelength, then falls back to -amplitude. Uses BOSL2’s path_sweep() for
efficient rendering when render=true. Ideal for architectural or design
elements like jagged edges or rhythmic patterns.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`total_length`       | Total horizontal length of the wave [required].
`amplitude`          | Vertical amplitude of the wave (peak-to-peak is 2*amplitude) [required].
`wavelength`         | Length of one complete wave cycle [required].
`interval`           | Distance between points along the x-axis [default: 1].
`phase_shift`        | Horizontal shift of the wave (distance) [default: 0].
`y_move`             | Vertical offset of the wave [default: 0].
`render`             | Render the wave as a 3D object [default: false].
`anchor`             | Anchor point (BOSL2 style) [default: BOTTOM].
`spin`               | Rotation angle in degrees around Z (BOSL2 style) [default: 0].

**Example 1:** Rendered sawtooth wave

<img align="left" alt="sawtoothWave() Example 1" src="images/curves/sawtoothwave.png" width="320" height="240">

<br clear="all" />

    include <_core/curves.scad>;
    stroke(sawtoothWave( total_length=100, amplitude=30, wavelength=15,interval=10 ));

**Example 2:** Sawtooth wave with phase shift

<img align="left" alt="sawtoothWave() Example 2" src="images/curves/sawtoothwave_2.png" width="320" height="240">

<br clear="all" />

    include <_core/curves.scad>;
    stroke(sawtoothWave( total_length=100, amplitude=30, wavelength=15,interval=10,phase_shift=10 ));

**Example 3:** Sawtooth wave with y move

<img align="left" alt="sawtoothWave() Example 3" src="images/curves/sawtoothwave_3.png" width="320" height="240">

<br clear="all" />

    include <_core/curves.scad>;
    stroke(sawtoothWave( total_length=100, amplitude=30, wavelength=15,interval=10,y_move=10 ));

---

### Function: fibonacciSpiral()

**Synopsis:** Generates a Fibonacci (golden) spiral path with optional bounds and centering.

**Topics:** [Geometry](Topics#geometry), [Spirals](Topics#spirals), [Mathematics](Topics#mathematics)

**Usage:** 

- points = fibonacciSpiral(max_width=100);
- fibonacciSpiral(max_height=80, render=true);

**Description:** 

Creates a golden spiral path based on the golden ratio (phi ≈ 1.618), scaled to fit
within specified max_width or max_height bounds. The spiral grows exponentially
with angle, using the radius formula 10 * phi^(angle/90). Can return points or
render a 3D object, with an option to center the spiral at the origin. Uses BOSL2
for efficient path generation and rendering.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`max_width`          | Maximum width of the spiral bounding box (optional).
`max_height`         | Maximum height of the spiral bounding box (optional).
`points`             | Number of angle steps for the spiral [default: 360].
`angle_step`         | Angle increment between points in degrees [default: 1].
`center`             | Center the spiral at [0,0] if true [default: false].
`anchor`             | Anchor point (BOSL2 style) [default: BOTTOM].
`spin`               | Rotation angle in degrees around Z (BOSL2 style) [default: 0].

**Example 1:** Centered spiral with max width

<img align="left" alt="fibonacciSpiral() Example 1" src="images/curves/fibonaccispiral.png" width="320" height="240">

    include <_core/curves.scad>;
    stroke(fibonacciSpiral(max_width=100, center=true));

<br clear="all" /><br/>

**Example 2:** Uncentered spiral with max height

<img align="left" alt="fibonacciSpiral() Example 2" src="images/curves/fibonaccispiral_2.png" width="320" height="240">

    include <_core/curves.scad>;
    stroke(fibonacciSpiral(max_height=61.8, points=540 ));

<br clear="all" /><br/>

---

### Function: dropletWave()

**Synopsis:** Calculates the height of a damped sinusoidal wave emanating from a point.

**Topics:** [Mathematics](Topics#mathematics), [Waves](Topics#waves), [Animation](Topics#animation)

**Description:** 

Computes the amplitude of a wave at a given radial distance and time, simulating
a droplet ripple effect. The wave features configurable amplitude, wavelength,
speed, and damping, with a clean cutoff when the wave front hasn't yet reached
the point. Ideal for animations or procedural wave patterns.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`r`                  | Radial distance from the wave origin.
`t`                  | Time parameter for wave propagation.
`amplitude`          | Maximum wave height [default: 1].
`length`             | Wavelength of the wave [default: 10].
`speed`              | Wave propagation speed [default: 5].
`damping`            | Damping factor to reduce amplitude over distance [default: 0.5].

**Returns:** 

The wave height at the specified distance and time, or 0 if the wave hasn't arrived.

---

### Function: clothoid()

**Synopsis:** Generates a point on a clothoid (Euler spiral) curve.

**Topics:** [Geometry](Topics#geometry), [Parametric Curves](Topics#parametric-curves)

**See Also:** [generalizedClothoid()](#function-generalizedclothoid)

**Description:** 

Computes the coordinates of a point on a clothoid curve (Euler spiral) based on a parameter t,
a radius of curvature r, and a length l. The clothoid is defined using Fresnel integrals
approximated by power series, scaled by the clothoid parameter A = sqrt(r * l).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`t`                  | Scalar parameter along the curve, typically in the range [0, 1].
`r`                  | Radius of curvature at the start of the clothoid (in mm).
`l`                  | Length of the clothoid curve (in mm).

---

### Function: generalizedClothoid()

**Synopsis:** Generates a 2D path for a generalized clothoid curve.

**Topics:** [Geometry](Topics#geometry), [Parametric Curves](Topics#parametric-curves), [Numerical Integration](Topics#numerical-integration)

**See Also:** [clothoid()](#function-clothoid)

**Description:** 

Computes a series of points along a generalized clothoid (Euler spiral) curve using numerical integration.
The curve is defined by the maximum arc length, curvature derivative, initial curvature, initial angle,
and number of points. The x and y coordinates are calculated by integrating the cosine and sine of the
orientation angle using the trapezoidal rule.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`s_max`              | Maximum arc length of the clothoid curve (in mm).
`kappa_prime`        | Curvature derivative (rate of change of curvature with respect to arc length, in 1/mm²).
`kappa_0`            | Initial curvature at the start of the curve (in 1/mm).
`theta_0`            | Initial orientation angle of the curve (in radians).
`num_points`         | Number of points to generate along the curve.

---

### Module: goldenRectangle()

**Synopsis:** Creates a golden rectangle with an inscribed Fibonacci spiral.

**Topics:** [Geometry](Topics#geometry), [Spirals](Topics#spirals), [Mathematics](Topics#mathematics)

**See Also:** [fibonacciSpiral()](#function-fibonaccispiral)

**Usage:** 

- goldenRectangle(max_width, max_height,[center],[spiral_thickness],[rect_thickness],[anchor],[spin]);

**Description:** 

Generates a 3D object consisting of a golden spiral (based on fibonacciSpiral())
inscribed within its bounding rectangle (from boundingRect()). The spiral and
rectangle are rendered with separate thicknesses, using BOSL2 for efficient
path generation and extrusion. Either max_width or max_height must be specified
to define the spiral’s bounds.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`max_width`          | Maximum width of the rectangle and spiral (optional).
`max_height`         | Maximum height of the rectangle and spiral (optional).
`center`             | Center the spiral and rectangle at [0,0] [default: false].
`spiral_thickness`   | Diameter of the spiral extrusion [default: 2].
`rect_thickness`     | Height of the rectangle extrusion [default: 1].
`anchor`             | Anchor point (BOSL2 style) [default: BOTTOM].
`spin`               | Rotation angle in degrees around Z (BOSL2 style) [default: 0].

**Example 1:** Rectangle with spiral (max width)

<img align="left" alt="goldenRectangle() Example 1" src="images/curves/goldenrectangle.png" width="320" height="240">

<br clear="all" />

    include <_core/curves.scad>;
    goldenRectangle(max_width=100, spiral_thickness=3, rect_thickness=2);

**Example 2:** Centered with max height

<img align="left" alt="goldenRectangle() Example 2" src="images/curves/goldenrectangle_2.png" width="320" height="240">

<br clear="all" />

    include <_core/curves.scad>;
    goldenRectangle(max_height=61.8, center=true, spiral_thickness=2);

---

