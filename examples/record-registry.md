# Record registry

The registry demonstrates keyed storage, borrowed access, and value-based relationships. It follows [section 7.1](../spec/uml-dx.md#71-record-management) of the specification.

```text
Record
    id: ID {id}
    name: String {attributes across instances are unique}

Registry
    records: Record^[(*)recordId: ID]
        {keys are in :Record.id}
        {keys across instances are unique}
    retiredIds: ID[] {elements are in former :Record.id}
    lookup(id: ID) -> Record&? as found

Report
    recordNames: String[] {elements are in :Record.name}
    export() -> Future<Nothing>
```

- `records` maps IDs to shared records. A key may occur in only one participating registry.
- Membership in `:Record.id` constrains the key population. To require each key to equal the ID of its own mapped record, add an invariant over `records.entries[*]` that requires `e.key = e.value.id` for every entry `e`.
- `retiredIds` may contain former IDs. Replace `are in` with `map onto` to require exact coverage of all former IDs.
- `lookup` returns a named optional non-owning reference. `export` returns a future whose completion carries no result value.
