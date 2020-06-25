# Working with Idris FAQ

Sometimes while working with the compiler you might encounter some weird errors. Here is a list for how to solve the most common ones while compiling the project.

## How do I fix `Control.Delayed not found` ?

Try invoking idris with `-p contrib`

Like this: `idris2 -p contrib`

## How do I fix `Network.Socket not found` ?

Try invoking idris with `-p network`

Like this: `idris2 -p network`

## None of these worked! What do I do?

Verify that you've compiled the libraries and installed them with `make all` 

You can check which libraries are installed the idris prefix. Usually `$(HOME)/.idris2/idris-0.2.0/` (`idris-0.2.0` might be different if you're working on a higher version)