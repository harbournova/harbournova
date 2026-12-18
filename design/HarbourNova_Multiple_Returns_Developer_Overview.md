<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Multiple return values in HarbourNova: returning related results together

**Developer overview of HN1 multiple returns and matching-target assignment — updated December 18, 2026**

> This article covers functions, application methods, saved Callables and native APIs with a fixed result list. The examples use a stock allocation service and the HN1 date parser.

An application operation often produces more than one useful answer. Allocating stock produces an allocated quantity and a backordered quantity. A lookup can produce a found/not-found indication together with the requested information. A validation operation can produce a usable value or structured information explaining why it could not produce one.

HarbourNova lets a function or method declare these related results directly. The caller receives them through **matching-target assignment**:

```harbour
l_iAllocated,l_iBackordered := SplitStock(12,7)
```

`l_iAllocated` receives the first result and `l_iBackordered` receives the second. The function runs once. Its declaration gives the count, order and types of the results. The caller accounts for every position.

The feature is useful when several values form one operation's answer but the application does not need a separate object or collection to hold that answer. Each result remains an ordinary HN value, with its own type and assignment rules.

## Choosing how an operation returns its answer

Multiple returns complement the other ways an HN API can communicate results:

| Approach | When it fits | Tradeoffs for the caller and API designer |
| --- | --- | --- |
| **Multiple return values** | A small, fixed set of related outputs that callers normally use separately. | The declaration exposes the ordered result contracts. Callers must account for every position, including unwanted results. Changing the number or order changes the interface. |
| **One Array** | A sequence, a variable number of items, or an answer that should be stored and passed around as one collection. | The Array is one result. Its element count does not become the function's result count, and matching-target assignment does not unpack it. |
| **One object** | An answer with meaningful field names, behavior, or a useful identity of its own. | The object packages the answer for later use. Its members provide names instead of requiring the caller to remember result positions. |
| **Output/reference parameters** | An interface deliberately modifies caller-owned variables, possibly combining input and output behavior. | References make that mutation part of the input contract. The caller supplies writable destinations, and the API defines when those destinations change. |

An object is often clearer for a large or evolving result. An Array remains appropriate for a list of records or measurements. Multiple returns work particularly well for a stable pair or small group of values consumed immediately after a call.

The benefit is a direct interface and explicit checks. It is not a promise that multiple returns always run faster, allocate less memory, or avoid all internal allocation. Those properties depend on the implementation and the values involved.

## A complete first example

Consider a helper that divides a requested quantity into the amount available now and the amount to backorder. This example assumes non-NULL, nonnegative quantities; its purpose is to demonstrate the result contract.

```harbour
//======================================================================================================================
function Main()
local l_iAllocated   Integer
local l_iBackordered Integer

l_iAllocated,l_iBackordered := SplitStock(iRequested = 12,iAvailable = 7)

? l_iAllocated     // 7
? l_iBackordered   // 5

return NULL
//======================================================================================================================
// Returns the allocated quantity first and the backordered quantity second.
function SplitStock(par_iRequested Integer Required,;
                    par_iAvailable Integer Required) returns (Integer,Integer)
if par_iRequested <= par_iAvailable
    return par_iRequested,0
endif

return par_iAvailable,par_iRequested-par_iAvailable
//======================================================================================================================
```

`returns (Integer,Integer)` declares exactly two result positions. Both normal return paths supply two expressions in the same order:

| Position | Meaning | Receiving variable in this call |
| --- | --- | --- |
| 1 | Quantity allocated from available stock. | `l_iAllocated` |
| 2 | Quantity still required. | `l_iBackordered` |

The variable names help readers understand the application, but the matching itself is positional. Calling the variables `l_iNow` and `l_iLater` would not change which result goes where. Naming the first receiver `l_iBackordered` would not make HN reorder the results.

`Required` means that the caller must supply the argument. It does not, by itself, express the example's non-NULL or nonnegative preconditions. Parameter contracts and application validation remain separate concerns.

The semicolon after the first parameter continues the declaration on the next line. The caller uses `iRequested` and `iAvailable` as argument names. HN removes the leading `par_` from each formal parameter name.

## Declaring a result contract

### One result or several

An ordinary function without a result annotation retains its single-result behavior. An explicitly typed single result uses `returns Type`. Two or more results use a parenthesized list:

| Declaration form | Meaning |
| --- | --- |
| `function Name(...)` | One ordinary result, without an explicit result datatype restriction. |
| `function Name(...) returns Any` | One result that may contain any supported HN value type. |
| `function Name(...) returns Text` | One result checked against the Text result contract. |
| `function Name(...) returns (Integer,Text)` | Two ordered results with separate contracts. |

HN1 supports **2 through 256 positions** in a multiple-result declaration. The upper limit is a language implementation limit, not a recommendation for API design.

The canonical single-result form has no surrounding result-list parentheses: write `returns Text`, not `returns (Text)`. An empty result list is also invalid. This feature introduces neither a zero-result tuple nor a new void-return form.

Each position can use the supported HN type constraints. For example, `Number(7,3)` describes one result even though its own type specification contains a comma. A declaration can combine constrained Number, constrained Text, Array, Error, or other supported types in different positions.

Result declarations contain types and constraints. They do not declare named result variables, supply result defaults, or return references to the callee's local variable slots.

### Any remains supported

**`Any` remains a supported datatype for both single-result and multiple-result declarations.** Use it when a result's datatype legitimately varies between calls. It can appear in one, several, or every result position, and can be mixed with more specific types in the same declaration.

For example, this application-defined helper returns either an Integer or Text in its first position, followed by a NULL Error value:

```harbour
function ReadApplicationValue(par_lUseText Boolean Required) returns (Any,Error)
if par_lUseText
    return "ready",NULL
endif

return 42,NULL
//======================================================================================================================
function DemonstrateAnyResults()
local l_xValue   Any
local l_errValue Error

l_xValue,l_errValue := ReadApplicationValue(lUseText = false)
// l_xValue holds Integer 42. l_errValue is NULL.

l_xValue,l_errValue := ReadApplicationValue(lUseText = true)
// l_xValue now holds Text "ready". l_errValue is NULL.

return NULL
```

The `Any` receiving variable preserves the actual returned value and its datatype. An `Any` result may also be NULL. Each call still returns exactly two values: `Any` describes the permitted value in one position, not a variable number of results or an automatically packed result list.

A typed receiving variable still enforces its own contract. If the first destination were declared `Integer`, receiving the Text outcome would fail the matching-target assignment before either result was written. Declaring a result as `Any` does not disable destination checks.

### The declaration is required

The function body does not implicitly define a multiple-result interface. This declaration is invalid:

```harbour
function InvalidPair()
return 10,"ready"
```

It needs an explicit `returns (Integer,Text)` clause. The same requirement applies to a wrapper that forwards several results from another function. An unannotated wrapper does not acquire a multiple-result signature from its body.

### NULL is a supplied result

NULL occupies a result position just as another value does. It neither removes that position nor shifts later results to the left.

In HN1, source-level `returns` annotations admit NULL. For example, `returns (Integer,Text)` declares two result positions, either of which may contain NULL. Each receiving variable still applies its own type and value constraints.

Here is a small lookup example. The helper recognizes one warehouse so that both outcomes are visible without requiring a database or another API:

```harbour
function DemonstrateWarehouseLookup()
local l_lFound     Boolean
local l_iAvailable Integer
local l_cWarehouse Text

l_lFound,l_iAvailable,l_cWarehouse := FindWarehouseStock(1)
// true, 7, "Main warehouse"

l_lFound,l_iAvailable,l_cWarehouse := FindWarehouseStock(99)
// false, NULL, NULL

return NULL
//======================================================================================================================
function FindWarehouseStock(par_iWarehouseId Integer Required) returns (Boolean,Integer,Text)
if par_iWarehouseId == 1
    return true,7,"Main warehouse"
endif

return false,NULL,NULL
```

The unsuccessful lookup still returns three values. The Boolean distinguishes an unsuccessful lookup from a successful lookup whose quantity happens to be zero. That meaning belongs to this helper's documented convention; HN does not automatically interpret the first result as a success flag.

The `Integer` and `Text` receivers both admit `NULL`. Keep those types when only the presence of the value varies. Use `Any` when the datatype itself can vary, as in `ReadApplicationValue()`.

Native APIs retain their documented result contracts. Multiple returns do not relax those contracts, including when a caller discards a result.

### Every normal return supplies the complete shape

Every normal completion of a multiple-result function must supply its declared number of results. Different branches can return different values, but not different result counts.

For a two-result function:

| Return form | Meaning |
| --- | --- |
| `return 7,5` | Two supplied values. |
| `return NULL,NULL` | Two supplied values, subject to the applicable contracts. |
| `return NULL` | One supplied value; it does not fill two positions. |
| Bare `return` | Does not supply the declared result list. |
| Reaching the end without a complete return | Does not supply the declared result list. |

Provable declaration and count violations are rejected during compilation. Execution still checks completion paths that cannot be proved statically, including an unproved conditional fallthrough. Missing results are never padded with NULL, and excess results are never silently dropped.

An exception is not a normal return. It follows HN's exception-handling rules and does not need to manufacture a result list.

In ordinary single-result functions and methods, HN treats a bare `return` or fallthrough as one NULL result. The application coding standard requires an explicit return on every normal path. Write `return NULL` when there is no meaningful single result. A multiple-result routine must supply the complete list.

## Receiving every position

### Exact count, explicit discards

Declare the receiving variables normally, then write a comma-separated list followed by `:=` and one top-level producer call. There are no parentheses around the receiving list and no `@` markers on its variables.

The right-hand side must be that call. This is invalid:

```harbour
l_iAllocated,l_iBackordered := 7,5
```

Matching-target assignment does not introduce general parallel assignment of arbitrary expressions.

Using the earlier `SplitStock()` function and already declared Integer variables:

| Call or assignment | Behavior |
| --- | --- |
| `l_iAllocated,l_iBackordered := SplitStock(12,7)` | Receives both values. |
| `l_iAllocated,_ := SplitStock(12,7)` | Receives 7 and discards the second value. |
| `_,l_iBackordered := SplitStock(12,7)` | Discards the first value and receives 5. |
| `_,_ := SplitStock(12,7)` | Explicitly discards both positions. |
| `SplitStock(12,7)` | A standalone call; discards the complete result list. |
| `l_iAllocated := SplitStock(12,7)` | Invalid: one target cannot receive two results. |
| `l_iAllocated,l_iBackordered,l_iExtra := SplitStock(12,7)` | Invalid: three targets cannot receive two results. |

A discard counts as a position. An empty position or an omitted trailing target is not a way to shorten the receiving list.

The exact identifier `_` is reserved for this purpose. It needs no declaration, stores no value, and can appear more than once because it has no variable identity. It cannot be declared or read as an ordinary variable, including as a catch binding. Longer identifiers in existing code, such as `_temporary` and `customer_id`, remain ordinary names. A new application local would use a name such as `l_iCustomerId`. The Text value `"_"` remains ordinary data.

This feature does not add a standalone `_ := expression` statement. Use a standalone call to ignore all of a call's results.

**Discarding does not skip computation.** The producer still executes, every result expression is evaluated as required, and every returned position is checked against its result contract. An error while producing or validating a discarded result still fails the call.

### Supported destinations

Each non-discard target must resolve to a distinct, writable ordinary HN variable. Normal visibility, ownership, and reference rules still apply.

| Destination | Supported by matching-target assignment? |
| --- | --- |
| A declared local variable or parameter. | Yes, when writable. |
| An accessible ordinary `static` or `global` variable. | Yes, under its normal scope and access rules. |
| A retained ordinary variable, including one captured by an existing closure. | Yes, while it remains a valid writable variable. |
| A reference parameter whose ultimate destination is an ordinary variable. | Yes; the ultimate variable's contract still applies. |
| An application property such as `l_oStock:p_iAvailable` or a native property such as `l_waStock:!RecordCount`. | No. |
| An indexed Array or Hash destination, such as `l_aStock[1]`. | No. |
| A WorkArea field, such as `ListOfStock->Quantity`. | No. |
| A nested or starred receiving pattern. | No. |

An explicit reference parameter must ultimately name an eligible variable. Passing an indexed entry or field through a parameter cannot make it eligible. HN1 also excludes direct references to properties.

If a result must eventually reach a property or indexed entry, first receive it into ordinary variables, then perform the required assignments explicitly. Those later assignments have their own validation and failure behavior; they do not become part of the original matching-target assignment's guarantee.

Combined declaration-and-receiving syntax is not introduced. Keep declarations separate from the receiving statement.

### Different names must identify different variables

This receiving statement is invalid:

```harbour
l_iAllocated,l_iAllocated := SplitStock(12,7)
```

The same error can occur at runtime when different names refer to one variable. The following call deliberately passes the same destination twice.

```harbour
function DemonstrateAliasedTargets()
local l_iQuantity Integer := 100

ReceiveStock(@l_iQuantity,@l_iQuantity)

return NULL
//======================================================================================================================
function ReceiveStock(@par_iAllocated   Integer Required,;
                      @par_iBackordered Integer Required)
par_iAllocated,par_iBackordered := SplitStock(12,7)

return NULL
```

The reference parameters have different names, but both identify `l_iQuantity`. The inner matching-target assignment rejects the duplication before writing either result. Without a surrounding handler, that error propagates to the caller.

Known repeated names can be rejected during compilation. Aliases that become apparent only during execution are checked then. A runtime alias error does not promise that the producer has not already executed.

Two distinct variables may nevertheless receive the same value or a reference to the same object. **The restriction concerns destination-variable identity, not equality or identity of the returned values.**

## Calls in ordinary expressions

A multiple-return call does not automatically become an Array, a tuple object, or a scalar value. HN does not silently choose its first result.

Using `SplitStock()`:

| Context | Result |
| --- | --- |
| Matching-target assignment | Receives all positions, with optional explicit discards. |
| Standalone call | Ignores all results after normal production and validation. |
| Single-target assignment | Rejected for a multiple-result call, even if the target is untyped or declared Any. |
| Arithmetic or another scalar expression | Rejected; the call supplies several results where one value is required. |
| One argument of another call | Does not expand into several arguments; a multiple-result value is invalid in that scalar argument position. |
| Complete forwarding from a declared multiple-result wrapper | Supported, subject to the wrapper's result contracts. |

Both of the following expressions are invalid because they use a two-result call where one value is required.

```harbour
l_iTotal := 10+SplitStock(12,7)
SplitStock(SplitStock(12,7),20)
```

If a scalar expression needs just one answer, make that choice explicit. This complete wrapper uses the earlier helper:

```harbour
function AllocatedQuantity(par_iRequested Integer Required,par_iAvailable Integer Required) returns Integer
local l_iAllocated Integer

l_iAllocated,_ := SplitStock(par_iRequested,par_iAvailable)

return l_iAllocated
//======================================================================================================================
function DemonstrateScalarWrapper()
local l_iCombined Integer

l_iCombined := 10+AllocatedQuantity(12,7)   // 17

return NULL
```

The wrapper returns one value, so it can participate in ordinary expressions. It still requests and validates the underlying function's complete result list.

### Returning an Array remains a single return

```harbour
function GetStockPairArray() returns Array
return {7,5}
//======================================================================================================================
function DemonstrateArrayResult()
local l_aiQuantities Array

l_aiQuantities := GetStockPairArray()   // One Array containing two elements.

return NULL
```

`l_iAllocated,l_iBackordered := GetStockPairArray()` would be a result-count mismatch. The Array's two elements are not two callable results. An Array may also occupy one position in a multiple-result contract, such as `(Array,Integer)`.

The same distinction applies to an object or WorkArea returned as one value. The number of fields, members, or records inside it does not determine the function's result count.

## Evaluation, checks, and assignment failures

### What runs, and in what order

For a normal matching-target assignment, the observable sequence is:

1. **Evaluate the call's arguments once, in source order.** Named arguments keep their written evaluation order even when that order differs from the parameter declaration. A failing argument prevents later arguments and the producer body from running.
2. **Execute the producer once.** In an explicit `return expression1,expression2,...`, evaluate the result expressions once, from left to right. An exception while evaluating one expression prevents later expressions from running.
3. **Complete the callee's return and cleanup rules.** Values are captured before required `finally` cleanup. Successful cleanup completes before final result-contract validation and delivery. Nested calls during cleanup do not replace the pending outer results.
4. **Validate the receiving assignment.** Check the complete result shape, destination validity and distinctness, and each destination's type and constraints. Prepare all permitted conversions before writing any results.
5. **Write the prepared results.** Cleanup associated with replaced values happens after all receiving writes have completed.

Compile-time checks can reject invalid code before any execution. The sequence above describes the execution obligations that remain; it does not require every possible check to be postponed until runtime.

Result-expression evaluation and result-contract validation are separate stages. A value can be computed successfully but later fail its declared return contract. Do not rely on that contract failure occurring before subsequent result expressions or required `finally` code run.

A pending return is also not a snapshot of every reachable object. Reassigning a local variable during `finally` does not replace an already captured value. Mutating an object referred to by that value remains an ordinary mutation of the shared object.

### Result contracts and receiving contracts are different checks

The function's result declaration says what it may deliver. A receiving variable says what that variable may store. Both matter.

This example deliberately chooses a destination that is too short for the returned label:

```harbour
function ReadStockStatus() returns (Integer,Text)
return 7,"available"
//======================================================================================================================
function DemonstrateReceivingFailure()
local l_iAvailable Integer             := 99
local l_cStatus    Text(MaxLength = 4) := "old"
local l_lCaught    Boolean             := false

try
    l_iAvailable,l_cStatus := ReadStockStatus()
catch l_errReceiving HNError
    l_lCaught := true
endtry

// l_lCaught is true. l_iAvailable is still 99 and l_cStatus is still "old".
return NULL
```

The producer's Text result contract accepts `"available"`. The receiving variable's four-character limit does not. The assignment therefore writes neither result: it does not update `l_iAvailable` and then discover that `l_cStatus` is invalid.

Passing a typed destination through an untyped reference parameter does not remove its real constraints. An Any result likewise cannot bypass a typed destination's checks.

### Existing conversions still apply

Multiple returns use HN's established type-specific conversion and constraint rules. They do not create general Text parsing, silent truncation, or a new numeric-conversion policy.

For example, an exact Number result can undergo the normal declared-scale rounding when received into a Number variable with a smaller scale:

```harbour
function QuotedAmount() returns (Number(7,3),Text)
return hn_NewNumber(1.235),"quoted"
//======================================================================================================================
function DemonstrateNumberReceiving()
local l_nAmount Number(5,2)
local l_cStatus Text

l_nAmount,l_cStatus := QuotedAmount()
// l_nAmount is the exact Number 1.24. l_cStatus is "quoted".

return NULL
```

`hn_NewNumber()` accepts a numeric value. Here the literal `1.235` is already an exact [Number](HarbourNova_HN1_Number_Data_Type.md). The producer preserves its three decimal places. Only the destination rounds it to two. A precision or range failure in any position prevents all receiving writes.

### The precise failure guarantee

**If the call cannot deliver valid results, or a required check fails before receiving writes, the matching-target assignment writes none of its results.**

This is a guarantee about those receiving writes. It does not restore a snapshot of the application before the statement started.

| Failure point | Effect on the receiving result writes | Other effects |
| --- | --- | --- |
| An argument expression fails. | None occur. | Earlier argument effects remain; later arguments and the producer do not run. |
| The producer or a return expression raises an exception. | None occur. | Earlier effects remain, and normal exception cleanup applies. |
| Required callee cleanup fails. | None occur. | Cleanup effects remain; the call has not delivered normal results. |
| A result or destination contract, count, or alias check fails before assignment. | None occur. | Producer effects and independent callback writes remain. |
| Cleanup of replaced values fails after assignment. | The receiving writes have already completed. | The new values remain; the cleanup error can interrupt subsequent execution. |

For example, a producer may receive `@l_iAvailable` as an input reference and change it while running. If the later receiving assignment fails, that explicit change is not undone. The same applies to changes made by callbacks, file operations, database operations, or other side effects.

Consequently, catching an exception from a matching-target statement does not always mean that every involved variable still has its earlier value. The failure stage and independent side effects matter.

The feature also does **not** promise that several variables become visible to other threads as one atomic transaction. Shared variables continue to require the application's normal synchronization. The all-or-none receiving-check guarantee should not be used as a substitute for that synchronization.

### Returned references keep their ordinary meaning

Returning an Array, object, Error, WorkArea, or another managed reference does not deep-copy its contents. Distinct receiving variables may refer to the same underlying value, just as they can after ordinary reference-valued assignments.

Pending results remain valid through nested calls and required cleanup. Discarding a result does not destroy a value that is still retained elsewhere. These lifetime guarantees allow the caller to use returned values normally; they do not introduce a public result-container object.

## Functions, methods, and forwarding

### Forwarding a complete result list

A wrapper can return the complete result list from one call:

```harbour
function AllocateFromMainWarehouse(par_iRequested Integer Required) returns (Integer,Integer)
return SplitStock(par_iRequested,7)
//======================================================================================================================
function DemonstrateForwarding()
local l_iAllocated   Integer
local l_iBackordered Integer

l_iAllocated,l_iBackordered := AllocateFromMainWarehouse(12)
// 7 and 5, forwarded from one SplitStock() invocation.

return NULL
```

The wrapper must declare its own complete result contract. Its result count must match, and the values must satisfy its contracts through the permitted checks and conversions. A wrapper may apply different compatible constraints; forwarding does not bypass its own checks.

`return Producer()` forwards the complete list. Each expression in an explicit comma-separated `return` list, however, must produce one value. A form such as `return SplitStock(12,7),0` does not splice the pair into a three-result return.

The same restriction applies to ordinary argument lists. Multiple results do not implicitly expand into several arguments.

### Methods use the same result rules

The application declares the instance method `Allocate()` and the class method `MainWarehouse()` in `StockService`. Each separate implementation repeats its full contract. Both methods forward the results of the earlier `SplitStock()` helper.

```harbour
class StockService
    public
        method Allocate(par_iRequested Integer Required,par_iAvailable Integer Required) returns (Integer,Integer)
        class method MainWarehouse(par_iRequested Integer Required) returns (Integer,Integer)
endclass
//======================================================================================================================
method StockService:Allocate(par_iRequested Integer Required,par_iAvailable Integer Required) returns (Integer,Integer)
return SplitStock(par_iRequested,par_iAvailable)
endmethod
//======================================================================================================================
class method StockService:MainWarehouse(par_iRequested Integer Required) returns (Integer,Integer)
return SplitStock(par_iRequested,7)
endmethod
//======================================================================================================================
function DemonstrateMethods()
local l_oService     StockService := StockService()
local l_fnAllocate   Callable     := @l_oService:Allocate()
local l_iAllocated   Integer
local l_iBackordered Integer

l_iAllocated,l_iBackordered := l_oService:Allocate(iAvailable = 7,iRequested = 12)
l_iAllocated,l_iBackordered := StockService:MainWarehouse(12)
l_iAllocated,l_iBackordered := l_fnAllocate:Exec(12,7)

return NULL
```

All three calls return `7` and `5`, in that order. The first call supplies named arguments in reverse order. HN drops the leading `par_` from caller-visible parameter names. Argument binding never changes result order.

Both methods are [application members](HarbourNova_HN1_Classes.md#application-and-native-members), so the caller uses `:` with the object or the class. The `@` expression saves an instance method bound to `l_oService`. Its empty parentheses are part of the reference syntax. The Callable's `:Exec(12,7)` invocation supplies the arguments and delivers the same two results.

A declaration and its implementation must agree on count, order, types and constraints. An explicit override preserves the inherited result contract. A dynamically resolved positional call checks the actual target's result shape at execution. Named arguments require a known signature.

The construction expression `StockService()` yields a single object. A constructor cannot declare a result list or return a value explicitly.

### APIs retain their declared interfaces

Native HN APIs can expose multiple results through an explicit result contract. Application code receives those results with the same matching-target syntax and checks.

Adding language support does not automatically migrate existing APIs. A single-result API remains single-result; an output-reference parameter remains part of its interface until that API is explicitly redesigned. In particular, this feature does not change `hn_SQLSelect()` into a multiple-return API. Its documented row-count and output-reference behavior remains the applicable interface; see the [Local SQL Developer Overview](HarbourNova_Local_SQL_Developer_Overview.md).

Changing an API's result count, order, or contract is an interface change. Even callers that discard a position still depend on the complete declared shape. Rebuild affected callers through the normal HN build process when that contract changes.

## Returned errors and exceptions

`Error` is a normal result type using HN's established structured error value. `HNError` remains the accepted spelling in a catch declaration. Returning an Error value does not, by itself, throw an exception, invoke unhandled-error reporting, or preserve other receiving variables.

The native properties `:!IsNull` and `:!IsNotNull` test for the presence of a value. Both are safe on `NULL` and take no parentheses. The API defines what a missing Error means.

The warehouse example treats a failed length check as a returned Error. The caller keeps the existing code until the new one passes validation.

```harbour
function WarehouseCode(par_cCode Text Required) returns Text(MaxLength = 8)
return par_cCode
//======================================================================================================================
function TryWarehouseCode(par_cCode Text Required) returns (Text,Error)
try
    return WarehouseCode(par_cCode),NULL
catch l_errValidation HNError
    return NULL,l_errValidation
endtry
//======================================================================================================================
function DemonstrateCodeValidation() returns Text
local l_cStoredCode   Text := "WH-01"
local l_cCandidate    Text
local l_errValidation Error

l_cCandidate,l_errValidation := TryWarehouseCode("WAREHOUSE-TOO-LONG")
if l_errValidation:!IsNull
    l_cStoredCode := l_cCandidate
endif

// The candidate is NULL. The validation Error leaves "WH-01" in place.
return l_cStoredCode
```

`WarehouseCode()` returns Text constrained to eight characters. The long argument cannot satisfy that result contract. `TryWarehouseCode()` explicitly catches the resulting HNError and normally returns two values: NULL and the caught Error.

With a valid argument such as `"WH-02"`, the first result is that Text and the second is NULL. The `if l_errValidation:!IsNull` branch then installs the new code. A NULL Error means success by this helper's convention.

The candidate variable is significant. If the caller wrote directly into `l_cStoredCode`, a normal failure result of `NULL,l_errValidation` would assign NULL to that variable. Returning an Error is a successful language-level return of ordinary data, even when the data reports an unsuccessful application operation.

A Boolean status can also be useful, especially when “not found,” “unchanged,” or “cancelled by the user” are ordinary application outcomes. HN does not enforce any relationship between a Boolean result, another returned value, and an Error result. Document those relationships as part of the API.

Multiple returns do not replace exceptions. A function that raises an exception and does not convert it into ordinary results follows the established exception path. Discarding an Error position does not catch such an exception. Existing `try`, `catch`, `finally`, rethrow, and primary/suppressed-error rules continue to apply.

### A native API with an Error result

The [temporal API](HarbourNova_HN1_Temporal_Data_Types_Developer_Overview.md) provides a small test case. `hn_ParseDate()` takes invariant date text and returns `(Date,Error)`. The year 2027 has 28 days in February.

| Input | First result | Second result | `l_errDate:!IsNull` | `l_errDate:!IsNotNull` |
| --- | --- | --- | --- | --- |
| `"2027-02-28"` | February 28, 2027 | `NULL` | `true` | `false` |
| `"2027-02-29"` | `NULL` | A date validation Error | `false` | `true` |

```harbour
function DisplayDate(par_cInput Text Required) returns Boolean
local l_dDate   Date
local l_errDate Error

l_dDate,l_errDate := hn_ParseDate(par_cInput)
if l_errDate:!IsNotNull
    ? l_errDate:!Message
    return false
endif

? l_dDate

return true
```

The Error occupies the second result position. Neither receiver needs `@`. For the invalid date, the call completes normally and writes both results before the `if` runs. The program reads the native `:!Message` property only when an Error exists. A thrown exception would follow the normal exception path and bypass this test.

## Boundaries to keep in mind

Matching-target assignment receives the fixed results of **one top-level call**. Nested scalar calls and ordinary argument expressions remain useful within that call. The feature does not add general parallel assignment, variable swaps, Array unpacking, nested receiving patterns, variable-length native result lists, or a public tuple/result-bundle datatype.

A saved Callable preserves the target's result contract. Saving a method changes when the caller supplies the arguments. It gives the caller no special permission to select only the first result. HN1 introduces no multiple-result CodeBlock declaration or automatic foreign-language tuple conversion here.

For an application API, document what every result position means, when it may be NULL, and which outcomes are normal returns versus exceptions. Keep small result lists stable and readable. When callers need a named, extensible value that they can retain or pass around as a unit, an object or collection remains a useful return type.

With those choices made explicitly, multiple returns let the function declaration describe the whole answer and let the receiving statement show exactly how the caller intends to use it.
