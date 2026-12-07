# Sequence diagram guidance

Use a sequence diagram to show how participants cooperate to perform a behavior. Show what must happen, who is responsible, and which occurrences must precede others. Record an execution mechanism when the design depends on it.

The [UML-DX specification](../spec/uml-dx.md#65-sequence-diagram-extensions) defines three extensions for these diagrams: communication arrows, quantified interactions, and generalized returns. Use a [connectivity view](../spec/uml-dx.md#64-design-connectivity) to collect selected usage and participation relationships across several workflows.

## Choose the arrow by communication intent

| Intent | Arrow | Meaning |
| --- | --- | --- |
| Invocation or request | Solid line, filled arrowhead. | Ask a selected recipient to perform a behavior. |
| Return or response | Dashed line, open arrowhead. | Send a response to the originator of a particular invocation. |
| Publication | Solid line, open arrowhead. | Make information available to any participating consumers. |

When bringing a diagram over from standard UML, check the arrow conventions. In UML, synchronous calls use filled arrowheads and asynchronous calls and signals use open arrowheads. In UML-DX, the distinction between invocation and publication is about recipient selection. Specify blocking or progress separately when it matters. [UML 2.5.1, chapter 17](https://www.omg.org/spec/UML/2.5.1/)

Use operation names for invocations and data or event names for publications. Include parameters and correlation identifiers when they help readers understand the exchange. A subscription is a directed invocation, and its acknowledgment can be a return. Later recipient-independent emissions are publications.

### Camera configuration and image publication

The detector invokes camera configuration and receives a correlated status response. The camera later publishes an image. The two arrows show the detector and recorder consuming the same publication.

![The detector sends configure to the camera and receives status. The camera then publishes one image, shown flowing to both the detector and the recorder.](assets/sequence-diagrams/camera-publication.png)

## Show meaningful execution intervals

A **lifeline** identifies a participant, such as an object, role, service, or component. An **execution block** is UML's execution specification, also called an activation bar. It shows the interval during which a particular behavior is active, including any waiting.

| Occurrence | What to show |
| --- | --- |
| Invocation received | Start a block where the invoked behavior begins. Show a later start if the work is deferred. |
| Return received | Continue an active execution, start a handler, or show receipt alone, according to what the design requires. |
| Publication received | Start a block when handling the event initiates behavior. A receipt can also simply make data available. |
| Internal or external trigger | Start a block where the behavior begins, such as at a timer, local action, or state change. |
| Behavior ends | End its block at termination. Show its result, failure, or cancellation separately when relevant. |

Separate blocks can show distinct executions. Nest a block to show a nested execution. Overlap shows active intervals that overlap. Use `par` or lifelines for distinct execution roles when the concurrency itself matters. A self-message is useful for a meaningful internal invocation. For local computation, label the execution with the behavior.

## Show required ordering

Within an ordinary sequential region, follow the drawn order of occurrences on each lifeline. A message send precedes its corresponding receipt. Together, these rules can establish order across lifelines. Vertical position alone leaves events on different lifelines unordered.

| Requirement | What to show |
| --- | --- |
| After a request | Put the dependent occurrence after the send or receipt, whichever the requirement uses. |
| After completion | Show the execution finish, reply, or completion event the next action depends on. Include a specific result if the action depends on it. |
| Independent or concurrent behavior | Use `par` for operands that may interleave. Use `strict` or explicit general ordering when cross-lifeline precedence matters. |

Use guarded `alt` or `opt` fragments for conditional behavior and `loop` where repetition matters.

### Approval before dispensing

The ATM may dispense only after receiving approval. A denied path cannot dispense. Both diagrams show the approved path. The left adds a blocking requirement. The right leaves the ATM free to do other work while approval is pending.

![Two ATM approval interactions use the same arrows. Both put approval before dispensing. The left labels the ATM as blocked until approval and the right leaves blocking unspecified.](assets/sequence-diagrams/atm-approval.png)

### Capture requires progress before the return

The camera can complete `capture()` only after it receives `trigger()`. If the same detector execution issues both requests, it must be able to send the trigger while capture is pending. This is a progress requirement in addition to the ordering requirement. Assigning the trigger to an independent execution is a different design that can also satisfy the ordering.

![The detector sends capture followed by trigger while capture is pending. The camera then returns the image in response to capture.](assets/sequence-diagrams/capture-trigger.png)

## Quantified maximum reduction

Use a [quantified interaction](../spec/uml-dx.md#quantified-interactions) when one interaction pattern applies to an indexed population. Here, a coordinator partitions a nonempty array into `N` nonempty chunks, assigns one chunk to each worker, and collects every local maximum. Each `local_max` return carries the index and result. The receipt is inside the frame because the final reduction needs all the results.

![A for-each frame applies to all worker indices from zero to N exclusive. The coordinator asks each worker for a local maximum and receives its indexed result inside the frame. It computes the final maximum after the frame completes.](assets/sequence-diagrams/quantified-reduction.png)

The frame leaves the relative order of workers' interactions open. Place receipts outside the frame if later behavior depends only on finishing dispatch. State any failure, retry, or timeout policy separately.

## Multiple responses to one request

Use [generalized returns](../spec/uml-dx.md#generalized-returns) when several responses belong to one invocation, including responses after the initiating execution ends. In this example, one `record(10s)` request produces image responses and a terminal `complete` response. Each image can start a separate handling execution on the detector's lifeline.

![The detector's initiating execution ends after sending record. The camera returns images in a loop and finally returns complete. The detector shows separate execution blocks for image and completion handling.](assets/sequence-diagrams/streamed-responses.png)

A response stream keeps the association with the original request. A publication stream describes repeated recipient-independent emissions. Use a loop to show either pattern. When the caller receives a future as part of its interface, model that returned handle with [`Future<T>`](../spec/uml-dx.md#45-asynchronous-and-incremental-contracts).

## Cancellation, errors, and termination

Show cancellation as an invocation. If the distinction matters, show the request, actual termination, and acknowledgment as separate occurrences. For example, `cancel(searchId)` can receive its own acknowledgment. A terminal `cancelled` response can report the outcome of the earlier `search(A)` invocation. Identify which request each response belongs to.

Show an invocation failure as a correlated error return when that is the interface contract. An independent fault can be a publication. Use `alt` for alternative outcomes. Use `break` when the selected alternative replaces the rest of the enclosing interaction. State separately which outstanding executions must terminate.

## Local computation and protected behavior

Label a local execution with the behavior that matters. For example, the coordinator can show `P = partition(A)` and `result = max(m)` as labeled execution blocks. Use a self-invocation when the call to a distinct operation matters.

Use the standard UML `critical` fragment to protect occurrences from interleaving on its covered lifelines. For example, a withdrawal can include checking a shared account balance and deducting funds as a protected region. The enclosed occurrences must remain free of interleaving from another withdrawal on that lifeline. State rollback or all-or-nothing guarantees separately if the design needs them.

## Time and participant lifetimes

Use standard UML time or duration constraints and observations to express elapsed time. Use drawn order to show precedence within a lifeline.

| Requirement | Example |
| --- | --- |
| Delay | Allow at least 100 ms between a failed attempt and its retry. |
| Deadline | Publish detections within 50 ms of receiving an image. |
| Timeout | If no response arrives within 5 s, follow the timeout alternative. |
| Periodicity | Space consecutive image publications 32–35 ms apart. |

A deadline constrains an event. A timeout specifies what happens if the event is still pending when the interval ends. Show the alternatives with `alt`. A timing diagram can help when elapsed time is the main concern.

A participant can exist across several executions. Use the standard UML creation message, a dashed line with an open arrowhead directed to the new lifeline header. Mark destruction with an X at the end of the lifeline. A destruction message can end at that marker. For example, a coordinator can create a worker, invoke its computation, receive the result, and destroy the worker. The computation occupies only part of the worker's lifetime.

## Review checklist

- Are participants and their responsibilities clear at the chosen level of detail?
- Does each message use the arrow that matches its intent?
- Can readers associate each important response with its invocation?
- Are execution starts, finishes, and required cross-lifeline order clear?
- Do the diagram and its constraints state the required blocking, progress, timing, and delivery guarantees?
- Do arrows from a publication show observed flows to consumers?

## References

- Object Management Group, [UML 2.5.1](https://www.omg.org/spec/UML/2.5.1/), chapter 17.
- IBM, [Messages in UML diagrams](https://www.ibm.com/docs/en/dma?topic=diagrams-messages-in-uml).
- UML Diagrams, [Sequence Diagrams Reference](https://www.uml-diagrams.org/sequence-diagrams-reference.html).

Adapted from *Sequence Diagram Guidance*, revision 6. The five diagrams are reproduced from that revision.
