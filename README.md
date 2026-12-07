# UML-DX

UML Design Extensions is a working notation for communicating implementation-independent software design. It adds readable declarations for typed maps, callable values, ownership and access, incremental execution, population constraints, and design connectivity. It is an unofficial companion to UML 2.5.1.

Read the [v1.9 specification](spec/uml-dx.md), start with the textual [record registry](examples/record-registry.md), or see how a [graphical class view](spec/uml-dx.md#75-order-and-payment-identifiers) shows selected key connections. The [edge cases](examples/edge-cases.md) cover specific constructs.

```text
Registry
    records: Record^[(*)recordId: ID]
        {keys are in :Record.id}
    lookup(id: ID) -> Record&? as found
```

The registry holds shared records in a map keyed by `ID`. The constraint requires each key to identify an existing record. The lookup returns an optional non-owning reference.

## Design guides

- [Sequence diagrams](guide/sequence-diagrams.md) covers messages, execution lifetimes, and ordering, with five worked diagrams.
- [Design process](guide/design-process.md) covers iterative refinement from responsibilities and capabilities through contracts and workflows.
- [Provisions-and-Needs Collaboration](guide/collaboration.md) covers exchanging needs, agreeing on commitments, and keeping outstanding items visible.
- [Navigation connectivity example](spec/uml-dx.md#74-navigation-connectivity) shows when and how to use the notation across several workflows.

## Editions and contributions

- [v1.9 changelog](CHANGELOG.md)
- [Comparison with UML, OCL, and related work](guide/uml-and-ocl-comparison.md)
- [Contributing](CONTRIBUTING.md)
- [License](LICENSE)
