<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# HarbourNova

**A modern programming language for data-oriented applications.**

HarbourNova (HN) builds on xBase and Harbour. It brings exact decimal arithmetic, Unicode text, native collections, local relational queries and concurrent work into the same programming language. Familiar constructs such as a WorkArea alias and a CodeBlock sit alongside typed function signatures, multiple return values and explicit rules for sharing data.

This public repository contains the HarbourNova design documents. Each article explains an area of the language or its tools, the decisions behind it and how those decisions affect application code.

## Start here

**[From Harbour Legacy to HarbourNova](design/From_Harbour_Legacy_to_HarbourNova.md)** follows a routine through both languages, then compares Unicode identifiers, function calls, data types, classes, database access, threading, compilation and deployment. It also shows how `hnmake` takes over from `hbmk2` using a two-project example from the Local Sandbox. The final section gives a practical order for migrating an existing Harbour application.

If you are exploring HN for the first time, start with the type system and multiple return values. For a working installation, the Local Sandbox walkthrough includes two supplied programs and their expected output. For a particular design question, use the index below.

## Language and application code

| Design document | What it covers |
| --- | --- |
| [The HarbourNova preprocessor](design/HarbourNova_Preprocessor.md) | Header files, explicit symbolic values, conditional builds, safe mode and the conversion of Harbour commands and expressions. |
| [The HarbourNova type system](design/HarbourNova_Type_System.md) | How declarations affect assignment, NULL, omitted arguments, conversions, result lists and collection contents. |
| [Multiple return values](design/HarbourNova_Multiple_Returns_Developer_Overview.md) | Declaring and receiving related results, selecting positions and distinguishing a result list from one Array. |
| [Classes](design/HarbourNova_Classes.md) | Properties, methods, inheritance, construction, object lifetime, access control and the two member selectors. |
| [DataObjects](design/HarbourNova_DataObjects.md) | Projecting SQL rows, working with runtime property names, sealing the property set and identifying read-only results. |
| [Error handling and exceptions](design/HarbourNova_Error_Handling_and_Exceptions.md) | Returned and raised Errors, recovery, cleanup, propagation, causes and diagnostics across Task boundaries. |
| [Application Coding Standard](design/HarbourNova_Application_Coding_Standard.md) | Naming, layout, comments, headers, SQL aliases and complete source examples that apply the conventions together. |

## Values and data processing

| Design document | What it covers |
| --- | --- |
| [The Number data type](design/HarbourNova_Number_Data_Type.md) | Exact decimal arithmetic, precision, scale, rounding, storage and consistency between application code and Local SQL. |
| [Temporal data types](design/HarbourNova_Temporal_Data_Types_Developer_Overview.md) | Dates, times, timestamps, time zones, elapsed durations and calendar intervals. |
| [Text, Unicode and binary data](design/HarbourNova_Text_Unicode_and_Binary_Data.md) | Counting characters and bytes, preserving exact data, choosing an encoding and handling invalid input. |
| [JSON](design/HarbourNova_Json_Data_Type.md) | Parsing, accessing and editing Json values, distinguishing null from missing data and choosing a view or a snapshot. |
| [Native collections](design/HarbourNova_Native_Collections.md) | Choosing an Array, Hash, Set, CountedSet, Stack, Deque, Queue or Tensor. Examples cover duplicates, ordering, empty operations and sharing. |
| [Tensors](design/HarbourNova_Tensors_Developer_Article.md) | Shape, rank, resizing, dense and sparse storage, and dictionary encoding of repeated values. |
| [Local SQL](design/HarbourNova_Local_SQL_Developer_Overview.md) | Native Cursors, independent WorkAreas, parameter bindings, joins, aggregation and the choice of a Cursor or row objects as output. |
| [Multithreading, Jobs and Tasks](design/HarbourNova_Multithreading_Jobs_and_Tasks.md) | Starting and observing work, limiting concurrency, transferring values, managing failures and scheduling TaskTimer invocations. |

## Building, testing and using the tools

| Design document | What it covers |
| --- | --- |
| [Build toolset and editor integration](design/HarbourNova_Build_Toolset_Developer_Overview.md) | Building with `hnmake`, selecting targets and profiles, managing workspaces, packaging resources and explaining a rebuild. |
| [HNB Modules and compilation options](design/HarbourNova_HNB_Modules_and_Compilation_Options.md) | Generated C, p-code, runtime services, module checks, calling exported functions and classes, debugging and replacement. |
| [HN Web Foundation](design/HarbourNova_Web_Foundation.md) | The browser components used by DataWharf and the editor, with a form you can inspect and a walkthrough of how each host handles actions. |
| [HN Central and the Local Sandbox](design/HarbourNova_Central_and_the_Local_Sandbox.md) | Opening installed examples, making a personal copy, compiling, running, debugging, comparing output and refreshing project news. |
| [HNTest](design/HarbourNova_HNTest_Developer_Overview.md) | Selecting tests, checking positive and negative cases, interpreting results and retaining evidence of what ran. |
| [Agent Skills](design/HarbourNova_Agent_Skills_Developer_Overview.md) | Using project guidance, examples, tool commands and verification steps for AI-assisted HN development. |
| [Native performance after the Beta](design/HarbourNova_Post_Beta_Native_Performance_Developer_Overview.md) | The measurement plan, C implementation priorities and possible uses for Rust while preserving language behavior. |

[Browse the design folder](design/)

## Reading the design documents

The articles describe the HarbourNova design as it evolves. They include implemented behavior, design decisions and explicitly identified work for later development. Availability depends on the compiler, runtime, packages and editor extension in a particular distribution. Consult the release notes for that distribution before relying on a feature.

A complete source example identifies its entry point. Short excerpts assume the declarations or data described next to them. Where a document shows an expected failure, the diagnostic or returned Error is part of the example.

## Follow the project

- [HarbourNova website](https://harbournova.org/)
- [HarbourNova users community](https://groups.google.com/g/harbournova-users)
- [HarbourNova on GitHub](https://github.com/harbournova)

Questions, feedback, and real application use cases are welcome. For feedback on a document, please identify the article and section so the discussion can stay focused.

## License and copyright

Copyright 2026 Eric Lendvai (WA-USA)

Unless a file or an identified portion states otherwise, the original HarbourNova documentation and other original material in this repository are licensed under the **GNU General Public License, version 3 or, at your option, any later version** (`GPL-3.0-or-later`).

See [LICENSE.txt](LICENSE.txt) for the full license and [COPYRIGHT.md](COPYRIGHT.md) for the copyright notice, scope, and treatment of separately licensed material.
