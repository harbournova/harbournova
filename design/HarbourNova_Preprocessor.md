<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# The HarbourNova preprocessor

*How to read a compile-time reference, control an include and trace a source conversion to the statement the compiler receives.*

**Developer overview — December 19, 2026**

Look at these two expressions.

```harbour
l_iMinimum := #[MinimumLinksReview]
l_iMinimum := par_iMinimumLinks
```

The first line asks the preprocessor to resolve a definition. The second reads a parameter when the function executes. Both can put `4` into the same local. To change the first value, change the build input and recompile the affected source. To change the second, pass a different argument.

Harbour's preprocessor made it possible for a header to extend the source language. That power also makes it possible for a line to mean something quite different after a new header is included. HarbourNova keeps source conversion and gives the reader an explicit way to recognize ordinary compile-time values. It also separates the rules for defining a value from those for rewriting an expression or a whole statement.

## A two-file test

Create a program source and a header in the same source folder. Add the program to the build and make the folder available to the include search. The files use the link counts from the [coding standard](HarbourNova_Application_Coding_Standard.md). The input deliberately contains values on both sides of the threshold and one exactly equal to it.

**`LinkIndex.hnh`**

```harbour
#SafeOn
#ifndef LinkIndexIncluded
#define LinkIndexIncluded

#define MinimumLinksReview 4
#define ShowCounts

#endif
```

**`Main.hnp`**

```harbour
#SafeOn
#include "LinkIndex.hnh"

//======================================================================================================================
function Main()
local l_aiCounts Array   := {6,0,3,2,4}
local l_iMinimum Integer := #[MinimumLinksReview]
local l_iMatches Integer := 0
local l_iCount   Integer

for each l_iCount in l_aiCounts
    if l_iCount >= l_iMinimum
        l_iMatches++
    endif
endfor

#ifdef ShowCounts
? l_iMinimum
#endif
? l_iMatches

return NULL
//======================================================================================================================
```

The header declares two different kinds of information. `MinimumLinksReview` supplies a literal. `ShowCounts` is a presence switch. `#ifdef` asks whether the name is defined. Defining a name with the explicit value `false` still defines it.

Try these edits independently, starting each time with the original files.

| Edit | Output values, in order | Reason |
| --- | --- | --- |
| No edit | `4`, `2` | The counts 6 and 4 qualify. |
| Change the threshold to `3` | `3`, `3` | The count 3 now qualifies. |
| Remove `#define ShowCounts` | `2` | The compiler receives only the final output statement. |
| Use `#define ShowCounts false` | `4`, `2` | The condition checks presence. |
| Set the local to `7` just before the loop | `7`, `0` | A runtime assignment changes the local only. |

A literal can also be part of a runtime calculation. In `#[MinimumLinksReview]+l_iOffset` only the marked reference comes from the symbol table. A change to `l_iOffset` affects the next evaluation without rebuilding the program.

## Reading symbols and conditions

| Source form | Question it answers |
| --- | --- |
| `#define Name` | Is a compile-time flag present? |
| `#define Name 4` | Which literal should a marked reference supply? |
| `#[Name]` | Which compile-time value is requested here? |
| `#ifdef Name` or `#ifndef Name` | Does this definition exist at this point? |
| `#if`, `#else`, `#endif` | Which source reaches the compiler for this build? |
| `#undef Name` | Where does this definition cease to be available? |
| `#include "Name.hnh"` | Which additional source should be processed here? |

Use a bare name in the definition and a marked reference when using its value in an expression. Whitespace, indentation and case conventions can make a symbol easier to recognize. They do not decide which namespace the source uses.

The compiler's preprocessor tests deliberately use a runtime local and a definition with identical spelling. This small diagnostic breaks the usual naming convention to expose the distinction.

```harbour
#SafeOn
#define Threshold 4

function Main()
local Threshold Integer := 3

? Threshold
? #[Threshold]
? #[threshold]

return NULL
```

The three values are `3`, `4` and `4`. In application code, call the local `l_iThreshold` and retain the spelling of the defined name. Identifier comparison and Text comparison are separate operations. The preprocessor also exercises Unicode case folding in identifiers. Those rules do not give a Text search the same behavior.

The characters `#[Threshold]` inside a quoted Text literal are data. The diagnostic `? "#[Threshold]"` displays the spelling. Put the reference outside the quotes to display its value. This is especially useful when generating documentation or HN source from HN itself.

## Choosing a source profile

`#SafeOn` expresses a limit on the kind of transformations a source uses. It is useful for declarations, constants, platform selection and most application headers. `#SafeOff` enables deliberate source conversions. These profiles concern preprocessing. They do not control runtime bounds checks, exception handling, memory protection or the privileges of an executing program.

| Facility | `#SafeOn` | `#SafeOff` |
| --- | --- | --- |
| Includes, compile-time conditions and literal definitions | Yes | Yes |
| Explicit `#[Name]` references | Yes | Yes |
| Zero-argument definitions containing more general token text | Restricted to the safe literal forms | Permitted by the advanced profile |
| `#ConvertExpression` and `#ConvertStatement` | Excluded | Available |
| Function-like `#define Name(args)` | Excluded | Excluded from ordinary HN source |
| Inherited command and translation spellings | Excluded | Reserved for migration |
| Implicit substitution of a bare runtime name by an ordinary definition | Excluded | Excluded |

State the intended profile explicitly when porting a header or publishing an example. Older sources and transition builds can have different defaults. A header that declares literal limits should be usable without giving every file the ability to install conversions.

A private migration facility named `#AllowDirectVariableInvocation` exists in the transition design for inherited definitions and rewrite spellings. It implies the advanced mode and conflicts with `#SafeOn`. Keep it out of new headers. A converted module should no longer depend on it.

## Expression and statement conversions

The HN preprocessor test suite checks an expression that adds 41 and a statement that passes a captured operand to a function. The following self-contained version keeps that arithmetic and uses an ordinary output routine to make the expansion visible.

```harbour
#SafeOff
#ConvertExpression AddOffset(<iValue>) => ((<iValue>)+41)
#ConvertStatement ShowResult <iValue> => WriteResult(<iValue>)

//======================================================================================================================
function Main()
local l_iResult Integer := AddOffset(1)

ShowResult l_iResult

return NULL
//======================================================================================================================
function WriteResult(par_iValue Integer Required)
? par_iValue

return NULL
//======================================================================================================================
```

Read `<iValue>` as a marker in a source pattern. The matching input replaces the corresponding marker on the right of `=>`. After these two conversions, the relevant statements have the following meaning.

```harbour
local l_iResult Integer := ((1)+41)

WriteResult(l_iResult)
```

The output is `42`. There is no runtime call frame for `AddOffset`. There is one for `WriteResult`. Changing the source expression to `AddOffset(2*3)` produces `47`. Parentheses preserve the operand's grouping and the grouping of the complete replacement.

### Count the evaluations

This rule deserves careful review even though the arithmetic looks straightforward.

```harbour
#ConvertExpression Twice(<x>) => ((<x>)+(<x>))
```

The source `Twice(ReadNext())` expands to two calls of `ReadNext()`. If the calls advance a position, the operation consumes two entries. A function taking one value evaluates the supplied expression once before entering the function. A local also makes the intended evaluation explicit.

```harbour
local l_iValue Integer := ReadNext()

? l_iValue+l_iValue
```

Use a normal function for computations that need a stable value, an argument contract, a breakpoint or a reusable result. Use a conversion when the source form itself is the reason for the rule. Check every marker for repeated use, omitted use and changes to evaluation order.

## Porting a Harbour header

The familiar pairs of Harbour directives encode an important difference in matching. Some old programs rely on abbreviated keywords. A direct search-and-replace can preserve every full spelling while silently losing an abbreviated form.

| Harbour Legacy form | Meaning to recover | HN review |
| --- | --- | --- |
| `#translate` | Token pattern with inherited abbreviation behavior | Inventory abbreviated uses, expand them and review an expression conversion. |
| `#xtranslate` | Full-keyword token pattern | Review for `#ConvertExpression`. |
| `#command` | Statement pattern with inherited abbreviation behavior | Inventory abbreviated uses before choosing the full statement pattern. |
| `#xcommand` | Full-keyword statement pattern | Review for `#ConvertStatement`. |
| Literal `#define` | A build-time value | Retain the definition and mark value references explicitly. |
| Function-like macro | A computation or a source rewrite | Choose a function or an explicit conversion after checking evaluation count. |

Both HN conversion forms use full-keyword matching. Case-insensitive matching does not license a shortened keyword. Test the spelling that appears in the callers, including old command files and generated source.

### A real conversion that can be removed

The Harbour_EL header `hb_el.ch` implemented `TRY` by opening a sequence with a break handler. It translated `CATCH` to recovery, `FINALLY` to the cleanup clause and `ENDTRY` to the end of the sequence. That made structured-looking source available to programs using Harbour.

HN recognizes the exception constructs in its grammar. The compiler can check the catch binding, the position of a rethrow and the control flow through cleanup. Carrying over the old conversions would hide those constructs from the HN parser. Remove the inherited rules for this group together and review what each old recovery block caught. In particular, a break payload and an HN Error have different contracts. See [Error handling and exceptions](HarbourNova_Error_Handling_and_Exceptions.md).

Another useful review is a header that implements multiline Text with streaming pragmas. HN's `text to` block has its own indentation and line-ending rules. Compare the resulting Text including the last line ending before replacing a legacy expansion.

## Includes, incremental builds and debugging

The include guard in `LinkIndex.hnh` defines a flag on first entry. A second visit in the same preprocessing context skips the definitions. A guard cannot make two different headers with the same guard name safe to use together. Choose names specific to the header.

To reproduce an unexpected result, retain the source, effective profile, definitions supplied by the build and the set of include directories in search order. Check the following in sequence.

1. Identify the source selected by the active target. Confirm that the intended header was found, particularly if two packages contain the same filename.
2. Find the definition active at the use, including conditional branches and intervening `#undef` directives.
3. Establish whether the line uses a value, a full statement conversion or an expression conversion. For each rule, write down the resulting tokens and count the evaluations.
4. Check the expanded expression under the ordinary HN type and operator rules. A valid match can produce a type error.
5. Rebuild the affected target. Verify that the launched executable or loaded HNB contains the revised source.

The build can reuse work only when the relevant compiler inputs still agree. A changed included definition can invalidate a compilation even if the timestamp and contents of `Main.hnp` are unchanged. The same header can also contribute different code under two profiles.

Preprocessing and source debugging answer different questions. A conversion trace explains what the compiler received and where it came from. Source-level debugging identifies the original source associated with an instruction in the running product. When inspecting a previously loaded module, the copy currently in the editor may be newer. Use the module identity and its recorded source information.

## Related reading

[Build toolset and editors](HarbourNova_Build_Toolset_Developer_Overview.md) · [HNB Modules and compilation](HarbourNova_HNB_Modules_and_Compilation_Options.md) · [Application Coding Standard](HarbourNova_Application_Coding_Standard.md) · [From Harbour Legacy to HarbourNova](From_Harbour_Legacy_to_HarbourNova.md)
