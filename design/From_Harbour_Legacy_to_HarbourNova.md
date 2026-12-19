<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# From Harbour Legacy to HarbourNova

*A feature-by-feature guide for developers who already know Harbour.*

**Developer overview — December 19, 2026**

Start with a small piece of Harbour code that computes two answers. Count the values at or above a limit and add those values. In Harbour, one familiar solution returns the count and writes the total through a reference. Another returns a two-element Array. In HarbourNova, the function can declare both answers and the caller can receive them together.

```harbour
l_iMatches,l_iTotal := Summarize(l_aiValues,iMinimum = 4)
```

That line introduces several of the changes discussed here. The count and total are independent results. The optional argument has a public name. Its default belongs to the function declaration. The two receiving variables can impose their own type constraints. An editor can discover these facts from the published signature.

**Harbour Legacy (HL)** is the name used here for the established Harbour language and toolchain. **HarbourNova (HN)** builds on that work. HN retains the xBase programming model, much of the familiar expression syntax, CodeBlocks, the preprocessor and the ability to compile through C. It also makes deliberate changes to source, runtime behavior, data representation, libraries and tools.

This article is a feature inventory and migration guide. It covers the language and the system around it. Individual function replacements belong in the API catalog. The comparison uses standard Harbour as a baseline. A particular Harbour installation can already have similar facilities through libraries, extensions, alternate compilers or local headers.

> **Reading the comparison.** The HN column describes the intended public design. The installed compiler, runtime, packages, target and editor determine what can be exercised together. Where work belongs to a later stage or a separate package, the distinction is called out. This inventory is not a release manifest.

## Find the part that affects your code

- [A complete before-and-after example](#one-routine-in-both-languages)
- [Source, operators and control flow](#source-operators-and-control-flow)
  - [Unicode source and identifier length](#unicode-source-and-identifier-length)
- [Calls, visibility and lifetime](#calls-visibility-and-lifetime)
  - [Calling a saved function or method](#calling-a-saved-function-or-method)
- [Values and collections](#values-and-collections)
  - [Precision and scale](#precision-and-scale)
  - [What a Harbour type test tells you](#what-a-harbour-type-test-tells-you)
- [Classes and DataObjects](#classes-and-dataobjects)
- [Cursors, WorkAreas and Local SQL](#cursors-workareas-and-local-sql)
- [Errors and concurrency](#errors-and-concurrency)
- [Compilation, libraries and deployment](#compilation-libraries-and-deployment)
  - [From hbmk2 to hnmake](#from-hbmk2-to-hnmake)
- [Editor, testing and application development](#editor-testing-and-application-development)
- [A practical migration order](#a-practical-migration-order)

## One routine in both languages

The input `{6,0,3,2,4}` comes from the [page-link exercise](HarbourNova_Application_Coding_Standard.md#a-complete-source-example). It gives a useful boundary test. The last entry equals the threshold. Both routines assume present nonnegative integers and a valid threshold.

### Harbour Legacy

```harbour
FUNCTION Main()
   LOCAL aValues := { 6, 0, 3, 2, 4 }
   LOCAL nMatches, nTotal

   nMatches := Summarize( aValues, 4, @nTotal )
   ? nMatches
   ? nTotal
RETURN NIL

FUNCTION Summarize( aValues, nMinimum, nTotal )
   LOCAL nValue
   LOCAL nMatches := 0

   nTotal := 0
   FOR EACH nValue IN aValues
      IF nValue >= nMinimum
         nMatches++
         nTotal += nValue
      ENDIF
   NEXT
RETURN nMatches
```

The caller passes `@nTotal` because this version of the routine writes the caller's variable. That is an appropriate use of a reference when changing the caller's state is part of the operation. In this routine the two quantities have equal standing as answers.

### HarbourNova

```harbour
//======================================================================================================================
function Main()
local l_aiValues Array := {6,0,3,2,4}
local l_iMatches Integer
local l_iTotal   Integer

l_iMatches,l_iTotal := Summarize(l_aiValues,iMinimum = 4)
? l_iMatches
? l_iTotal

return NULL
//======================================================================================================================
// The caller supplies present Integer counts and a present minimum.
// Return the number of qualifying values and their sum.
function Summarize(par_aiValues Array Required,;
                   par_iMinimum Integer = 1) returns (Integer,Integer)
local l_iMatches Integer := 0
local l_iTotal   Integer := 0
local l_iValue   Integer

for each l_iValue in par_aiValues
    if l_iValue >= par_iMinimum
        l_iMatches++
        l_iTotal += l_iValue
    endif
endfor

return l_iMatches,l_iTotal
//======================================================================================================================
```

Both programs print **2 and 10**. In HN, omit the minimum to use 1 and receive 4 and 15. Set it to 7 to receive 0 and 0. To receive only the total, write `_,l_iTotal := Summarize(l_aiValues,iMinimum = 4)`. The underscore discards one position after the producer meets its contract.

The example also illustrates what remains familiar. The loop visits the elements, the comparison selects qualifying values and the accumulator uses `+=`. No object hierarchy is required to express a two-number calculation. The scope and type prefixes shown here follow the project coding standard. They are conventions for people reading the program.

## Source, operators and control flow

| Area | Harbour Legacy baseline | HarbourNova design |
| --- | --- | --- |
| Program and include files | `.prg` and `.ch` | `.hnp` and `.hnh`. Review includes, file selection and generated source together. |
| Source characters | Source, code page and tool options can be interdependent. | The source itself is UTF-8. Function names, parameters and variables can contain Unicode letters. |
| Identifier length | The inherited [symbol name limit](https://github.com/harbour/core/blob/master/include/hbvmpub.h) is 63 bytes. | The entire normalized identifier is significant. Exceeding the compiler's 4,096-byte limit produces an error. |
| Routines | Functions and procedures, including established command-style idioms | Application examples use `function`, parenthesized calls and an explicit return. A routine without a meaningful value can return NULL. |
| Assignment | Existing code can use `:=` and context-dependent `=`. | Use `:=` for assignment. A single `=` has defined uses such as named arguments and declaration defaults. |
| Comparisons | `=`, `==` and several inequality spellings can depend on historical exactness rules. | `==` and `!=` are the ordinary pair. `===` and `!==` express stricter comparison. Review the operands before replacing an operator. |
| Logical values | `.T.` and `.F.`, dotted logical operators and shorthand forms | `true`, `false`, `and`, `or`, `not` and `!` are the standard application spellings. |
| Missing value | `NIL` participates in several conventions, including missing parameters. | `NULL` is the public null literal. Omission, unavailable results and uninitialized storage have separate rules. |
| Local declarations | Function-level locals are familiar, often collected before executable statements. | A lexical block can declare locals in its declaration section. The binding exists within its scope. |
| Iteration | `DO WHILE`, `FOR`, `FOR EACH`, `LOOP`, `EXIT` | Pre-test loops remain useful. `repeat … until` adds a body-first loop. HN application code closes both forms of `for` with `endfor`. |
| Record iteration | Commonly a positioning operation and a loop testing the WorkArea state | `scan … endscan` expresses traversal. `scan prescan` prepares membership and order before the body runs. |
| Multiline content | Text commands, streaming pragmas and application headers | `text to … endtext` has defined common indentation and LF rules. Review the last newline. |
| Object context | `WITH OBJECT` selects a receiver. | `with … endwith` selects a receiver. `using … endusing` adds scope-based closure for a directly constructed object. |

### Unicode source and identifier length

Unicode in HN extends to the names the compiler reads. A programmer can use a French function name, a Portuguese parameter name or a Greek letter in a calculation. Quoted strings and comments are only two of the places where Unicode can appear.

Save these lines as UTF-8 in `Main.hnp`. The function `CompterDécimales` reads the retained scale of a decimal value. Both the function name and its parameter contain an accented letter.

```harbour
//======================================================================================================================
function Main()
? CompterDécimales(1.20)     // 2
? CompterDécimales(1.200)    // 3

return NULL
//======================================================================================================================
function CompterDécimales(par_nQuantité Number Required) returns Integer
return par_nQuantité:!Scale
//======================================================================================================================
```

For lookup, HN normalizes the identifier and compares it without regard to case. `COMPTERDÉCIMALES` names the same function. Likewise, the precomposed `é` and the sequence `e` followed by U+0301 (combining acute accent) have the same identity here. A second declaration differing only in those spellings would collide. Text stored in the program has its own comparison rules.

An identifier is one kind of source token. Keywords keep their established spellings. A name can begin with an underscore or a supported Unicode starting character, and can continue with characters such as digits and combining marks. A leading combining mark, a currency sign or an emoji is invalid as an identifier start. The compiler supports a defined subset of Unicode for identifiers.

**How many characters count?** The entire name counts after normalization and case folding. The generated C symbol test in HNTest uses these two public functions.

```text
HNTest_GeneratedCSymbolLongFunctionSharedPrefixForCodegenFunctionAlpha
HNTest_GeneratedCSymbolLongFunctionSharedPrefixForCodegenFunctionBeta
```

They share the first **65 ASCII characters**. The first difference is at position 66. The functions return 1,000 and 2,007 respectively. The test calls both and checks their sum of 3,007, exercising compilation and linking as well as name lookup.

There is no fixed prefix at which HN stops comparing names. The current compiler accepts up to **4,096 UTF-8 bytes** in the normalized identifier. That is a byte limit, so the number of letters that fit depends on their encoding. Exceeding it produces a diagnostic. The compiler never resolves a name by silently dropping its suffix.

When porting a program, check references that match a declaration only in the first 63 bytes. A spelling difference beyond that boundary can now select a different declaration or expose an undeclared name. The project's ASCII filename convention places no ASCII restriction on the source inside those files.

### Reading a converted source file

The small changes matter in a large conversion. In the two routines above, `NEXT` became `endfor`. Match each closing keyword to its opener before replacing a generic `END` or a `NEXT` that names its loop variable. Both `for` and `for each` end in `endfor`. A `do while` closes with `enddo`, a `while` with `endwhile`, and a `do case` with `endcase`. Keep the semicolon at the end of a continued source line. Prefer `//` or a block comment for commentary in new source.

A declaration default, a NULL replacement and a fallback expression are different operations. In HN, `hn_GetFirstNonNull(0,7)` returns zero and `hn_GetFirstNonNull(NULL,7)` returns seven. Evaluation stops at the first present value. Before converting an ordinary eager `NVL` helper from a Harbour header or library, check whether an expression that would be skipped has an observable side effect.

With `text to`, quote characters, comment markers and preprocessor references in the body are literal text. The optional `additive` form appends to the destination. Use `TextLF`, `TextCR` or `TextCRLF` for characters and their `Raw` counterparts for bytes. A string comparison in a ported test can fail because a single final line ending changed.

### A block-local variable used by the terminating test

```harbour
local l_iPosition Integer := 0

repeat
    local l_iCurrent Integer := l_iPosition+1

    l_iPosition := l_iCurrent
until l_iCurrent == 3

? l_iPosition
```

The body executes three times. Its current `l_iCurrent` remains visible through the terminating condition and goes out of scope afterwards. A `loop` in this construct goes to the condition after the necessary inner cleanup. An `exit` leaves without evaluating that condition. A captured local from one iteration retains the identity of that iteration's cell. This matters when building a collection of deferred operations.

### What happens to a Harbour header?

Harbour's [standard command definitions](https://github.com/harbour/core/blob/master/include/std.ch) show how much familiar syntax is supplied by preprocessing. HN keeps includes, compile-time conditions and symbolic definitions, and makes the use of an ordinary compile-time value explicit.

| Earlier source | HN review |
| --- | --- |
| A bare macro such as `MaxRows` in an expression | Use `#[MaxRows]` for a compile-time value. Leave an ordinary variable as a variable. |
| `#command` or `#xcommand` | Review for native syntax first. Otherwise consider `#ConvertStatement` under the advanced profile. |
| `#translate` or `#xtranslate` | Consider `#ConvertExpression`. Check grouping and repeated evaluation. |
| Function-like macros | Decide whether the operation needs source conversion or an ordinary typed function. |
| Header-defined exception commands | Use native exception handling. Inspect the original recovery semantics. |

`#SafeOn` supports the restricted value and include profile. `#SafeOff` permits deliberate conversions. The HN conversion directives use full keyword matching. Expand inherited abbreviated calls before testing the replacement. A successful build of a header in isolation says little about its effect on all of its callers.

A Harbour `&` expression needs a separate review. Determine whether the program is constructing a name, selecting a function, evaluating an expression or generating a complete routine. A key lookup or a Callable can remove the need to compile source at runtime. When compilation really is required, choose between expression, complete CodeBlock and full-source compilation. The short forms have no implicit access to the caller's locals or receiver. Supply the input explicitly.

Read [The HarbourNova preprocessor](HarbourNova_Preprocessor.md) for the two-file exercise and the Harbour_EL exception-header comparison.

## Calls, visibility and lifetime

### Function and method contracts

| Facility | Effect on an HN caller |
| --- | --- |
| Optional declarations and `Any` | Retain dynamic values where needed and narrow selected boundaries. The runtime still knows the value's type. |
| Named arguments | Put positional arguments first. Supply optional choices by their external names. Argument expressions evaluate in source order. |
| Local and external parameter names | `par_iMinimum` normally exposes `iMinimum`. An explicit name in brackets can preserve a published interface. |
| `Required` | A missing argument is an error. A supplied NULL is still supplied. |
| Constant defaults | Omission selects the default. Supplying NULL bypasses it. |
| Reference formals | The declaration identifies a writable reference. Use `@` at the call site to make the intended change visible. |
| Typed returns | `returns Type` declares one result. `returns (Type,Type)` declares a fixed list. Each position has its own contract. |
| Multiple returns | Two through 256 positions. Receive using matching-target assignment, with `_` for explicit discards. |
| Function and method references | `@FunctionName()` saves a function. `@l_oPage:DisplayTitle()` saves a method bound to a particular object. Invoke either Callable with `:Exec(...)`. |
| CodeBlocks | Remain useful for local expressions and captures. A bound method reference carries a selected receiver and signature. |

An old Array result has its own observable behavior. A caller can save it, iterate it, edit an element or pass the whole Array to another routine. Only replace it with multiple returns when those positions really are separate answers. An Array returned as one value still occupies one result position.

Moving an output parameter also changes timing. The original routine above resets the caller's total before entering the loop. The HN version receives both answers only after successful result production and checking. For a mid-loop failure, determine whether another part of the application depended on a partial update.

### Calling a saved function or method

Inside `Main()` in the Unicode example, replace the two output statements with the following lines. The first obtains a reference to the function. The second calls it.

```harbour
local l_fnCount Callable := @CompterDécimales()

? l_fnCount:Exec(1.200)     // 3
```

**Use `:Exec(...)` for a Callable or CodeBlock.** HN gives these values a special invocation form. The `:!` selector requests a native property or method. For example, `par_nQuantité:!Scale` reads a native property of Number inside the function. Writing `l_fnCount:!Exec(1.200)` would request a native member named `Exec` and is invalid for this call.

A saved method follows the same rule. The [coding standard's Page class](HarbourNova_Application_Coding_Standard.md) defines `DisplayTitle()`. With `l_oPage` holding an instance, `l_oPage:DisplayTitle()` calls the method now. Assigning `@l_oPage:DisplayTitle()` to a Callable retains that receiver for a later `:Exec()`. The parentheses in the reference are empty even when the eventual call takes arguments.

### Where state lives

| Declaration or mechanism | Lifetime and visibility to review |
| --- | --- |
| Local or parameter | Current invocation and lexical scope, subject to valid references and captures |
| `static` | Retained state associated with its declaration. Review first-use initialization and synchronization of later writes. |
| `task static` | Separate state for a logical execution. A reused worker thread must not leak a previous Task's state into the next one. |
| `global` | An application-runtime binding visible under the appropriate declaration rules. Sharing a binding does not lift restrictions on its contents. |
| Library-private retained state | `liblocal static` and `liblocal task static` keep implementation state within the library boundary. |
| Application values | Named runtime-managed entries for coordinated access, with explicit copy, lock and replacement operations. |

In existing Harbour code, search for `PUBLIC`, `PRIVATE`, memory variables, unqualified fields and helper routines that rely on caller-visible names. Identify the actual owner before assigning a new scope. An automatically promoted global can create a race that a private invocation never had.

See [Multiple return values](HarbourNova_Multiple_Returns_Developer_Overview.md) and [The type system](HarbourNova_Type_System.md).

## Values and collections

The largest changes often appear when data leaves a file, passes through ordinary application code and enters another database. A migration that converts everything to a string or an approximate number at the first boundary cannot recover the original distinctions later.

### Scalar and structured values

| Concern in existing code | HN model | Check during conversion |
| --- | --- | --- |
| Numeric variables used for both counts and amounts | SmallInteger, Integer and BigInteger are signed 16-, 32- and 64-bit integers. Number is exact decimal. Float is binary64. | Test overflow, integer division, explicit Float conversion and rounding at the destination. |
| Decimal precision and scale | `Number(p,s)` permits precision `p` from 1 to 1,000 and scale `s` from −1,000 to 1,000. | Check the value after rounding to the destination scale. A carry can require an extra digit. |
| String containing either text or bytes | Unicode Text and exact Raw | Identify the point where bytes become characters and where Text must be encoded again. |
| String length and position | TextChar, code points, code units and encoded bytes have distinct meanings. | Check a combining character, a supplementary character and an embedded zero byte. |
| Code pages and case conversion | UTF-8, UTF-16 and UTF-32 Text with explicit ASCII constraints and operation-specific comparison rules | Document any legacy decoding. A case fold need not normalize Unicode. |
| Date and timestamp arithmetic | Date, Time, Timestamp, TimestampTZ, Duration and Interval | Distinguish a local reading, a resolved instant, elapsed time and calendar arithmetic. |
| Identifiers stored as formatted strings | Native UUID | Preserve identity across storage and presentation. |
| Bit-level values | Fixed and varying bit strings | Preserve the bit length, including unused bits in a final storage byte. |
| JSON through encoding and decoding helpers | Native Json with editing, scalar extraction, read-only views, immutable snapshots and typed database mappings | Keep missing members, JSON null and HN NULL distinct. JS and JSB fields expose one Json datatype. |
| `ValType(x) == "N"` in Harbour | `hn_ValueType(x)` gives the HN type name, such as `"Integer"`, `"Number"` or `"Float"`. | Decide whether this code needs any numeric value, a whole number, or a particular arithmetic type. |

[Harbour's JSON routines](https://github.com/harbour/core/blob/master/src/rtl/hbjson.c) already provide encoding and decoding. HN adds a persistent document value in program memory with its own editing and access rules. A JSON number need not travel through binary floating point. The native value also has different ordering and SQL eligibility from Text.

See [Number](HarbourNova_Number_Data_Type.md), [Temporal data types](HarbourNova_Temporal_Data_Types_Developer_Overview.md), [Text and Raw](HarbourNova_Text_Unicode_and_Binary_Data.md) and [Json](HarbourNova_Json_Data_Type.md).

### Precision and scale

`Number(p,s)` describes what a destination can store. Precision `p` limits the number of significant decimal digits allowed by the declaration. Scale `s` specifies where to round. The largest declared precision and the largest positive scale are both **1,000**. Scale can reach **−1,000** and can also exceed precision. Omitting `s` in `Number(p)` selects zero.

| Declaration | Input | Effect of assignment |
| --- | --- | --- |
| `Number(5,2)` | `12.345` | Stores `12.35`. Three digits are available before the point and two after it. |
| `Number(5,2)` | `999.995` | Rounds to `1000.00`, which no longer fits. The assignment fails. |
| `Number(3,-2)` | `12345` | Rounds to the nearest hundred and stores `12300`. |
| `Number(3,5)` | `0.001234` | Stores `0.00123`. Two leading fractional zeros precede the three significant digits. |

An unconstrained `Number` has a much larger capacity, up to **131,072 digits before the decimal point and 16,383 fractional places**. Those figures describe what the decimal engine can hold. They are separate from the ranges accepted in a declaration.

The Unicode example preserves the scale of each argument. `1.20 == 1.200` is true because the mathematical values agree. `1.20 === 1.200` is false because their retained scales differ. Assign both to `Number(5,2)` destinations first and each destination contains `1.20`.

### What a Harbour type test tells you

In Harbour, [`ValType()`](https://github.com/harbour/core/blob/master/src/rtl/valtype.c) reports a short [type code](https://github.com/harbour/core/blob/master/src/vm/itemapi.c). For example, `"C"` means character, `"D"` means date and `"N"` means numeric. Both `ValType(7)` and `ValType(7.50)` return `"N"`. A test for `"N"` answers “is this numeric?” It cannot tell the caller which arithmetic the programmer intended.

In HN the following statements show why this matters.

```harbour
local l_iCount Integer := 7
local l_nValue Number  := 7.50

? hn_ValueType(l_iCount)    // Integer
? hn_ValueType(l_nValue)    // Number
? l_iCount/2                // 3
? l_nValue/2.0              // Decimal value 3.75
```

Integer division drops the fractional part. Exact decimal division preserves it here. If a calculation must retain half units, use decimal operands even when the first input happens to be a whole number. For example, `7.0/2.0` gives `3.5`.

When migrating `ValType(x) == "N"`, read the code that follows the test. A check for `hn_ValueType(x) == "Number"` alone would exclude Integer and Float. If a routine always requires an Integer, declare that parameter as Integer. If a Number may be used only when it has no fractional part, `:!IsInteger` tests the value. A Number holding `7.00` passes that test and remains a Number.

### What an Array used to represent

Harbour has substantial [Array](https://github.com/harbour/core/blob/master/src/vm/arrays.c) and [Hash](https://github.com/harbour/core/blob/master/src/vm/hashes.c) support. When reviewing a program, inspect the operations performed on each collection. They frequently reveal a more specific contract.

| Existing pattern | HN choice | Difference visible to the program |
| --- | --- | --- |
| An indexed list | Array | Keep one-based access. Specify an element contract when appropriate. |
| Key-to-value lookup | Hash | Choose comparison and ordering policies. Use a combined operation for a shared numeric update. |
| A Hash whose values merely mark presence | Set | Store one representative of each admitted member. Combine sets directly. |
| A frequency table | CountedSet | Separate total occurrences from distinct members. Union takes the larger multiplicity. Sum adds counts. |
| Append and remove the last element | Stack | Top-based push, peek and pop with an explicit empty outcome. |
| Insert and remove at either end | Deque | Both ends have named inspection and removal operations. |
| Producer and consumer lists | Queue | Bounded capacity, captured messages, waits, timeout, close, drain and abort. |
| Rectangular nested Arrays | Tensor | Explicit rank, shape and coordinates, with dense or sparse storage and optional dictionary encoding. |
| A nested Array with unequal row lengths | Keep the Array structure | A Tensor requires a rectangular domain. Decide how missing cells should be represented before converting. |

An ordered Hash, Set or CountedSet follows its defined sorted order. A conversion from a structure whose visible order was insertion order needs a separate sequence if chronology matters. A copied outer Array can still refer to the original children. Distinguish shallow copy, a deep collection copy, a read-only view and an immutable snapshot.

See [Native collections](HarbourNova_Native_Collections.md) and [Tensors](HarbourNova_Tensors_Developer_Article.md).

## Classes and DataObjects

Harbour's [class header](https://github.com/harbour/core/blob/master/include/hbclass.ch) supports a range of declaration styles, including data, access and assignment forms. HN makes classes part of the compiler's language model. The declaration is the reference point for constructors, access, member kinds, parameter contracts and overrides.

| Concern | HN design |
| --- | --- |
| Instance data and computed access | One `property` declaration describes storage or calculated behavior with the applicable getter and setter. |
| Class-owned state and behavior | `class property` and `class method` distinguish shared class members from instance members. |
| Visibility and writes | Public, protected and private access with separate write restrictions, including initialization-only writes. |
| Inheritance | Single inheritance with explicit override contracts, abstract and final members. Review every use of multiple bases. |
| Source organization | One authoritative class declaration. Method, accessor, constructor and destructor implementations can reside in separate source files. |
| Initialization | Base stages run before derived stages. Initializers and constructors have defined ordering and visibility during construction. |
| Lifetime | Active uses, ordinary references and saved bound Callables can keep an instance alive. Destruction unwinds completed stages. |
| `release` | Clears a particular reference. Other references can keep the object alive. |
| `with` and `using` | `this` selects the innermost block receiver. `self` and `::` retain the method receiver. A `using` block closes the object it constructs on exit. |
| Runtime identity | `:!ClassName` identifies the actual class. `:!LibraryAlias` records the applicable creation alias. |
| Native members | Application members use `:`. Native members use `:!`. There is no automatic fallback from one namespace to the other. |
| Runtime field sets | A DataObject can expose a query projection. Application construction, typed property creation and sealing extend the design. |

A migration tool cannot decide what a colon means by looking at its punctuation alone. In `l_oRow:ClassName` the application may be reading a projected field. In `l_oRow:!ClassName` it asks the runtime for the class. Mechanically changing every occurrence would corrupt valid data access.

Sealing a DataObject fixes its property names. A writable value can still change. A Local SQL DataObject result has a stronger read-only contract. A class is usually preferable when the object must enforce behavior across several coordinated properties.

See [Classes](HarbourNova_Classes.md) and [DataObjects](HarbourNova_DataObjects.md).

## Cursors, WorkAreas and Local SQL

Harbour developers will recognize the alias, the selected WorkArea and the arrow in `ListOfPages->Title`. The important migration question is which part of the program owns the records and which part owns the current position.

In HL the [replaceable database driver layer](https://github.com/harbour/core/blob/master/src/rdd/wacore.c) supplies much of the work-area behavior. Code using DBF tables can depend on the driver, memo format, index expression, collation, deleted-record setting, record locks and file sharing. Treat these as requirements when moving existing data. Opening a native HN Cursor by itself cannot reproduce them. HN separates the native in-memory data engine from legacy-format driver support. Check the selected driver's ability to preserve field widths, decimal precision, NULLs, text encoding, index order and update semantics. For a write path, reopen the data with the intended consumer and compare the stored values as well as the display.

| Concern | HN design | Consequence for application code |
| --- | --- | --- |
| Records | A Cursor holds a schema and records, including field types and NULL rules. | Retain the dataset if another operation needs the same records. |
| Navigation | A WorkArea is a view over a Cursor. | Open another view for an independent position. Editing a shared underlying record can still affect both views. |
| Naming | A typed WorkArea variable, a typed parameter and a registered alias can provide source names. | Keep the reference alive. An alias alone does not retain a view. |
| Lookup | A visible binding takes precedence over a wider alias. Even a NULL binding wins. | Pass the required data to the function. Accidental lookup of another invocation's local alias is unsafe. |
| Record processing | `scan … endscan` expresses traversal. `prescan` fixes the membership and order first. | Revisit HL loops which update the key that drives traversal. A prescan does not freeze record contents. |
| Filtering | Explicit selection criteria and materialized query results replace reliance on a persistent `SET FILTER`. | Write down which later operations previously inherited the filter. Apply the predicate at the appropriate boundary. |
| Query processing | Local SQL operates on HN data already available to the application. | A backend request still goes through its own connection and dialect. Decide where each restriction or join should run. |
| Transfer | A completed dataset can be handed off using a supported publication contract. | Open a view in the receiving execution. Never assume a worker's selected alias follows the data. |

### One query with an explicit result

Use the [page index](HarbourNova_Application_Coding_Standard.md) from the coding standard. The input Cursor contains `pk`, `fk_Page` and `Target` for each link occurrence. Supply a present Cursor, an available alias and a non-NULL Integer page key. This routine keeps repeated links and returns them in key order.

```harbour
function ReadPageLinks(par_curLinks Cursor Required,par_iPagePk Integer Required) returns (Integer,WorkArea,Error)
local l_waSource  WorkArea := hn_CursorUse(par_curLinks,"ListOfPageLinks")
local l_hBindings Hash     := {"PagePk" => par_iPagePk}
local l_cSQL      Text
local l_waLinks   WorkArea
local l_iRows     Integer

text to l_cSQL
    select ListOfPageLinks.pk     as LinkPk,
           ListOfPageLinks.Target as Target
      from ListOfPageLinks
     where ListOfPageLinks.fk_Page = :PagePk
     order by ListOfPageLinks.pk
      into cursor
endtext

l_iRows := hn_SQLSelect(l_cSQL,hBindings = l_hBindings,xResult = @l_waLinks)
if l_iRows == -1
    return -1,NULL,hn_SQLLastError()
endif

return l_iRows,l_waLinks,NULL
```

There are three independent names here. `ListOfPageLinks` identifies the source. `:PagePk` requests a value from the bindings Hash. `@l_waLinks` identifies the output slot. The SQL text needs neither the HN parameter name nor the destination variable name. The application supplies data separately from SQL syntax.

A count of zero gives the caller a usable empty result. A count of minus one sends the SQL Error back immediately. The successful result owns a materialized dataset, so the input view can go out of scope. For the five pages used above, the JSON page yields six rows and the Native Performance page yields none.

### What Local SQL adds

- Use expressions, explicit aliases and optional `TYPE` annotations to describe projected values. Use `hn_SQLDescribe()` to inspect the resulting schema without evaluating the row expressions.
- Filter with predicates including `IS NULL`, `IN`, `BETWEEN` and `LIKE` with an escape character. Test SQL NULL behavior independently of HN comparisons.
- Combine sources with inner, left, right, full and cross joins. Group with `GROUP BY` and `HAVING`. Check the supported aggregates and expression types before moving a backend query.
- Choose `DISTINCT`, `UNION` or `UNION ALL` deliberately. Removing repeated targets in the example changes the meaning from link occurrences to destinations.
- Specify tie breakers and NULL placement before using `LIMIT` and `OFFSET`. Without a unique final key, two pages of results can disagree about the boundary.
- Use `into cursor` for further relational processing, `into object` for at most one row, or `into objects array` for individual read-only row snapshots.

The [Local SQL guide](HarbourNova_Local_SQL_Developer_Overview.md) covers source visibility, callbacks, binding and output errors, precise values, joins and completed Cursor publication. A native field type can be storable even when a particular SQL expression on that type is unavailable.

## Errors and concurrency

### From recovery blocks to an explicit error contract

HL applications commonly combine `ErrorBlock()`, `BEGIN SEQUENCE`, `RECOVER`, `ALWAYS` and library error conventions. Some headers already spell a sequence as `TRY` and `CATCH`. Check what the old macro actually expanded to, especially whether it restored the previous handler or converted a return value into a break.

| In HN | What to review when porting |
| --- | --- |
| A returned Error | Receive the full result list and inspect the Error slot before using the other values. A successful call can return an Error as data. |
| A raised Error | Use `try`, `catch`, `finally` and `endtry`. A native handler can inspect a matching failure. |
| Propagation | A bare `throw` in the handler propagates the occurrence. Construct a new Error with a cause only when the operation adds a useful new level of meaning. |
| Identity | Keep the API identity, error code and occurrence identity. Message wording can change or be localized. |
| Context | Inspect Cargo, the cause, diagnostics and suppressed errors. A failure in cleanup must remain discoverable alongside the original failure. |
| Resource lifetime | Use `using` for its supported construction and closing contract. Use `finally` for separate cleanup obligations. Check early return paths as well as exceptions. |

In `ReadPageLinks()` a SQL failure represented by `-1` is an ordinary return path. Merely surrounding the call with `try` would leave that failure unchecked. An unhandled exception raised during setup has a different path to the caller. The [error handling guide](HarbourNova_Error_Handling_and_Exceptions.md) demonstrates both, including what happens when cleanup also fails.

### From threads to work the application owns

[Harbour already supports multithreading](https://github.com/harbour/core/blob/master/src/vm/thread.c), including thread creation, joining and mutex operations. An existing program may also implement its own pool. Find the code that owns inputs, signals completion, aggregates results and handles shutdown before replacing its worker loop.

| Requirement | HN facility |
| --- | --- |
| Start one operation | A Task entry and its arguments produce a run control. The same entry can have many runs. |
| Coordinate several operations | Job descriptors form a Batch. The caller can wait immediately or keep a Batch control and inspect progress later. |
| Bound work | The Batch limit `iMaxConcurrentTasks` works within runtime limits on active and queued work. Even sequential execution through a Batch requires an MT target. |
| Recover outputs | A return list retains its arity and order. A function returning one Array has one result. A Batch retains submission order for reporting. |
| Handle failure | Choose cancellation of remaining work or collection of independent outcomes. A wait timeout alone leaves the operation running. |
| Share state | Supported shared collections provide synchronized operations. A `sync` block protects an invariant spanning several operations. A Queue transfers messages under its capture and waiting rules. |
| Isolate state | Ordinary supported input graphs are captured under the Task transport rules. `task static` follows logical execution rather than a reusable OS thread. |
| Schedule repeated work | A TaskTimer can arrange one invocation or repeat after completion. Stopping further scheduling and cancelling a dispatched run are separate decisions. |
| Observe work | Run, parent, Batch and definition identities let a developer relate progress and failures to the exact invocation. |

A useful first test is to run the same independent partitions with Batch limits of one and two. Compare the returned counts, totals, reported failures and order. Then fail one worker deliberately and verify that the caller observes every required outcome. The [Jobs and Tasks guide](HarbourNova_Multithreading_Jobs_and_Tasks.md) includes both submission styles and the steps for cancelling a running Job.

## Compilation, libraries and deployment

### Keep three decisions separate

1. **How is a function compiled?** Both Harbour and HN can use C as an intermediate representation. In HN, `-gc0`, `-gc1` and `-gc2` represent p-code in generated C. `-gc3` emits C control flow for the function body. The native compiler can optimize those branches. HN runtime services, including VM services, still participate.
2. **How is the code delivered?** A native executable targets a platform and toolchain. A compiled HNB Module can run on compatible hosts with the required runtime and dependencies. An HNB can also be a component of a larger application.
3. **Does the running application need a compiler?** Executing an existing HNB does not require compiling its source. An application that compiles supplied HN source in memory needs the corresponding compiler support, headers, definitions and diagnostics.

HL developers who use [Harbour portable objects](https://github.com/harbour/core/blob/master/src/vm/runner.c) will recognize the attraction of loading compiled code. Rebuild the source for HN. An HRB file and an HNB have different formats, dependencies and load contracts.

| HNB concern | What the host must decide |
| --- | --- |
| Inspection | Use `hnrun --info` to examine metadata. Use `hnrun --check` to check compatibility and dependencies before execution. |
| Entry points | Establish what belongs in the optional `AfterLoad()` and `BeforeUnload()` hooks and what belongs in `Main()`. Keep initialization separate from command-line processing. |
| Public interface | Load under an explicit alias. Resolve exported functions and classes in the intended module. An occupied alias needs an explicit decision. |
| Replacement | Existing Callables and objects can retain the original generation. A fresh lookup uses the new interface. Test both paths and any removed export. |
| Debugging | Choose the debug information and source content deliberately. An embedded source file travels with the module. Check what is present in the distribution. |

The [HNB guide](HarbourNova_HNB_Modules_and_Compilation_Options.md) shows actual calls into loaded modules, dependency checks, source matching and the effect of replacement. The [native performance article](HarbourNova_Post_Beta_Native_Performance_Developer_Overview.md) discusses longer-term work and how to measure it. Do not plan deployment on the assumption that a compiler switch removes the VM.

### From hbmk2 to hnmake

**`hnmake` replaces [`hbmk2`](https://github.com/harbour/core/blob/master/utils/hbmk2/hbmk2.prg) as the application build tool in HarbourNova.** Harbour developers already use projects, libraries and incremental builds. The main change is how much HN language information is available to the build tool and how the editor, command line and automated builds share it.

- **One project definition.** The terminal, VS Code and VSCodium can use the same sources, dependencies, target and profile. A named profile records choices such as Linux with GCC or Windows with MSVC. A developer can reproduce an editor build from a terminal.
- **Incremental builds that understand calls.** Changing the body of a function can leave its callers reusable. Changing its parameters or result list can require rechecking those callers. The compiler also records included headers and class dependencies.
- **Checks before linking.** The builder can catch a mismatch between a caller and the function it expects, a class and its separately compiled methods, or a resource request and the selected package. A native linker alone cannot check those HN rules.
- **An explanation for a rebuild.** `hnmake plan` shows the intended work. `hnmake explain` helps identify which input, option or dependency made an artifact stale. Structured output also gives the editor precise diagnostics and identifies the executable produced by the selected build.
- **Repeatable delivery.** Package locks, resource placement and workspace relationships are recorded with the project. Run and Debug can use the actual artifact returned by the build, reducing the chance of launching a different profile's executable.

`hnmake` is a native tool written in Rust. An ordinary application build with the installed HN toolset requires the selected native compiler and linker. It has no dependency on an HL installation, `hbmk2`, Python or GNU Make.

#### Watch a library change reach its caller

Open a personal copy of [Array totals across projects](HarbourNova_Central_and_the_Local_Sandbox.md#a-second-example-with-a-real-dependency) in the Local Sandbox. The `Example:app` executable calls `TotalPrices()` in `Prices:library`. The original input `{10,20,30}` produces `Total: 60`.

| Edit or action | What to inspect in the build |
| --- | --- |
| Build twice with the same inputs and profile. | The second build can reuse the up-to-date products. |
| Change `30` to `35` in `Main.hnp`. | The caller changes. The library remains reusable. Running the new executable produces `Total: 65`. The original output comparison should fail. |
| Restore `30` and build again. Change only the implementation of `TotalPrices()` while preserving its signature and result. | Rebuild the library and relink the application. The caller's compiled code can remain reusable. Check for `Total: 60`. |
| In the personal copy, add a required input to `TotalPrices()` and leave its caller untouched. | The old call no longer matches the declaration. Resolve the diagnostic before running again. Restore the original signature to finish the exercise. |

#### Bringing an existing build across

Keep the working `hbmk2` command and project files. Capture a verbose build on each supported platform, including generated headers, library search paths, preprocessor definitions and pre-build or post-build scripts. HNConvert can translate supported `.hbp` and `.hbm` inputs and flag choices that need review. Use the resulting HN project for ordinary builds. Replacing the command name in an old script leaves its options and project format unresolved.

| Build input or operation | HN equivalent or review point |
| --- | --- |
| Source lists, target kind, compiler and linker arguments | A `.hnproject.json` manifest describes targets, inputs, dependencies and profiles. Keep platform choices in profiles. |
| Several related projects | A `.hnworkspace.json` manifest names projects and build relationships. A saved `.code-workspace` can point to it. |
| Scripts selecting different commands | `hnmake` validates the model, resolves the build graph and supports building, explaining and running a selected target and profile. |
| Rebuilding | Review recorded input changes and build signatures. Run a second unchanged build and then change a shared header. Check which targets rebuild in each case. |
| Reusable packages | A `.hnpackage.json` manifest describes exports. `project.hnlock.json` records resolved dependencies for repeatable verification. |
| Embedded or installed assets | `embedded` and `pack` share `res:/` paths. The latter uses a companion `.hnres` file. External files and build-only inputs have separate dispositions. |
| Native extensions | Review C declarations, runtime entry points, value ownership, character encodings and thread assumptions. Rebuild and qualify the extension on each target. |

The embedded original file payload is limited to **500 MiB per executable** in the documented build model. That is 524,288,000 bytes across the embedded files. Moving an asset to the companion pack can preserve its virtual path. Include the companion in installation and update tests.

An HL function beginning with `hb_` is a clue for the API inventory. Search the HN catalog by purpose and compare parameter names, omission rules, return list, Error behavior and ownership. A global substitution of `hn_` for `hb_` cannot establish any of those contracts. Apply the same review to contributed packages and locally maintained C code.

See [Building HarbourNova applications](HarbourNova_Build_Toolset_Developer_Overview.md).

## Editor, testing and application development

HL projects range from small command-line builds to complete IDE environments. The changes below concern the information the HN tools share. Keep command-line builds reproducible so that an editor command and a test run can be compared against the same target.

| Area | What changes for the developer |
| --- | --- |
| Project editing | A workspace can identify a project, target and profile. The Project Editor exposes the manifest structure, field edits, JSON and a review of changes. |
| Source assistance | Published signatures and the API catalog supply names, types, defaults and result positions. Check the installed catalog when an editor and compiler disagree. |
| Debugging | Use the matching executable or module, debug data and source. Check launch versus attach, breakpoints, stepping, call frames and source identity when a rebuilt file is skipped. |
| HN Central | Inspect information and links from the editor. A deliberate news refresh and an example build are separate operations. |
| Local Sandbox | Open a supplied example, run it with its recorded dependencies and compare captured output. Keep edits in a personal copy. Test interactive behavior separately. |
| HN Web Foundation | DataWharf and editor webviews use shared browser components. Host code still owns database operations, files, commands and application state. |
| HNTest | Select a registered scope and mode. Distinguish a failed assertion, an expected diagnostic, an unavailable prerequisite and an omitted test. Preserve the run evidence. |
| Application coding standard | Prefixes, casing, layout, SQL aliases, result order and Error conventions make new HN code consistent. Distinguish style guidance from compiler requirements. |
| Agent Skills | Use instructions and examples matched to the language and installed tools. Build and test generated changes under the project's own settings. |

For an installation check, begin with the [two supplied Sandbox examples](HarbourNova_Central_and_the_Local_Sandbox.md). Their source and expected output are small enough to inspect by hand. Then run a project target through the [build tools](HarbourNova_Build_Toolset_Developer_Overview.md) and examine the evidence described in [HNTest](HarbourNova_HNTest_Developer_Overview.md).

For interface work, follow the actual page and panel integrations in [HN Web Foundation](HarbourNova_Web_Foundation.md). For generated application code, use [Agent Skills](HarbourNova_Agent_Skills_Developer_Overview.md) together with the [Application Coding Standard](HarbourNova_Application_Coding_Standard.md).

## A practical migration order

Keep a working HL build and its test data while introducing HN. Port one complete operation at a time, including its error path and observable result. The `hnconvert` migration design distinguishes mechanical rewrites from changes that require a developer to resolve the meaning of the original code. Decisions about decimal rounding, record visibility, resource ownership and the intended meaning of missing data require application knowledge.

| Step | Work | Evidence to keep |
| --- | --- | --- |
| 1. Establish a baseline | Record compiler, headers, libraries, RDDs, build switches, external processes and platform assumptions. | A clean HL build and a reproducible run with representative input. |
| 2. Inventory the source | Expand command headers. Locate macros, abbreviations, implicit variables, dynamic calls and by-reference outputs. | Source and preprocessed forms of each affected routine. |
| 3. Define boundaries | Map files, parameters, result lists, tables, external calls and errors. | A table of types, encodings, NULL rules, scales and ownership on both sides. |
| 4. Port deterministic routines | Start with calculations and transformations. Make conversion and rounding explicit. | Equal outcomes or a recorded reason for the difference, including boundary values. |
| 5. Move the data path | Establish Cursor ownership and view lifetimes. Translate filters, scans and queries. | Counts, ordering, duplicate keys, empty results, NULL values and failure behavior. |
| 6. Reintroduce concurrency | Begin with a limit of one. Increase it under the same inputs. Exercise cancellation, timeout and failure. | Ordered results and evidence that each owner accounted for its work. |
| 7. Validate delivery | Check packages, native libraries, resources, debug information and installed paths. | A clean install that can run without finding files in the developer's source tree. |

The first example provides a small acceptance test. With a threshold of four the routines must produce two matches and a total of ten. With seven they must produce two zero values. A missing result, a NULL result, an Array containing two elements and an Error each mean something different. Preserving those distinctions is what makes the migrated interface dependable.
