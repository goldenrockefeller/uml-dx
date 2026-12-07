# UML, OCL, and related work

UML-DX places frequently used software contracts beside the declarations they govern. The following comparisons use the [record registry](../examples/record-registry.md) as a running example.

| Design requirement | UML or OCL approach | UML-DX shorthand |
| --- | --- | --- |
| Access records by ID | Model a qualified association and describe its cardinality. | `records: Record^[(*)recordId: ID]` names the typed key and states shared ownership. |
| Restrict keys to known IDs | Add an invariant comparing the keys to the modeled ID population. | `{keys are in :Record.id}` states the membership constraint beside the map. |
| Match each key to its mapped record | Add an invariant over the relevant association links or entries. | Use `records.entries[*]` and compare `e.key` to `e.value.id` for each entry. |
| Store a replaceable callback | Model a strategy as an interface, or use a callable modelling extension. | `transform: (:Sample) -> Sample` declares a function-valued attribute. |

These are design comparisons. A UML-DX declaration can combine several independent requirements, so translating it may need more than one UML construct or OCL constraint.

- The [OMG UML specification](https://www.omg.org/spec/UML/2.5.1/) and [OMG OCL specification](https://www.omg.org/spec/OCL/2.4/) provide the baseline.
- [Heinzl and Schreibmann](https://www.scitepress.org/papers/2018/67836/67836.pdf) propose a UML stereotype for callable references. [Lano and Kolahdouz Rahimi](https://kclpure.kcl.ac.uk/portal/en/publications/extending-ocl-with-map-and-function-types/) describe OCL map and function types. [Lano and Siala](https://doi.org/10.1007/s11334-026-00639-3) develop the extended OCL semantics further.
- The [Umple manual](https://manual.umple.org/umple/GettingStarted.html) shows how textual models can be taught alongside diagrams. The [Alloy tutorial](https://alloytools.org/tutorials/online/maintext-default.html) illustrates constraints through examples and counterexamples, an approach also used in the [UML-DX edge cases](../examples/edge-cases.md).
