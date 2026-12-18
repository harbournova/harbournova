<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# HNB Modules and compilation options in HarbourNova

*Portable bytecode, native compilation, source-level debugging, and the lifetime of dynamically loaded code.*

**Developer overview — updated December 18, 2026**

## Why use an HNB Module?

A developer can compile a HarbourNova (HN) program once and distribute the same **HNB Module** to compatible Windows and Linux hosts. When a module supplies just one part of an application, that part can be updated without rebuilding the native executable.

An HNB contains **bytecode**, the instructions executed by the HN virtual machine (VM). The compiler packages those instructions with a description of the module's public interface and the runtime services it needs. The module can travel as a `.hnb` file or as the same bytes in memory.

The native program that runs the module can be the standalone runner, `hnrun`, or an application that supports HNB loading. Separating the module from its host has several practical benefits.

- **During development**, an edit can go straight from the HN compiler to execution. The native host is already built, so each edit can skip the C compiler and linker.
- **For distribution**, one portable module can serve compatible hosts on different operating systems. The recipient needs the runtime and the services the module uses. The original development tools can stay on the build machine.
- **For support**, a developer can identify the exact compiled generation, check its dependencies, and use a Debug module to examine the source that went into that build.
- **For extensible applications**, a host can [call functions, construct objects, and invoke methods in a loaded HNB](#calling-functions-and-classes-in-a-loaded-hnb). The host controls when a replacement becomes active.

A shorter build cycle does not predict how fast the code will run. A native executable can use the same bytecode interpreter as an HNB. HN also retains a [generated C option](#can-generated-c-run-without-the-vm) that lets the processor execute a function's control flow directly.

## From Harbour Legacy to HarbourNova

Harbour Legacy (HL) developers already know two ways to package p-code, the Harbour term for bytecode. The compiler can place it inside generated C or produce a separate **Harbour Portable Object** (`.hrb`) with `-gh`. The [Harbour compiler options](https://github.com/harbour/core/blob/master/src/compiler/hbusage.c) also include a *real C* generation mode.

The [Harbour HRB runner](https://github.com/harbour/core/blob/master/src/vm/runner.c) supports loading from a file or from memory, executing code, looking up functions, and unloading a module. Functions such as `hb_hrbRun()`, `hb_hrbLoad()`, `hb_hrbDo()`, and `hb_hrbUnload()` make that possible. Harbour also has a source debugger, an Error object, and a powerful preprocessor.

**HN makes the compiled module easier to inspect before execution and easier to diagnose afterward.** A host can check the public interface and dependencies before calling any application code. If execution fails, the debugger can identify the build and match it to the source that produced it.

| Question | Harbour Legacy | HarbourNova |
| --- | --- | --- |
| What travels with the code? | An [HRB file](https://github.com/harbour/core/blob/master/src/compiler/genhrb.c) contains a format version, symbols, and function bodies in p-code. | An HNB also describes callable signatures, classes, required APIs, native member contracts, and runtime features. |
| Can this host run it? | The HRB loader reads the module and resolves symbols according to the selected binding options. | Inspection and compatibility checking are explicit operations that can finish before application code runs. |
| Where does execution begin? | The HRB runner uses the designated startup symbol and the Harbour initialization and exit conventions. | Standalone execution requires a public `Main()`. Optional `AfterLoad()` and `BeforeUnload()` functions have distinct roles. |
| Which source belongs to this build? | The [Harbour debugger](https://github.com/harbour/core/blob/master/src/debug/debugger.prg) uses compiler debug information and source available to the debugger. | A Debug HNB can carry the original application sources and their hashes so the debugger can recognize a different local revision. |
| How is a failure explained? | Harbour errors describe the subsystem, operation, codes, and other details of the failure. | HN combines that information with source and stack information, application context, and the identity of the error occurrence. |
| How can a developer trace a source conversion? | Harbour can produce preprocessed output (`.ppo`) and a preprocessor trace (`.ppt`). | HN makes symbol references explicit and distinguishes expression conversions from statement conversions. Its tracing design links each expansion to the definition or rule that produced it. |

HNB has its own executable format and calling conventions. Moving an HRB-based application to HN involves compiling the adapted source and reviewing the host's loading and initialization code. Changing a file extension cannot convert an HRB into an HNB.

### Ideas familiar from other languages

Several design choices will also be familiar to developers coming from outside Harbour.

- **Visual FoxPro and Harbour.** Visual FoxPro's [Exception information](https://www.vfphelp.com/help/_5WN12PG7C.htm) and [call-stack reporting](https://www.vfphelp.com/help/html/46323555-76a2-48d4-961a-890047eff487.htm) help identify the statement and calling sequence involved in a failure. HN brings those source details together with Harbour's operation, subsystem, file, and operating-system information in one Error.
- **Java.** The [Java VM verifier](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html#jvms-4.10) illustrates why compiled instructions deserve their own checks. HN examines instruction boundaries, branches, stack use, and the contracts of the operations a module calls.
- **C# and .NET.** A debugger can recover [source embedded in .NET debugging information](https://learn.microsoft.com/en-us/visualstudio/releases/2017/vs2017-relnotes-v15.5#embedded-source-and-embedded-pdb-support). A Debug HNB carries participating application source within the module itself.
- **C and C++.** [Clang's macro diagnostics](https://clang.llvm.org/diagnostics.html) show the value of tracing a problem through an expansion. HN's preprocessor design connects a use in the application with the definition or conversion that affected it.
- **Erlang.** [Erlang code loading](https://www.erlang.org/doc/system/code_loading.html) illustrates how work already in progress can finish in an earlier version. HN defines its own replacement rules around a consumer's library alias, compiled generations, and references that keep code alive.

This overview describes the HN design. The standalone workflow uses one application source and its headers. Loading a library into a running application and compiling source supplied as Text are additional host capabilities. A host can execute precompiled modules without carrying a source compiler.

## Three ways to compile HN source

Packaging determines how a program starts. Code generation determines how the body of a function runs. Both native paths in the diagram use the platform C compiler and linker.

```mermaid
flowchart TD
    Compiler["HN compiler"] --> HNB["HNB Module"]
    Compiler --> Packed["C with embedded p-code"]
    Compiler --> Direct["C statements and runtime calls"]
    HNB --> Host["hnrun or an HN host"]
    Packed --> NativeP["Native build with embedded p-code"]
    Direct --> NativeC["Native build with compiled control flow"]
    Host --> Interpreter["HN bytecode interpreter"]
    NativeP --> Interpreter
    NativeC --> Services["HN runtime and VM services"]
    Interpreter --> Services
```

### Standalone HNB bytecode

The HN compiler produces the compiled module directly. The receiving host supplies the VM and resolves the required runtime operations. A standalone program can be launched by `hnrun` without generating C, creating native object files, or linking a new executable for that program.

### Native executable with embedded p-code

The HN compiler emits C containing instruction arrays and functions that pass those instructions to the interpreter. The platform C compiler creates native object files and the linker builds the executable. The operating system starts the program, which initializes its HN runtime. An end user can launch it without a separate `hnrun` process or `.hnb` file.

The low-level compiler options `-gc0`, `-gc1`, and `-gc2` select compact, readable, and more verbose representations of p-code in the C source. Compact output is the default C representation. The three forms use the same execution model.

### Can generated C run without the VM?

**The `-gc3` option can bypass the bytecode interpreter for a generated function body. The executable still uses the HN VM.** This distinction is easier to see by following a single operation.

Consider an `if` in a function. With p-code, the interpreter reads a conditional jump and determines the next instruction. With `-gc3`, traditionally called *real C*, the HN compiler emits C statements and branches. The platform C compiler turns that control flow into machine code. A compiled branch selects the next part of the function.

The generated code can still call a VM helper to obtain and validate the logical value of the condition. A native HN program initializes the VM and uses its services to manage call frames, handle HN values, and propagate errors. Even within a generated function, a CodeBlock can retain its own bytecode.

Both native forms start independently of `hnrun`. The [native performance design](HarbourNova_Post_Beta_Native_Performance_Developer_Overview.md) discusses further opportunities to generate direct calls when the compiler can establish that doing so preserves HN behavior.

### Executables, static libraries, and shared libraries

Both native paths use a platform C compiler and linker. The C compiler produces object files such as `.o` or `.obj`. The linker can use them directly or take them from a static library.

| Product | Linux x64 | Windows x64 | Where it fits |
| --- | --- | --- | --- |
| Native executable | Executable file | `.exe` | Start an application with its linked HN runtime. |
| Static library | `.a` | `.lib` | Reuse compiled HN or C code when linking a native target. |
| Shared library | `.so` | `.dll` and import library | Expose native functions through a C interface. |
| HNB Module | `.hnb` | `.hnb` | Supply compiled HN code to a compatible host. |

An HN static library also supplies information about its HN interface. The HN1 shared-library build target is C-only. A dynamically loaded HNB library exposes HN functions and classes through the HN module system. The [build toolset overview](HarbourNova_Build_Toolset_Developer_Overview.md) describes how projects combine native targets, packages, and resources.

## What the preprocessor contributes

A developer sees the original HN source. The compiler sees the result of preprocessing that source and its headers. A change to an included file can change the behavior of a program even when the main source file has exactly the same contents.

HN makes a compile-time value visible at the point of use. A definition such as `#define MaxRetries 3` gives the symbol a value. The expression `#[MaxRetries]` requests that value during compilation. A runtime variable has its own name and storage. An application can change the runtime value while it is running. Changing the definition takes effect on recompilation.

The HN preprocessor design distinguishes two kinds of work.

| Purpose | Mechanism |
| --- | --- |
| Include declarations, define literal values, and select source conditionally | The `#SafeOn` profile supports a restricted set of directives and explicit symbol references. |
| Introduce deliberate source conversions | The `#SafeOff` profile permits advanced rules. `#ConvertExpression` describes an expression or token conversion. `#ConvertStatement` describes a statement conversion. |

The distinction helps when a diagnostic points to code that looks valid in the editor. A developer needs to know which header supplied a definition, which rules were active, and what expression reached the compiler. The design for tracing preprocessing records the chain of includes and the definitions and conversions involved. The debugger has a complementary job. It shows the original application source associated with the executing instructions.

### What can be compiled into a standalone module?

The standalone HNB workflow accepts one application source file (`.hnp`) and its application headers (`.hnh`). The source can contain multiple functions, classes, methods, and CodeBlocks. A single compilation unit can therefore describe a substantial public interface.

Portable compile-time definitions and includes are supported. Platform-dependent conditional compilation in the application source or its headers would make the contents depend on the build machine. The standalone HNB path excludes those conditions. Code intended to run on different systems can make a platform choice at runtime.

Use a native project build for several separately compiled application sources, package dependencies, inline C, or native components that must be linked into the program. HNB code can call supported APIs implemented in native code. The host supplies those implementations. The module carries the information needed to identify and check them.

## What can be checked before execution?

An HNB contains symbols, instructions, declarations, imports, and information about its source. The public interface can describe a function's parameters and results, the base class of an exported class, its constructor, and which properties a caller can read or write. A host can examine this information without creating an object or invoking an initializer.

### Versions, generations, and compatibility

A product version answers only part of the compatibility question.

| Information | What it identifies |
| --- | --- |
| `CompilerVersion` | The compiler that produced the module. |
| `HNBRevision` | The format and execution rules the host must understand. |
| `VMVersion` | The instruction version the VM must support. |
| `ModuleName` | The logical module, which can keep its name over many builds. |
| `GenerationId` | The specific compiled content, identified by a SHA-256 digest. |

The HNB revision is an increasing integer. An executable module must match the exact revision supported by the runtime. A compiler update can preserve that revision. Editing one function can produce a new generation under the same revision. Debug and Release builds of the same source can also have different generation identifiers.

**Two modules with the same revision can have different runtime requirements.** The verifier checks the structure and integrity of the module, its instructions, branch destinations, stack use, and declarations. It checks the required VM features and compares imported operations with the contracts available on this host.

For example, a routine may have the expected name and accept the expected number of arguments. If a parameter now requires a reference, or the routine returns a different set of results, the old caller may no longer be compatible. Adding an unrelated API to a newer runtime leaves the module's requirements unchanged.

### Inspection, checking, and execution

| Operation | Question it answers | Runs application code? |
| --- | --- | --- |
| `hnrun --info` | What can the reader establish about this module, its exports, requirements, and debug information? | No |
| `hnrun --check` | Does this runtime accept the module and its dependencies? | No |
| `hnrun` | Can the module start as a program, and what happens when it runs? | Yes, after verification and initialization |

Inspection can identify an unsupported revision even when the reader cannot interpret the rest of the file. Compatibility checking can distinguish a missing dependency from an available dependency with a different interface. Both operations support `--json` so an editor or deployment tool can use the results directly.

A library can pass the compatibility check without defining `Main()`. A standalone launch still requires it. The runner verifies the actual bytes it will execute, even if a file with the same name passed a previous check.

### Portability and permissions

A portable HNB compiled on Linux can run on Windows, and the reverse is also possible. Each system supplies its own compatible host. The same module bytes can be checked separately on each machine, including against single-threaded and multithreaded runtimes.

For example, specifying the shared option explicitly when creating a collection requires a multithreaded VM. A single-threaded host can report `HNB_REQUIRES_MT` before any initialization code runs. Simply building a program with a multithreaded VM does not impose that requirement.

External files, platform services, and access permissions remain part of deployment. A content digest helps detect a change to the module. It cannot establish who published it or what the program will do. **HNB code runs with the privileges of its host.**

## Debugging the source that actually ran

A breakpoint at line 80 is useful only when line 80 in the editor corresponds to the program in memory. A later edit may have moved the statement to another line. A changed include file can alter its meaning while leaving the line itself untouched.

A **Debug HNB** carries compressed copies of the participating application sources as they appeared before preprocessing, together with logical filenames and source hashes. This includes application-owned headers. SDK and third-party header text is excluded by default. Definitions from those headers can still affect the resulting code.

The debugger uses the source information to decide what to display.

| State of the source | What the developer sees |
| --- | --- |
| The saved application source matches the build. | The debugger can use the editable local file. |
| The file is missing, has changed, or has unsaved edits. | A marked, read-only copy from the Debug module shows the source that was compiled. |
| A breakpoint belongs to a different local revision. | It stays unverified. Saving and rebuilding brings the edited source into the next session. |

The developer can set breakpoints on executable lines, step through calls, continue execution, select a stack frame, inspect local variables, and evaluate supported Watch expressions. The [HN editor integration](HarbourNova_Build_Toolset_Developer_Overview.md) uses the same language conventions in the debugger. An application member uses `:` and a native member uses `:!`.

The debugger can first request a source index with `--check --json --source-index`. Matching names and hashes often provide all the information it needs. Retrieving the actual source text with `--info --json --include-source` is a separate decision.

**Release** is the default HNB compilation mode. It omits the embedded original sources and retains the information needed to identify and verify the module. Tools can examine `CompileMode`, `HasDebugInfo`, and `HasEmbeddedSource` separately. A Debug HNB should be shared with the same care as the source files it contains.

## Error reporting from compilation through execution

A failure to build a module, a refusal to load it, and an exception raised by a running program call for different responses. HN preserves the stage at which a problem was detected.

| Stage | Information available to the developer |
| --- | --- |
| Preprocessing and compilation | The diagnostic code, severity, message, and available source location. A related location can identify a conflicting declaration or a definition in an included file. |
| Verification | A problem with the module structure, instructions, revision, or required VM features. |
| Dependency resolution | The name of the missing or incompatible API or dependency. A matching name alone may hide a changed signature. |
| Startup | A missing standalone entry point or a failure during initialization. |
| Application execution | The operation that failed, the source and call stack where available, and the application context captured with the Error. |

### What the Error remembers

A call stack explains how execution reached a routine. It may say little about why the application called it. A single routine can serve many requests or run several times during one operation.

HN's `ContextInfo` stack lets an application record the work in progress at each level. When a failure occurs, HN captures the active context before exception handling or cleanup changes it. A handler can therefore recover both the sequence of calls and the application activity associated with those calls.

An Error can report the routine, file, line, column, and, when captured, the source text. It can also preserve the operation, subsystem, operating-system details, and an underlying cause. The native properties `:!SourceLineNumber` and `:!SourceText` illustrate a useful distinction. A line number can remain available even when the build omits the text of that line.

A message helps a person understand the problem. Diagnostic identifiers and error numbers help tools classify it. An occurrence identifier, when available, distinguishes one failure from another of the same kind. Rethrowing the original Error preserves that occurrence. A higher-level Error can retain the earlier one as its cause.

### Who returned the process exit code?

The same numeric exit code can come from two different places. For example, `hnrun` uses 6 when a standalone program lacks `Main()`. An application that successfully entered `Main()` can also choose to exit with 6.

The optional `--result-file` record supplies both `ExitCode` and `ExitCodeSource`. A value of `Runner` identifies a runner outcome. `Application` identifies the application's exit. An unfinished record can remain marked `Interrupted` after a forced stop. This lets automation distinguish the source of the result without interpreting the application's console output.

## Running an HNB program

The standalone workflow keeps building and running separate. `hnmake --compile-hnb` produces a module, with `--debug` selecting the Debug form. `hnrun` supplies the execution environment. A change in the command-line arguments requires another run. A change in the source or an included definition requires another compilation.

### Startup and shutdown

The runtime recognizes three public functions with reserved roles.

| Function | Role in a standalone program |
| --- | --- |
| `AfterLoad()` | Optional initialization after verification and runtime setup. |
| `Main(...)` | Required entry point. It receives the application arguments supplied after `--`. |
| `BeforeUnload()` | Optional finalization during orderly shutdown. |

Only `Main()` receives command-line arguments. On normal completion, the runtime joins the Tasks started by `Main()` before calling `BeforeUnload()`. The module's code and state remain available during finalization.

If `AfterLoad()` fails, the initializer is responsible for any partial work. The runtime does not invoke `BeforeUnload()` to reverse an incomplete initialization. A forced process termination can also prevent finalization.

### The Local Sandbox

The Local Sandbox illustrates an important consequence of separating a compiled module from a running program. **The editor can reuse compiled code while each run starts with fresh application state.**

Under **Build with**, Automatic chooses an eligible HNB build when the selected tools support it. It selects Native for an example that requires a native project. An explicit HNB choice reports why an example is ineligible. An explicit Native choice uses the platform toolchain.

The editor can send saved source and headers to the compiler, retain the verified result in memory, and pass it to a fresh `hnrun` process through a dedicated pipe. Standard input remains available to the application. No temporary `.hnb` file is required.

Release and Debug results are cached separately. Reuse depends on the effective source and headers, compilation options, dependencies, and tool identities. A changed header can invalidate an otherwise unchanged example. The results display can distinguish compilation time, a cache hit, and execution time.

Automatic selection takes place before the build starts. A failure after the HNB path has been selected ends the operation. A silent retry as Native could conceal the failure or repeat work the application had already performed. The Sandbox workspace itself confers no additional operating-system isolation.

## Calling functions and classes in a loaded HNB

When `hnrun` starts an HNB program, it calls `Main()`. An HN application that loads an HNB as a library keeps control and chooses which operation to call. A library can omit `Main()` entirely.

In the dynamic loading design, the host uses a **library alias** to identify the module. The alias belongs to the caller, is case-insensitive, and can differ from both the filename and the internal module name.

Suppose `NumericTools.hnb` exports a function named `Add` and a class named `Accumulator`. The function returns the sum of two numbers. Each accumulator keeps a running total. Its instance method, also named `Add`, changes that total and returns the new value.

A developer can inspect the interface with `hnrun --info` before loading the module. `ExportedFunctions` lists ordinary public functions. `ExportedClasses` describes public constructors, methods, and properties, including which members belong to the class and which require an object. `Main()`, `AfterLoad()`, and `BeforeUnload()` have reserved roles. A host cannot retrieve them with `hn_GetHNBFunction()`.

### Load once and call a function

The host loads the file under an available alias, `"Numbers"`. It looks up `Add` by name once and calls it twice with different arguments.

```harbour
local l_iStatus Integer
local l_errLoad Error

l_iStatus,l_errLoad := hn_LoadHNBFromFile("NumericTools.hnb","Numbers")
if l_iStatus != 0
    ? l_errLoad:!Message
else
    local l_fnAdd     Callable
    local l_errLookup Error

    l_fnAdd,l_errLookup := hn_GetHNBFunction("Numbers","Add")
    if l_errLookup:!IsNotNull
        ? l_errLookup:!Message
    else
        ? l_fnAdd:Exec(7,5)   // 12
        ? l_fnAdd:Exec(3,4)   // 7
    endif
endif
```

`hn_LoadHNBFromFile()` returns an Integer status followed by an Error. Zero means complete success. The file argument can also name an embedded `res:/` resource. If the host has retrieved the bytes from a database into a `Raw` variable, it can use `hn_LoadHNBFromRaw(l_rModule,"Numbers")` without creating an intermediate file. The runtime verifies the bytes in each case. The following excerpts assume a successful load.

**Lookup and execution are separate operations.** Each of the three lookup functions returns `(Callable,Error)`. On success, the first result holds a reference to the selected operation and the Error is `NULL`. The selected code runs only when the host invokes the Callable.

| Lookup function | Text arguments in order | Effect of `:Exec(...)` |
| --- | --- | --- |
| `hn_GetHNBFunction()` | Alias, function name | Calls the exported function. |
| `hn_GetHNBConstructor()` | Alias, class name | Creates a new instance on each call. |
| `hn_GetHNBClassMethod()` | Alias, class name, method name | Calls the class method without an existing object. |

A direct source call such as `Numbers.Add(7,5)` requires a library interface known to the compiler. Passing `"Numbers"` to the loader at runtime cannot create that declaration. The lookup functions let the host supply both the alias and the export name as Text.

Always check the lookup Error before invoking a Callable. It can report a missing export or an inaccessible member. Once the call begins, the selected operation's own parameters, [return values](HarbourNova_Multiple_Returns_Developer_Overview.md), and error handling apply.

### Construct an object and call an instance method

The constructor accepts an initial total. This example starts at 10, adds 5 through the object, then adds 2 through a saved reference to the same object's method.

```harbour
local l_fnNewTotal Callable
local l_errLookup  Error

l_fnNewTotal,l_errLookup := hn_GetHNBConstructor("Numbers","Accumulator")
if l_errLookup:!IsNotNull
    ? l_errLookup:!Message
else
    local l_oTotal       Object   := l_fnNewTotal:Exec(10)
    local l_fnAddToTotal Callable := @l_oTotal:Add()

    ? l_oTotal:Add(5)           // 15
    ? l_fnAddToTotal:Exec(2)    // 17
    ? l_oTotal:!ClassName       // "Accumulator"
    ? l_oTotal:!LibraryAlias    // "Numbers"
endif
```

The object itself identifies which `Add` to call, so `l_oTotal:Add(5)` needs no alias. The expression `@l_oTotal:Add()` saves the method bound to that object. The empty parentheses are part of the reference syntax. When `l_fnAddToTotal:Exec(2)` runs, it sees the current total of 15, even though the method was saved when the total was 10.

The example uses `:` for the application method and `:!` for the native properties `ClassName` and `LibraryAlias`. The language uses the special form `:Exec(...)` to invoke a saved [Callable](HarbourNova_HN1_Classes.md#method-references-and-the-callable-datatype).

### Call a class method

Suppose `Accumulator` also defines a public class method named `FromPair`. It returns a new accumulator initialized with the sum of its two arguments. The host can call it before it has any accumulator object.

```harbour
local l_fnFromPair Callable
local l_errLookup  Error

l_fnFromPair,l_errLookup := hn_GetHNBClassMethod("Numbers","Accumulator","FromPair")
if l_errLookup:!IsNotNull
    ? l_errLookup:!Message
else
    local l_oTotal Object := l_fnFromPair:Exec(7,5)

    ? l_oTotal:Add(3)   // 15
endif
```

Here `FromPair` returns an object whose total is 12. The instance method then adds 3 to that object. A class method can also return a scalar or other declared results. The module's [class visibility and property access rules](HarbourNova_HN1_Classes.md) apply throughout.

## Loading and replacing code in a running application

Loading under an alias that is already in use requests a replacement, even if the new file contains identical bytes. This matters when an application has already saved a Callable or created an object from the earlier load.

### A name, a generation, and a live instance

Three identities explain what happens when a host loads code repeatedly.

| Identity | What can change? |
| --- | --- |
| Library alias | The host can bind the same name to a replacement. |
| `GenerationId` | A different build can supply different compiled content under the same name. |
| `InstanceId` | A complete unload followed by a fresh load of identical bytes creates a new lifetime and a new process-local identity. |

Two aliases for the same live generation share its state. Initialization runs once for that lifetime. A library host can supply initialization arguments to an `AfterLoad` hook that accepts them. Adding a second alias does not initialize the module a second time.

### What happens to a call already in progress?

By default, replacement under an existing alias requires the previous module to unload successfully. An executing routine, a Task, a live object, a saved Callable, a CodeBlock, or another dependency may still need it. The host can inspect the reasons for retention and decide when to try again.

With `lReplaceIfUnloadFails` enabled, the host can permit a distinct replacement to become active while the previous generation remains loaded. This option covers specific recoverable unload problems. The replacement must still pass verification and initialization. Once that replacement succeeds, the time at which a reference was obtained matters.

- A fresh lookup through the alias sees the new public interface. An export removed from that interface stays unavailable.
- An existing Callable continues to invoke its original target. A running routine finishes in its own generation, and existing objects retain their original class identity and state.
- The runtime keeps the previous instance identifiable while references to it remain. Finalization must wait until its users have finished.

Suppose the host retains the `Add` Callable and the accumulator from the examples above. After replacement, invoking that Callable still runs the original function. The accumulator keeps its total and its original methods. A fresh `hn_GetHNBFunction("Numbers","Add")` looks only in the new module and returns an Error if that export is gone.

The status `HN_HNB_LOADED_PREVIOUS_NOT_UNLOADED` means **the new binding is active and the preceding instance remains loaded**. A host that blindly retries every nonzero status could replace working code a second time.

A candidate rejected before cleanup leaves the old binding available. If the previous lifetime has already ended and initialization of the replacement fails, the host cannot assume that the former state can be restored. A failed finalizer also needs its own diagnosis because repeating it could repeat a side effect.

## Compiling source at runtime

An application can execute precompiled HNB code without including a source compiler. A different requirement arises when an application accepts HN source as Text and needs to compile it during execution.

The runtime compilation design distinguishes three inputs.

| Input | Operation | Result on success |
| --- | --- | --- |
| An expression | `hn_CompileExpression()` | A CodeBlock with no formal parameters. Evaluation occurs when the block is invoked. |
| A complete CodeBlock literal | `hn_CompileCodeBlock()` | The CodeBlock described by the source, with its declared parameters. |
| Full HN source | `hn_CompileHNBFromText()` | A compilation result containing the HNB module as Raw bytes. |

Expression and complete-block compilation return a CodeBlock and an Error according to HN's [multiple return conventions](HarbourNova_Multiple_Returns_Developer_Overview.md). The distinction matters when the expression itself produces a block. In expression mode the first invocation produces that inner block. In complete-block mode the caller receives the declared block directly.

These short forms have no implicit access to the caller's locals, parameters, instance receiver, or preprocessor environment. The caller supplies the data explicitly. A CodeBlock written directly in an HN source file can still capture enclosing variables under the normal language rules.

Full-source compilation can receive application headers in memory under logical names, together with definitions and compilation options. Its result describes the compilation and carries `ModuleBytes` on success. If writing an optional output file fails after compilation succeeds, the application can retain the bytes and report the output error. Loading or executing those bytes is a separate decision.

The `RuntimeCompilation` option controls whether a host includes these facilities. The design calls for a default of `false` in native applications, a default of `true` with an opt-out in `hnrun`, and a choice per Local Sandbox example. A loaded module cannot enable a compiler that the host omitted. The editor can still compile an example externally for such a host.

## Choosing a compilation path

| Development or deployment requirement | Suitable choice |
| --- | --- |
| Run a single compilation unit frequently during development | Standalone HNB or the HNB path in the Local Sandbox |
| Distribute the same compiled code to compatible Windows and Linux hosts | Release HNB with documented runtime requirements |
| Diagnose a problem against the exact application sources that produced it | Debug HNB and matching debugger |
| Build a complete application from several source files, packages, and native dependencies | Native project build |
| Let the interpreter execute p-code packaged inside the application | Native build with embedded p-code |
| Compile a function's control flow into machine code | Generated C operations through `-gc3` |
| Share code selected at link time | Native static library |
| Integrate external code through exported C functions | Native shared library with a C interface |
| Call functions and use classes supplied by a separately distributed module | [Load an HNB under a library alias](#calling-functions-and-classes-in-a-loaded-hnb) and look up its public interface |
| Update an independently maintained component in a running process | Dynamic HNB loading with explicit replacement and lifetime rules |
| Compile an expression, CodeBlock, or source module supplied as Text | A host with runtime compilation enabled |

These choices can coexist. A native application can contain functions compiled to C, use runtime services implemented in native libraries, and load HNB Modules for independently maintained components. The developer chooses which code belongs in the executable, which code should travel separately, and which source, if any, the application should compile while it runs.

## Related reading

- [Building HarbourNova applications](HarbourNova_Build_Toolset_Developer_Overview.md)
- [Classes in HarbourNova 1](HarbourNova_HN1_Classes.md)
- [Multiple return values in HarbourNova](HarbourNova_Multiple_Returns_Developer_Overview.md)
- [Native performance and compiler optimization](HarbourNova_Post_Beta_Native_Performance_Developer_Overview.md)
- [Browse the public HarbourNova design articles](.)
- [HarbourNova users community](https://groups.google.com/g/harbournova-users)
