<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# The HarbourNova type system

*How a declaration follows a value through an assignment, a function call, a collection and a database result.*

**Developer overview — December 19, 2026**

Consider the literal `1.235`. It is an exact decimal Number. A function can return it with three decimal places. A receiving variable declared `Number(5,2)` stores `1.24`. An unconstrained Number can retain `1.235`. Where did the rounding happen?

```harbour
//======================================================================================================================
function Main()
local l_nFull    Number
local l_nRounded Number(5,2)

l_nFull := ReadAmount()
l_nRounded := l_nFull

? l_nFull
? l_nFull:!Scale
? l_nRounded
? l_nRounded:!Scale

return NULL
//======================================================================================================================
function ReadAmount() returns Number(7,3)
return 1.235
//======================================================================================================================
```

The scales are 3 and 2. The assignment to `l_nRounded` applies the narrower contract. The original value retains its own scale. HN uses the same distinction between the value and its destination when receiving results into properties, binding parameters and storing elements in constrained collections.

## Three questions to ask about an expression

1. **What can this location hold?** A declaration can constrain a variable, parameter, stored property, result position or collection element.
2. **Is a value available?** A location can be uninitialized, contain NULL or hold a present value.
3. **What operations are permitted?** An access path can permit modification, offer a read-only view or expose an immutable snapshot. A shared value has additional ownership rules.

A variable name helps a reader answer these questions. The compiler and runtime enforce the actual declarations, independently of the [application naming convention](HarbourNova_Application_Coding_Standard.md).

```harbour
local l_xSource Any     := 42
local l_iCount  Integer := 0

l_iCount := l_xSource
l_xSource := "42"
```

The first assignment to `l_iCount` supplies an Integer value. The final statement changes the value held in `l_xSource`. It does not change the declaration of `l_iCount` or the earlier Integer it received. A further attempt to assign the Text directly to the Integer would require a conversion. A string of digits still has the Text datatype.

Use `Any` at a boundary where different kinds of value are intentional. Once the representation is known, validate it and give the rest of the program a narrower contract. The dynamic value retains its actual datatype even when the receiving declaration imposes no particular one.

## Initialization, NULL and empty content

HN distinguishes absence from values that have useful zero or empty states. The difference is observable without converting anything to display text.

| State or input | Meaning | Useful check |
| --- | --- | --- |
| Uninitialized typed storage | No readable value has been established. | Assign according to the declaration before reading it. |
| NULL | An initialized absence where permitted. | `:!IsNull` is true. |
| `0` | Present numeric zero | `:!IsNotNull` and `:!IsZero` are true. |
| `false` | Present Boolean | The test for presence succeeds. The Boolean itself is false. |
| `""` | Present Text with no content | `:!IsEmpty` is true. |
| `{}` | Present empty Array | Contains no positions. |
| `{NULL}` | Present Array with one position | The element is NULL and the Array is nonempty. |
| JSON `null` | A node in a present Json document | Inspect the Json kind. |

For an applicable typed NULL, `:!IsEmpty` and `:!IsZero` return false. They do not convert absence to empty content or zero. Use a presence test first if the distinction affects control flow. Other native members have their own receiver rules. A NULL-aware property gives no general permission to call every method on NULL.

An uninitialized variable is different again. For example, `task static ts_iCount Integer` without an initializer does not establish a zero counter. Reading an uninitialized slot raises a diagnostic. Use `task static ts_iCount Integer := 0` when zero is the intended first value. Each logical execution has its own retained cell. An ordinary local is appropriate when each function call should start over.

### An omitted argument is a call decision

The following short function exposes the distinction without a database, external state or a configuration file.

```harbour
function LinkLimit(par_iMinimum Integer = 4) returns Integer
return par_iMinimum
```

| Expression | Result |
| --- | --- |
| `LinkLimit()` | 4, because the argument was omitted |
| `LinkLimit(0)` | 0 |
| `LinkLimit(iMinimum = 7)` | 7 |
| `LinkLimit(iMinimum = NULL)` | NULL |

An explicitly supplied NULL bypasses the default. With `par_iMinimum Integer Required` the caller has to supply an argument. It can still supply NULL. A routine requiring a present positive number needs the appropriate value check in addition to the presence of the argument.

### Supplying a fallback without losing a zero

A declaration default answers “was an argument provided?” A fallback can instead answer “did evaluating this expression produce a value?” Try these three expressions with the function above.

```harbour
? hn_GetFirstNonNull(LinkLimit(),7)
? hn_GetFirstNonNull(LinkLimit(0),7)
? hn_GetFirstNonNull(LinkLimit(NULL),7)
```

The results are **4, 0 and 7**. The first call uses its declaration default. The second supplies zero, a present value. The last supplies NULL, so the second expression provides the answer. An empty Text or a false Boolean would also win over a later fallback.

`hn_GetFirstNonNull()` is a compiler intrinsic. Supply one or more positional expressions. It evaluates them from left to right and stops at the first non-NULL value. If all are NULL the result is NULL. A later expression that changes a variable, reads a file or raises an Error will never run when an earlier expression supplies the result. Keep a required side effect in a separate statement.

## Choosing the numeric domain

| Type | Range or representation | Typical boundary |
| --- | --- | --- |
| SmallInteger | Signed 16-bit, −32,768 through 32,767 | A field with a known small range |
| Integer | Signed 32-bit, −2,147,483,648 through 2,147,483,647 | Ordinals, bounded counts, status codes |
| BigInteger | Signed 64-bit, −9,223,372,036,854,775,808 through 9,223,372,036,854,775,807 | File byte counts and large collection counts |
| Number | Exact decimal values with retained scale | Quantities, rates, money calculations and database numeric columns |
| Float | Binary64 floating point | An explicitly approximate calculation or binary floating-point interface |

The fixed-integer names have the same widths on supported platforms. BigInteger has a finite range. Select an exact Number when the required decimal capacity exceeds a fixed integer. Number can hold up to 131,072 integer digits and 16,383 fractional places within its unconstrained domain. Declaration limits and operation-specific scale rules are separate.

`Number(5,2)` allows three integer digits and two fractional positions. Apply the destination rounding rule before checking whether the result fits.

| Supplied Number | Candidate at scale 2 | Result |
| --- | ---: | --- |
| `12.344` | `12.34` | Fits |
| `12.345` | `12.35` | Halfway rounds away from zero |
| `-12.345` | `-12.35` | Same rule for negative values |
| `999.995` | `1000.00` | Exceeds the three integer positions |

A failed checked store leaves the previous value of that destination intact. The ability to represent the source exactly cannot guarantee that a particular destination accepts it.

A decimal point can change the arithmetic domain. Fixed-integer division discards the fractional portion. `1.0/8.0` yields the exact decimal `0.125`. A recurring result such as one third requires a finite result scale. Use an explicit conversion when crossing into or out of Float. See [Number](HarbourNova_Number_Data_Type.md) for the conversion choices and the distinction between `1.20 == 1.200` and `1.20 === 1.200`.

## Text and binary values

```harbour
local l_cCode    Text(ASCII,MaxLength = 2) := "BE"
local l_cCaption Text(UTF8,MaxLength = 12)
local l_rBody    Raw(MaxLength = 4096)
```

`Text` carries Unicode content. ASCII constrains its characters. `UTF8`, `UTF16` and `UTF32` identify encodings. Text length normally counts TextChars, while a separate storage limit counts encoded bytes. Raw counts bytes. A field that accepts two characters can require more than two bytes.

A `TextChar` identifies an extended grapheme cluster. A `CodePoint` refers to an individual code point. An accented letter can be one cluster with two scalar values. Use the unit named by the API, particularly for search positions and lengths. [Text, Unicode and binary data](HarbourNova_Text_Unicode_and_Binary_Data.md) gives exact byte sequences and boundary tests.

A UUID has its own identity type. Its printed spelling is a representation. The same reasoning applies to a bit string stored at a specified bit length. A byte buffer alone cannot express how many trailing bits are significant. The Cursor mapping distinguishes fixed and varying bit strings.

## Six questions about time

| Question | Datatype | Information retained |
| --- | --- | --- |
| Which calendar day? | Date | Year, month and day |
| What time of day? | Time | Clock components and fractional seconds |
| Which local date and clock reading? | Timestamp | A calendar reading without resolution to an instant |
| Which instant? | TimestampTZ | A resolved instant with recorded offset and applicable context |
| How much elapsed time? | Duration | An elapsed amount |
| Which calendar-relative change? | Interval | Calendar components as well as the applicable time component |

A timestamp with a recorded offset and a timestamp without one cannot always be interchanged. A local clock reading can occur twice on a day when the offset changes. Adding one calendar month and adding 30 elapsed days also answer different questions. The [temporal article](HarbourNova_Temporal_Data_Types_Developer_Overview.md) covers input, rounding and the permitted arithmetic.

## A container and its contents

```harbour
local l_aiValues Array := {1,2,3}
local l_aiTyped  Array := hn_NewArray(aValues = {1,2,3},ValueType = Integer)
```

Both variables hold Arrays. Only the second constructor specifies that the collection's elements are Integers. A local's element prefix does not retroactively constrain an Array created by another function. Passing the Array to a function with an Array parameter checks the container contract at that boundary. Inspect the receiving API's element requirements as well.

| Representation | Contract to pay attention to |
| --- | --- |
| Hash | Key identity, Text comparison, value restrictions and mutability |
| Set and CountedSet | Member type, equality, ordering and whether multiplicity matters |
| Stack and Deque | Element type and the ends exposed for removal |
| Queue | Positive capacity, permitted message values and sharing |
| Tensor | Shape, rank and optional homogeneous cell contract |
| Json | Document kind, editing rights and snapshot or view semantics |
| Cursor and WorkArea | Typed fields on the dataset, independent position and order on the view |

A variable declared `Object` can hold a class instance under the applicable contract. Naming a specific class narrows the receiver and makes more member checking possible before execution. A DataObject provides a system-class identity with a data-dependent set of properties. Two DataObjects can have different fields even when their runtime class names match.

## Properties, methods and references

```harbour
? l_oLine:p_nAmount:!Abs():!Scale
```

Read that expression from left to right. The application defines `p_nAmount`. The Number's native method `Abs()` returns a Number. Its native `Scale` property observes the result. The expression assumes a present receiver and a suitable amount. The member namespace is chosen at each step by `:` or `:!`.

An ordinary value parameter and an explicit reference parameter confer different rights. A function can receive a reference to a mutable collection as an ordinary argument and edit permitted contents. Replacing the caller's variable itself requires a writable reference.

```harbour
function ResetCount(@par_iCount Integer Required)
par_iCount := 0

return NULL
```

Call it with `ResetCount(@l_iCount)`. The declaration and call both show the intent. The underlying destination retains its own restrictions. References cannot be used to smuggle an invalid value into a constrained slot.

A Callable obtained through `@ResetCount()` is a reference to the function. The parentheses in that expression do not invoke it. A CodeBlock represents an executable block with its own capture rules. The `@` on a variable and the `@` on a function reference have different roles.

## Parameter names and result contracts

In an application declaration such as `par_iMinimum Integer = 4` the external name is normally `iMinimum`. An explicit external name can keep an established interface stable. The declaration `par_iMinimum Integer [iLimit] Required` exposes `iLimit`. Positional arguments come first. Named arguments bind by identity, while supplied expressions retain their written evaluation order.

A result list assigns a type to each position.

```harbour
function MeasureAmount(par_nAmount Number Required) returns (Number(7,3),Boolean)
if par_nAmount:!IsNull
    return NULL,false
endif

return par_nAmount,true
```

Receive both positions with `l_nAmount,l_lPresent := MeasureAmount(1.235)`. Use `_,l_lPresent` when only the flag is needed. Discarding the amount still requires the producer to satisfy its first result contract. The receiver can impose a further precision check. The [multiple returns article](HarbourNova_Multiple_Returns_Developer_Overview.md) explains how those checks interact with writes.

A compiler can reject a known arity mismatch, an unknown named parameter on a resolved signature or a known incompatible member. A value obtained through `Any`, an external result or a dynamic call may need checking at execution. A declared contract still applies when the answer becomes known later.

## Keeping values meaningful across a Cursor boundary

A field code is metadata for a storage contract. The source declaration uses a datatype name. The following selection shows how the two relate in HN's Cursor registry.

| Cursor codes | HN value | What to preserve |
| --- | --- | --- |
| `L` | Boolean | False and NULL |
| `IS`, `I`, `IB` | SmallInteger, Integer, BigInteger | Width and range |
| `N`, `F` | Number, Float | Decimal scale versus binary approximation |
| `C`, `CV`, `M` | Text | Fixed, varying or long text field semantics |
| `B`, `BV`, `R` | Raw | Exact bytes and length rules |
| `BS`, `BSV` | BitString, BitStringVarying | Bit length |
| `D`, `TM`, `DT`, `DTZ` | Date, Time, Timestamp, TimestampTZ | Calendar, clock and instant semantics |
| `DUR`, `ITV` | Duration, Interval | Elapsed or calendar-relative semantics |
| `UUI` | UUID | Typed identifier |
| `JS`, `JSB` | Json | Field representation and document semantics |

The registry covers more cases than any particular reader, SQL operator or backend adapter. Storage support alone does not promise comparison, grouping, sorting or round-trip support. For example, JS and JSB can deliver the same native Json datatype while retaining different representation requirements on the field. Converting to Text too early hides the distinction.

## Read-only access and stable values

Two variables can refer to the same mutable document. A read-only view refuses writes through that reference while reflecting edits through the original. An immutable snapshot retains the captured content. With Json, `:!AsReadOnly()` and `:!AsConst()` expose that difference directly. A working copy is appropriate when the recipient needs to edit independently.

The same review applies at a Task boundary. Ask which contract governs the transfer. An immutable capture, a shared collection and a resource control have different rules even if the caller stores each in an `Any` variable. Use the narrowest representation that preserves the facts the next operation needs.

## Related reading

[Native collections](HarbourNova_Native_Collections.md) · [DataObjects](HarbourNova_DataObjects.md) · [Classes](HarbourNova_Classes.md) · [Local SQL](HarbourNova_Local_SQL_Developer_Overview.md) · [Multithreading](HarbourNova_Multithreading_Jobs_and_Tasks.md)
