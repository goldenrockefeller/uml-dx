# Changelog

## 1.9

- Integrated v1.8 Addendum 01. An independent `...` leaves parameters unspecified. A starred declaration followed by `, ...` specifies zero or more arguments. Written parameter order leaves implementation order open.
- Made the map-key colon explicit and required `keys` or `values` for constraints on map contents. Retained wildcard expansion to mapped values and the `attributes` selector for whole maps.
- Required grouping when union and infix intersection mix. Defined callable return precedence and right-associative arrows. Clarified unique resolution in type extraction, including typed overload selection.
- Distinguished iterator termination from yielded optional absence. Added `T[... <~ S]`, `T[... ~> R]`, and `T[... <~ S, ~> R]` for intermediate input and final results, with `->` accepted in place of the final-result marker `~>`. Distinguished a future of an iterator from asynchronous advancement.
- Limited locality and temporal qualifiers to classifier instance populations and their attribute projections. Defined historical uniqueness by disjoint value sets belonging to distinct attributes on instances.
- Excluded absent optional values from all population comparisons, including both sides of membership, coverage, and exclusion.
- Introduced callable types, population selectors, and constraint placement before examples that compose them. Restored explanatory prose, repaired the population overview table, and streamlined implementation asides.
- Added selective specification and design connectivity through `«external»`, `uses`, and `participates in`. Added separate companion guides for design process and Provisions-and-Needs Collaboration.
- Added sequence-diagram extensions for communication arrows, quantified interactions, and generalized returns, with a companion guide and five worked diagrams.

## 1.8

Consolidated the existing specification by concept. Addendum 01 revised the meaning of parameter ellipsis and introduced explicit starred variadic declarations.
