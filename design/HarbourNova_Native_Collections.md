<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Native collections in HarbourNova

*Choosing among Array, Hash, Set, CountedSet, Stack, Deque, Queue and Tensor.*

**Developer overview — December 19, 2026**

Take the five Integers `{2,0,1,0,3}`. An Array preserves all five positions. A Set answers whether zero occurs. A CountedSet records that zero occurs twice. A Stack built from these values returns 3 first. A Deque can return either 2 or 3 first, depending on the end the program chooses.

The same data leads to different answers because each collection defines a different operation. In Harbour an Array and a few helper functions can implement a stack. The attraction of a native Stack in HN is that the runtime knows which end is the top, how to check an element, how to handle an empty removal and how to synchronize a shared operation.

## Choose the operation first

| What the caller needs | Type | What identifies a value |
| --- | --- | --- |
| Retrieve the third item and preserve duplicates | Array | One-based position |
| Retrieve the value associated with a name or another admitted key | Hash | Key under the Hash comparison contract |
| Test membership and discard duplicates | Set | Distinct member |
| Count repetitions while retaining one representative | CountedSet | Member and occurrence count |
| Undo the most recent change first | Stack | Top |
| Insert or remove at either end | Deque | First or last |
| Hand messages to consumers and limit pending work | Queue | Next available message and operation status |
| Preserve coordinates across several dimensions | Tensor | One-based coordinate in each dimension |

A Cursor has another purpose. It holds typed rows with a schema and supports WorkAreas and Local SQL. A DataObject exposes named properties. A Json value preserves a JSON document. Each can be a better representation than a collection of loosely related values.

The source excerpts below are independent. Include `hncollection.hnh` at the top of a program that uses the symbolic options or Queue statuses. The examples use the native `:!` selector. Brackets retain their usual indexing role.

## Positions and keys

```harbour
local l_aiCounts Array := hn_NewArray(aValues = {2,0,1,0,3},ValueType = Integer)
local l_hTotals  Hash  := hn_NewHash({"Matched" => 3,"Skipped" => 2},;
                                     iTextCase = #[HN_TEXT_CASE_SENSITIVE])

? l_aiCounts[3]
? l_hTotals["Matched"]
```

The first output is 1 and the second is 3. The declaration `Array` specifies what the variable can hold. The `ValueType` supplied to the constructor restricts the values stored in that Array. Naming a variable `l_aiCounts` communicates the intended element type to a reader. It cannot impose that restriction on an untyped Array.

A Hash keeps a value for each admitted key. Choosing text-key comparison is part of creating the Hash. In a case-sensitive index, changing the spelling from `"Matched"` to `"matched"` can change the lookup. A key with a stored NULL and an absent key convey different information. Use a presence operation when the difference matters.

A common error under concurrency is to read a number by key, increment a local and write the result back. Two readers can see the same old number. For a shared numeric counter, use the Hash's combined operation.

```harbour
local l_xNewValue Any
local l_errUpdate Error

l_xNewValue,l_errUpdate := l_hTotals:!AddToValue("Matched",1)
if l_errUpdate:!IsNotNull
    ? l_errUpdate:!Message
else
    ? l_hTotals["Matched"]
endif
```

For the private Hash above, `l_xNewValue` is 4 and the lookup also yields 4. In a shared Hash another operation could take place before the second lookup. Use the returned value to report the outcome of this particular addition. A missing key produces an Error and leaves the Hash unchanged. A present NULL value propagates NULL without an Error. Initialize the counter explicitly when zero is required.

## Membership and multiplicity

```harbour
#include "hncollection.hnh"

//======================================================================================================================
function Main()
local l_aiValues    Array      := {2,0,1,0,3}
local l_setiValues  Set        := hn_NewSet(l_aiValues,ValueType = Integer,lOrdered = true)
local l_csetiValues CountedSet := hn_NewCountedSet(l_aiValues,ValueType = Integer,lOrdered = true)
local l_biZeros     BigInteger
local l_errCount    Error

? l_setiValues:!Count
? l_csetiValues:!Count
? l_csetiValues:!DistinctCount

l_biZeros,l_errCount := l_csetiValues:!CountOf(0)
if l_errCount:!IsNotNull
    ? l_errCount:!Message
else
    ? l_biZeros
endif

return NULL
//======================================================================================================================
```

The four values are **4, 5, 4 and 2**. CountedSet's `Count` is the number of occurrences. Its `DistinctCount` is the number of different members. Asking for the count of an absent admitted member yields zero and a NULL Error. A rejected input is a different outcome. Inspect the Error before interpreting the count.

The operation names are similar but their results express different facts.

| Operation | Set | CountedSet |
| --- | --- | --- |
| `Add(0)` on the original input | Returns false because 0 is already present. | Returns the new occurrence count, 3. |
| `Remove(0)` on the original input | Removes the member. | Removes one occurrence, leaving one. |
| `Contains(0)` after that removal | false | true |
| Remove all occurrences | Removing a member suffices. | `RemoveAllOccurrences(0)` reports how many were removed. |
| `Clear()` | Empties the Set. | Removes every occurrence of every member. |

`Add`, `Remove`, `Contains` and `RemoveAllOccurrences` also return an Error in the last position. `Clear()` returns the Error alone. A false Boolean with no Error often means the requested change was unnecessary.

### Building counts from an existing summary

An Array input contributes one occurrence per element. A Hash or explicit member-to-count initializer supplies **absolute counts**.

```harbour
local l_csetiLeft  CountedSet := hn_NewCountedSet({1 => 2,2 => 4},ValueType = Integer)
local l_csetiRight CountedSet := hn_NewCountedSet({2 => 6,3 => 5},ValueType = Integer)
```

The left side describes six occurrences. The right describes eleven. A zero count represents absence. Negative counts are invalid. When equivalent members appear more than once in an explicit count initializer, the last explicit count applies. To accumulate repeated input events, supply the original sequence or add each occurrence.

CountedSet uses BigInteger for counts. Both a member's count and the collection total have to fit. Expanding the collection into an Array can exhaust storage long before that numeric limit. For a frequency report, iterate distinct values and read their counts.

## Combining two collections without changing either one

The inputs above are the multiplicities used in HarbourNova’s collection tests. Treat an absent member as having count zero.

| Operation | Rule at a single member | Count of 1 | Count of 2 | Count of 3 | Total |
| --- | --- | ---: | ---: | ---: | ---: |
| Left | Input | 2 | 4 | 0 | 6 |
| Right | Input | 0 | 6 | 5 | 11 |
| Union | Larger count | 2 | 6 | 5 | 13 |
| Intersection | Smaller count | 0 | 4 | 0 | 4 |
| Left difference right | Left minus right, with a lower bound of zero | 2 | 0 | 0 | 2 |
| Symmetric difference | Absolute difference | 2 | 2 | 5 | 9 |
| Sum | Add both counts | 2 | 10 | 5 | 17 |

Use `Union` to retain the larger observed multiplicity. Use `Sum` to merge independent partitions whose occurrences all contribute. For member 2, these choices give 6 and 10. Choosing the wrong operation changes a report without producing a type error.

```harbour
local l_csetiTotal CountedSet
local l_errMerge   Error

l_csetiTotal,l_errMerge := l_csetiLeft:!Sum(l_csetiRight)
if l_errMerge:!IsNotNull
    ? l_errMerge:!Message
else
    ? l_csetiTotal:!Count
endif
```

Set supports union, intersection, difference and symmetric difference on membership. It has no occurrence sum. Both families return new collections and require compatible operands of the same kind. Match the element contract, applicable Text comparison, ordering and sharing settings. The compatibility check still matters if one operand happens to be empty.

## Ordering is part of construction

A text member raises two independent questions. Do `"WA"` and `"wa"` represent the same member? In what order should the program visit the distinct members?

```harbour
local l_csetcCodes CountedSet

l_csetcCodes := hn_NewCountedSet({"WA","wa","OR"},;
                                 iTextCase = #[HN_TEXT_CASE_INSENSITIVE],;
                                 lOrdered = true,;
                                 ValueType = Text)
```

Here the two Washington spellings contribute two occurrences to one member. The total is 3 and the distinct count is 2. The first representative supplies the spelling. Choose a case policy explicitly when Set or CountedSet can admit Text, including an unconstrained collection. Omit the text policy when the declared type excludes Text.

**Ordered means sorted by the collection's defined comparison.** It does not preserve insertion order. The ordered integer Set constructed earlier visits 0, 1, 2 and 3. When insertion order is itself important, retain a sequence. Do not rely on an incidental traversal order of an unordered collection.

## Stack and Deque

A Stack takes its initial Array from bottom to top. A Deque takes its initial Array from first to last. Neither requires elements to be removed to inspect them.

```harbour
local l_stackiHistory Stack   := hn_NewStack({10,20,30},ValueType = Integer)
local l_dequeiPending Deque   := hn_NewDeque({10,20,30},ValueType = Integer)
local l_iValue        Integer := -1
local l_lFound        Boolean
local l_errRead       Error

l_lFound,l_errRead := l_stackiHistory:!Pop(@l_iValue)
if l_errRead:!IsNotNull
    ? l_errRead:!Message
elseif l_lFound
    ? l_iValue
endif

l_lFound,l_errRead := l_dequeiPending:!RemoveFirst(@l_iValue)
if l_errRead:!IsNotNull
    ? l_errRead:!Message
elseif l_lFound
    ? l_iValue
endif
```

The Stack supplies 30 and retains 10 and 20. The Deque supplies 10 and retains 20 and 30. `@l_iValue` identifies writable storage. A successful removal also reports `true`. On a valid empty removal the operation returns `false` with a NULL Error and leaves the destination untouched. Printing the old destination without checking `l_lFound` would repeat an earlier item.

| Need | Stack | Deque |
| --- | --- | --- |
| Insert | `Push(value)` | `AddFirst(value)` or `AddLast(value)` |
| Inspect without removal | `Peek(@value)` | `PeekFirst(@value)` or `PeekLast(@value)` |
| Retrieve and remove | `Pop(@value)` | `RemoveFirst(@value)` or `RemoveLast(@value)` |
| Empty it | `Clear()` | `Clear()` |

Insertion and clearing return an Error. Inspection and removal return a Boolean and an Error. For a shared sequence, try the removal directly. A preceding `IsEmpty` observation cannot reserve the next item.

## A Queue is a channel for messages

Construct a Queue with a positive capacity. It starts empty. Each accepted send occupies one place. The next receive takes the oldest available message. A capacity of one gives a particularly useful test.

```harbour
local l_queueiValues Queue := hn_NewQueue(1,ValueType = Integer)
local l_iStatus      Integer
local l_xMessage     Any
local l_errQueue     Error

l_iStatus,l_errQueue := l_queueiValues:!Send(42,0)
if l_errQueue:!IsNotNull
    ? l_errQueue:!Message
elseif l_iStatus == #[HN_QUEUE_SEND_ACCEPTED]
    l_iStatus,l_xMessage,l_errQueue := l_queueiValues:!Receive(0)
    if l_errQueue:!IsNotNull
        ? l_errQueue:!Message
    elseif l_iStatus == #[HN_QUEUE_RECEIVE_MESSAGE]
        ? l_xMessage
    endif
endif
```

Here zero requests an immediate attempt. The excerpt handles successful transfer and reports Errors. The following sequence exercises the other normal outcomes. Start with a new capacity-one Queue, with no competing Task.

| Step | Operation | Expected status or transition | Pending |
| ---: | --- | --- | ---: |
| 1 | Receive immediately | Receive timeout | 0 |
| 2 | Send 42 | Accepted | 1 |
| 3 | Send 43 immediately | Send timeout | 1 |
| 4 | Close | Changes to closed | 1 |
| 5 | Send 44 | Closed | 1 |
| 6 | Receive | Message, with value 42 | 0 |
| 7 | Receive again | Closed | 0 |

`Close()` allows already accepted work to drain. `Abort()` discards pending messages and reports an aborted state to later operations. Both return a state-change Boolean and an Error. Repeating an operation that leaves the state unchanged can return false with a NULL Error. Inspect `GetInfo()` for a point-in-time observation of state, capacity, pending count and waiters.

**Use the receive status to recognize a message.** A permitted NULL payload is a message. A timeout, a drained closed Queue and an abort also return a NULL value position. Only the status distinguishes all four. Operational failures have their own error status and non-NULL Error.

In a single-threaded build an operation that would have to wait returns immediately. A shared Queue in a multithreaded build supports coordinated producers and consumers. A sender must still handle timeout, cancellation and shutdown. The runtime validates message eligibility and captures supported payloads for delivery. Sending an ordinary nested collection does not grant the receiver unrestricted access to the sender's mutable data.

## Traversal, copies and shared ownership

| Traversal | What changes when the loop variable is assigned |
| --- | --- |
| Hash value | The current live value can change. The traversal's keys remain fixed. |
| Stack, bottom to top | The current writable element can change. Iteration itself does not pop. |
| Deque, first to last | The current writable element can change. Iteration itself does not remove. |
| Set or CountedSet | The loop binding changes. The member stays in the collection. CountedSet visits each distinct member once. |
| Queue | Use receive operations. There is no ordinary live message enumeration. |

Keep structural changes out of a protected traversal. Using another variable that refers to the same collection does not evade the guard. For a shared collection, observe the synchronization requirements for live traversal or work from a private copy. Individual synchronized operations alone cannot protect an entire loop.

Here two Array positions refer to the same child.

```harbour
local l_aiChild Array := {17}
local l_aSource Array := {l_aiChild,l_aiChild}
local l_aOuter  Array := l_aSource:!Copy()
local l_aDeep   Array := l_aSource:!Copy(iCopyMode = #[HN_COPY_DEEP_COLLECTIONS])

l_aiChild[1] := 21
? l_aOuter[1][1]
? l_aDeep[1][1]

l_aDeep[1][1] := 35
? l_aDeep[2][1]
? l_aiChild[1]
```

The outputs are **21, 17, 35, 21**. The shallow copy gives the outer Array its own identity. The deeper copy duplicates the supported child once and preserves both references to that duplicate. It does not recursively clone arbitrary application objects or duplicate a Queue. An independent editable copy and an immutable snapshot answer different needs.

A local collection belongs to its logical execution. Explicitly shared Hash, Set, CountedSet, Stack, Deque and Queue instances have their own synchronization contracts. Sharing the outer collection does not turn every child into a shared object. For a rectangular data space, [Tensors](HarbourNova_Tensors_Developer_Article.md) describe independent copies and read-only access for that type.

## Related reading

[Multithreading, Jobs and Tasks](HarbourNova_Multithreading_Jobs_and_Tasks.md) · [Multiple return values](HarbourNova_Multiple_Returns_Developer_Overview.md) · [DataObjects](HarbourNova_DataObjects.md) · [The type system](HarbourNova_Type_System.md)
