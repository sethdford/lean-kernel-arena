# Files that are wrong in one place

Each file in `bad/` is wrong in one place, and the file of the same name in `good/` is the same construction without the mistake.
Eleven of the 27 wrong files end in a proof of `F := ∀ p : Prop, p`. The others end in a declaration that is ill typed or false.
None has an axiom, and 18 have no inductive type.

Each pair is for one mistake that a checker could make:

| Pair | The mistake |
|---|---|
| `binder-type` | The type that a function states for its variable is not compared with the type it is checked against. |
| `checked-against-another-type` | A function that occurs twice is known to be checked, but not against which type. |
| `field-of-a-structure` | Two projections of the same structure are equal, whatever their numbers. |
| `function-at-another-level` | The value of a function is remembered without the levels it was found for, after many uses at other levels. |
| `ill-typed-binder` | The type of a variable reduces to the right one, but it is not well typed itself. |
| `ill-typed-inner-binder` | The type of a variable reduces to the right one but is not well typed itself, in a function applied where it stands. |
| `imax-is-not-its-second-part` | `imax u v` becomes `v` when the levels of a definition are filled in. |
| `imax-is-not-max` | `imax u v` becomes `max u v` when the levels of a definition are filled in. |
| `level-of-a-function-type` | `Type → Prop` is taken to be in a universe that is too small for it. |
| `levels-of-a-definition` | The same definition with the same argument at two levels counts as one. |
| `levels-of-a-type` | The same inductive proposition at two levels counts as one. |
| `levels-of-an-argument` | An argument of this type at one level is taken where the type is wanted at another. |
| `number-before-2-to-32` | The number before 2^32 is taken for 2^32. |
| `number-before-2-to-53` | The number before 2^53 is taken for 2^53. |
| `number-before-2-to-63` | The number before 2^63 is taken for 2^63. |
| `offset-of-a-level` | `u + 2 ≤ max 2 (u + 1)` is taken to hold, which it does for `u = 0` alone. |
| `parameter-for-a-field` | A computation rule takes the constructor's parameter for its field. |
| `pi-domain` | Two function types are compared by their codomains alone. |
| `quotient-of-something-else` | `Quot.lift` computes on every constant with three arguments, and not on `Quot.mk` alone. |
| `recursor-with-another-premise` | The recursor of a type with one element asks for a proof of `T` in place of the case of that element. |
| `undeclared-level-in-a-known-function` | A function with a level parameter was checked against this type in a declaration that has the parameter. |
| `undeclared-level-known-from-elsewhere` | A stored term with a level parameter was checked in a declaration that has the parameter. |
| `undeclared-level-of-a-constant` | A constant is used at a level that the declaration does not have. |
| `value-at-another-level` | The value of a closed term is remembered without the levels it was found for. |
| `variable-32-places-away` | A function that mentions a variable 32 places away is the same whatever that stands for. |
| `variable-64-places-away` | A function that mentions a variable 64 places away is the same whatever that stands for. |
| `variable-8-places-away` | A function that mentions a variable 8 places away is the same whatever that stands for. |

Lean does not elaborate the wrong files, so `lean4export` cannot produce them. A Python script wrote them.
