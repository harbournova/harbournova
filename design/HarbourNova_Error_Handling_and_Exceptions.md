<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Error handling and exceptions in HarbourNova

*Reading a returned Error, preserving an exception and finding the original failure after cleanup.*

**Developer overview — December 19, 2026**

February 2027 has 28 days. What happens when an application asks HarbourNova to parse `"2027-02-29"`?

```harbour
local l_dValue   Date
local l_errParse Error

l_dValue,l_errParse := hn_ParseDate("2027-02-29")
if l_errParse:!IsNotNull
    ? l_errParse:!Message
else
    ? l_dValue
endif
```

The call completes normally. It places NULL in the Date position and an Error in the second position. A surrounding `catch` would have nothing to catch for this particular failure. Change the input to `"2028-02-29"` and the same call supplies a valid Date and a NULL Error.

HN uses one structured Error model across several delivery mechanisms. **First find out how the operation reports a problem. Then decide which conditions the caller can handle.** A return contract tells you where to look. An Error tells you what happened.

## Four common result contracts

| Operation | Normal outcome to check | How to recognize a problem |
| --- | --- | --- |
| Parse a Date or Json document | Typed value and Error | Inspect the Error position before using the value. |
| Pop a Stack | Found flag, Error and a writable destination | An empty Stack yields false and a NULL Error. An unsuccessful removal leaves the destination unchanged under the Stack contract. |
| Receive from a Queue | Status, message and Error | A timeout, a closed Queue and a message containing NULL are distinct outcomes. Check the status. |
| Execute a Local SQL selection | Row count with a receiving variable | Zero is a successful empty query. On `-1` read `hn_SQLLastError()` before another SQL operation. |

An invalid call, a runtime contract violation or an exception raised by a callee can follow the exception path. A function that returns an Error for one condition can still raise an exception for another. For example, malformed input Text and a call with an argument that cannot satisfy the function's declared contract enter different checks.

## Giving a routine a useful contract

The following function adds a rule to date parsing. A missing revision date is invalid for this operation. An invalid calendar date should preserve the parser's own diagnostic. The program deliberately tests both and then checks a leap day.

```harbour
//======================================================================================================================
function Main()
local l_cInput   Text
local l_dDate    Date
local l_errCheck Error

for each l_cInput in {NULL,"2027-02-29","2028-02-29"}
    l_dDate,l_errCheck := ReadRevisionDate(l_cInput)
    if l_errCheck:!IsNotNull
        ? l_errCheck:!RoutineName
        ? l_errCheck:!ErrorNo
        ? l_errCheck:!Message
    else
        ? l_dDate
    endif
endfor

return NULL
//======================================================================================================================
// A missing argument is a call error. A supplied NULL is an application condition.
// Return the validated Date and a NULL Error, or NULL and the responsible Error.
function ReadRevisionDate(par_cInput Text Required) returns (Date,Error)
local l_dDate    Date
local l_errParse Error

if par_cInput:!IsNull
    return NULL,hn_NewError("ReadRevisionDate",1,"A revision date is required.")
endif

l_dDate,l_errParse := hn_ParseDate(par_cInput)

return l_dDate,l_errParse
//======================================================================================================================
```

The first iteration constructs an application Error numbered 1 in `ReadRevisionDate`. The second forwards the parser's original Error. The third returns a Date. The caller can use a common interface while retaining the original owner of each condition.

`Required` means the caller must supply the argument. An explicit NULL satisfies that requirement and reaches the body. Omitting the argument altogether violates the call contract. This distinction lets an importer report a missing field separately from an incorrectly written application call.

## Recognizing a condition across occurrences

A number such as 1 has no universal meaning across HN APIs and applications. The owning routine matters. Use the native fields together.

| `:!Kind` | Condition identity | Meaning of the number |
| --- | --- | --- |
| `HN_ERROR_KIND_API` | Kind, qualified `RoutineName` and `ErrorNo` | Local to the HN operation |
| `HN_ERROR_KIND_CUSTOM` | Kind, qualified `RoutineName` and `ErrorNo` | Local to the application or library routine |
| `HN_ERROR_KIND_RUNTIME` | Kind and `ErrorNo` | Runtime-wide, with NULL routine identity |

A custom routine can give its own condition 1 a precise meaning without coordinating a number range with every package. Preserve that meaning when the routine evolves. A change in `InterfaceRevision` gives additional context and does not authorize reuse of an old number for a different condition.

`Message` and `Details` help a person understand the failure. Branching on their spelling would make behavior depend on wording. `Status`, `DiagnosticId`, `Subsystem` and `OsCode` can provide further information when supplied. They do not replace the condition identity.

Two calls with the same invalid date can produce **two occurrences of the same condition**. `ErrorInstanceId` identifies a particular occurrence when available. A reference retained by the caller and the same Error rethrown by a handler refer to that occurrence. `TimestampUtc` records when it was created. Use the condition to choose a remedy and the occurrence to correlate reports.

## Catching and propagating an exception

HN recognizes `try`, `catch`, `finally`, `throw` and `endtry` in the language. The catch binding has an explicit name followed by `HNError`. Elsewhere, use `Error` as the ordinary datatype. The handler receives a non-NULL Error with the available failure context already captured.

This negative test is derived from the public Error interface checks. The constructor requires a positive error number. An `Any` variable deliberately supplies an invalid number at execution time.

```harbour
local l_xCode     Any     := 0
local l_errSaved  Error   := hn_NewError("ReadRevisionDate",1,"Missing date")
local l_errCaught Error

try
    try
        l_errSaved := hn_NewError("ReadRevisionDate",l_xCode,"Invalid date")
    catch l_errInner HNError
        l_errCaught := l_errInner
        throw
    endtry
catch l_errOuter HNError
    ? l_errOuter:!RoutineName
    ? l_errOuter:!ErrorInstanceId == l_errCaught:!ErrorInstanceId
    ? l_errSaved:!Message
endtry
```

The failed constructor call belongs to `hn_NewError` itself. The inner handler saves a reference and rethrows. The outer handler receives that same occurrence. The earlier Error still says `"Missing date"` because the replacement never completed. A failed attempt to construct an application Error can therefore produce an API Error.

The bare `throw` belongs inside the handler. It preserves the origin and the captured stack. Creating a new Error with the same message would produce a new occurrence. The example uses only the supported rethrow form.

There are three useful block arrangements.

- Use `try … catch … endtry` when a handler can resolve the problem or propagate it after recording context.
- Use `try … finally … endtry` when the only duty here is cleanup.
- Use `try … catch … finally … endtry` when the scope has both duties. The catch variable belongs to its clause. Save a reference outside the clause if a later step needs it.

A catch that completes normally handles the exception. A logging-only handler should rethrow when the caller still needs to know the operation failed.

## Cleanup and a second failure

A `finally` clause runs on normal completion and structured transfers such as `return`, `exit` and `loop`, as well as when an exception unwinds through the scope. With a pending return, the result expressions have already been evaluated. Reassigning a scalar local during cleanup cannot rewrite the captured result. Changing an object reachable through a returned reference can still affect its contents.

The following test uses two independently invalid constructor calls to exercise the case where cleanup fails while another Error is travelling outward.

```harbour
local l_xCode      Any     := 0
local l_errUnused  Error
local l_hSecondary Hash
local l_aErrors    Array
local l_errCleanup Error

try
    try
        l_errUnused := hn_NewError("ReadInput",l_xCode,"First failure")
    finally
        l_errUnused := hn_NewError("ReleaseInput",l_xCode,"Cleanup failure")
    endtry
catch l_errPrimary HNError
    ? l_errPrimary:!Message
    l_hSecondary := l_errPrimary:!Suppressed
    l_aErrors := l_hSecondary["Errors"]
    if l_aErrors:!IsNotNull
        for each l_errCleanup in l_aErrors
            ? l_errCleanup:!Message
        endfor
    endif
endtry
```

The original failure remains primary. The cleanup failure appears under `Suppressed`. Both failed calls violate the same constructor rule, so their messages can even be identical. Compare the recorded source lines and occurrence identifiers when distinguishing them. `CaptureState` and `OmittedCount` report the completeness of the secondary list. An unavailable list is different from a complete, empty list.

If only the cleanup fails, that failure has to be handled in its own right. A pending successful return is no guarantee that the caller will receive values.

## Creating a new Error with a cause

Sometimes the outer operation has a condition of its own. An invalid calendar date can make an entire revision record unusable. A caller responsible for records may need the record number and the original date diagnostic together.

```harbour
local l_dDate     Date
local l_errParse  Error
local l_errRecord Error

l_dDate,l_errParse := hn_ParseDate("2027-02-29")
if l_errParse:!IsNotNull
    l_errRecord := hn_NewError("ReadRevisionRecord",2,"Revision date rejected",;
                               cDetails = "Field RevisionDate",;
                               xCargo = {"RevisionDate",17},;
                               errCause = l_errParse,;
                               lSnapshotCargo = true)
    ? l_errRecord:!Message
    ? l_errRecord:!Cause:!Message
endif
```

The record Error has its own identity. Its `Cause` preserves the earlier parser occurrence. `Suppressed` answers a separate question about additional failures during cleanup. Do not add a wrapper at every function boundary. Forwarding the original Error is sufficient when the outer operation has nothing useful to add.

### Choosing live or captured Cargo

`Cargo` carries optional application data. Its ordinary ownership rules matter when the same buffer is reused. This is the difference exercised by HN's Error tests.

```harbour
local l_aiRow     Array := {17}
local l_aContext  Array := {l_aiRow,l_aiRow}
local l_errLive   Error
local l_errSaved  Error

l_errLive := hn_NewError("ReadRevisionRecord",3,"Live context",xCargo = l_aContext)
l_errSaved := hn_NewError("ReadRevisionRecord",4,"Captured context",;
                          xCargo = l_aContext,lSnapshotCargo = true)

l_aiRow[1] := 99

? l_errLive:!Cargo[1][1]
? l_errSaved:!Cargo[1][1]
```

The values are 99 and 17. Ordinary Cargo can refer to the original collection. `lSnapshotCargo = true` requests an independent immutable capture of supported data at construction. It preserves the earlier value even if the caller edits or releases its own collection. A cyclic input or an unsupported resource can make strict capture fail. Keep diagnostic Cargo small and use values with a known capture contract.

## Reading the captured evidence

Start at the failure location. Move outward through the call stack, then examine the application context and related failures.

| Information | How to use it |
| --- | --- |
| `SourceRoutine`, `SourceFile`, `SourceLineNumber`, `SourceColumnNumber` | Locate the recorded source position. Line and column start at one. The column uses TextChar positions. |
| `SourceText` | Read the captured line when the build permits it. Avoid assuming the file on disk still matches. |
| `CallStack` | The immediate frame comes first, followed by callers. Available frame fields include `FunctionName`, `SourceFile` and `LineNumber`. |
| `AppContextInfoStack` | Read developer-supplied context from the outermost entry toward the current operation. |
| `CallStackCaptureState` and `CallStackOmittedCount` | Distinguish complete, truncated and unavailable evidence. An unknown omission count can be NULL. |
| `Arguments` and `TruncatedTextFields` | Inspect the supplied argument descriptions and which diagnostic Text fields were shortened. |
| `Recoverability` | Check the supplied recovery information. Severity alone cannot determine whether an operation is safe to retry. |

The routine that owns a numbered condition need not be the routine at the top of a captured stack. The first identifies the interface. The second helps locate the occurrence. `:!ToText()` and `:!ToJson()` provide reporting forms. Review payloads and paths before exposing diagnostic reports outside the application.

## Across a Task boundary

A Task's run record separates execution status from the function's declared return list. A failed execution does not publish a partial list. A wait can deliver the original failure into the owner's exception-handling scope. A result query provides an observation of the run.

With a Batch that collects individual failures, check each row before using its business results. With cancellation of remaining Jobs, distinguish the original failed Job from siblings cancelled during cleanup. The two cases call for different investigation.

Before retrying any failed operation, establish which effects have already taken place. An exception can unwind control flow. It cannot undo an earlier file write or commit. Even a multiple-target assignment has distinct evaluation, validation and assignment stages. The [multiple returns article](HarbourNova_Multiple_Returns_Developer_Overview.md) describes the guarantees at each stage.

## Related reading

[Multithreading](HarbourNova_Multithreading_Jobs_and_Tasks.md) · [Temporal values](HarbourNova_Temporal_Data_Types_Developer_Overview.md) · [Native collections](HarbourNova_Native_Collections.md) · [HNB debugging](HarbourNova_HNB_Modules_and_Compilation_Options.md)
