As a dependently typed language, the Idris compiler has access to a lot of information from the programs it typechecks. One use for this information is to streamline the development process by providing a user experience akin to a _discussion_ with the compiler rather than a fight. This page lists which features are supported by which editors, and provides links to the tools necessary to use those editor features. 

If you are running a Unix-based OS and want to use the Neovim editor, you can find an (opinionated) setup guide [here](https://github.com/joelberkeley/words/blob/master/setup-idris-neovim.md).

| Feature | [Idris2-LSP](https://github.com/idris-community/idris2-lsp) | [idris2-vim](https://github.com/edwinb/idris2-vim)  | [idris2-mode](https://github.com/idris-community/idris2-mode) (Emacs) | [idris-mode](https://github.com/idris-hackers/idris-mode) (Emacs)
| --- |:---:| :---:|:---:|:---:|
| [Go to definition](#go-to-definition)           | <li>[x] </li> | <li>[ ] </li> | <li>[x] </li> | <li>[x] </li> |
| [Case split](#case-split)                       | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> |
| [Get type](#get-type)                           | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> |
| [Get documentation](#get-documentation)         | <li>[x] </li> | <li>[x] </li> | <li>[ ] </li> | <li>[ ] </li> |
| [Get definition](#get-definition)               | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> |
| [Autocomplete](#autocomplete)                   | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> |
| [Proof search](#proof-search)                   | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> |
| [Skeleton definition](#skeleton-definition)     | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> |
| [Jump to next hole](#jump-to-next-hole)         | <li>[x] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> |
| [Hole list](#jump-to-next-hole)                 | <li>[x] </li> | <li>[ ] </li> | <li>[x] </li> | <li>[x] </li> |
| [Suggest hole names](#suggest-hole-names)       | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> |  <li>[ ] </li> |
| [Compiler history](#compiler-history)           | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> |
| [Search from signature](#Search-from-signature) | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> |
| [Coloured code output](#coloured-code-output)   | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> |
| [A REPL](#repl)                                 | <li>[ ] </li> | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> |
| [Generate definition](#generate-definition)     | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> | <li>[x] </li> |

#### Go to definition

From a term, jump to the file where it is defined

#### Case split

From a pattern variable, split it into its constructors and generate a suitable right-hand-side

#### Get type

From a term, get its type.

#### Get documentation

From a term get its documentation from its doc-comment

#### Get definition

From a term that is publicly exported, get its implementation.

#### Autocomplete

Suggest valid terms while typing

#### Proof search

From a hole, generate a term that fits the type automatically. Allow to cycle through multiple candidates.

#### Skeleton definition

From a type signature, generate a skeleton definition. From an interface declaration, generate the list of required methods.

#### Jump to next hole

From anywhere in the program, move the cursor to the next hole that needs to be completed.

#### Suggest hole names

Avoid compiler errors while compiling code with multiple identical hole names, as per [#640](https://github.com/idris-lang/Idris2/pull/640).

#### Compiler history

Allow to show the history of previous compiler messages. This is particularly useful when comparing type signatures, effects of rewrites or types of holes.

#### Search from signature

Search through the imported modules and find all the functions that implement a given type signature.

#### Coloured code output

Code shown by the compiler is optionally coloured to facilitate readability.

#### REPL

Read-Eval-Print-Loop, a prompt with which to interact with the current file.

#### Generate definition

Based on the type signature, if the function is trivial, generate its body. (Particularly useful when implementing simple helper functions).