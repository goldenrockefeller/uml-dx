# Provisions-and-Needs Collaboration

Cooperating designers share the parts of their designs that affect one another, communicate their needs, and reconcile their provisions at the level of detail that lets each party make progress. A cooperating design may be owned by an individual, a team, or another design unit.

This guide fits into the [iterative design process](design-process.md). The [UML-DX connectivity notation](../spec/uml-dx.md#64-design-connectivity) can make dependencies and external capabilities visible. The parties can use ordinary prose to record the status of their discussions and agreements.

## Share the objective and the need

State what the design needs and why. A concrete solution can help start the discussion. Record it as a proposal until the parties agree on what they will rely on. A particular interface, representation, or performance bound can become a requirement when compatibility or another design objective calls for it.

It is easy to mistake a proposed solution for the need itself, especially when the request names an operation or interface. Confirm the distinction before assessing the proposal or agreeing to provide it.

### Speak, listen, and reply carefully

- **Speak carefully.** State the needed outcome, explain why it matters, and label any proposed solution. Make actual constraints explicit. A backend engineer might say, “We need to start navigation from positions outside navigable geometry. One option is an operation called `findNearestNavigablePoint(...)`.”
- **Listen carefully.** Restate the need in your own words and check any inference that could narrow the solution. The engine engineer might ask, “Do you need a route from that position, or does the backend also need the nearest navigable point as a separate result?”
- **Reply carefully.** Say which part of the need you can meet, what conditions apply, and whether your answer is an offer, a proposal, or a commitment. The engine engineer might reply, “If you only need the route, we could handle that case in `findRoute(...)`. Let's agree on what it should return when there is no suitable starting point before we settle the interface.”

## Distinguish provisions from commitments

| Term | Meaning |
| --- | --- |
| Provision | A capability, piece of information, or guarantee a design offers or proposes to offer. |
| Need | A capability, piece of information, or guarantee a design requires from another design to fulfil a responsibility. |
| Proposed solution | A candidate way to satisfy a need. |
| Commitment | An obligation the relevant parties agree to deliver or rely on, including meaningful conditions and qualifications. |
| Outstanding item | A need, incompatibility, uncertainty, or decision that remains unresolved. |

Use the appropriate label when a reader might otherwise treat a proposal or stated need as an agreement. The notation `uses` can identify a need. Agreement comes from the parties.

| Party | Provides or proposes to provide | Needs from the other party |
| --- | --- | --- |
| Navigation engine | Route computation, environment loading and updates, and reachability information. | Environment data, position conventions, and the application's routing requirements. |
| Navigation backend | Application-facing navigation and delivery of results. | Route computation, useful failure information, and any availability or concurrency guarantees needed by the application. |

## Reconcile in both directions

A need can reveal a reciprocal need, expose incompatible assumptions, or be satisfied by a capability already offered. A backend's need for route computation may reveal the engine's need for agent dimensions or clearance requirements.

When an environment update can invalidate a route, the parties can consider a backend-initiated validation request, an engine notification, or responsibility for active routes assigned to the engine. Compare these options against the responsibilities and intended workflows. A named capability can express the need early, and a partial signature or more precise contract can follow when useful.

The following activities can recur in a conversation, model exchange, or review:

1. **Expose.** Share the relevant parts of the designs and what they provide.
2. **Identify.** Communicate needs, assumptions, and constraints. Confirm which details are required and which are proposed.
3. **Reconcile.** Reply to the confirmed needs. Discover missing needs, resolve incompatibilities, and explore alternative allocations of responsibility.
4. **Agree.** Record the commitments required for each party to proceed.
5. **Refine.** Incorporate the agreements into the designs and keep outstanding items visible.
6. **Revisit.** Repeat the relevant activities when requirements or findings affect an agreement.

## Maintain a shared record

Keep agreed commitments and material outstanding items in a record the relevant parties can access. It can be a design section, a separate document, or a shared issue tracker. Link to an existing contract when it already records the agreement. For an outstanding item, include the responsible parties, relevant conditions, and the decision or action needed when that information helps.

| State | Shared item |
| --- | --- |
| Commitment | The engine will compute routes for the agreed environment and agent dimensions. |
| Commitment | The backend will supply agent dimensions in the agreed units. |
| Outstanding | Decide who is responsible for detecting route invalidation after an environment change. |

Apply [selective specification](../spec/uml-dx.md#selective-specification) to the record. Capture what others need to rely on and what still affects their work. The [design process guide](design-process.md#handoffs) describes how to carry that context into a handoff.

## Related reading

- Rebecca Wirfs-Brock, [Responsibility-Driven Design](https://wirfs-brock.com/Design.html), and Rebecca Wirfs-Brock and Alan McKean, [Object Design: Roles, Responsibilities, and Collaborations](https://wirfs-brock.com/rebecca/books/ObjectDesign/) (2003).
- David L. Parnas, [On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623) (1972). See information hiding and independent development.
- Carnegie Mellon Software Engineering Institute, [Documenting Software Architecture: Documenting Interfaces](https://www.sei.cmu.edu/library/documenting-software-architecture-documenting-interfaces/) (2002).
- Amazon Web Services, [Provide service contracts per API](https://docs.aws.amazon.com/wellarchitected/2025-02-25/framework/rel_service_architecture_api_contracts.html) (2025 edition). An example of agreed contracts supporting independent work.
- Team Topologies, [Team Topologies Interaction Modes: Breaking Through Common Misconceptions](https://teamtopologies.com/news-blogs-newsletters/2025/2/21/team-topologies-interaction-modes-breaking-through-common-misconceptions) (2025). See focused collaboration and ongoing provision through clear boundaries.
