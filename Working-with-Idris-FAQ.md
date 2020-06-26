# Working with Idris FAQ

Sometimes while working with the compiler you might encounter some weird errors. Or sometimes you might wonder about how to do something specific. Here is a list of how to solve some of the most common problems.

## How can I see logs of what the compiler is doing?

Add `%logging n` where `n` is your log-level. For example

```idris
module TestFile

%logging 5
```

If you are in the repl you can type `:log n` to change the log level for the current session

## How do I fix `Control.Delayed not found` ?

Try invoking idris with `-p contrib`

Like this: `idris2 -p contrib`

## How do I fix `Network.Socket not found` ?

Try invoking idris with `-p network`

Like this: `idris2 -p network`

## None of these worked! What do I do?

If you're lucky, the libraries are compiled but not installed. Try running `make install` to fix this.

Otherwise you might have to bootstrap again. With

```
make bootstrap SCHEME=chez
make install
```

You can check which libraries are installed the idris prefix. Usually `$(HOME)/.idris2/idris-0.2.0/` (`idris-0.2.0` might be different if you're working on a higher version)