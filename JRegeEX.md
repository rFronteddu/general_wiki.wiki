RegEX is a means of describing a set of strings using a subset of common characteristics.

## Character class
The word "class" in the phrase "character class" does not refer to a .class file. **In the context of regular expressions**, a character class is a set of characters enclosed within square brackets. It specifies the characters that will successfully match a single character from a given input string.

| Construct | Description | Example |
| -- | -- | -- |
| [abc] | a, b, or c (simple class) | [bcr]at matches cat and rat |
| [^abc] | Any character except a, b, or c (negation) | | [^bcr]at no match, [^bcr]at matches hat |
| [a-zA-Z] | a through z, or A through Z, inclusive (range) | foo[1-5] matches foo5 | 
| [a-d[m-p]] | a through d, or m through p: [a-dm-p] (union) | [0-9&&[345]] matches 3, 4, and 5, |
| [a-z&&[def]] | d, e, or f (intersection) | .. |
| [a-z&&[^bc]] | a through z, except for b and c: [ad-z] (subtraction) | .. |
| [a-z&&[^m-p]] | a through z, and not m through p: [a-lq-z] (subtraction) | .. |

* **Simple Class**: Overall match succeeds only when the first letter matches one of the characters defined by the class.
* **Negation**: Match all characters except those listed. Insert "^" at the beginning of the class.
* **Ranges**": "-" can be used to specify ranges such as [1-5] or [a-h]
* **Intersection**: "&&" to match characters common to intersected classes. Can be done with ranges too.
* **Subtraction**: You can use subtraction to negate one or more nested character classes