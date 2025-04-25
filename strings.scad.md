# LibFile: strings.scad

String handling

To use, add the following lines to the beginning of your file:

    include <_core/strings.scad>

## File Contents

- [`CR`](#constant-cr)
- [`str_center_pad()`](#function-str_center_pad) – Centers a string with padding.
- [`str_left_pad()`](#function-str_left_pad) – Left-pads a string with a specified character to reach a given length.
- [`replace()`](#function-replace) – Replaces all occurrences of a pattern in a string with a replacement string.
- [`index_of()`](#function-index_of) – Finds the first occurrence of a pattern in a string.
- [`search_index()`](#function-search_index)
- [`fallback_if()`](#function-fallback_if) – Returns a fallback value if the input matches an error condition.
- [`starts_with()`](#function-starts_with) – Checks if a string starts with a specified substring.
- [`ends_with()`](#function-ends_with) – Checks if a string ends with a specified substring.
- [`upper()`](#function-upper) – Converts a string to uppercase.
- [`lower()`](#function-lower) – Converts a string to lowercase.
- [`ascii_code()`](#function-ascii_code)
- [`substring()`](#function-substring) – Extracts a portion of a string starting at a given index.
- [`equals()`](#function-equals) – Compares two strings for equality.
- [`before()`](#function-before) – Extracts the portion of a string before a specified index.
- [`after()`](#function-after)
- [`between()`](#function-between) – Extracts a substring between two indices.
- [`join()`](#function-join)
- [`formatWeight()`](#function-formatweight) – Formats a weight in kilograms or tons with appropriate units.


### Constant: CR

**Description:** 

Carriage return

---

### Function: str\_center\_pad()

**Synopsis:** Centers a string with padding.

**Topics:** [Text Formatting](Topics#text-formatting), [Utilities](Topics#utilities)

**Description:** 

Pads a string on both sides with a specified character to reach a given length.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`str`                | The string to pad.
`length`             | Desired total length.
`char`               | Padding character [default: " "].

**Example 1:** 

    include <_core/strings.scad>
    padded = str_center_pad("Test", 10);  // Returns "   Test   "

<br clear="all" /><br/>

---

### Function: str\_left\_pad()

**Synopsis:** Left-pads a string with a specified character to reach a given length.

**Topics:** [Text Formatting](Topics#text-formatting), [Utilities](Topics#utilities)

**Description:** 

Pads a string on the left side with a specified character to reach a given length.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`str`                | The string to pad.
`length`             | Desired total length.
`char`               | Padding character [default: " "].

**Example 1:** 

    include <_core/strings.scad>
    padded = str_left_pad("Test", 10);  // Returns "      Test"

<br clear="all" /><br/>

---

### Function: replace()

**Synopsis:** Replaces all occurrences of a pattern in a string with a replacement string.

**Topics:** [String Manipulation](Topics#string-manipulation), [Text Processing](Topics#text-processing)

**See Also:** [index\_of()](#function-index_of)

**Description:** 

Replaces all occurrences of a specified substring or pattern in the input string with a replacement string.
Supports both exact string matching and regular expression matching, with optional case-insensitive comparison.
Uses index_of() to locate all matches and delegates the replacement logic to replace_at_indices(). If no matches are found,
the original string is returned unchanged.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`string`             | The input string to process.
`replaced`           | The substring or pattern to search for and replace.
`replacement`        | The string to insert in place of each match.
`ignore_case`        | If true, performs a case-insensitive search. [default: false]
`regex`              | If true, treats replaced as a regular expression pattern. [default: false]

**Returns:** 

A new string with all occurrences of the replaced pattern substituted with the replacement string.

---

### Function: index\_of()

**Synopsis:** Finds the first occurrence of a pattern in a string.

**Topics:** [String Manipulation](Topics#string-manipulation), [Pattern Matching](Topics#pattern-matching)

**See Also:** [replace()](#function-replace), [starts\_with()](#function-starts_with), [search\_index()](#function-search_index)

**Description:** 

Searches for the first occurrence of a specified pattern within a string and returns its position as a [start, end] array.
Supports both exact string matching and regular expression matching, with optional case-insensitive comparison.
Returns an empty array [] if no match is found or if the pattern is empty.
Delegates to search_index() for the actual search after handling the empty pattern case and regex parsing.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`string`             | The input string to search within.
`pattern`            | The substring or regular expression pattern to search for.
`ignore_case`        | If true, performs a case-insensitive comparison. [default: false]
`regex`              | If true, treats the pattern as a regular expression. [default: false]

**Returns:** 

An array [start, end] containing the start (inclusive) and end (exclusive) indices of the first match,
or an empty array [] if no match is found or if the pattern is empty.

---

### Function: search\_index()

---

### Function: fallback\_if()

**Synopsis:** Returns a fallback value if the input matches an error condition.

**Topics:** [Utilities](Topics#utilities), [Control Flow](Topics#control-flow)

**Description:** 

Evaluates an input value against a specified error condition and returns the fallback value if they match,
otherwise returns the original value. This function serves as a simple conditional selector, often used
to handle edge cases or undefined results in recursive operations. It is an internal helper function
within the string manipulation library.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`value`              | The input value to check.
`error`              | The condition or value that triggers the use of the fallback (e.g., undef).
`fallback`           | The value to return if the input matches the error condition.

**Returns:** 

The original value if it does not match the error condition, otherwise the fallback value.

**Example 1:** 

    include <_core/strings.scad>
    result = fallback_if(10, undef, 0);
    echo(result);  // Outputs: 10

<br clear="all" /><br/>

**Example 2:** 

    include <_core/strings.scad>
    result = fallback_if(undef, undef, 100);
    echo(result);  // Outputs: 100

<br clear="all" /><br/>

---

### Function: starts\_with()

**Synopsis:** Checks if a string starts with a specified substring.

**Topics:** [String Manipulation](Topics#string-manipulation), [Pattern Matching](Topics#pattern-matching)

**See Also:** [substring()](#function-substring), [equals()](#function-equals)

**Description:** 

Determines whether a string begins with a specified substring, starting from a given position.
Supports both exact matching and regular expression matching, with optional case-insensitive comparison.
If regex is true, uses _match_parsed_peg and _parse_rx for pattern matching; otherwise, performs a direct substring comparison.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`string`             | The input string to check.
`start`              | The substring or pattern to search for at the start.
`pos`                | The starting position in the string to begin the check. [default: 0]
`ignore_case`        | If true, performs a case-insensitive comparison. [default: false]
`regex`              | If true, treats start as a regular expression pattern. [default: false]

**Returns:** 

true if the string starts with the specified substring or matches the pattern, false otherwise.

---

### Function: ends\_with()

**Synopsis:** Checks if a string ends with a specified substring.

**Topics:** [String Manipulation](Topics#string-manipulation), [Pattern Matching](Topics#pattern-matching)

**See Also:** [after()](#function-after), [equals()](#function-equals)

**Description:** 

Determines whether a string ends with a specified substring.
Supports case-sensitive or case-insensitive comparison based on the ignore_case parameter.
Uses helper functions from _core.scad for substring extraction and comparison.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`string`             | The input string to check.
`end`                | The substring to search for at the end.
`ignore_case`        | If true, performs a case-insensitive comparison. [default: false]

**Returns:** 

true if the string ends with the specified substring, false otherwise.

---

### Function: upper()

**Synopsis:** Converts a string to uppercase.

**Topics:** [String Manipulation](Topics#string-manipulation), [Text Processing](Topics#text-processing)

**See Also:** [ascii\_code()](#function-ascii_code), [join()](#function-join)

**Description:** 

Transforms all lowercase characters in a string to uppercase.
Uses helper functions from _core.scad to convert characters based on ASCII codes.
Non-lowercase characters (e.g., numbers, symbols) remain unchanged.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`string`             | The input string to convert to uppercase.

**Returns:** 

A new string with all lowercase characters converted to uppercase.

---

### Function: lower()

**Synopsis:** Converts a string to lowercase.

**Topics:** [String Manipulation](Topics#string-manipulation), [Text Processing](Topics#text-processing)

**See Also:** [ascii\_code()](#function-ascii_code), [join()](#function-join)

**Description:** 

Transforms all uppercase characters in a string to lowercase.
Uses helper functions from _core.scad to convert characters based on ASCII codes.
Non-uppercase characters (e.g., numbers, symbols) remain unchanged.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`string`             | The input string to convert to lowercase.

**Returns:** 

A new string with all uppercase characters converted to lowercase.

---

### Function: ascii\_code()

---

### Function: substring()

**Synopsis:** Extracts a portion of a string starting at a given index.

**Topics:** [String Manipulation](Topics#string-manipulation), [Text Processing](Topics#text-processing)

**See Also:** [between()](#function-between), [before()](#function-before), [after()](#function-after)

**Description:** 

Returns a substring of the input string starting at the specified index. If a length is provided,
it extracts that many characters; otherwise, it extracts from the start index to the end of the string.
Relies on the between() function to perform the actual extraction, handling edge cases such as
invalid indices or lengths internally.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`string`             | The input string to extract from.
`start`              | The starting index (inclusive) of the substring.
`length`             | The number of characters to extract. If undefined, extracts to the end of the string. [default: undef]

**Returns:** 

The extracted substring, or an empty string if the start index is beyond the string length,
or undef if the input is invalid.

---

### Function: equals()

**Synopsis:** Compares two strings for equality.

**Topics:** [String Manipulation](Topics#string-manipulation), [Comparison](Topics#comparison)

**See Also:** [lower()](#function-lower), [starts\_with()](#function-starts_with), [ends\_with()](#function-ends_with)

**Description:** 

Determines if two strings are equal, with an option for case-insensitive comparison.
If ignore_case is true, converts both strings to lowercase before comparing using the lower() function;
otherwise, performs a direct string comparison. Useful for validating string matches in various contexts.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`this`               | The first string to compare.
`that`               | The second string to compare.
`ignore_case`        | If true, performs a case-insensitive comparison. [default: false]

**Returns:** 

true if the strings are equal (considering case sensitivity based on ignore_case), false otherwise.

---

### Function: before()

**Synopsis:** Extracts the portion of a string before a specified index.

**Topics:** [String Manipulation](Topics#string-manipulation), [Text Processing](Topics#text-processing)

**See Also:** [after()](#function-after), [between()](#function-between), [join()](#function-join)

**Description:** 

Returns the substring of the input string from the beginning up to, but not including, the specified index.
Handles various edge cases: returns undef if the input string or index is undefined, the full string if
the index exceeds the string length, an empty string if the index is 0 or negative, and the appropriate
substring otherwise. Uses join() to concatenate characters into the result.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`string`             | The input string to extract from.
`index`              | The position up to which to extract (exclusive). [default: 0]

**Returns:** 

The substring before the specified index, the full string if index exceeds length, an empty string if
index is 0 or negative, or undef if the input string or index is undefined.

---

### Function: after()

---

### Function: between()

**Synopsis:** Extracts a substring between two indices.

**Topics:** [String Manipulation](Topics#string-manipulation), [Text Processing](Topics#text-processing)

**See Also:** [before()](#function-before), [after()](#function-after), [join()](#function-join)

**Description:** 

Extracts a substring from the input string between the start index (inclusive) and end index (exclusive).
Handles various edge cases by returning undef, adjusting indices, or extracting partial substrings.
Uses helper functions from _core.scad for substring extraction and joining.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`string`             | The input string to extract from.
`start`              | The starting index (inclusive). If negative, extracts from the beginning to end.
`end`                | The ending index (exclusive). If greater than string length, extracts from start to the end.

**Returns:** 

The extracted substring, or undef if the input is invalid.

---

### Function: join()

---

### Function: formatWeight()

**Synopsis:** Formats a weight in kilograms or tons with appropriate units.

**Topics:** [Utilities](Topics#utilities), [Formatting](Topics#formatting), [Weight](Topics#weight)

**Usage:** 

- weight_str = formatWeight(value);

**Description:** 

Formats a weight value, displaying in kilograms (Kg) for values up to 1000 kg
and in metric tons (t) for values above 1000 kg. Applies decimal precision based
on magnitude: 3 decimals (< 1 kg), 2 decimals (1–20 kg), 0 decimals (> 20 kg),
or 2 decimals (in tons).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`value`              | Weight in kilograms (scalar).

**Returns:** 

String with formatted weight and unit (Kg or t).

---

