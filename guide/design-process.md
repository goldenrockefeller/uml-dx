# Iterative design process

This guide describes a way to refine a software design as responsibilities, capabilities, and shared decisions become clearer. The [UML-DX specification](../spec/uml-dx.md) provides the notation and explains when to use it. The [collaboration guide](collaboration.md) covers how cooperating designers reach and maintain agreements.

## Levels of design refinement

| Level | Primary question | Typical output |
| --- | --- | --- |
| Responsibilities | What is this design accountable for? | Scope, boundaries, responsibility allocations, and exclusions. |
| Capabilities | What must it provide or accomplish? | Named functions, services, groups of operations, and needed capabilities. |
| Interactions | What must cooperating capabilities exchange or guarantee? | Usage relationships, partial signatures, data contracts, assumptions, and guarantees. |
| Workflows | How do the capabilities cooperate to achieve an objective? | Named scenarios, sequence or activity diagrams, ordering, and conditions. |

Start at the level that exposes the next useful decision. A workflow can reveal a missing responsibility. Defining a capability can uncover a new dependency or a need to divide responsibility differently. Apply the levels again within a subsystem or capability as useful.

Structural and data modeling can occur at every level. For example, cooperating designs may need an agreed coordinate frame early, while the representation of geometry inside one design can wait.

## A useful iteration

1. Establish or revisit the design's responsibilities and boundary.
2. Identify the capabilities it offers and the capabilities it needs at the current level of detail.
3. Work with cooperating designers to reconcile needs, assumptions, and provisions. Capture the commitments that enable independent work and keep material uncertainties visible. See [Provisions-and-Needs Collaboration](collaboration.md).
4. Refine the signatures, data types, constraints, and scenarios that the next round of work depends on.
5. Bring together useful usage and participation relationships across workflows. The [design connectivity rules](../spec/uml-dx.md#64-design-connectivity) and [navigation example](../spec/uml-dx.md#74-navigation-connectivity) show how to express that view. Use the [sequence-diagram guide](sequence-diagrams.md) when a workflow needs message and ordering detail.
6. Check the design against relevant scenarios, stakeholder requirements, and what has been learned from implementation. Revisit the affected responsibilities, contracts, and models as needed.

An iteration can cover just part of the system. Designers can work at different levels of detail and progress at different rates while keeping shared commitments compatible.

For a particular coordination task, stop when the parties have enough compatible information to proceed and know how to account for the remaining uncertainties. Resolve questions that could invalidate substantial upcoming work first. Revisit agreements as new requirements or findings affect them.

## Handoffs

Give the reader the responsibilities they inherit, the relevant design views and workflows, and the parties they may need to coordinate with. Link to authoritative models and current agreements. Include contacts and unresolved decisions where useful. The [shared record](collaboration.md#maintain-a-shared-record) can carry the commitments and outstanding items, with a link from the handoff.

External declarations, usage dependencies, and workflow participation are useful entry points. Choose additional artifacts, such as a component diagram or coordination record, when they help the intended reader.

## Related reading

- Carnegie Mellon Software Engineering Institute, [Attribute-Driven Design (ADD), Version 2.0](https://www.sei.cmu.edu/library/attribute-driven-design-add-version-20/). See decomposition, responsibilities, interfaces, and refinement.
- NASA, [Systems Engineering Handbook, §4.0 System Design Processes](https://www.nasa.gov/reference/4-0-system-design-processes/) and [§4.3 Logical Decomposition](https://www.nasa.gov/reference/4-3-logical-decomposition/). See successive refinement, allocation, and interfaces.
- Carnegie Mellon Software Engineering Institute, [Documenting Software Architecture: Documenting Behavior](https://www.sei.cmu.edu/library/documenting-software-architecture-documenting-behavior/) (2002).
- Paul Clements et al., [Documenting Software Architectures: Views and Beyond, 2nd ed.](https://sei.cmu.edu/library/documenting-software-architectures-views-and-beyond-second-edition/) (2010). See how to select views and document interfaces and behavior.
