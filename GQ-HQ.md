GQ HQ sounds so cool, doesn't it?

This is just a place where I'm going to post some useful little tidbits of information that may assist you in using GQ.

###Debugging Selectors
Selectors can get extremely complicated and it may not always be clear exactly what is happening internally when a selector is being built. Knowing this can really help visualize how your selector is being interpreted and therefore how it's actually functioning, not how you intended it to function.

If you build GQ in `Debug` mode, and define the preprocessor definition `GQ_VERBOSE_SELECTOR_COMPILIATION` during that built, `GQSelector` will include `iostream` and it and every selector subclass will print information about their construction to the console. This insight helped me go from 10/36 tests passing to 36/36 passing in the same day. On that note, this insight can not only help you fix selectors, but fix GQ as well. ;)
