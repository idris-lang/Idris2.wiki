# The Idris editor experience

As a dependently typed language. the Idris compiler has access to a lot of information from the programs it typechecks. One use for this information is to streamline the development process by providing a user experience akin to a _discussion_ with the compiler rather than a fight. This page aims to list and record which features are supported by which editors as well as links to the tool to install the necessary plugins to use those editor features.

| Features | [Idris-LSP](https://github.com/idris-community/idris2-lsp) | [idris2-vim](https://github.com/edwinb/idris2-vim)  | [idris2-mode](https://github.com/redfish64/idris2-mode) | [nvim-idris2](https://github.com/ShinKage/nvim-idris2/)
| ------------------- |:-------------:| :-----:|:---:|:---:|
| Go to definition      | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> |
| Case split            | <li>[ ] </li> | <li>[x] </li> | <li>[ ] </li> | <li>[ ] </li> |
| Get type              | <li>[ ] </li> | <li>[x] </li> | <li>[ ] </li> | <li>[ ] </li> |
| Get documentation     | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[x] </li> |
| Get definition        | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[x] </li> |
| Autocomplete          | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> |
| Proof search          | <li>[ ] </li> | <li>[x] </li> | <li>[ ] </li> | <li>[ ] </li> |
| Skeleton definition   | <li>[ ] </li> | <li>[x] </li> | <li>[ ] </li> | <li>[ ] </li> |
| Jump to next hole     | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> |
| Suggest hole names    | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> |
| Compiler history      | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[x] </li> |
| Search from signature | <li>[ ] </li> | <li>[ ] </li> | <li>[ ] </li> | <li>[x] </li> |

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

From a type signature, generate a skeleton definition

#### Jump to next hole

From anywhere in the program, move the cursor to the next hole that needs to be completed.

#### Suggest hole names

Avoid compiler errors while compiling code with multiple identical hole names, as per [#640](https://github.com/idris-lang/Idris2/pull/640).

#### Compiler history

Allow to show the history of previous compiler messages. This is particularly useful when comparing type signatures, effects of rewrites or types of holes.

#### Search from type signature

Search through the imported modules and find all the functions that implement a given type signature.