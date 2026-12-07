# Changelog

## 1.9

- Integrated v1.8 Addendum 01. An independent `...` leaves parameters unspecified. A starred declaration followed by `, ...` specifies zero or more arguments. Written parameter order leaves implementation order open.
- Distinguished named keyed collections from typed-key maps. An unnamed `[(*)]` index defaults to integer positions, while a named untyped key leaves the collection kind open. Use `{seq}` to require a sequence. Map contents still use explicit `keys` or `values` selectors, with wildcard expansion to mapped values and `attributes` for whole maps.
- Required grouping when union and infix intersection mix. Defined callable return precedence and right-associative arrows. Clarified unique resolution in type extraction, including typed overload selection.
- Distinguished iterator termination from yielded optional absence. Added `T[... <~ S]`, `T[... ~> R]`, and `T[... <~ S, ~> R]` for intermediate input and final results, with `->` accepted in place of the final-result marker `~>`. Distinguished a future of an iterator from asynchronous advancement.
- Limited locality and temporal qualifiers to classifier instance populations and their attribute projections. Defined historical uniqueness by disjoint value sets belonging to distinct attributes on instances.
- Excluded absent optional values from all population comparisons, including both sides of membership, coverage, and exclusion.
- Introduced callable types, population selectors, and constraint placement before examples that compose them. Restored explanatory prose, repaired the population overview table, and streamlined implementation asides.
- Added selective specification and design connectivity through `«external»`, `uses`, and `participates in`. Added separate companion guides for design process and Provisions-and-Needs Collaboration.
- Added sequence-diagram extensions for communication arrows, quantified interactions, and generalized returns, with a companion guide and five worked diagrams.
- Added optional graphical views for textual class models, with arrows at the classifier, operation or capability, and identifier attribute levels. Added foreign-ID shorthand and an example of a plain-English population constraint attached to a referencing attribute.
- Made visibility symbols directly applicable to classifier and package declarations, including when the enclosing namespace is implicit.

## 1.8

Consolidated the existing specification by concept. Addendum 01 revised the meaning of parameter ellipsis and introduced explicit starred variadic declarations.
