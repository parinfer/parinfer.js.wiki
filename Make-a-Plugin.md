So you're thinking about making a Parinfer plugin for your favorite editor?
Thanks, you're a huge help!  If your editor supports JavaScript or Clojure
plugins, the reference implementation can be used as is.  If not, you can port
Parinfer to another language by approaching it in the following order.

1. __Get a feel__ for what Parinfer does using the home page [animations].
1. __Clarify specifics__ by reading the [test cases].
1. __Interactively probe__ the rules with the side-by-side editor for each mode, [Indent] and [Paren].
1. __Follow the source__ of the [Clojure implementation].
1. __Strengthen__ your understanding using the [formal analysis] if that's your thing.
1. __Reference__ the source code of [existing plugins].

[animations]:http://shaunlebron.github.io/parinfer
[test cases]:https://github.com/shaunlebron/parinfer/tree/master/parinfer-lib/test/parinfer/cases
[Indent]:http://shaunlebron.github.io/parinfer/#indent-how-it-works
[Paren]:http://shaunlebron.github.io/parinfer/#fixing-existing-files
[Clojure implementation]:https://github.com/shaunlebron/parinfer/tree/master/parinfer-lib/src/parinfer
[formal analysis]:http://shaunlebron.github.io/parinfer/#mathematical-foundation
[existing plugins]:http://shaunlebron.github.io/parinfer/#editor-plugins