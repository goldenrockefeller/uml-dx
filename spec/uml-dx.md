# UML-DX 1.9

Composable type, access and contract notation for human-readable software design.

UML Design Extensions. Working specification and unofficial companion to UML 2.5.1.

## Contents

- [1. Introduction and design philosophy](#1-introduction-and-design-philosophy)
- [2. Declarations and the type system](#2-declarations-and-the-type-system)
- [3. Ownership, access and lifetime](#3-ownership-access-and-lifetime)
- [4. Functions, operations and execution](#4-functions-operations-and-execution)
- [5. Populations, constraints and relationships](#5-populations-constraints-and-relationships)
- [6. General design contracts](#6-general-design-contracts)
- [7. Integrated design examples](#7-integrated-design-examples)
- [8. Reference material](#8-reference-material)

## 1 Introduction and design philosophy

#### Why extend UML?

UML is effective at describing classes, operations, relationships and multiplicities. Everyday software contracts, however, can be awkward to communicate directly: a map with a meaningful key, a replaceable function, a non-owning view, an asynchronous result, or a name that must correspond to a record elsewhere.

Many of these requirements can already be expressed through classifiers, associations, profiles or OCL (Object Constraint Language). The issue is the effort required to write, read and connect those descriptions. UML-DX puts common design contracts alongside the declarations they govern.

#### Design objective: knowledge transfer per second

Optimize for how quickly a reader reaches the correct understanding, not the number of symbols or words. Prefer readable phrases when they convey intent faster. Concise forms remain useful for familiar concepts. Explain related constructs together so their combinations become predictable.

A model defines the space of valid implementations. Specify meaningful requirements, not mechanisms unless required.

#### Selective specification

Make design information explicit when it helps readers understand the design, coordinate work, or rely on an important commitment. The useful level of detail can vary across the same model. For example, a navigation request's dependence on route computation may matter to two cooperating designers while its internal helper calls can remain unspecified.

Declarations are optional and non-exhaustive unless the governing notation or an explicit constraint says otherwise. Omitted details remain unspecified. Explicit defaults and closed contracts, such as exact cardinality and exact coverage of a population, retain their stated meaning. Omitted annotations leave other guarantees in force. Use an ordinary constraint when a list needs to be exhaustive.

#### How to read this specification

This is an unofficial extension, not a replacement for UML. UML-DX class models are primarily textual. Section 6.4 describes selected connectivity across design elements and workflows. Section 6.5 defines three sequence-diagram extensions, and section 6.6 describes optional graphical class views. Section 7.3 illustrates other applications of the notation. See section 8.6 for the release history.

The companion guides cover [sequence diagrams](../guide/sequence-diagrams.md), [iterative design](../guide/design-process.md), and [Provisions-and-Needs Collaboration](../guide/collaboration.md).

## 2 Declarations and the type system

Start with the notation for values, type composition and classifier relationships. Later chapters use these types to express access and behavior.

### 2.1 Declaration grammar and naming

A declaration may identify a value by name, by type, or by both, depending on context. A colon introduces its type.

```text
x: T
f(x: T) -> R
callback: (:T) -> R
```

`f` declares an operation. `callback` declares an attribute whose value is a function. Its type, `(:T) -> R`, describes a function that takes one `T` and returns an `R`. The arrow can be written as a return-type colon. Section 4.1 gives the full signature notation.

In a parameter list, `x` supplies a name, `:T` supplies a type, and `x: T` supplies both. Tuple components and map keys use the same naming convention. Ownership and access modifiers follow the placement rules in chapter 3.

### 2.2 Composite types, absence and unspecified types

Tuples group fields into one value; unions describe alternatives. These structures make interfaces readable without a new named classifier for every small composite type.

| Notation | Meaning |
| --- | --- |
| `(:A, :B) / (x: A, y: B)` | Tuple with unnamed / named fields. |
| `A \| B / (ok: T) \| (error: E)` | Union / tagged alternatives whose names distinguish cases. |
| `A & B` | Intersection: value satisfying both types. |
| `Something` | A value whose type the model leaves unspecified; not a universal Any type. |
| `Nothing / [0]` | No value (void); Nothing is the recommended readable form. |
| `()` | Zero-element tuple: exactly one possible value, carrying no data. |
| `T[0]` | A present collection with exactly zero elements of T. |

Omitting a type is not the same as explicitly requiring no value. Something[5] describes five elements of an unspecified type; [5] alone is invalid. [0] is a special shorthand for Nothing, not a general standalone multiplicity or an empty collection. Optional absence (T?, with null for absence) is also distinct from a present empty value.

#### Why keep the empty tuple?

An empty tuple can be composed with other types even though it has no fields. For example, a task can describe its arguments as a tuple, with `()` for a task with no arguments. An enum such as `Color` can be understood as `(Red: ()) | (Green: ()) | (Blue: ())`: each case has one possible payload, and the tag carries all the information. Standard UML enumeration syntax remains preferred.

### 2.3 Collections and indexing

Multiplicity describes how many values may occur. Indexing describes how those values are accessed. Parenthesized cardinality inside brackets introduces indexing. A key name, a key type, or both can follow the cardinality.

| Notation | Meaning |
| --- | --- |
| `T[*] / T[N] / T[M..N]` | Unordered, unique multivalued property: unrestricted, exact or bounded count. |
| `T? / T[0..1]` | Optional value: absent or one T. |
| `T[]` | Variable-length sequence with contiguous positional indices. |
| `T[(*)]` | Variable-length indexed collection with an unnamed, untyped index. Read as a sequence with contiguous `Integer` positions by default. |
| `T[(N)] / T[(M..N)]` | Fixed-length or bounded sequence. |
| `V[(*)key]` | Keyed collection with a named key. Key type and collection kind are unspecified. |
| `V[(*)key] {seq}` | Sequence with a named positional index. |
| `V[(*):K] / V[(*)k:K]` | Map with key type K, unnamed or named k. |
| `V[(N):K] / V[(M..N)k:K]` | Map with exact or bounded entry count. |
| `T[...]` | Iterator or generator; incremental pull traversal. |

Unparenthesized multiplicities retain UML defaults: unordered and unique unless modified. Sequences permit repeated values. Maps have unique keys, may repeat mapped values, are partial by default and do not guarantee traversal order. Cardinality counts entries, not values per key.

The variable-length form `T[(*)]` leaves the index unnamed and is read as an integer-indexed sequence by default. In `V[(*)key]`, the name communicates the key's role and leaves the collection kind open. A map or a sequence can satisfy that declaration. Use `{seq}` on the keyed collection when sequence behavior is required. In `V[(*)key] {seq}`, the name denotes a positional index.

A colon after the cardinality and optional key name introduces a typed map key. `V[(*):K]` and `V[(*)key:K]` are maps, including when `K` is a tuple or callable type. An explicitly typed integer map key may be noncontiguous. `V[K]` is invalid as map syntax.

```text
samples: Float[(*)sampleKey]
sampleSequence: Float[(*)sampleIndex] {seq}
employees: Employee[(*)employeeId: ID]
pixels: Color[(*):(x: Int, y: Int)]
queues: Job[][(*):String]
snapshots: User[(*):String][]
```

Postfix constructors wrap the immediately preceding type. `queues` maps names to job sequences, and `snapshots` is a sequence of maps.

#### Collection guarantees

Braces add a constraint to a declaration or to part of its type. In a nested type, a constraint applies to the part immediately before it. Section 6.3 gives examples of constraint placement.

Retain UML `{ordered}`, `{nonunique}`, `{unique}` and `{seq}` where applicable. A map can require ordered traversal, unique mapped values (`{values are unique}`), or a mapping for every admissible key (`{total}`).

Collection expressions can also be used as populations. Their wildcard projections, including logical map keys, values and entries, are defined in section 5.2.

### 2.4 Generics and reusable type information

A generic contract specifies which types or values can specialize a classifier or operation. Parameter-access contracts are discussed in section 4.2.

#### Generic declarations

| Notation | Meaning |
| --- | --- |
| `C<T> / f<T>() / T: Interface` | Generic classifier, operation and type bound. Combine bounds with & or \|. |
| `out T / in T / inout T` | Covariant, contravariant, invariant parameter; invariant by default. |
| `literal N: Int = 3` | Generic value parameter with default; constant expressions allowed. |
| `type Item / type Item = Int` | Associated type declaration / definition; access as C.Item. |
| `type A = B / type(A.id)` | Alias / extraction of an attribute's type. |
| `type(A.f) / type(A.f())` | Extract callable signature / return specification. |

```text
Vector<T, literal N: Int = 3>
    data: T[(N)]
```

Variance expresses substitutability, not conversions. `type((A.x, A.y))` extracts a tuple type. Defaults use `T = Float` or `x: T = value`.

Each reference in a type extraction must resolve to exactly one declaration. Parameter types may resolve an overload. If `A` declares `f(index: Int) -> Byte` and `f(name: String) -> Text`, `type(A.f(:Int))` extracts `Byte`. `type(A.f())` extracts the return specification of a uniquely resolved `A.f`.

### 2.5 Generalization and realization in text

Standard UML generalization relates a specific classifier to a more general classifier. Realization relates an implementing classifier to a specification, such as an interface. UML-DX preserves the graphical relations and adds readable textual declarations. The shorthand triangle always points toward the general classifier or specification.

| Notation | Meaning |
| --- | --- |
| `A specializes B` | A --\|> B: A specializes the more general classifier B. |
| `A realizes B` | A ..\|> B: A realizes the specification B. |

#### Multiple relationships

A classifier may have several independent relationships. Use a comma-separated list or an intersection of the named classifier requirements. Each operand must be a valid target of the corresponding UML relationship.

```text
Circle specializes Shape
       realizes Drawable, Serializable
```

```text
Circle --|> Shape
       ..|> Drawable & Serializable
```

Both declarations establish the same three relationships. Similarly, A specializes B, C and A specializes B & C both establish generalizations to B and C. The same equivalence applies to the arrow forms.

```text
A realizes B, C       // same as A ..|> B & C
A specializes B & C    // same as A --|> B, C
```

#### Type composition versus classifier relationships

An intersection in a type declaration such as resource: Readable & Writable requires the value to satisfy both types. In a relationship declaration, the same & expresses the combined requirements of separate relationships. Commas are a convenient enumeration of those relationships. A union B | C is not accepted as a specialization or realization target in this notation: a declaration establishes definite relationships, not alternative possibilities.

```text
Repository<T> specializes DataStore<T>
              realizes Iterable<T> & Serializable
```

Generic arguments compose with these declarations. All underlying UML restrictions on valid generalizations and realizations still apply.

### 2.6 Composition and precedence

In `items: (A | B)[]`, the parentheses group the alternatives into the element type. Group mixed unions and intersections at every level, including in generic bounds. Write `(A | B) & C` or `A | (B & C)` to select the intended grouping. The ungrouped `A | B & C` is invalid.

Postfix modifiers between a callable's parameter list and return separator modify the callable. Those after the separator modify the result.

```text
handlers: (:Request)[(*):String] -> Response
factories: ()[] -> T
factory: () -> T[]
```

`handlers` is a map of functions, `factories` is a sequence of functions, and `factory` is a function returning a sequence.

A callable's return separator consumes the full return type to its right. Chained arrows associate to the right. `(:Event) -> A | B` is a callable returning `A | B`. Group a callable type that is itself a union or intersection operand, as in `((:Event) -> A) | B`.

### 2.7 Visibility on declarations

Place the visibility symbol directly before the declaration it applies to. This placement works for classifiers and packages as well as members, wherever the underlying UML visibility is applicable.

| Symbol | Visibility |
| --- | --- |
| `+` | Public |
| `-` | Private |
| `#` | Protected |
| `~` | Package |

```text
+ NavigationEngine
    - geometry: Geometry
    + findRoute(...) -> Route

- PathOptimizer
    optimize(...) -> Route

- GeometryProcessor
    process(...)
```

For a package, place the symbol before `package`.

```text
+ package Navigation
    + NavigationEngine
    - PathOptimizer

- package GeometryUtilities
    MeshProcessor
    SpatialIndex
```

Visibility is interpreted relative to the enclosing namespace. The design context can leave the identity of that namespace implicit. Use each symbol where UML allows it. For example, a package can be marked public or private. Omitting the symbol leaves visibility unspecified in UML-DX.

## 3 Ownership, access and lifetime

Ownership determines responsibility for lifetime; access permissions determine what a holder can do. These are independent properties.

### 3.1 Ownership, access and validity

Lifetime responsibility and mutation permission are independent. A read-only reference does not make the underlying object immutable, and mutable access does not imply exclusive access.

| Notation | Meaning |
| --- | --- |
| `T` | Owned attribute or returned value. |
| `T& / T&!` | Non-owning read-only / mutable reference or view. |
| `T^ / T^!` | Shared ownership with read-only / mutable access. |
| `T~` | Weak reference: may expire; does not retain the owner. |
| `!` | Permission to mutate, not a promise of mutation or exclusivity. |
| `{move}` | Transfers ownership to a receiving operation. |

In `T&`, the ampersand comes after a type and marks a non-owning reference. Between two types, as in `A & B`, it marks the intersection introduced in section 2.2.

A shared owner retains the nearest relevant lifetime-owning object, including when the value is a view of its data. A borrowed reference leaves that lifetime independent of the borrow. A view's validity can end before the owner's lifetime ends. For example, resizing a buffer may invalidate a view while the buffer remains alive. Access through a weak reference requires a live referent for the duration of the access.

```text
Buffer
    getData() -> Float[]&
        {valid until resize or destruction}
    shareData() -> Float[]^
    copyData() -> Float[]
```

`getData` returns a borrowed view valid until resize or destruction. `shareData` retains the relevant owner and leaves validity across resizing unspecified. `copyData` returns an owned value.

### 3.2 Modifier placement and omitted types

#### Modifiers attach to the level they describe

```text
samples: Sample&[]    // sequence of borrowed samples
view: Sample[]&       // borrowed view of a sequence
shared: Buffer^! {readOnly}
```

`{readOnly}` keeps the attribute bound to its assigned shared reference. The `!` in `Buffer^!` permits mutation of the buffer through that reference.

The same placement rules apply to associated types:

```text
first<C: Container>(c: C) -> C.Item&?
```

`C.Item&?` is an optional borrowed reference to an item.

#### Modifiers when a type is omitted

With a declared type, attach ownership and access modifiers to the type, as in `x: T&!` or `owner: T^`. If the type is omitted, attach them to the name, as in `x&!` or `owner^`. These retain the same access and ownership guarantees with `T` unspecified. With both a name and a type, `x&!: T` is invalid.

## 4 Functions, operations and execution

Signatures describe what can be called, how arguments and receivers are accessed, and what the caller receives. Execution contracts add independent guarantees.

### 4.1 Declared operations and callable types

A class diagram should distinguish an operation offered by an object from a function stored as data. Both expose a signature, but only the latter is an assignable value.

```text
Processor
    threshold: Float
    process(input: Sample) -> Result
    transform: (:Sample) -> Sample
```

process is an operation. transform is a function-valued attribute: its value may be replaced unless reassignment is restricted. A colon introduces a type; an arrow may replace the return-type colon. Both forms are equivalent.

| Notation | Meaning |
| --- | --- |
| `x: T` | Attribute or variable of type T. |
| `f(x: T): R or f(x: T) -> R` | Declared operation. |
| `f: (:T) -> R` | Function-valued attribute. |
| `(x) / (:T) / (x: T)` | Parameter name only / type only / both. |
| `f() -> Nothing / f() -> [0]` | Explicit absence of a return value. |
| `f: () -> Nothing` | Callable with no ordinary parameters and no returned value. |

A function type uses a parameter list followed by a return separator. Without the separator, parentheses can describe a tuple instead.

### 4.2 Parameter direction and receiver access

A parameter contract describes how an operation may use or replace an argument.

| Notation | Meaning |
| --- | --- |
| `x: T / in x: T` | Default read-only input reference; usable while valid. |
| `x: T! / x!` | Mutable input; type may be omitted. |
| `out x: T` | Supplies a value to the caller. |
| `inout x: T / inout x: T!` | May replace the caller's value; ! also permits mutation of referenced data. |
| `x: T^ / x: T~ / x: T {move}` | Shared ownership, weak reference or ownership transfer. |

Ordinary input references provide access while the referent is valid. Lifetime extension and exclusive access require their own guarantees. Any reference retained after the operation returns must remain valid for its later uses. Parameter direction governs the flow of values into and out of the operation. Mutation permission governs changes to referenced data.

#### Receiver access

Ordinary operations have an implicit containing object. Receiver annotations are optional; an unmarked operation makes no additional receiver-access claim. A function-valued attribute has no required receiver unless explicitly requested. A leading & requests read-only access to the containing instance; ! or &! requests mutable access. The marker is not an ordinary argument.

```text
evaluate: (&, :Input) -> Float
update: (&!, :Input) -> Nothing
clear!()                    // mutable receiver
size&() -> Int              // read-only receiver
```

clear(!) and clear(&!) are equivalent to clear!(); size(&) is equivalent to size&(). Ordinary UML operation syntax clear() remains valid. The receiver is the containing object, not a separate named self parameter.

#### Unspecified and variadic parameters

An independent `...` leaves parameters unspecified, including their number, names or types and whether the actual interface is variadic. A listed parameter remains a requirement. Written parameter order imposes no implementation order. Use an ordinary constraint when order is a design requirement.

| Notation | Contract |
| --- | --- |
| `process()` | No ordinary parameters. |
| `process(...)` | Ordinary parameter list unspecified. |
| `process(image: Image)` | One specified ordinary parameter. |
| `process(image: Image, ...)` | Specified `image` parameter with the remaining parameters unspecified. |
| `process(...): Result` | Parameters unspecified and return type specified. |
| `f(*args: T, ...)` | Named variadic parameter of type `T`. |
| `f(*:T, ...)` | Unnamed variadic parameter of type `T`. |
| `f(*args, ...)` | Named variadic parameter of unspecified type. |
| `f(*, ...)` | Variadic parameter with name and type unspecified. |
| `f(x: X, *args: T, ...)` | One specified `X` parameter and a variadic `T` parameter. |

A starred declaration followed by `, ...` accepts zero or more arguments, each satisfying its stated type and access contract. These forms apply to declared operations and callable types.

```text
sum(:Float, ...) -> Float         // partially specified signature
sum(*:Float, ...) -> Float        // zero or more Float arguments
sum(values: Float[]) -> Float     // one sequence argument
handler: (*:Event, ...) -> Nothing
```

Forms such as `f(..., x: X)` and `f(*args: T, ..., flag: Bool)` remain unspecified. This parameter notation can also describe message signatures in sequence diagrams.

### 4.3 Naming values and higher-order functions

A name communicates the role of a value or makes it available to a constraint. The keyword as names a value without changing its type or turning it into a tuple. This works with either return separator, because -> substitutes for the return-type colon.

```text
find(key: K): V? as result
find(key: K) -> V? as result
```

Both name an optional V. By contrast, -> (result: V?) returns a one-field tuple; -> (x: A, y: B) as pair names the whole tuple.

#### Name the function or its result

Name a callable after its parameter list, before the return separator. Name its result after the return type. A result name by itself specifies that a result exists and leaves its type open.

| Notation | Meaning |
| --- | --- |
| `() -> T / () as f -> T` | Unnamed / named function returning T. |
| `() -> T as r` | Function returning a value named r. |
| `() as f -> T as r` | Names both function and result. |
| `() as f -> as r` | Names both; result type unspecified. |

```text
getTransform() -> (:Float) as transform -> Float as output
```

Calling getTransform returns the function transform. Invoking transform produces output. A grouped callable may also be named as a whole, e.g. ((:Float) -> Float) as transform.

### 4.4 Omitted returns, unspecified values and explicit void

| Notation | Meaning |
| --- | --- |
| `f()` | Return specification omitted. |
| `f() ->` | Return type unspecified; no explicit presence or absence guarantee. |
| `f() -> Something` | A returned value exists; its type is unspecified. |
| `f() -> as result` | Equivalent to -> Something as result. |
| `f() -> Nothing / [0]` | Explicitly no returned value. |

The first two forms leave the return contract incomplete in UML-DX; neither asserts void. Use Nothing when no returned value is a design requirement. This is an extension convention, not a reinterpretation of every existing UML model.

### 4.5 Asynchronous and incremental contracts

An operation may return a future. An iterator exposes values incrementally. The two contracts can be composed.

| Notation | Meaning |
| --- | --- |
| `Future<T>` | Eventual result of type `T`. |
| `Future<Nothing> / Future<[0]>` | Awaitable completion without a result value. |
| `Future<()>` | Awaitable result carrying a zero-element tuple. |
| `Future<T?> / Future<T>?` | Future of an optional result / optional future. |
| `Future<T[...]>` | Future whose result is an iterator. |
| `Future<T>[...]` | Iterator that yields futures. |
| `T[...] {async}` | Iterator with asynchronous advancement. |

A future is a value even when awaiting it produces no value. It may already be ready when returned. A nonblocking call requires a separate guarantee.

`scan() -> Future<Sample[...]>` describes an iterator delivered through a future. `scan() -> Sample[...] {async}` describes an iterator with asynchronous advancement.

#### Intermediate input, output and final result

| Notation | Meaning |
| --- | --- |
| `T[...]` | Yields intermediate values of type `T`. |
| `T[... <~ S]` | Accepts intermediate inputs of type `S` and yields `T`. |
| `T[... ~> R]` | Yields `T` and has a final result of type `R`. |
| `T[... <~ S, ~> R]` | Accepts intermediate inputs of type `S`, yields `T`, and has a final result of type `R`. |

`...` starts the incremental interface at the current bracket level. After it, `<~` introduces the send type and `~>` introduces the final result type. When both clauses appear, place the send clause first and separate the clauses with a comma at that bracket level. The final-result marker `~>` may also be written `->`. Arrows, commas and ellipses within nested constructs follow their own rules.

```text
T[... <~ (:A) -> B]        // send type (:A) -> B
T[... <~ (:A) -> B, ~> R]  // send type (:A) -> B; final result R
T[... <~ S, ~> (:A) -> B]  // send type S; final result (:A) -> B
T[... <~ S, -> R]          // equivalent to T[... <~ S, ~> R]
```

Termination is implicit for finite iterators and distinct from every yielded value, including optional absence. A yielded `Sample?` may be absent while iteration continues. A final result is separate from intermediate output.

Send and final-result types are independent. Omission leaves the corresponding flow unspecified. `Nothing` explicitly specifies absence of that flow.

```text
save(data: Buffer^) -> Future<Nothing>
receive() -> Future<Message>
scan() -> Sample[...] {async}
navigate(goal: Pose) -> Feedback[... ~> NavigationResult] {async}
simulate(config: Config) -> State[... <~ Control, ~> SimulationResult]
subscribe(callback: (:Event) -> Nothing) -> Subscription
```

#### Push, pull and communication

An iterator is a pull interface; a callable can serve as a push endpoint. A factory returning an iterator can expose repeatable traversal when guaranteed. Reusable interfaces such as `Channel<T>`, `Event<T>` and Subscription express communication contracts without additional stream punctuation. Retain UML `{stream}` for incremental parameter transfer during execution and «signal» for signals.

### 4.6 Concurrency and error contracts

Retain UML `{sequential}`, `{guarded}`, `{concurrent}` and `{query}` where relevant. Shared mutation and concurrent use are separate design decisions. A query guarantees no modeled state changes.

Use an optional result for normal absence, `Result<T,E>` or another explicit error type for failure data, or `{throws ...}` for exceptional behavior. Omission leaves error behavior unspecified.

## 5 Populations, constraints and relationships

A population determines what is being considered. A constraint determines what must be true. Keeping these decisions independent lets the same vocabulary express local collections, system-wide instance populations, and historical relationships.

### 5.1 Population fundamentals, selectors and inference

A population is a group of objects or values used to express a relationship or the scope of a constraint. Start with a classifier and one attribute:

```text
Record
    name: String
```

A leading colon selects instances. `:Record` selects the existing records. A dot followed by an attribute name projects those instances onto their values for that attribute. `:Record.name` therefore selects the records' names.

| Notation | Meaning |
| --- | --- |
| `:Record` | All currently existing Record instances. |
| `:Record.name` | Name values of currently existing Record instances. |
| `:Record._` | Infer the attribute name from the constrained declaration. |
| `record / record.name` | A named instance or its attribute. |
| `validIds / store.records` | A named collection or a particular object's collection. |

The inference placeholder `_` selects the corresponding attribute on the named classifier. For a constraint on an attribute called `name`, `:Record._` means `:Record.name`, provided that `Record.name` exists and is compatible.

#### Selectors: what is constrained?

| Notation | Meaning |
| --- | --- |
| `elements (default)` | Members of the current non-map collection. |
| `keys` | Map keys, not key-value pairs. |
| `values` | Mapped values, not keys. |
| `attributes / attr.` | Whole values of the currently constrained attribute. |

Type compatibility is required. A `String` is compared with `String` values such as `:Record.name`. A reference can identify a referent in an object population; ownership does not change the referent type. Do not infer conversions or silently project collection attributes.

Instance populations are current and system-wide by default. `historical` and `former` qualify time. `local` and `global` qualify locality. These qualifiers apply to classifier instance populations and their attribute projections (section 5.4).

The following guide connects the independent choices described in sections 5.2-5.7.

| Choice | What it determines |
| --- | --- |
| Population expression | Objects or values selected by `:T`, `:T.a`, a named collection or a projection. |
| Selector | `elements` (default for non-map collections), `keys` or `values` for map contents, or `attributes` / `attr.` for whole attributes. |
| Instance quantification | Current instance by default. `across instances` gathers corresponding attributes. |
| Locality | `global` (default for instance populations) or `local`. |
| Time | Current (default), `historical` or `former`. |
| Requirement | `unique`, `in`, `cover`, `onto`, or `disjoint from`. Identification has a distinct role. |

### 5.2 Collection expansion and map projections

A collection is a value. Use `[*]` to select every member of one collection level. Repeating the wildcard selects deeper levels explicitly. On a map, `[*]` selects mapped values. Keys and entries have their own projections.

```text
matrix: T[][]
records: Record[]
departments: Department[]
```

| Notation | Meaning |
| --- | --- |
| `matrix` | The matrix value, in an ordinary value expression. |
| `matrix[*]` | All row occurrences. |
| `matrix[*][*]` | All cell occurrences across the rows of this matrix. |
| `records[*].name` | Name attribute of every record in the collection. |
| `departments[*].employees[*].id` | Employee IDs projected through both collections. |

A collection name used as a population denotes its immediate members. In that context, `matrix` denotes the same row occurrences as `matrix[*]`. Use an explicit expansion before projecting an attribute across a collection, as in `records[*].name`.

#### A common rule for all indexed collections

A sequence wildcard expands its elements and a map wildcard expands its mapped values. Named projections select keys, values, or key-value entries. The entry projection preserves the association between each key and its value.

```text
groups: Person&[][(*)groupId: ID]
```

| Notation | Meaning |
| --- | --- |
| `groups[*] / groups.values[*]` | All mapped lists of non-owning Person references. |
| `groups.keys[*]` | All group ID keys. |
| `groups.entries[*]` | All associated (key: ID, value: Person&[]) tuples. |
| `groups[*][*]` | All Person references across the mapped lists. |
| `groups[*][*].name` | Names of the referenced people. |

For `V[(*):K]`, the entry projection exposes `(key: K, value: V)`. The logical fields are named `key` and `value` even when the map index has a descriptive name. For example, an invariant can require `e.key = e.value.id` for every entry `e` in `records.entries[*]`.

### 5.3 Instance quantification and inferred populations

#### How defaults and across work

For non-map collections, omitting the selector means `elements`. A population constraint on map contents requires `keys` or `values`. Use `attributes` or `attr.` to select whole attribute values, including whole maps. Wildcard projections follow section 5.2.

Without `across`, the implicit scope is the current instance and selected structure. With `across instances`, gather the corresponding attribute from all instances of the containing classifier (conceptually `:ContainingType._`), then apply the selector.

```text
Registry
    names: String[]
    records: Record[(*):ID]
```

On `names`, `elements` selects the names in the current registry and `elements across instances` selects the names in all registries. On `records`, `keys across instances` selects keys from all registries. The selector is applied after choosing the corresponding attribute population.

### 5.4 Locality and temporal scope

#### Current and historical populations

A population normally describes what exists now. Some contracts must also account for deleted objects or previous attribute values. For a classifier instance population or its attribute projection, use `historical` for members that occur now or occurred earlier. Use `former` for members that occurred earlier and are currently absent.

| Population expression | Meaning |
| --- | --- |
| `:User.username` | Usernames currently assigned. |
| `historical :User.username` | All usernames ever assigned. |
| `former :User.username` | Previously assigned usernames that are currently unassigned. |

For an eligible population `P`, `former P` is `historical P` minus current `P`. For example, `historical :User.username` includes usernames of deleted users. A username that becomes active again leaves `former :User.username` and remains historical.

#### Local and global populations

Instance populations are global by default. They span the modeled system. Use `local` to restrict participation to the relevant local scope.

| Population expression | Meaning |
| --- | --- |
| `:Worker.label` | Current labels throughout the modeled system. |
| `global :Worker.label` | Current labels throughout the modeled system, with scope stated explicitly. |
| `local :Worker.label` | Current labels within the relevant local scope. |

Locality restricts the population at the relevant time. The modifiers can be combined. `historical local :Worker.label` selects every label assigned within the locality. `former local :Worker.label` selects labels previously assigned there that are currently absent from that locality.

#### Local scope is optional to define

```text
Worker
    {local scope: process}
    label: String
```

Here, `local :Worker.label` selects worker labels in the relevant process. A scope may also be a tenant, a subsystem or another modeled boundary. If the scope definition is omitted, `local` still requires a locality and leaves its precise boundary open.

#### Which populations can be qualified?

Only classifier instance populations and their attribute projections can carry `global`, `local`, `historical` or `former`. Express container-based history policies with ordinary constraints.

| Expression | Validity |
| --- | --- |
| `historical usernames[*]` | Invalid. Selects from a container. |
| `former map.keys[*]` | Invalid. Selects from a container. |
| `global records[*]` | Invalid. Selects from a container. |
| `local records[*]` | Invalid. Selects from a container. |

### 5.5 Uniqueness and explicit occurrence scope

Uniqueness applies to one population of occurrences. In a current population, distinct participating occurrences must have distinct values. In a historical scope, they must have disjoint historical value sets. The selector determines what is compared. The population scope determines which occurrences participate.

```text
{[selector] [across [instances]] [are] unique [within P]}
```

Square brackets in this grammar indicate optional words. The recommended readable form uses across instances and are where helpful. within P overrides the inferred uniqueness scope, rather than adding a membership test.

| Notation | Meaning |
| --- | --- |
| `{unique} / {elements are unique}` | Distinct elements in the current non-map collection. |
| `{keys unique} / {keys are unique}` | Distinct keys in the current map (already a map guarantee). |
| `{values unique} / {values are unique}` | Distinct mapped values in the current map. |
| `{attributes across instances are unique}` | Distinct whole attribute values across instances. |
| `{elements across instances are unique}` | No element repeats within or between corresponding collections. |
| `{keys across instances are unique}` | No key repeats within or between corresponding maps. |
| `{values across instances are unique}` | No mapped value repeats within or between corresponding maps. |

For a map's contents, name the selector. `{unique}` and `{elements are unique}` are invalid on map contents. On `Registry.records` from section 5.3, `{keys across instances are unique}` prevents a key from occurring in multiple registries.

When a population operator compares selected values, exclude absent optional values from every participating population, including the target of a relationship. Present empty collections and empty tuples participate as values. Section 5.7 applies this rule to membership, coverage and exclusion.

`across instances` is system-wide by default. To change the inferred scope, use `within local :ContainingType._` or an explicit historical attribute projection (section 5.4). Ordinary collection uniqueness remains local to that collection. Most uniqueness declarations do not need within. Use it only when the desired occurrence scope differs from the inferred one, or when spelling out the scope helps the reader. It does not establish a second population against which to test membership.

```text
Person
    name: String
        {attributes across instances are unique within :Person.name}
    email: String
        {attributes across instances are unique within :Person._}
```

These same-class examples are equivalent to omitting within. The explicit path selects the corresponding attribute occurrences of all Person instances; _ resolves to email in the second example. A population of Person objects alone does not match String values. The selected value type must match the projected scope type. Do not use within permittedNames merely to require names to be allowed; use in permittedNames for membership.

#### Occurrence identity matters

Suppose four cells hold A, B, C and A. The set of values is `{A, B, C}`, which is a valid set. Uniqueness fails because two different cell occurrences hold A. Conceptually the assignment from participating occurrences to their values must be injective. The target set need not contain duplicates, but the source occurrences must remain distinguishable. An explicit scope must identify the occurrences being constrained, not merely list admissible values.

#### Three different matrix contracts

```text
matrix: T[][] {unique}                       // distinct rows
matrix: T[] {unique} []                      // per-row uniqueness
matrix: T[] {unique within matrix[*][*]} []   // all cells unique
```

In the last form the inner constraint selects cells, and the explicit scope includes every cell of the matrix. The selected type T matches the projected cell type. The constraint is not a check that cells belong to a set of permitted values; it requires distinct values among the participating cell occurrences. The projection identifies a population. A value population can be represented as a set; evaluating uniqueness must nevertheless distinguish source occurrences. A repeated value cannot be hidden by set conversion. The same projected expression can supply the target value population of a membership or coverage constraint.

#### History and occurrence identity

A historical attribute occurrence is identified by the owning instance and the attribute. Its historical value set contains the present values assigned to that occurrence at participating times. Repeated observation and reassignment of the same value to that occurrence leave the set unchanged. Historical uniqueness requires disjoint historical value sets for distinct participating attribute occurrences within the specified scope.

```text
User
    username: String
        {attributes across instances are unique
         within historical :User.username}
```

| Scenario | Satisfies the constraint |
| --- | --- |
| Alice changes her username from `alice123` to `alice456`. | Yes. |
| Bob later takes `alice123`. | No. |
| Alice later reclaims `alice123`. | Yes. |
| Bob takes `alice123` after Alice's account is deleted. | No. |

Historical uniqueness leaves same-user reuse open. A separate constraint can require that Alice be able to reclaim her former username or prohibit reuse altogether.

### 5.6 Object identity and composite identifiers

#### Identity versus uniqueness

```text
Customer
    id: ID {id}
    email: String? {attributes across instances are unique}
```

| Aspect | {id} | {attr. across unique} |
| --- | --- | --- |
| Purpose | Identifies an instance. | Prohibits equal selected values. |
| Composite | Multiple id properties can jointly identify an instance. | Apply to a composite value or state a tuple constraint. |
| Optional absence | Identity should be defined when required. | Absent optional values are ignored. |

An individual component of a composite identifier need not be independently unique. A property can be unique without serving as identity.

#### Identification scope

Identification is system-wide by default: `{id}` and `{global id}` are equivalent. Use `{local id}` for identification within the designated locality. Section 5.4 describes how to define that locality or leave its exact boundary open.

```text
id: ID {id}             // system-wide identification
id: ID {global id}      // same as {id}
id: ID {local id}       // identification within locality
```

Both scopes support composite identifiers.

### 5.7 Membership, coverage and exclusion

These operators relate selected values S to a target population P. Unlike uniqueness, they constrain which values occur, not how many occurrences each value has. They combine naturally with uniqueness to express stronger relationships.

| Notation | Meaning |
| --- | --- |
| `elements are in P` | Subset: every selected value belongs to P. |
| `elements cover P` | Superset: every target value occurs; extra values are allowed. |
| `elements map onto P` | Exact coverage: every target value occurs and no outside values occur. |
| `elements are disjoint from P` | Exclusion: no selected value occurs in P. |

These operators accept `elements`, `keys`, `values` and `attributes` according to the selector rules in section 5.3. `across instances` aggregates corresponding attributes before applying the selector. Target and selected values must be type-compatible. The compact forms are `in`, `cover`, `onto` and `disjoint from`.

Apply each relationship after excluding absent optional values on both sides. In `customerId: ID? {attributes are in :Customer.id}`, an absent ID satisfies membership, a present matching ID satisfies it, and a present unmatched ID violates it. An absent target value requires no coverage. Present source and target values determine exact coverage and exclusion. A source with no present values cannot cover a nonempty target of present values.

```text
Registry
    records: Record[(*):ID] {keys map onto requiredIds}
    reservedIds: ID[] {elements are disjoint from activeIds}
```

```text
Department
    employeeIds: ID[]
        {elements across instances map onto :Employee.id}
        {elements across instances are unique}
```

The registry has exactly the required keys; a map already has unique keys. The department rules require each employee ID to occur exactly once throughout the departments, assuming IDs identify employees uniquely. Exact coverage is analogous to surjectivity of the assignment onto P; uniqueness makes that assignment bijective when the same occurrences are used. Empty departments remain possible unless separately prohibited.

#### Value-based relationships and cardinality

```text
Record
    name: String {attributes across instances are unique}
Report
    recordNames: String[] {elements are in :Record.name}
```

The report relates to existing records by name. The membership constraint requires each reported string to occur in `:Record.name`. The uniqueness constraint lets each present name identify one record. An object membership constraint can instead select referents, as in `people: Person&[] {elements are in :Person}`.

A relationship can use a qualified instance population as its target. For example, `records: Record[(*):ID] {keys are in local :Record.id}` requires each key to occur among the record IDs in the current locality.

#### Referencing an identifier

An attribute can refer to an existing instance by requiring its value to belong to a population of identifiers.

```text
Customer
    id: Integer {id}

Order
    id: Integer {id}
    customerId: type(Customer.id) {attributes are in :Customer.id}
```

The same `customerId` declaration can use a shorter spelling:

```text
customerId: Integer {foreign id to Customer.id}
```

The shorthand requires an unambiguous target attribute that independently identifies instances throughout the model. For such a target, `{foreign id to Customer.id}` is equivalent to `{attributes are in :Customer.id}`. The usual type compatibility and optional-absence rules apply. Use the general population notation or an explicit constraint for composite or locally scoped identifiers.

Here, a mandatory `customerId` names exactly one customer. Cross-instance uniqueness on `customerId` gives at most one order per customer. Adding `{attributes across instances cover :Customer.id}` gives at least one. Together they establish one-to-one correspondence. The `map onto` form combines membership and coverage.

Population constraints can also be written in precise natural language. Attach the constraint to the attribute whose relationship it governs and name the participants and their cardinalities explicitly. See the [order and payment example](#75-order-and-payment-identifiers).

#### Historical uniqueness and relationships

```text
Record
    id: ID {id}
        {attributes across instances are unique
         within historical :Record.id}
AuditLog
    ids: ID[] {elements are in historical :Record.id}
Archive
    retiredIds: ID[] {elements map onto former :Record.id}
```

The Record rule requires disjoint historical ID sets for distinct Record instances, including deleted instances. The log may contain current or former IDs; the archive covers exactly the distinct values no longer assigned (duplicates require a separate uniqueness constraint). These modifiers also work with cover and disjoint from. Type compatibility still applies.

## 6 General design contracts

Contracts may be written inline, attached at an exact structural level, or referenced by name. UML-DX preserves ordinary UML and OCL constraints for requirements that need more general expressions.

### 6.1 Complexity and behavioral guarantees

A design can state an algorithmic guarantee without choosing an algorithm. Complexity describes an upper bound on a resource as problem size changes, rather than a particular runtime or implementation.

| Notation | Meaning |
| --- | --- |
| `{time O(n)}` | Ordinary upper bound over admissible inputs. |
| `{worst time O(n)}` | Explicit worst-case upper bound. |
| `{expected time O(n)} / {time O(n)~}` | Expected upper bound. |
| `{amortized time O(n)} / {time O(n)*}` | Amortized bound over an operation sequence. |
| `{time O(n)~*}` | Expected amortized upper bound. |
| `{average time O(n)} / {best time O(n)}` | Average-case / best-case upper bound. |

```text
sort(arr: T[]!)
    {time O(n log n) where n = size(arr)}
    {space O(1)}
```

```text
find(key: K) -> V? as found
    {expected time O(1), worst time O(n)}
```

The find contract allows a linear worst case while requiring constant expected time. Better complexity satisfies an upper bound. These forms also apply to space, comparisons, allocations or other named resources. where introduces variables and assumptions; state non-obvious probability distributions or workload assumptions when they matter. Omitted complexity makes no promise.

### 6.2 General constraints and OCL

OCL (Object Constraint Language) is a declarative companion to UML for expressing invariants, preconditions, postconditions and derived values. Retain its conventions for pre, post, result and @pre. Ordinary constraints, including population constraints, can also be written in precise natural language.

```text
withdraw(amount: Float) -> Nothing
    {pre amount > 0}
    {pre amount <= balance}
    {post balance = balance@pre - amount}
```

The extension does not replace OCL. It gives common requirements directly readable notation, leaving complex constraints to general expressions or named notes. Specify outcomes, not algorithms for checking or enforcing them.

### 6.3 Constraint placement and named notes

In a nested type, a constraint applies to the structure immediately before it. Uniqueness of rows differs from uniqueness of cells within a row.

```text
matrix: T[][] {unique}                  // distinct rows
matrix: T[] {unique} []                 // distinct cells per row
matrix: T[] {unique} [] {unique}        // both
```

#### Referring to a constraint

A note places a constraint's definition elsewhere. The definition applies at the reference's position.

| Notation | Meaning |
| --- | --- |
| `{see Name} / {@Name}` | Readable named reference / compact shorthand. |
| `{Name: constraint} / {@Name: constraint}` | Equivalent named definitions. |
| `{@} / {@, @}` | One anonymous reference / stacked anonymous references. |
| `{@: constraint}` | Anonymous definition, matched in reference order. |
| `{@1: constraint}` | Optional numbered definition for the first local anonymous reference. |

Named references resolve by name regardless of definition order. In the following example, the note applies at the inner collection level and selects every cell of the matrix.

```text
matrix: T[] {see DistinctCells} []
{DistinctCells: unique within matrix[*][*]}
```

Anonymous references are local to the preceding declaration and pair with definitions in appearance order. Numbering makes the pairing explicit.

```text
matrix: T[] {@} [] {@}
{@: unique}
{@: unique}
```

```text
find(key: K) -> V? {see SearchCost}
{SearchCost: expected time O(1), worst time O(n)}
```

Definitions can group requirements. Multiple references and inline constraints can share braces, as in `{@C1, @C2, unique}`. Standard UML graphical notes and dashed connectors remain available. Prefer `{see Name}` when space allows.

### 6.4 Design connectivity

A connectivity description brings together the design relationships a reader needs to see across workflows. A component dependency can identify who needs to coordinate. A connectivity description can also identify which capability they need to discuss, even before its signature is settled.

A capability is something a design provides or needs. It may be a single operation, a group of operations, or a named capability described in prose. Connectivity can be expressed at the level of a subsystem, classifier, operation, or capability.

| Notation | Question answered |
| --- | --- |
| `«external»` | Which modeled elements are outside this design's responsibility boundary? |
| `uses` | Which elements or capabilities does this element need? |
| `participates in` | Which workflows or modeled interactions involve this element? |

These statements are independent. A usage dependency can be stated without a workflow. Participants may cooperate indirectly. Different capabilities in a design can rely on different subsets of its external elements.

#### External design elements

`«external»` marks an element outside the design responsibility boundary of the current model. A declaration can record the capabilities and guarantees relevant to this design. For example:

```text
«external»
NavigationEngine
    findRoute(...)
```

The engine's own model can describe the rest of its design. Different consumers can describe different subsets of its capabilities. The marker concerns design responsibility regardless of where the description appears. Deployment and access are separate design decisions.

Use `externals:` to group external declarations. The heading applies to each declaration beneath it and is equivalent to marking each with `«external»`.

```text
externals:
    NavigationEngine
        findRoute(...)
        updateEnvironment(...)

    Mapping
        getGeometry(...)
```

An external declaration can state a proposed need or an established guarantee. Label the status when readers need to tell which it is. For coordination, a contact or a link to the provider's model can accompany the declaration in ordinary prose. See the [collaboration guide](../guide/collaboration.md).

#### Usage dependencies

`uses` expresses a dependency on an element or capability needed by the subject. Where the elements admit a UML Usage relationship, it is the textual counterpart of `«use»`.

```text
NavigationBackend
    requestNavigation(...)
        uses NavigationEngine.findRoute
```

Group several dependencies under `uses:` or write repeated inline `uses` statements. Each entry states a separate dependency, and the list's order carries no execution meaning.

```text
NavigationBackend
    requestNavigation(...)
        uses:
            - Mapping.getGeometry
            - NavigationEngine.loadEnvironment
            - NavigationEngine.findRoute
```

`uses` states a design dependency at the declared level. Use a workflow or a separate constraint for guarantees about calls, ordering, or when a dependency applies. State conditions or alternatives explicitly when they matter.

A usage dependency can refer to named capabilities before they are refined into operations:

```text
NavigationBackend.RouteDelivery
    uses NavigationEngine.RouteComputation
```

If the need includes a particular guarantee, record it alongside the dependency or in the relevant contract. For example, a need for route computation against a specified environment, or for geometry in a consistent coordinate frame, calls for more detail than the capability name.

#### Workflow participation

`participates in` associates an element with a named workflow or modeled interaction. It identifies involvement. The workflow or a separate constraint can state the participant's role and which paths involve it.

```text
NavigationBackend
    requestNavigation(...)
        participates in InitialNavigation
```

Several participations can be listed under `participates in:`. Use `workflows:` as an equivalent shorthand when all targets are workflows. Prefer `participates in` for its explicit meaning and its applicability to named interactions as well as workflows.

```text
requestNavigation(...)
    participates in:
        - InitialNavigation
        - NavigationRecovery
```

Participation applies at the level stated. A classifier and one of its operations can each participate independently. Choose the level that helps the reader see where coordination is needed.

#### Using a connectivity view

Workflow descriptions show how capabilities cooperate to accomplish an objective. Sequence diagrams can show messages and ordering within selected interactions. A connectivity view complements those diagrams by collecting the dependencies and participations that are useful across scenarios.

Name the capability carrying the responsibility, then select the dependencies and workflows that help the reader understand it. Record a repeated dependency once for that capability. Preserve conditions, alternatives, information requirements, and guarantees when they affect how the view should be read. Keep detailed message exchanges and paths in the linked workflow.

A dependency seen in one scenario may be conditional. A list of uses and a list of participations can be read independently. If a dependency applies to a specific workflow, state that association explicitly or record it in the workflow itself. A connectivity view can precede workflows, be derived from them, or be refined alongside them.

Structural declarations, external elements, usages, and participations can be combined or separated across views. In a separate relationship view, a qualified subject such as `NavigationBackend.requestNavigation` refers to the existing element. References and the responsibility boundary must be clear in the model context. Use ordinary links to reach declarations and workflows in other documents.

Section 7.4 shows integrated and separate views. The [design process guide](../guide/design-process.md) shows how they can be refined over time.

### 6.5 Sequence-diagram extensions

A sequence diagram shows what participants do together and which occurrences must precede others. Sequence diagrams using UML-DX follow [UML 2.5.1, chapter 17](https://www.omg.org/spec/UML/2.5.1/) with the three extensions below. Use a [connectivity view](#64-design-connectivity) to collect selected dependencies and participation across scenarios. Use a sequence diagram when the communication, execution intervals, or ordering within an interaction matters.

#### Communication intents and arrow semantics

In UML-DX, ordinary message arrows encode communication intent. State any required blocking, progress, or timing separately.

| Intent | Meaning | Arrow |
| --- | --- | --- |
| Invocation or request | Select an intended recipient and request behavior. | Solid line, filled arrowhead. |
| Return or response | Respond to the originator of a particular invocation. | Dashed line, open arrowhead. |
| Publication | Make information available without selecting its consumers. | Solid line, open arrowhead. |

A publication may have zero, one, or many consumers. An arrow to a shown consumer depicts an information flow. The sender leaves consumer selection open. A subscription is a directed invocation and can have a correlated acknowledgment. Subsequent recipient-independent emissions are publications.

An arrow states its communication intent independently of the label. Use operation names for invocations and data or event names for publications when they help identify the communication. Standard UML creation and destruction retain their specialized lifetime notation.

#### Quantified interactions

Use a frame labeled `for each i ∈ S` to apply one interaction pattern to every index in a finite domain `S`. The domain is fixed at frame entry. Its size may be determined at runtime.

An indexed lifeline such as `workers[i]: Worker` binds each instance of the interaction to its indexed participant. Distinct indices identify distinct participants in that indexed population. Unindexed lifelines are shared across instances.

The frame has one body instance for each index, and each instance keeps the ordering shown in the body. Instances may interleave subject to the constraints on shared participants. The frame adds no relative order between instances. Dependent behavior on participating lifelines proceeds after every instantiated body completes. An empty domain completes immediately.

Place receipt of each result inside the frame when later behavior depends on receiving all results. Place the receipt outside the frame when the dependency is on completing the dispatches. Use standard UML `loop` for ordered repetition or `par` for enumerated operands that may interleave. See [Quantified maximum reduction](../guide/sequence-diagrams.md#quantified-maximum-reduction) for a worked example.

#### Generalized returns

A return uses the dashed, open-headed arrow and must be associated with a particular prior invocation. It goes to the invocation's originator. Where concurrent invocations make the association ambiguous, specify the correlation, for example with a request identifier.

An invocation may have zero, one, or multiple returns. A return can arrive after the invoking execution ends. On receipt, it can continue an execution, start a new one, or make data available. Execution lifetime and blocking are separate from the association between invocation and return.

When a recipient needs to distinguish intermediate results from completion, specify a terminal response or another completion condition. A response stream repeats correlated returns. A publication stream repeats recipient-independent emissions. Use an ordinary UML `loop` where repetition matters.

The [sequence diagram guide](../guide/sequence-diagrams.md) has worked examples for all three extensions and guidance on ordering, cancellation, timing, and participant lifetimes.

### 6.6 Graphical class views

The textual declarations express the class model. Draw a graphical view when seeing selected connections together helps the reader. Use relationship arrows for the three kinds below, with each arrow attached to the declaration it relates.

| Relationship | Arrow starts at | Arrow points to |
| --- | --- | --- |
| `specializes` or `realizes` | Specializing or realizing classifier | General classifier or realized specification |
| `uses` | Operation or named capability that declares a use | Used operation or named capability |
| Identifier reference | Attribute constrained to refer to an identifier | The referenced identifier attribute |

Use the usual UML arrows for specialization and realization. An ordinary property such as `position: Position` can be read in its class's attribute list without a separate arrow to `Position`. Uses declared for whole classifiers or subsystems remain available in the textual model. Draw a `uses` arrow in a class view when both endpoint operations or capabilities are named.

Either form in section 5.7 can supply a key-to-key arrow when the target identifier is unambiguous. For example, an arrow from `Order.customerId` begins at that attribute row and ends at the `Customer.id` row. Use attached constraints to state cardinality. See the [worked graphical view](#75-order-and-payment-identifiers).

## 7 Integrated design examples

These examples combine the rules from the preceding chapters. Section 7.3 illustrates how the same vocabulary may help in other UML diagrams.

### 7.1 Record management

A registry manages records by ID. A report refers to those records by name.

```text
Record
    id: ID {id}
    name: String {attributes across instances are unique}
```

```text
Registry
    records: Record^[(*)recordId: ID]
        {keys are in :Record.id}
        {keys across instances are unique}
    retiredIds: ID[] {elements are in former :Record.id}
    lookup(id: ID) -> Record&? as found
        {expected time O(1)}
```

```text
Report
    recordNames: String[] {elements are in :Record.name}
    export() -> Future<Nothing>
```

The registry holds shared records. Its keys identify existing records and cannot repeat across registries. To require each key to equal its own mapped record's ID, add the entry constraint from section 5.2. `lookup` returns a named optional non-owning reference. A report refers to records by name, and `export` can be awaited for completion.

`retiredIds` contains only formerly assigned IDs that are currently unassigned. Use `map onto former :Record.id` to require exact coverage.

### 7.2 Nested group membership and indexing

#### A complete grouping contract

```text
Group
    id: ID {id}
Person
    name: String
Registry
    groups: Person&[] {see DistinctPeople} [(*)groupId: ID]
        {keys map onto :Group.id}
```

```text
{DistinctPeople: unique within groups[*][*]}
```

Every registered group ID has a corresponding list, and no extra group IDs are allowed. The people are accessed through non-owning references. DistinctPeople attaches at the inner list level and selects all person-reference occurrences across the lists of this registry, prohibiting repeated referents, not merely repeated lists. This does not require every Person to appear, nor does it imply uniqueness across different Registry instances. Those are separate requirements.

The explicit uniqueness scope selects the participating reference occurrences across the nested lists.

#### Local and historical identification in combination

```text
Worker
    {local scope: process}
    id: Int {local id}
    label: String
        {attributes across instances are unique
         within historical local :Worker._}
```

Within each process, workers must have distinct IDs while they exist. The label constraint is stronger across time: distinct worker instances in that locality cannot reuse a label, even after the earlier worker no longer exists.

### 7.3 Prospective applications beyond class models

The extension was developed through class modeling, but many constructs describe types, access and contracts rather than diagram geometry. Other UML diagram kinds use typed values, operation signatures, properties and constraints. The same vocabulary may make these descriptions more precise without requiring a new diagram syntax.

#### Activity diagrams: typed flows and results

```text
input: Record&[]
output: Record&[][(*)category: ID]
    {keys are in :Category.id}
```

An activity grouping records can describe the structure of its output and the valid categories. Ownership and complexity annotations could also describe its inputs and operation contract.

#### Sequence and communication diagrams: message contracts

```text
search(query: Query) -> Future<Record&[]>
save(records: Record^[]) -> Future<Nothing>
```

Signatures can distinguish an eventual borrowed result from awaitable completion without a value. Section 6.5 gives arrow and interaction rules for UML-DX sequence diagrams. The signature describes the caller-visible interface separately from those message and ordering rules.

#### Component and composite structure diagrams: interfaces and parts

```text
workers: Worker[(4)]
sensors: Sensor[(*)sensorId: ID]
receive() -> Future<Measurement>
```

Parts and interface contracts may communicate indexed structure, resource access, cardinality and asynchronous behavior. The notation does not prescribe a deployment or a communication mechanism.

#### State machines: event and state contracts

```text
submit(job: Job^)
{activeJobs are in :Job}
```

Event parameters can describe ownership. State invariants can constrain populations, while standard guards and transitions remain responsible for control flow. These examples illustrate possible uses of the structural notation. Section 6.5 states the sequence-diagram extensions. Standard UML supplies the underlying semantics in the other diagram contexts shown here.

### 7.4 Navigation connectivity

Three workflows give context for the navigation backend's responsibilities.

| Workflow | Selected interactions |
| --- | --- |
| `InitialNavigation` | The backend obtains geometry from Mapping, loads the environment into NavigationEngine, and requests a route. |
| `RouteRecalculation` | The backend obtains an updated position from Localization and requests a route from NavigationEngine. |
| `EnvironmentUpdate` | The backend obtains changed geometry and requests an environment update from NavigationEngine. |

#### Integrated view

The backend model places usage and participation beside its capabilities. It describes the portions of external designs relevant to these workflows.

```text
NavigationBackend
    requestNavigation(...)
        uses:
            - Mapping.getGeometry
            - NavigationEngine.loadEnvironment
            - NavigationEngine.findRoute
        participates in InitialNavigation

    recalculateNavigation(...)
        uses:
            - Localization.getPosition
            - NavigationEngine.findRoute
        participates in RouteRecalculation

    updateEnvironment(...)
        uses:
            - Mapping.getGeometry
            - NavigationEngine.updateEnvironment
        participates in EnvironmentUpdate

externals:
    NavigationEngine
        loadEnvironment(...)
        findRoute(...)
        updateEnvironment(...)

    Mapping
        getGeometry(...)

    Localization
        getPosition(...)
```

The engine's own model may give more detail about its operations:

```text
NavigationEngine
    loadEnvironment(environment: Environment)
    updateEnvironment(...)
    findRoute(start: Position, goal: Position) -> Route?
        {pre an appropriate environment is loaded}
        {post any returned route is traversable in that environment}

Route
    waypoints: Position[]
    length: Float
```

Each view specifies the detail its readers need. The backend can name its dependency while the engine model is still refining the signature.

#### Separate views

The same `requestNavigation` information can be arranged in separate sections or documents. Each relationship view identifies its subject by the name already introduced in the structural view.

**Structural view**

```text
NavigationBackend
    requestNavigation(...)
```

**Usage view**

```text
NavigationBackend.requestNavigation
    uses:
        - Mapping.getGeometry
        - NavigationEngine.loadEnvironment
        - NavigationEngine.findRoute
```

**Participation view**

```text
NavigationBackend.requestNavigation
    participates in InitialNavigation
```

**External view**

```text
externals:
    Mapping
        getGeometry(...)

    NavigationEngine
        loadEnvironment(...)
        findRoute(...)
```

This arrangement expresses the same selected relationships for `requestNavigation`. A designer can also separate just one view, such as usage, when that makes the structural view easier to read.

### 7.5 Order and payment identifiers

The class view below brings together the references to `Order.id`. Each order item and payment names its order by ID. The payment's one-to-one constraint sits on the attribute that establishes that relationship.

```text
Order
    id: Integer {id}

Payment
    order_id: Integer {foreign id to Order.id}
        {Each Payment belongs to exactly one Order.
         Each Order has exactly one Payment.}
```

![The OrderItem.order_id and Payment.order_id rows point to the Order.id row. The Payment.order_id row carries the one-to-one constraint.](../examples/assets/order-payment-foreign-id.png)

The foreign ID supplies the target of the arrow. The attached text states how many instances participate on each side. Writing `{attributes are in :Order.id}` on either referencing attribute supplies the same connection.

## 8 Reference material

Use these condensed tables to look up rules after reading the explanatory chapters. They summarize the existing semantics; they do not replace the normative explanations or add new rules.

### 8.1 Notation and symbol reference

Use this table to locate the explanatory section for each symbol or phrase. The meaning of a symbol can depend on its structural position.

| Notation | Purpose / reference |
| --- | --- |
| `name: T; :T` | Typed declaration or unnamed typed parameter; leading :T in a population expression selects instances (2.1, 5.1). |
| `->` | Alternative return-type colon (4.1). |
| `as` | Name a value or callable without changing its type (4.3). |
| `(), (:A,:B), (x:A,y:B)` | Empty tuple or tuple components; a parameter list when followed by a return separator (2.2, 4.1). |
| `A \| B; A & B` | Union and intersection. Group mixed uses at every level (2.2, 2.6). |
| `T[*], T[N], T[M..N]` | Unordered multivalued property; unique by default (2.3). |
| `T[]`, `T[(*)]`, `T[(N)]` | Variable-length sequence, unnamed index with a sequence default, and fixed-length sequence (2.3). |
| `V[(*)key]`, `V[(*)key] {seq}`, `V[(*)key:K]` | Named keyed collection, named positional sequence, and typed-key map (2.3). |
| `T[...]`, `T[... <~ S]`, `T[... ~> R]`, `T[... <~ S, ~> R]` | Iterator or generator forms. Use a comma between the send and final-result clauses. Either `~>` or `->` introduces the final result (4.5). |
| `...`, `*args: T, ...` | Unspecified parameters / explicit variadic parameter (4.2). |
| `T?, T[0..1]` | Optional presence (2.2-2.3). |
| `Something; Nothing; [0]` | Unspecified type with a value; explicit no value; compact void (2.2, 4.4). |
| `T&, T^, T~, !` | Non-owning access, shared ownership, weak reference, mutation permission (3). |
| `{move}` | Ownership transfer (3, 4.2). |
| `C<T>, literal N: Int` | Generic type and value parameters (2.4). |
| `type(A.id)`, `type(A.f())`, `type(A.f(:Int))` | Extract attribute type or return specification, optionally with typed overload selection (2.4). |
| `specializes; realizes` | Textual classifier relations; --\|> and ..\|> equivalents (2.5). |
| `+`, `-`, `#`, `~` before a declaration | Public, private, protected, or package visibility on a classifier, package, or member as applicable (2.7). |
| `[*], .keys, .values, .entries` | Population expansion and logical map projections (5.2). |
| `:T._` | Infer the currently constrained attribute name (5.1). |
| `local, global; historical, former` | Locality and temporal qualifiers for instance populations and their attribute projections (5.4). |
| `unique, in, cover, onto, disjoint from` | Uniqueness and population relationships (5.5-5.7). |
| `{id}, {local id}, {global id}` | Identity scope (5.6). |
| `{foreign id to C.id}` | Shorthand for membership in the population of a single-attribute system-wide identifier (5.7). |
| `{see Name}, {@Name}, {@}` | Named and anonymous constraint references (6.3). |
| `O(n)~, O(n)*, O(n)~*` | Expected, amortized and expected amortized bounds (6.1). |
| `«external»`, `externals:` | External element or group of declarations relative to the current design's responsibility boundary (6.4). |
| `uses`, `uses:` | Usage dependency or group of dependencies (6.4). |
| `participates in`, `participates in:`, `workflows:` | Workflow or interaction participation. `workflows:` is shorthand for workflow targets (6.4). |
| Solid filled, dashed open, solid open arrows | Directed invocation, correlated return, and recipient-independent publication in UML-DX sequence diagrams, respectively (6.5). |
| `for each i ∈ S` and an indexed lifeline | Quantified interaction and binding to a participant for each index (6.5). |
| Classifier, capability, or identifier arrow | A selected connection shown at the relevant declaration in a graphical class view (6.6). |

### 8.2 Defaults and omission semantics

These defaults distinguish explicit guarantees from information the model leaves open.

| Context | Default or effect of omission |
| --- | --- |
| Attribute or return type T | Owned value unless access/ownership modifier changes it. |
| Ordinary input parameter | Read-only reference contract; usable while valid. No implicit lifetime extension. |
| Receiver of ordinary operation | Implicit containing instance; unmarked access not additionally specified. |
| Omitted visibility | Visibility unspecified. An explicitly visible element can have an implicit enclosing namespace (2.7). |
| Function-valued attribute | No required receiver unless requested. |
| Unparenthesized multivalued property | Unordered and unique unless modified. |
| Sequence and map | Sequence contiguous indexed; map partial, unique keys, no guaranteed traversal order; repeats in values permitted. |
| Named key with omitted type | Collection kind and key type remain unspecified. Use `{seq}` to require a sequence (2.3). |
| Generic variance | Invariant unless in or out given. |
| Omitted operation return / bare arrow | No explicit presence or absence guarantee. Use Something or Nothing for explicit presence/absence. |
| Population selector | `elements` for non-map collections. Map contents require `keys` or `values`. `attributes` selects whole attribute values. |
| across omitted | Current instance / selected structure; across gathers corresponding attributes across instances. |
| Instance population locality and time | Global and current unless qualified. Local-scope definition optional. |
| within omitted | Default occurrence population; ordinary collection uniqueness remains collection-local. |
| Optional absence in population constraints | Exclude absent values on both sides of a relationship and from uniqueness. Present empty tuples and collections participate. |
| Omitted iterator send or final-result type | Corresponding flow unspecified. Use `Nothing` to specify its absence. |
| Parameter ellipsis | Independent `...` leaves parameters unspecified. A starred declaration followed by `, ...` specifies zero or more arguments. |
| {id} | Global identification; composite identifiers allowed. |
| Unspecified error, complexity or execution detail | No guarantee of success, resource bound, scheduling, etc. is added merely by omission. |
| Connectivity descriptions | Selected, non-exhaustive relationships by default. Grouped usage entries carry no execution order. |
| Sequence-diagram arrow or execution block | The arrow or block alone leaves blocking and progress unspecified (6.5). |

### 8.3 Glossary

The following definitions summarize the terminology used throughout the specification.

| Term | Meaning in UML-DX |
| --- | --- |
| Classifier | UML construct describing instances, such as a class, interface or data type. |
| Value | A modeled datum, including a composite, collection, or callable. |
| Occurrence | A distinct participating position or attribute. A historical attribute occurrence is identified by its owning instance and attribute. |
| Population | Group of objects or values that supplies a relationship target or constraint scope. |
| Projection | Selection of members or attributes from a population. |
| Selector | Identifies elements, keys, mapped values or whole attribute values. |
| Locality | Design-defined (or unspecified) local population boundary, such as a process or tenant. |
| Historical / former | All values ever present / previously present values not currently present. |
| Uniqueness | Distinct current values or disjoint historical value sets for distinct participating occurrences. |
| Identification | Semantic role of distinguishing an instance within a scope. |
| Ownership | Responsibility for or retention of relevant lifetime. |
| Access permission | Whether a holder may read or mutate a value through the specified access. |
| Constraint scope | The structure and population to which a requirement applies. |
| Contract | A requirement that valid implementations must satisfy, independent of mechanism unless stated. |
| Capability | Something a design provides or needs. It may be described by one operation, a group of operations, or a name and description. |
| Design responsibility boundary | The scope of design responsibility relative to which an element is marked external. |

### 8.4 Retained UML conventions

Retain UML visibility meanings and applicability (section 2.7), static underlining and abstract italics (or `{static}` / `{abstract}`), derived / properties, classifiers, interfaces, data types, generalization, realization, aggregation/composition, associations and multiplicities. Standard enumeration notation is preferred. Constructors may use the classifier name, e.g. Buffer(size: Int), or retained «Create» / «Destroy» stereotypes. Constructor omission does not imply default construction. Operators may be quoted, e.g. + "+"(other: Vector3) -> Vector3. Nominal types remain distinct from aliases.

### 8.5 Related work, scope and formalization

UML-DX is a proposed integration of readable, composable notation. It does not claim that the underlying concepts are new or otherwise impossible to model in UML. Existing work already addresses several of these problems individually, and extended OCL provides a natural comparison point.

#### Selected related work

- Heinzl, S. and Schreibmann, V. (2018). [Function References as First Class Citizens in UML Class Modeling](https://www.scitepress.org/papers/2018/67836/67836.pdf). ENASE, pp. 335-342. Introduces a UML stereotype for function references.
- Lano, K. and Kolahdouz Rahimi, S. (2021). [Extending OCL with Map and Function Types](https://kclpure.kcl.ac.uk/portal/en/publications/extending-ocl-with-map-and-function-types/). FSEN 2021. Proposes map and function types with extensions to OCL semantics.
- Lano, K. and Siala, H. (2026). [Extending OCL for semantic representation of software systems](https://doi.org/10.1007/s11334-026-00639-3). Innovations in Systems and Software Engineering. Develops extended OCL for program analysis and re-engineering.

UML-DX emphasizes human communication of implementation-independent software design, including local readability and the composition of type, access and population contracts. Whether it improves comprehension time or accuracy requires empirical evaluation.

#### What remains to be formalized

This is a human-readable working specification, not a machine-checked UML profile or adopted standard. Detailed parsing, general name resolution, composite occurrence scopes, and formal mapping into UML metaclasses remain open. Use explicit constraints for requirements that need additional precision.

#### Baseline references

See [OMG UML 2.5.1](https://www.omg.org/spec/UML/2.5.1/), [OMG OCL 2.4](https://www.omg.org/spec/OCL/2.4/) and the [Rust standard collection complexity conventions](https://doc.rust-lang.org/std/collections/). Section 5.4 gives the scope of v1.9 qualifiers. Designers may leave the precise locality boundary unspecified.

### 8.6 Revision history

#### Version 1.4 - previous revision

Introduces the UML-DX name, defines map projections including entries, clarifies omitted return specifications, and adds textual generalization and realization with multiple classifier targets. Earlier type, access and contract rules are retained.

#### Version 1.6 - temporal populations

Version 1.6 introduced historical populations and the past modifier (now former). Version 1.7 adds locality, scoped identification and modifier placement for omitted types. An explicit locality definition is optional; detailed history and locality boundaries may remain unspecified.

#### Version 1.8 - consolidated specification

Reorganizes the existing specification into concept-oriented chapters, unifying the presentation of population selection, projections, time, locality and identification. Adds navigable contents, bookmarks, a notation reference, a defaults table and a glossary. No new language features or semantic changes are intended.

#### Version 1.9 - consolidated revision

Integrates Addendum 01. Clarifies map declarations and selectors, type precedence and extraction, iterator termination, scope qualifiers, historical uniqueness and optional absence. Adds send and final-result types for incremental interfaces. Defines selective specification and adds notation for external elements, usage dependencies, and workflow participation. Adds sequence-diagram rules for communication arrows, quantified interactions, and generalized returns. Adds classifier and package visibility, foreign-ID shorthand, and graphical class views. See the [changelog](../CHANGELOG.md) for the release summary.
