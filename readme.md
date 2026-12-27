
# conjure-vs-code

VS Code extension for Conjure and the Essence Language

An extension providing features aiding the development of constraint models using Conjure. 

## Features

* Language Server features for Essence.
    * Semantic syntax highlighing.
    * Inline error reporting
    * Type and structural information
    * ~~Code autocomplete~~(WIP)


## Essence snippets

In an Essence file, run **Insert Snippet** or type a prefix and select a completion.
Press Tab to move between the placeholders.

| Construct | Prefix |
| --- | --- |
| Declarations | `given`, `find`, `letting` |
| Quantification over a domain | `forAll`, `exists` |
| Quantification over a collection | `forAllIn`, `existsIn` |
| List comprehension | `comprehension` (domain), `comprehensionFrom` (collection) |

## Requirements

LSP support is added to Conjure in version v2.5.0

If your conjure version is older than this, language support will be limited.

The most recent release can be found at: https://github.com/conjure-cp/conjure/
