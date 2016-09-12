This page provides a partial "cheat sheet" for help with converting parsers from [Sprache](https://github.com/sprache/sprache) to Superpower.

### Combinators and helper functions

| Sprache | Superpower | Notes |
| ------- | ---------- | ----- |
| `Parse.Char(x)` | `Character.EqualTo(x)` | |
| `XOr(x)` | `Or(x)` | Exclusive `X` matching is the default for all combinators |
| `XMany(x)` | `Many(x)` | |
| `Or(x)` | `Try().Or(x)` | The old non-exclusive matching is implemented through `Try()` |
| `Many(x)` | `Try().Many(x)` | |
| `DelimitedBy(x)` | `AtLeastOnceDelimitedBy(x)` | `ManyDelimitedBy()` is now also provided |
| `Optional()` | `OptionalOrDefault(x)` | An `Optional()` based on `T?` is provided for `struct`s only |
| `Return(x)` | `Value(x)` | |
| `Token()` | _none_ | This is what `Tokenizer<T>` provides |
| `End()` | `AtEnd()` | |
| `P.Except(x)` | `Not(x).Then(P)` | |
| `Parse.ChainOperator()` | `Parse.Chain()` | |