```
Text/
    - Ellis: Most of this could just be refactored into a standalone parsing library.

    PrettyPrint/
        - I think this should also be a standalone library.

    Levenshtein/
        - I think this should be a standalone library. It's only small, so there's an argument for bundling it with other things.

Data/
    List/
        AtIndex.idr
            - Ellis: I think this is general enough to be moved into base.
```