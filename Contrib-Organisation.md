General comments/discussion

@ohad: Some of the points become a bit less important if we also decide on an official package manager that supports meta-packages.
For example, we can have a JSON, XML, SExpression parsing libraries, all in separate repos + packages, and a meta-package that installs them all.

So long as they have a consistent module hierarchy (like `Text.JSON` and `Text.XML`, and so on) the decision about where to stick everything is less important!

```
Data/
    List/
        AtIndex.idr
            - Ellis: I think this is general enough to be moved into base.

Text/
    - Ellis: Most of this could just be refactored into a standalone parsing library.

    PrettyPrint/
        - Ellis: I think this should also be a standalone library.

    Distance/
        - Ellis: I think this should be a standalone library. It's only small, so there's an argument for bundling it with other things.

```