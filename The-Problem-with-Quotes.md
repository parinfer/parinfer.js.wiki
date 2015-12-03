A perfect storm can be created by quotes and comments, throwing a wrench into Parinfer's treatment of Lisp code and causing it to corrupt strings in user code.  We've found that _user intention_ cannot be purely determined from looking at the code at a single moment in time.  Thus, the problem is to figure out how to address this impurity without introducing too much complexity to the user.  After all, we want Parinfer to "simplify the way we write Lisp", not overcomplicate it.

## Fencing the problem

The type of problems that we're talking about only happen when a semicolon is involved (e.g. quote inside a comment `; "`, or a semicolon in a string `";"`).  All identified problems occur after your program steps inside this fence.

## Directional Quotes

Directional quotes would prevent this problem entirely but this isn't a reality, and I fear the overhead of forcing users to use special hotkeys to insert special quotes.

Also, I failed to come up with a simple, predictable system for _deducing_ quote directionality (can't determine a moment of first cause for determining a quote's correct direction)

## Problem with auto-escaping

Parinfer could escape quotes when found in a comment, but that would cause two problems:

- commenting out code becomes non-reversible
- some comments need literal quotes (like parsable jsdoc comments), though we could prevent escaping in these particular cases

## Solution: Hands Off when odd number quotes in a comment

Parinfer should not parse code that falls within the problem _fence_ (i.e. when an odd number of quotes is detected in a comment)

We should expose some data to allow plugins to highlight offending areas that should be fixed before Parindent re-enables.