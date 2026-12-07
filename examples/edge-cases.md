# Language edge cases

These examples illustrate the [v1.9 specification](../spec/uml-dx.md).

| Declaration or expression | Interpretation |
| --- | --- |
| `T[(*)]` | An unnamed index. Read as a sequence with `Integer` positions by default. |
| `V[(*)key]` | A keyed collection. Both map and sequence interpretations are possible. |
| `V[(*)key] {seq}` | Explicitly a sequence, with `key` naming the positional index. |
| `V[(*)key:(x: Int, y: Int)]` | A map with tuple keys. |
| `V[(*):ID] {unique}` | Invalid. A constraint on map contents requires an explicit selector. |
| `V[(*):ID] {values are unique}` | Distinct mapped values. |
| `f(:Float, ...)` | A specified `Float` parameter and an unspecified remainder. |
| `f(*:Float, ...)` | A variadic parameter accepting zero or more `Float` arguments. |
| `f(values: Float[])` | One sequence parameter. |
| `A \| B & C` | Invalid. Group the union or intersection. |
| `(:A) -> B \| C` | Callable returning a union. |
| `((:A) -> B) \| C` | Union whose first alternative is a callable. |
| `T[... <~ (:A) -> B]` | Accepts a callable of type `(:A) -> B` and yields `T`. The final result is unspecified. |
| `T[... <~ (:A) -> B, ~> R]` | Accepts a callable of type `(:A) -> B`, yields `T`, and has a final result of type `R`. |
| `T[... <~ S, ~> (:A) -> B]` | Accepts `S`, yields `T`, and has a callable of type `(:A) -> B` as its final result. |
| `T[... <~ S ~> R]` | Invalid. The send and final-result clauses require a comma between them. |
| `historical :User.username` | All username values assigned within the modeled history. |
| `historical usernames[*]` | Invalid. The qualifier applies to classifier instance populations and their attribute projections. |

An iterator of type `Sample?[...]` can yield an absent sample and then continue. Termination is a separate event.

For `customerId: ID? {attributes are in :Customer.id}`, an absent ID is allowed, a present matching ID satisfies membership, and a present unmatched ID violates it. See [population relationships](../spec/uml-dx.md#57-membership-coverage-and-exclusion).
