# LibFile: currency.scad

Currency handling

To use, add the following lines to the beginning of your file:

    include <_core/currency.scad>

## File Contents

- [`add_thousands_separators()`](#function-add_thousands_separators) – Adds thousands separators to an integer string.
- [`split_by_decimal()`](#function-split_by_decimal) – Splits a string into integer and decimal parts.


### Function: add\_thousands\_separators()

**Synopsis:** Adds thousands separators to an integer string.

**Topics:** [String Formatting](Topics#string-formatting), [Number Display](Topics#number-display)

**See Also:** [substring()](./_core/strings.scad#function-substring)

**Description:** 

Formats an integer string by adding thousands separators (e.g., commas) every three digits from the right.
Handles negative numbers by preserving the leading minus sign.
Uses helper functions from _core.scad for substring extraction and processing.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`integer_str`        | The input string representing an integer (e.g., "1234567").
`separator`          | The character to use as the thousands separator. [default: ","]

**Returns:** 

A string with thousands separators added (e.g., "1,234,567").

---

### Function: split\_by\_decimal()

**Synopsis:** Splits a string into integer and decimal parts.

**Topics:** [String Manipulation](Topics#string-manipulation), [Number Parsing](Topics#number-parsing)

**Description:** 

Splits a string representing a number into its integer and decimal parts, using the first decimal point as the separator.
Returns a two-element array containing the integer part and decimal part.
If no decimal point is found, the decimal part is an empty string.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`str`                | The input string to split (e.g., "123.45").

**Returns:** 

A two-element array [integer_part, decimal_part].

---

