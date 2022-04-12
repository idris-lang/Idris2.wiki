## About

Trying to fix a bug or hack on a feature but don't know where to start? This page will hopefully help!

Didn't find what you were looking for and then spent ages searching for it with `rg` (or `grep`) and `find`? Please add it here to save the next person (and your future self) the trouble!

## Interactive Editing

In general, the sources for interactive editing can be found in the [`src/TTImp/Interactive/`](/idris-lang/Idris2/blob/main/src/TTImp/Interactive) directory.

### Case splitting

The case splitting machinery lives in [`src/TTImp/Interactive/CaseSplit.idr`](/idris-lang/Idris2/blob/main/src/TTImp/Interactive/CaseSplit.idr).

## Logging

### Adding `log` statements

To add a `log` statement somewhere in the Idris sources, you'll need a log level (e.g. `3`), one of the `knownTopics` from [`src/Core/Options/Logging.idr`](/idris-lang/Idris2/blob/main/src/Core/Options/Log.idr), and a string with the stuff you want to log. You may also be interested in the `coreLift` and/or `coreRun` functions from [`src/Core/Core.idr`](/idris-lang/Idris2/blob/main/src/Core/Core.idr).

## Primitives

### Mapping primitive operations to backend functions

The data type for primitive functions is `PrimFn`, found in [`src/Core/TT.idr`](/idris-lang/Idris2/blob/main/src/Core/TT.idr). These are converted to names by `opName`, and to terms in the `allPrimitives` list, both from [`src/Core/Primitives.idr`](/idris-lang/Idris2/blob/main/src/Core/Primitives.idr). Primitives are added to the compiler context by `addPrimitives` in [`src/Core/InitPrimitives.idr`](/idris-lang/Idris2/blob/main/src/Core/InitPrimitives.idr).

During code generation in the backends they are compiled to backend code by `schOp` from [`src/Compiler/Scheme/Common.idr`](/idris-lang/Idris2/blob/main/src/Compiler/Scheme/Common.idr) (for the Scheme backends) and by `jsOp` from [`Compiler.ES.Codegen.idr`](/idris-lang/Idris2/blob/main/src/Compiler/ES/Codegen.idr) (for the JS backends).

## Lexing and Parsing

The parser and lexer are mainly implemented in [`src/Parser`](https://github.com/idris-lang/Idris2/tree/main/src/Parser). Within that tree, modules named `Source.idr` apply to Idris source code, and modules named `Package.idr` apply to Idris IPKG files. These modules also depend on several standalone types and functions defined in [`src/Libraries/Text`](https://github.com/idris-lang/Idris2/tree/main/src/Libraries/Text).

There is a blog post from 2021 with additional descriptions of these and other related modules: <https://alexhumphreys.github.io/2021/08/29/the-parsers-of-idris2.html>. TODO: that information should be summarized here, and reviewed by an Idris core developer.

## Idris2 Executable

### Command Line Options

Command line options are define in [`src/Idris/CommandLine.idr`](/idris-lang/Idris2/blob/main/src/Idris/CommandLine.idr).
They are parsed in function `Idris.CommandLine.getOpts` (function `Idris.CommandLine.getCmdOpts` reads them
from the list of command line arguments). Module [`src/Idris/SetOptions.idr`](/idris-lang/Idris2/blob/main/src/Idris/SetOptions.idr)
provides the functionality for processing the command line options specified by the user. This is also where the
BASH autocompletion script is implemented.