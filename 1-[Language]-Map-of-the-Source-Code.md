## About

Trying to fix a bug or hack on a feature but don't know where to start? This page will hopefully help!

## Interactive Editing

In general, the sources for interactive editing can be found in the [`src/TTImp/Interactive/`](/idris-lang/Idris2/tree/main/src/TTImp/Interactive) directory.

### Case splitting

The case splitting machinery lives in [`src/TTImp/Interactive/CaseSplit.idr`](/idris-lang/Idris2/tree/main/src/TTImp/Interactive/CaseSplit.idr).

## Logging

### Adding `log` statements

To add a `log` statement somewhere in the Idris sources, you'll need a log level (e.g. `3`), one of the `knownTopics` from [`src/Core/Options/Logging.idr`](/idris-lang/Idris2/blob/main/src/Core/Options/Log.idr), and a string with the stuff you want to log. You may also be interested in the `coreLift` and/or `coreRun` functions from [`src/Core/Core.idr`](/idris-lang/Idris2/blob/main/src/Core/Core.idr).