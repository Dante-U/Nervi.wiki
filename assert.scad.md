# LibFile: assert.scad


To use, add the following lines to the beginning of your file:

    include <_core/assert.scad>;

## File Contents

- [`is_num_positive()`](#function-is_num_positive) – Checks if a value is a positive number.
- [`is_meters()`](#function-is_meters) – Checks if a value is a positive number representing a plausible length in meters.
- [`is_between()`](#function-is_between) – Checks if a value is within a specified range.
- [`is_greater_than()`](#function-is_greater_than) – Checks if a value is greater than a threshold.
- [`is_less_than()`](#function-is_less_than) – Checks if a value is less than a threshold.
- [`is_dim_pair()`](#function-is_dim_pair) – Checks if an array represents a valid pair of dimensions.
- [`isLine()`](#function-isline) – Checks if a list represents a valid 2D line segment.
- [`isPoint()`](#function-ispoint) – Checks if a value is a valid 2D or 3D point.


### Function: is\_num\_positive()

**Synopsis:** Checks if a value is a positive number.

**Topics:** [Validation](Topics#validation), [Numbers](Topics#numbers)

**See Also:** [is\_between()](#function-is_between)

**Usage:** 

- result = is_num_positive(x);

**Description:** 

Determines whether the input value is a valid number and greater than zero.
Relies on BOSL2's is_num() function to validate the input as a number.
Returns true only if the input is a number and positive (x > 0).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`x`                  | The value to check. No default.

**Returns:** 

Boolean: true if x is a number and x > 0, false otherwise.

---

### Function: is\_meters()

**Synopsis:** Checks if a value is a positive number representing a plausible length in meters.

**Topics:** [Validation](Topics#validation), [Numbers](Topics#numbers)

**See Also:** [is\_num\_positive()](#function-is_num_positive)

**Usage:** 

- result = is_meters(x, [plausible=true]);

**Description:** 

Determines whether the input value is a positive number, suitable for representing a length in meters.
If plausible is true, asserts that the value is less than 1000 meters to catch potentially erroneous inputs.
Relies on BOSL2's is_num() for number validation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`x`                  | The value to check. No default.
`plausible`          | If true, checks if x is less than 1000 meters. Default: true

**Returns:** 

Boolean: true if x is a positive number (and less than 1000 if plausible=true), false otherwise.

---

### Function: is\_between()

**Synopsis:** Checks if a value is within a specified range.

**Topics:** [Validation](Topics#validation), [Numbers](Topics#numbers)

**See Also:** [is\_num\_positive()](#function-is_num_positive)

**Usage:** 

- result = is_between(x, min, max, [min_inc=true], [max_inc=true]);

**Description:** 

Determines whether the input value x is within the range defined by min and max.
The min_inc and max_inc parameters control whether the bounds are inclusive (true)
or exclusive (false). Relies on BOSL2's is_num() to validate numeric inputs.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`x`                  | The value to check. No default.
`min`                | The minimum bound of the range. No default.
`max`                | The maximum bound of the range. No default.
`min_inc`            | Whether the minimum bound is inclusive. Default: true
`max_inc`            | Whether the maximum bound is inclusive. Default: true

**Returns:** 

Boolean: true if x is within the range, false otherwise.

---

### Function: is\_greater\_than()

**Synopsis:** Checks if a value is greater than a threshold.

**Topics:** [Validation](Topics#validation), [Numbers](Topics#numbers)

**See Also:** [is\_less\_than()](#function-is_less_than), [is\_between()](#function-is_between)

**Usage:** 

- result = is_greater_than(x, threshold, [inclusive=true]);

**Description:** 

Determines whether the input value x is greater than the specified threshold.
The inclusive parameter controls whether the comparison is inclusive (>=, true)
or exclusive (>, false). Relies on BOSL2's is_num() to validate numeric inputs.
Returns false if x is undef or not a number.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`x`                  | The value to check. No default.
`threshold`          | The threshold value to compare against. No default.
`inclusive`          | Whether the comparison is inclusive (>=). Default: true

**Returns:** 

Boolean: true if x is a number and greater than (or equal to, if inclusive) the threshold, false otherwise.

---

### Function: is\_less\_than()

**Synopsis:** Checks if a value is less than a threshold.

**Topics:** [Validation](Topics#validation), [Numbers](Topics#numbers)

**See Also:** [is\_greater\_than()](#function-is_greater_than), [is\_between()](#function-is_between)

**Usage:** 

- result = is_less_than(x, threshold, [inclusive=true]);

**Description:** 

Determines whether the input value x is less than the specified threshold.
The inclusive parameter controls whether the comparison is inclusive (<=, true)
or exclusive (<, false). Relies on BOSL2's is_num() to validate numeric inputs.
Returns false if x is undef or not a number.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`x`                  | The value to check. No default.
`threshold`          | The threshold value to compare against. No default.
`inclusive`          | Whether the comparison is inclusive (<=). Default: true

**Returns:** 

Boolean: true if x is a number and less than (or equal to, if inclusive) the threshold, false otherwise.

---

### Function: is\_dim\_pair()

**Synopsis:** Checks if an array represents a valid pair of dimensions.

**Topics:** [Validation](Topics#validation), [Dimensions](Topics#dimensions)

**See Also:** [is\_num\_positive()](#function-is_num_positive)

**Usage:** 

- result = is_dim_pair(dims);

**Description:** 

Determines whether the input is a valid two-element array [dim1, dim2] where both
elements are positive numbers (e.g., [height, width] or [height, depth]). Returns false
if the input is undef, not a list, not exactly two elements, or contains non-positive
or non-numeric values. Relies on BOSL2's is_num() for number validation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`dims`               | The array to check, expected to be [dim1, dim2]. No default.

**Returns:** 

Boolean: true if dims is a two-element array of positive numbers, false otherwise.

**Example 1:** 

    include <_core/assert.scad>;
    // Valid dimension pair
    dims = [10, 20];
    if (is_dim_pair(dims)) {
      cuboid([dims[1], 5, dims[0]]);  // Creates a cuboid with width=20, height=10
    }

<br clear="all" /><br/>

**Example 2:** 

    include <_core/assert.scad>;
    // Invalid dimension pair (negative value)
    dims = [10, -5];
    if (is_dim_pair(dims)) {
      cuboid([dims[1], 5, dims[0]]);  // No cuboid created
    }

<br clear="all" /><br/>

**Example 3:** 

    include <_core/assert.scad>;
    // Undefined input
    dims = undef;
    if (is_dim_pair(dims)) {
      cuboid([10, 5, 10]);  // No cuboid created
    }

<br clear="all" /><br/>

---

### Function: isLine()

**Synopsis:** Checks if a list represents a valid 2D line segment.

**Topics:** [Geometry](Topics#geometry), [Validation](Topics#validation)

**Usage:** 

- result = isLine(path);

**Description:** 

Determines if the input is a valid 2D line segment, defined as a list of exactly two distinct points,
where each point is a valid 2D point (checked via isValidPoint).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | List representing a line segment, expected to contain two 2D points ([x1, y1], [x2, y2]).

**Example 1:** 

    include <_core/assert.scad>;
    line = [[0, 0], [1, 1]];
    echo(isLine(line)); // Outputs: true
    echo(isLine([[0, 0], [0, 0]])); // Outputs: false

<br clear="all" /><br/>

---

### Function: isPoint()

**Synopsis:** Checks if a value is a valid 2D or 3D point.

**Topics:** [Geometry](Topics#geometry), [Validation](Topics#validation)

**Usage:** 

- result = isPoint(pt); // 2D or 3D point return true

**Description:** 

Determines if the input is a valid 2D/3D point, defined as a list of exactly two numeric coordinates [x, y].

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`pt`                 | Value to check, expected to be a list of two numbers representing a 2D point.

**Example 1:** 

    include <_core/assert.scad>;
    point = [1, 2];
    echo(isPoint(point)); // Outputs: true
    echo(isPoint([1, "2"])); // Outputs: false

<br clear="all" /><br/>

---

