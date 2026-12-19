<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Multithreading, Jobs and Tasks in HarbourNova

*Starting work, limiting concurrency, transferring data and finding out what actually finished.*

**Developer overview — December 19, 2026**

What should a program receive from a function that finishes on another thread? It needs more than the function's return value. The function may still be waiting to start. It may have returned NULL successfully. The caller may have stopped waiting. A failure may have occurred in a child operation while the parent was cleaning up.

HarbourNova represents an execution explicitly. The application keeps a **run** and can ask about its state, wait for completion and examine the outcome. The runtime manages the threads that carry out the work. An application can organize its work around functions and their results without making an operating-system thread identifier part of its data model.

## The units of work

| Term | Meaning in HN |
| --- | --- |
| Callable | A reference to the function or method that will do the work. |
| Task definition | The identified implementation that can be submitted for execution. |
| Task Run | One admitted execution with its own identity, owner, progress, status and outcome. |
| Job | A description of a requested operation in a Batch, including its name, Callable and inputs. |
| Batch Run | One group of submitted Jobs, with a concurrency limit, failure policy and ordered results. |
| Worker | A runtime execution resource. The program need not create one per Job. |

Two calls of the same function can share a definition and have different arguments, names, start times, failures and results. A Job that never reaches admission can still have a reporting position in its Batch. It has no individual run to inspect.

## A first Task with two results

The following program splits the work of counting qualifying entries from the work of displaying the result. The input comes from the link-count exercise in the [Application Coding Standard](HarbourNova_Application_Coding_Standard.md). With five integers the sequential calculation is cheaper. That makes this a useful correctness test, with a known answer and no scheduling-dependent output.

Use a multithreaded target with Task entry metadata for the worker function. The build supplies the definition identity. A name string alone cannot turn an arbitrary piece of code into a Task entry.

```harbour
#include "hnconcurrency.hnh"

//======================================================================================================================
function Main()
local l_aiCounts Array := {6,0,3,2,4}
local l_oRun     HNTaskRun
local l_hWait    Hash
local l_hResult  Hash
local l_aValues  Array

if !hn_HasMultithreadingSupport()
    ? "Select a multithreaded target."
    return NULL
endif

try
    l_oRun := hn_StartTask(@CountLinks(),{l_aiCounts,4},"Count links")
    l_aiCounts[1] := 900

    l_hWait := hn_WaitTask(l_oRun)
    if l_hWait["AllSucceeded"]
        l_hResult := hn_GetTaskResult(l_oRun)
        l_aValues := l_hResult["ReturnValues"]
        ? l_aValues[1]
        ? l_aValues[2]
    else
        ? "The operation did not succeed."
    endif
catch l_errFailure HNError
    ? l_errFailure:!Message
    throw
endtry

return NULL
//======================================================================================================================
function CountLinks(par_aiCounts Array Required,;
                    par_iMinimum Integer Required) returns (Integer,Integer)
local l_iMatches Integer := 0
local l_iTotal   Integer := 0
local l_iCount   Integer

for each l_iCount in par_aiCounts
    if l_iCount >= par_iMinimum
        l_iMatches++
        l_iTotal += l_iCount
    endif
endfor

return l_iMatches,l_iTotal
//======================================================================================================================
```

The successful output is **2 and 10**. The Task uses the captured values 6 and 4. The parent's edit to 900 changes its own Array. If the calculation ever reports 904, the worker saw the wrong version of the input. This check works even when the worker starts after the parent's assignment.

Read the start call from the inside out. `@CountLinks()` obtains a Callable. The Array `{l_aiCounts,4}` supplies two arguments, the first of which is itself an Array. The outer call creates the run. Writing `CountLinks(l_aiCounts,4)` directly would invoke the function in the current execution.

## Waiting and observing

`hn_StartTask()` returns an `HNTaskRun`. Keep that control for as long as the application needs to wait, request cancellation or inspect the result. A Task name helps a person find the work. It is not a substitute for the control.

| Call | Question |
| --- | --- |
| `hn_GetTaskInfo(l_oRun)` | What is the current state, lineage and progress? |
| `hn_GetTaskResult(l_oRun)` | What outcome is available now? |
| `hn_WaitTask(l_oRun,0)` | Has the work finished at this observation point? |
| `hn_WaitTask(l_oRun,0.25)` | Can the caller wait up to a quarter of a second? |
| `hn_WaitTask(l_oRun)` | Wait through completion, subject to cancellation and failure handling. |

A result query does not wait. A returned record describes a point in time. Editing the Hash never reconfigures the execution. Request another record to see a later state.

```harbour
l_hWait := hn_WaitTask(l_oRun,0)

if l_hWait["WaitStatus"] == #[HN_WAIT_TIMEOUT]
    ? "Still pending"
elseif l_hWait["AllSucceeded"]
    ? "Results available"
else
    ? "Finished without a successful result"
endif
```

This fragment belongs inside the caller's error-handling scope. Waiting can propagate an unhandled worker Error. A timeout means the caller reached a waiting limit. The Task still belongs to its owner. A program that observes a timeout must retain the run and decide what to do next.

**Completion and success answer different questions.** A cancelled run can be finished. A run that has returned from its function can still be completing. Result validation, cleanup and required completion of owned children take place before the final success becomes visible.

## Interpreting the result record

Job and Task status symbols are defined by `hnconcurrency.hnh`. Queued, running and completing describe unfinished work. Succeeded, failed and cancelled are terminal outcomes. Inspect `Status` and `HasReturnValues` before dereferencing `ReturnValues`.

| Worker outcome | `HasReturnValues` | `ReturnValues` |
| --- | --- | --- |
| `return 42` | true | `{42}` |
| `return NULL` | true | `{NULL}` |
| `return 2,10` | true | `{2,10}` |
| `return {2,10}` | true | `{{2,10}}` |
| `return {}` | true | `{{}}` |
| Unfinished, failed or cancelled | false | NULL |

A successful run publishes one immutable ordered Array containing the complete fixed result list. An Array that is itself a single result occupies one position. There is no partial successful prefix when the last result fails validation.

A function can also return an Error as part of an approved result contract. An ordinary returned Error and an exception escaping the Task take different paths. Check the worker's documented result positions as well as the execution outcome. See [Error handling](HarbourNova_Error_Handling_and_Exceptions.md) for that distinction.

## Running several Jobs with one limit

The same `CountLinks` function can check two independent parts of the input. Split after the second position. The first partition contributes one match and six links. The second contributes one match and four links. The parent can verify the combined result against the original calculation.

This excerpt goes in a multithreaded caller with `hnconcurrency.hnh` and `hncollection.hnh` included. Each descriptor is a separate writable Hash. The keys shown are interface names, so preserve their spelling.

```harbour
local l_ahJobs    Array
local l_hLeft     Hash
local l_hRight    Hash
local l_hSummary  Hash
local l_hJob      Hash
local l_iMatches  Integer := 0
local l_iTotal    Integer := 0

l_hLeft := hn_NewHash({"Name" => "First two",;
                       "Function" => @CountLinks(),;
                       "Parameters" => {{6,0},4}},;
                      iTextCase = #[HN_TEXT_CASE_SENSITIVE])

l_hRight := hn_NewHash({"Name" => "Last three",;
                        "Function" => @CountLinks(),;
                        "Parameters" => {{3,2,4},4}},;
                       iTextCase = #[HN_TEXT_CASE_SENSITIVE])

l_ahJobs := {l_hLeft,l_hRight}
l_hSummary := hn_RunJobs(l_ahJobs,2,#[HN_JOB_FAILURE_COLLECT_ALL])

if l_hSummary["AllSucceeded"]
    for each l_hJob in l_ahJobs
        l_iMatches += l_hJob["ReturnValues"][1]
        l_iTotal += l_hJob["ReturnValues"][2]
    endfor
    ? l_iMatches
    ? l_iTotal
else
    for each l_hJob in l_ahJobs
        ? l_hJob["Name"]
        ? l_hJob["Status"]
    endfor
endif
```

`hn_RunJobs()` waits and publishes the outcomes into the original descriptor Hashes. A second reference to one of those Hashes observes the publication. A descriptor may also specify `MaxRunSeconds`. The runtime captures the description and its position at submission.

Use a distinct name for each member of the Batch. A Task or Job name contains 1 through 1,024 Unicode scalar values. It cannot start or end with whitespace, or contain a tab, carriage return or line feed. Internal spaces are significant. Both duplicate detection and named cancellation use exact, case-sensitive matching. Keep the original name when offering a Cancel button.

The second argument, `iMaxConcurrentTasks`, limits active work in this Batch. One is useful for a deterministic sequential comparison. Two makes up to two Jobs eligible to run concurrently. Zero requests capacity up to the number submitted, subject to the enclosing and runtime limits. A higher number cannot create more database connections, more independent work or more processor capacity.

Run the calculation with limits one and two. In both cases the result rows correspond to the original descriptors. Their order does not depend on which worker completed first. This also gives the parent a stable order in which to combine results where order matters.

### When the caller has other work to do

Use fresh descriptors from the preceding construction and replace the blocking call with the following sequence.

```harbour
local l_oBatch    HNBatchRun
local l_hWait     Hash
local l_ahResults Array
local l_hSummary  Hash

l_oBatch := hn_StartJobs(l_ahJobs,2,#[HN_JOB_FAILURE_COLLECT_ALL])

l_hSummary := hn_GetJobSummary(l_oBatch)
l_ahResults := hn_GetJobResults(l_oBatch)

l_hWait := hn_WaitJobs(l_oBatch)
if l_hWait["AllFinished"]
    l_ahResults := hn_GetJobResults(l_oBatch)
    l_hSummary := hn_GetJobSummary(l_oBatch)
endif
```

`hn_StartJobs()` returns an `HNBatchRun`. This path leaves the input descriptors alone. Use the returned result Array for inspection. The first observation can include unfinished rows or already completed work. The last observation follows completion. Editing the first Array cannot affect the second one.

Validate names, Callable signatures, arguments and destination access before submitting work. A description rejected before acceptance differs from a later inability to admit another member after earlier work has started. On a submission or output failure, do not resubmit an entire Batch blindly. An external write may already have taken effect.

## Failure policy and cancellation

| Policy | On a qualifying unhandled Job failure |
| --- | --- |
| `HN_JOB_FAILURE_CANCEL_REMAINING` | The default requests cancellation of unfinished siblings and respects required cleanup before reporting failure. |
| `HN_JOB_FAILURE_COLLECT_ALL` | Records eligible individual failures and permits independent Jobs to continue. Inspect every outcome. |

Collecting failures does not suppress infrastructure errors, cancel an owner's obligations or roll back completed changes. A failed Task can propagate the original Error when its owner waits. Querying a result from another observer does not discharge the owner's responsibility.

There are three different time controls.

1. **Waiting limit.** The caller decides how long to wait this time. Zero is an immediate observation.
2. **Execution allowance.** `nMaxRunSeconds` starts when the Callable actually begins executing. A zero allowance adds no local deadline. An inherited deadline can still apply.
3. **Cancellation.** `hn_RequestJobCancellation()` makes a cooperative request. The target can already be finished, and an accepted request still needs time to take effect.

For one Task use `hn_RequestJobCancellation(l_oRun)`. For a whole Batch pass `l_oBatch`. To address one member use `hn_RequestJobCancellation(l_oBatch,cTaskName = "Last three")`. A name selector belongs to a Batch. The Boolean reports the request outcome. Wait for actual completion before disposing of resources the worker needs.

A deadline includes supported waits inside the operation. Cleanup can extend beyond the nominal deadline. A time limit cannot turn a series of external changes into a transaction.

## What crosses the Task boundary

| Submitted input | Meaning for the worker |
| --- | --- |
| Admitted scalar | Receives its value. |
| Supported Array or local collection graph | Receives an independent immutable representation of the supported input. |
| Explicitly shared Hash, Set, CountedSet, Stack or Deque | Refers to the same synchronized collection, subject to its access rules. |
| Shared Queue | Uses the same communication resource. Its messages have a separate capture contract. |
| Supported run control | Observes the existing run under its ownership rules. |
| Arbitrary object, borrowed reference or native resource without a transport contract | Submission is rejected. |

A bound method carries a receiver. The receiver has to qualify for transport even if the argument Array is empty. Capturing a variable in a Callable does not bypass these restrictions.

For a shared counter use a combined operation when one exists. To preserve a relationship between two values, protect the entire change. The following excerpt requires a shared Hash with the indicated Integer entries. Every writer must respect the same rule.

```harbour
local l_lMoved Boolean := false

sync Resources = {l_hCounts}, TimeoutSeconds = 0
    if l_hCounts["Pending"] > 0
        l_hCounts["Pending"] -= 1
        l_hCounts["Started"] += 1
        l_lMoved := true
    endif
on timeout
    ? "Counters busy"
endsync
```

The operation preserves the sum under the stated contract. `sync` gives mutual exclusion, with no automatic rollback if an assignment raises an error. Keep the region short, validate inputs first and keep external I/O outside it. Supply the resources needed together. A nested scope cannot simply extend a held group with another unprotected resource. A Queue has its own waiting protocol and is unsuitable as a lock in that list.

Use `for each sync` for supported protected live iteration. Use a private copy for expensive work that can tolerate a point-in-time view. A `task static` belongs to its logical execution. A static or global reference to an object does not make every object reached through it safe to change concurrently.

## Setting the limits at startup

A Batch of three Jobs with `iMaxConcurrentTasks = 2` can start with two members and keep the third waiting. It does not follow that every offered Job has a Task Run yet. A description can be waiting for admission. Once admitted, a run waiting to enter its Callable counts against the runtime's queued allowance. On entry it moves to the active allowance. A started Task waiting for a child or finishing cleanup still counts as active.

| Setting | Standard MT default | Scope |
| --- | --- | --- |
| `iMaxActiveTasks` | 256 | Started Task Runs still to finish in this runtime |
| `iMaxQueuedTasks` | 2,048 | Admitted Task Runs still to enter their Callable |
| `iMaxConcurrentTasks` | 0 | For this Batch, request capacity up to its number of Jobs, within the applicable limits |

For a controlled test, configure the multithreaded application from `Main()` before the first submission.

```harbour
local l_lChanged Boolean := hn_ConfigureConcurrency(4,16)

? l_lChanged
```

With the standard defaults the first call returns true. Repeating the same call while configuration is open returns false. Both counts are required. A zero removes the corresponding configured count ceiling. Host limits, enclosing limits and real resource constraints still apply. Negative values are invalid. These settings govern logical work and do not reserve operating system threads.

The configuration window closes permanently on the first accepted Task, accepted Batch (even an empty one) or successful activation of a stopped TaskTimer. Constructing a stopped timer leaves it open. Finishing the last Task cannot reopen it. A late configuration attempt raises an Error even when the values are unchanged. A Batch limit of one still needs a multithreaded runtime.

### Choosing what to send

Pass a shared Hash to two workers when both should update the same counters. Use an admitted private input when each worker should see the values captured for it. Sending a message through a shared Queue uses the Queue's own message capture rules. Sharing access to the Queue does not give the receiver a writable alias to arbitrary sender state.

Keep this distinction when recording a failure. An Error returned in a normal result position is data. An unhandled raised Error fails the run and retains its occurrence identity through reporting. If diagnostic Cargo must preserve the contents of a supported mutable collection as they were when the Error was created, request `lSnapshotCargo = true` at construction. See [Error handling and exceptions](HarbourNova_Error_Handling_and_Exceptions.md) for the difference between a retained reference and a snapshot.

## Scheduling with TaskTimer

A timer schedules Task invocations. Construction captures the Callable, positive finite Duration, name and parameters. The timer starts stopped. The following example uses a one-second delay and the same worker.

```harbour
local l_durDelay Duration
local l_errDelay Error
local l_oTimer   TaskTimer
local l_lStarted Boolean

l_durDelay,l_errDelay := hn_NewDurationFromNanoseconds(1000000000)
if l_errDelay:!IsNull
    l_oTimer := hn_TaskTimer(@CountLinks(),l_durDelay,"Recount",aParameters = {{6,0,3,2,4},4})
    l_lStarted := l_oTimer:!Start()
else
    ? l_errDelay:!Message
endif
```

Keep the timer and its owner alive while scheduling is required. A one-shot timer can have `IsActive` false and `IsExecuting` true. Its pending delay is over and its callback is still working. `:!Stop()` controls scheduling. For a dispatched run, inspect `:!State` and its `LastTaskRun`, then apply the normal run controls.

With `lRepeat = true` the delay follows completion. Slow invocations do not build up a parallel series of missed ticks. The monotonic delay excludes system suspend by default. `lIncludeSuspend` can select the other behavior. Each invocation gets its own run identity and execution allowance.

## Diagnosing a slow operation

Start with `hn_GetTaskInfo()` or `hn_GetJobSummary()`. A queued Job suggests a different investigation from a running one or a Task completing its cleanup. `hn_ListTaskRuns()` offers a runtime-wide view of active work and bounded recent history. Retain the actual control when the program depends on the outcome. Diagnostic history can expire.

Use the run identifier to distinguish repeated executions, TaskCode to associate invocations with a definition, and the parent and Batch identifiers to follow ownership. A progress observation can change on the next query. A high completion percentage cannot stand in for final status.

For data-oriented work, partition at a boundary that already has independent ownership. Retrieve separate results, check every required outcome, publish data through a supported handoff and establish WorkAreas in the consuming execution. A worker's private alias does not become visible in the parent merely because the worker succeeded. The [Local SQL article](HarbourNova_Local_SQL_Developer_Overview.md) follows that process through the final join.

## Related reading

[Native collections](HarbourNova_Native_Collections.md) · [Multiple returns](HarbourNova_Multiple_Returns_Developer_Overview.md) · [JSON across Tasks](HarbourNova_Json_Data_Type.md) · [Classes](HarbourNova_Classes.md)
