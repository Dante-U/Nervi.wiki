# LibFile: math.scad

Math handling library

To use, add the following lines to the beginning of your file:

    include <_core/math.scad>

## File Contents

- [`decRound()`](#function-decround) – Rounds a number to a specified number of decimal places using a pre-adjustment step.
- [`adjustValue()`](#function-adjustvalue) – Slightly adjusts a value away from zero using EPSILON.
- [`evenOddSign()`](#function-evenoddsign) – Returns -1 for odd numbers and +1 for even numbers.
- [`bipolar()`](#function-bipolar) – Maps a boolean to a bipolar numeric value (true to 1, false to -1).
- [`clamp()`](#function-clamp) – Clamps a value to a specified range.


### Function: decRound()

**Synopsis:** Rounds a number to a specified number of decimal places using a pre-adjustment step.

**Topics:** [Math](Topics#math), [Number Theory](Topics#number-theory), [Floating Point](Topics#floating-point)

**See Also:** [adjustValue()](#function-adjustvalue), [EPSILON](./_core/constants.scad#constant-epsilon)

**Description:** 

Rounds a floating-point number to a specific number of `decimals`.
This version first calls `adjustValue()` to slightly nudge the input `value`
away from zero by adding or subtracting EPSILON *before* applying the
standard rounding logic (scaling by 10^decimals, rounding, unscaling).
This pre-adjustment step aims to potentially influence rounding behavior,
possibly to handle specific floating-point edge cases, but it results in
rounding behavior that deviates from the standard `round()` function's direct application.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`value`              | The number to round. Must be a numerical value.
`decimals`           | The number of decimal places to round to. Must be an integer >= 0. [default: 2]

**Example 1:** 

    include <_core/math.scad>
    // Note: The effect of EPSILON (1e-9) is usually invisible after rounding
    // to typical decimal places, as the nudge is smaller than the rounding precision.
    // Examples primarily show the rounding outcome, which often matches standard rounding.
    echo("Pi rounded to default (2) decimals: ", decRound(3.14159));          // Expect: 3.14
    echo("Pi rounded to 4 decimals: ", decRound(3.14159, 4));                  // Expect: 3.1416
    echo("A number rounded to 0 decimals: ", decRound(10.987, 0));            // Expect: 11
    echo("Rounding 5 (already integer): ", decRound(5, 3));                    // Expect: 5
    echo("Rounding negative number: ", decRound(-1.23456, 3));                 // Expect: -1.235
    // Test rounding near 0.5 after adjustment. The effect of adjustValue here
    // is typically negligible after multiplication unless dealing with extreme precision needs.
    // adjustValue(2.5) = 2.5+1e-9. (2.5+1e-9)*1 = 2.5+1e-9. round(2.5+1e-9) = 3.
    echo("Rounding edge case (halfway): ", decRound(2.5, 0));                 // Expect: 3
    // adjustValue(-2.5) = -2.5-1e-9. (-2.5-1e-9)*1 = -2.5-1e-9. round(-2.5-1e-9) = -3.
    echo("Rounding negative edge case (halfway): ", decRound(-2.5, 0));        // Expect: -3
    // Example where EPSILON *might* matter if precision was higher and value closer to boundary
    // echo( decRound(0.1250000000001, 2) ); // Might differ from standard round if EPSILON pushes it

<br clear="all" /><br/>

---

### Function: adjustValue()

**Synopsis:** Slightly adjusts a value away from zero using EPSILON.

**Topics:** [Math](Topics#math), [Floating Point](Topics#floating-point)

**See Also:** [EPSILON](./_core/constants.scad#constant-epsilon)

**Description:** 

Takes a numerical value and adds EPSILON if the value is non-negative (>= 0),
or subtracts EPSILON if the value is negative. This technique might be used
to perturb values slightly, potentially influencing rounding or comparison
results near zero or other critical points, sometimes aiming to mitigate
floating-point representation issues. Its effectiveness and necessity
depend heavily on the specific use case.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`value`              | The numerical value to adjust.

**Example 1:** 

    include <_core/math.scad>
    // Epsilon is 1e-9
    echo("Adjusting positive value (10.5): ", adjustValue(10.5));        // Expect: 10.500000001
    echo("Adjusting zero (0): ", adjustValue(0));                      // Expect: 1e-09
    echo("Adjusting negative value (-5.2): ", adjustValue(-5.2));       // Expect: -5.200000001
    echo("Adjusting small positive value (1e-10): ", adjustValue(1e-10)); // Expect: 1.1e-09
    echo("Adjusting small negative value (-1e-10):", adjustValue(-1e-10));// Expect: -1.1e-09

<br clear="all" /><br/>

---

### Function: evenOddSign()

**Synopsis:** Returns -1 for odd numbers and +1 for even numbers.

**Topics:** [Mathematics](Topics#mathematics), [Utilities](Topics#utilities)

**Usage:** 

- sign = evenOddSign(5); // Returns -1 (odd)
- sign = evenOddSign(4); // Returns +1 (even)

**Description:** 

Determines if a number is odd or even and returns -1 for odd numbers
and +1 for even numbers. Works with integers only.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`n`                  | The number to check. No default.

**Example 1:** Test odd and even numbers

    include <_core/math.scad>
    ColorScheme=Tomorrow
    echo(evenOddSign(5)); // ECHO: -1
    echo(evenOddSign(6)); // ECHO: 1

<br clear="all" /><br/>

---

### Function: bipolar()

**Synopsis:** Maps a boolean to a bipolar numeric value (true to 1, false to -1).

**Topics:** [Boolean](Topics#boolean), [Math](Topics#math)

**Description:** 

Transforms a boolean input into a bipolar output where `true` becomes `1` and
`false` becomes `-1`. Uses a concise mathematical approach for efficiency.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`b`                  | The boolean value to convert. Expected to be `true` or `false`.

**Returns:** 

1 if `b` is `true`, -1 if `b` is `false`.

**Example 1:** 

    include <_core/math.scad>
    value_true = bipolar(true);  // Returns 1
    value_false = bipolar(false); // Returns -1

<br clear="all" /><br/>

---

### Function: clamp()

**Synopsis:** Clamps a value to a specified range.

**Topics:** [Validation](Topics#validation), [Numbers](Topics#numbers)

**Usage:** 

- result = clamp(value, min_val, max_val);

**Description:** 

Clamps the input value to the range [min_val, max_val], returning min_val if value is below
the range, max_val if above, or value if within the range. Returns undef if any input is
non-numeric or undef. Relies on BOSL2's is_num() for number validation. Ensures min_val
does not exceed max_val.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`value`              | The value to clamp. No default.
`min_val`            | The minimum value of the range. No default.
`max_val`            | The maximum value of the range. No default.

**Returns:** 

Number or undef: The clamped value if inputs are valid, undef if any input is non-numeric or undef.

---

