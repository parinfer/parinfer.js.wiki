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

## The Trapdoor Solution

Perhaps a trapdoor can be setup to shutdown parinfer when we are inside the problem _fence_ (i.e. when an odd number of quotes is detected in a comment, disable parinfer)

But the key is to make this trapdoor _one-way only_.  Do not re-enable parinfer automatically if the code looks okay afterwards, since we cannot detect when things are okay once we enter this trapdoor.  Instead, we do the following:

- indicate to the user that the trapdoor was crossed and parinfer was disabled
- the user is expected to complete their edit before manually re-enabling parinfer.
- this allows a clear communication of user intention of what should be interpreted as _correct_.

## Minimizing Falls

It turns out that auto-closing quotes like those found in Atom editor can minimize the amount of times users will fall through this trapdoor.  For example, https://github.com/shaunlebron/parinfer/issues/56 is a non-problem if quotes are simplify inserted in pairs (when appropriate):

Code before:

```clj
(for [col columns]
  |
  [:div.td {:style "max-width: 500px;"}])
```

Code after (when typing a single quote):

```clj
(for [col columns]
  "|"
  [:div.td {:style "max-width: 500px;"}])
```

I think we need to keep these auto-closing quotes separate from Parinfer, especially since I think Parinfer is mostly being used after debouncing multiple inputs.  The auto-closing quote needs to be done instantly, and the debouncing would interfere with this.

## Conclusion

I don't think this problem has a perfect solution, but I think we can keep the simpicity of Parinfer by creating this trapdoor state.  It's important to clearly communicate to the user when it is disabled due to this.  The user is already expected to have some hotkey for enabling/disabling and toggling modes, so we don't need extra controls for them to re-enable.  And this can be combined with a standard editor feature of auto-closing quotes, which users are already familiar with.
