<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# HarbourNova Agent Skills: AI-driven application development

*Giving AI development agents the knowledge of HarbourNova they need to design, write, build, debug, and maintain real applications.*

**Developer overview — updated December 18, 2026**

> **Scope:** This article describes the official HarbourNova Agent Skills design for HN1. It explains how application developers can give their preferred AI development environment release-specific HN knowledge, how that knowledge is organized and distributed, and how it can be used throughout an application's development lifecycle.

## Why I want HarbourNova to include Agent Skills

One of the objectives of HarbourNova is to make it practical to develop sophisticated business and data-oriented applications with the assistance of artificial intelligence. I want developers to spend more of their time defining what an application should accomplish, deciding how it should behave, and reviewing the result, rather than repeatedly writing routine code or explaining the same technical rules to an AI model.

AI development tools have become remarkably useful at understanding requirements, generating code, analyzing existing applications, and diagnosing problems. However, their effectiveness depends on more than the intelligence of the model. They also need accurate information about the programming language, its libraries, its development tools, and the application in which they are working.

This is particularly important for HarbourNova. An AI model may recognize xBase syntax and have extensive knowledge of Clipper, Harbour, or Visual FoxPro. That knowledge is useful background, but HarbourNova has its own language rules, datatypes, APIs, error contracts, and build system. Similar-looking syntax does not necessarily have identical semantics.

A model may therefore generate code that looks entirely reasonable to an experienced xBase developer and still be wrong for HN. It may invent a plausible function name, use an inappropriate datatype, misunderstand a multiple-return operation, or suggest a build command intended for another language or toolchain.

**I want the official knowledge needed to develop HarbourNova applications to be distributed with HarbourNova itself, in a form that AI development agents can use directly.**

This is the purpose of HarbourNova Agent Skills.

## What is an Agent Skill?

An Agent Skill is a reusable collection of instructions and supporting information that an AI agent can load when performing a relevant task. It can teach an agent how to work with a particular language, framework, application, or development process without requiring that knowledge to have been included in the model's original training.

HarbourNova adopts the open [Agent Skills specification](https://agentskills.io/specification). A skill is organized as a directory with a `SKILL.md` file describing its purpose and instructions, together with any supporting references or examples needed to carry out its work.

The first official HN skill is named **`harbournova-development`**. It is a general-purpose application-development skill covering the development, maintenance, building, debugging, review, and modernization of HarbourNova applications. Specialized skills can be introduced where there is a demonstrated need for them.

A skill is different from several other things developers may associate with AI or programming:

| Component | Responsibility |
| --- | --- |
| **AI model** | Understands requests, reasons about problems, and proposes solutions. |
| **AI development agent** | Uses the model to work with files, development tools, and the application, within its permitted environment. |
| **HarbourNova Agent Skill** | Supplies HN-specific knowledge, reference material, and a workflow for using that knowledge correctly. |
| **Application instructions** | Describe the particular application's architecture, coding conventions, business rules, and restrictions. |
| **HN compiler and runtime** | Determine whether HN source is valid and provide the application's actual execution behavior. |
| **`hnmake`** | Coordinates project configuration, dependencies, compilation, and the selected build and execution workflows. |

The skill does not replace the model, the compiler, the programmer, or the documentation. It connects the AI agent to the knowledge and tools it needs to work with HN.

There is no special AI syntax to add to an HN application, and the application does not have to contain an AI component. The skill is a development resource, not a dependency that must be linked into the resulting executable.

## A language does not have to be widely represented in AI training data

Historically, the popularity of a programming language has had a significant influence on the amount of examples, tutorials, and technical discussions available about it. This also affects the background knowledge an AI model may have when asked to write code in that language.

For a new language, or a language undergoing substantial changes, waiting for future AI models to learn its latest syntax and API contracts would be a poor development strategy. Even an extensively represented language has version-specific behavior that a model can misunderstand.

Agent Skills offer a different approach. An agent can consult the language's own technical references at the time it needs them. A model that has never encountered a particular HN feature during training can reason about that feature using its documented rules and examples.

This does not require retraining an AI model each time HN introduces a new function or changes an interface. It also allows an older application to retain the documentation appropriate to its own release instead of depending on what the model remembers about the latest version.

**The amount of HarbourNova knowledge contained in a model's training data should not be the determining factor in whether that model can be useful for HN application development.** The model still needs sufficient reasoning and coding ability, but the skill provides the domain-specific foundation on which to apply those abilities.

## The information provided by the HarbourNova skill

The skill organizes HN knowledge by subject, so an agent can find the material relevant to the application change it is making.

| Subject | Examples of the knowledge an agent can consult |
| --- | --- |
| **Language** | Source files, declarations, variable scope, expressions, control flow, functions, methods, classes, and other language rules. |
| **Values and datatypes** | `Number`, `Text`, `NULL`, numeric precision, Unicode, and appropriate type selection. |
| **Temporal types** | Dates, local times, timestamps, elapsed durations, calendar intervals, and time-zone considerations. |
| **Functions and errors** | Parameter contracts, named arguments, multiple return values, structured errors, and cleanup behavior. |
| **Collections and Tensors** | Collection operations, indexing, mutation, sharing, ownership, and multidimensional data where supported by the target. |
| **Data and SQL** | Cursors, WorkAreas, Local SQL, parameter binding, and database-related boundaries. |
| **Concurrency** | Tasks, shared values, synchronization, and the restrictions that apply to concurrent execution. |
| **Modules and interoperability** | HNB modules, integration with other languages, embedded resources, and relevant ownership contracts. |
| **Web applications** | HNWF and FastCGI-related development considerations within the target's supported capabilities. |
| **Build and debugging** | HN project definitions, toolchain selection, `hnmake`, build results, and diagnostics. |
| **Migration** | Moving Harbour or Visual FoxPro application logic to HN without assuming that inherited language or API behavior is equivalent. |

These are knowledge areas, not a list of capabilities guaranteed to exist in every HN installation. The skill determines which instructions and interfaces apply to the selected release and target before recommending them.

The API material includes more than a collection of function names. When an agent selects a function or native member, it needs to know the accepted parameters, result count and types, applicable defaults, receiver, member kind, and relevant error and ownership behavior. A property is not interchangeable with a method simply because they have similar names.

Consider a change to an invoice calculation. The agent needs the application's declaration for `p_nBalance` and the HN release's [Number contract](HarbourNova_HN1_Number_Data_Type.md) for the remaining operations.

```harbour
local l_nAmount Number := l_oInvoice:p_nBalance:!Abs():!Round(2)
```

The first `:` selects an application property. Each `:!` calls a native method on the preceding Number. A change in punctuation can select a different operation even when both spellings are valid. An application can, for example, declare its own `ClassName` while `:!ClassName` still reports the object's runtime class. The [classes overview](HarbourNova_HN1_Classes.md#application-and-native-members) explains how HN keeps the two meanings separate.

## Why the skill is part of the HarbourNova release

I consider the relationship between a programming language and its AI-oriented knowledge to be particularly important. A generic, independently maintained skill could easily become inaccurate as the compiler, runtime, or public APIs evolve.

HarbourNova therefore maintains the official skill as part of the same development and release lifecycle as the language and its tools.

A release provides more than executable programs. It also defines the contracts under which application developers use those programs. The corresponding skill describes those same contracts in a form suitable for AI-assisted development.

The relationship can be illustrated as follows:

```text
          HarbourNova language and toolchain
                         |
        +----------------+----------------+
        |                |                |
     Compiler          Runtime      Language, API and
     and hnmake                     build contracts
        |                |                |
        +----------------+----------------+
                         |
                 Selected HN release
                         |
        +----------------+----------------+
        |                                 |
  Application toolchain          Release-matched skill
        |                                 |
        +----------------+----------------+
                         |
                AI-assisted HN project
```

The diagram represents the common release identity, rather than implying that the skill is generated directly from the compiler executable. Its reference material comes from the appropriate language specifications, authoritative catalogs, and reviewed application guidance.

Where practical, exact API information is generated from HN's canonical machine-readable catalogs. Behavioral explanations and workflows supplement those generated references. Small HN examples are qualified against the toolchain for which they are distributed.

This reduces the risk that a compiler, an API reference, and an AI skill describe three different versions of the same language feature.

### Working with several HN releases

Consider a developer maintaining an older inventory application while creating a new order-processing application using a newer HN release.

| Application | Development environment |
| --- | --- |
| Inventory application | Its selected HN toolchain and corresponding skill. |
| New order-processing application | Its independently selected HN toolchain and corresponding skill. |

The agent should not automatically select the newest compiler or recommend newer APIs to the older application. The application's target takes precedence.

HN's design uses the product release, source/build identity, contract identities, and applicable platform, runtime, and package information to establish a match. A version number by itself is not sufficient to prove that two toolchains and their skills are interchangeable.

If the agent cannot establish the target, it should identify the ambiguity before making changes that depend on it. If a capability cannot be established for the selected target, the agent should not invent an API, silently upgrade the project, or substitute a different semantic behavior merely to produce compilable code.

A toolchain upgrade becomes an explicit application-development decision, including the corresponding skill upgrade. Several HN versions can be retained separately without mixing their reference material in the same active skill location.

## The skill loads knowledge as it is needed

Providing an entire language reference, every API contract, and every example in the initial prompt would make an AI session unnecessarily large. Most application changes do not require information about every part of the language.

The Agent Skills approach uses **progressive disclosure**: the agent discovers the skill from a short description, loads its principal instructions when the task requires them, and reads the relevant supporting material as needed.

The conceptual organization of the HN skill is straightforward:

```text
harbournova-development/
    SKILL.md
    release.json
    references/
        ... language and datatype guidance ...
        ... API index and API families ...
        ... feature availability ...
        ... build, debugging, and migration guidance ...
    examples/
        ... HN source and example projects ...
```

`SKILL.md` provides the main working instructions and guides the agent to the appropriate references. `release.json` identifies the intended HN release and package. The references describe specific language and API subjects, including feature availability. Examples illustrate supported patterns using real HN source and project definitions.

For example, an agent modifying invoice calculations might consult numeric precision and error-handling guidance, then look up only the particular `Number` operations needed for the calculation. It does not need to load the complete Tensor, web application, or concurrency documentation to perform that task.

This organization can reduce unnecessary context consumption, repeated explanations, and corrective iterations. The amount of improvement depends on the model, the task, and how the agent actually uses the skill.

## Who can use HarbourNova Agent Skills?

I intend the skill to be useful to more than one category of developer.

| Developer | How the skill can help |
| --- | --- |
| **Experienced Harbour and Clipper developers** | Retain their knowledge of business application design while learning where HN introduces different language, datatype, API, and build contracts. |
| **Visual FoxPro developers** | Analyze existing business logic and data-processing code, identify semantic differences, and migrate selected functionality to the HN model. |
| **Developers coming from other languages** | Use an AI agent as a guide to HN's language, data model, and development workflow without first mastering the entire language reference. |
| **New HN developers** | Learn from contextual explanations and small examples while creating their first projects and diagnosing errors. |
| **Experienced HN developers** | Delegate routine implementation, refactoring, code review, investigation, and documentation while preserving their application architecture. |
| **Application development teams** | Give developers and agents a consistent release-specific foundation across different development environments and working sessions. |

A business-domain expert working with a capable AI agent may also be able to express requirements at a higher level than someone writing every line of source manually. That can make HN more approachable, but does not eliminate the need for technical review, correct requirements, security analysis, or verification of the resulting application.

The skill is designed for application development. It does not require access to the HarbourNova compiler's private development repository or the instructions used to maintain the HN implementation itself.

## Choosing an AI development environment

I do not want HarbourNova developers to be required to use a particular AI vendor, model, editor, or paid service.

The use of the open Agent Skills format is intended to make the same official HN knowledge portable between compatible development agents. Examples of agent environments with documented skills mechanisms include:

| Environment | How a developer can use the skill in principle |
| --- | --- |
| **OpenAI Codex** | Provide the skill to a compatible Codex CLI or editor-based agent working on the HN project. |
| **Claude Code** | Make the skill available in the project's skills directory and invoke it directly or through task relevance. |
| **GitHub Copilot** | Use a compatible agent environment, including the VS Code Copilot agent, with the project's skill resources. |
| **Cursor, Gemini CLI, and OpenCode** | Use the corresponding client's documented skill discovery and activation mechanisms. |
| **VSCodium** | Use a compatible installed AI agent or extension that supports the Agent Skills format. The editor alone does not determine skill support. |

The precise installation location, invocation syntax, permissions, and automatic discovery behavior are responsibilities of the particular agent environment. The common HN skill does not depend on proprietary hooks or a vendor-specific extension to the format. Client compatibility also depends on the agent's ability to read the supporting files and, for implementation tasks, use the selected development tools.

A practical setup is to:

1. Select the HarbourNova release that the application will target.
2. Obtain the official skill folder associated with that release.
3. Make the whole folder available to the AI agent using its documented project-scoped skills mechanism.
4. Ensure the agent can access the application's selected HN compiler, runtime, `hnmake`, and any required native toolchain.
5. Select the skill explicitly, or let a compatible agent discover it for an HN-related task.

Keeping the complete skill folder together matters: the main instructions refer to additional local reference files, release information, and examples. Copying only `SKILL.md` would omit much of the knowledge the agent needs.

The skill's reference material is designed to be available offline. Consulting it does not require access to a HarbourNova documentation service, an MCP server, or the private HN source. Whether the AI model itself can operate without an Internet connection depends on the chosen model and agent environment. A hosted AI service can still require network access, an account, and payment under its own terms.

## An example: developing a business application with an AI agent

Suppose I want to develop an order-processing application that calculates invoice totals, applies discounts, and reports invalid input without losing the reason for the failure.

Rather than describing HN's numeric representation, syntax, and error system in every request, I could give an agent the following task after making the HN skill available to it:

```text
Use the harbournova-development skill and the HN release selected by
this project.

Implement the invoice-total calculation for this application.

Use exact decimal arithmetic. Calculate line totals, discounts, and
invoice totals according to our business rules. The final currency
rounding policy is specified in the application documentation.

Return a meaningful structured failure for invalid quantities or
prices. Preserve the existing public application interface unless
we agree to change it.

Add focused checks for normal calculations, rounding boundaries,
invalid inputs, and empty invoices. Build and run the relevant
checks using the project's existing toolchain.

Explain the changes and report what was actually verified.
```

The important part of this request is the application's behavior. I should not have to supply the complete specification of HN's `Number` datatype, the syntax of multiple return values, or a list of all the supported `hnmake` options. Those are language and toolchain questions for the agent to resolve from the release-specific knowledge provided by the skill.

The agent's work should follow a recognizable development cycle:

| Step | What the agent should do |
| --- | --- |
| **Understand** | Inspect the project and the business rules. Identify important ambiguities, such as when discounts and rounding are applied. |
| **Select** | Determine the application's HN target and consult the relevant numeric, callable, and error-handling contracts. |
| **Implement** | Use the appropriate supported HN source constructs while preserving the existing application architecture. |
| **Build** | Use the project's existing build configuration and matching `hnmake`/toolchain, rather than inventing a separate build procedure. |
| **Verify** | Run focused application checks, inspect actual compiler diagnostics and program behavior, and correct problems within the task's scope. |
| **Report** | Explain what changed, which checks ran, their outcomes, and any unresolved issues or verification limits. |

The developer can then inspect the implementation, evaluate the application-specific policy choices, and determine whether the result satisfies the requirements.

### A small example of language knowledge that matters

HarbourNova's multiple-return design allows a function to return more than one separately declared result:

```harbour
function DescribeCount(par_iCount Integer Required) returns (Text,Integer)
return "items",par_iCount
```

The receiving code declares separate destinations and receives the corresponding values:

```harbour
local l_cLabel Text
local l_iCount Integer

l_cLabel,l_iCount := DescribeCount(3)
_,l_iCount        := DescribeCount(4)
```

The second call deliberately discards the first result. This is not an Array returned as a single value, nor is it permission to treat any multiple-return call as an ordinary scalar expression.

A general-purpose model might assume tuple assignment rules from Python, a single-result convention from traditional xBase, or another language's destructuring syntax. The HN skill directs the agent to the precise HN declaration, receiving, discard, and result-count rules for the applicable target.

The same principle applies when a financial calculation needs exact decimal values rather than binary floating-point approximations, or when error-handling code must distinguish a returned Error value from a raised exception.

## Working with existing Harbour and Visual FoxPro applications

The skill can be especially useful to developers who have substantial existing application code and want to preserve years of accumulated business knowledge.

Moving an application to HarbourNova is not simply a matter of changing source extensions or substituting function names. The existing program may depend on implicit conversions, global state, work-area selection, specific date or numeric behavior, legacy error conventions, and third-party libraries.

An AI agent can use its knowledge of the original environment to understand that code and the HN skill to identify the appropriate destination contracts.

For example, a developer might request:

```text
Analyze this existing Visual FoxPro invoice module and explain its
business behavior before changing it.

Identify assumptions about numeric rounding, NULL values, date
handling, cursor selection, and database access.

Using the harbournova-development skill for the selected HN
release, propose the HN equivalents where they preserve the
required behavior. Identify the areas requiring a design decision
instead of guessing or inventing an API.

Migrate one calculation at a time and compare its results with
representative reference cases from the original application.
```

HNConvert and the skill have complementary responsibilities. HNConvert helps with supported source and project conversion. The agent can help analyze intent, understand conversion results, resolve application-specific issues, and redesign sections that should use native HN behavior.

The goal is not to make HN emulate every behavior of Harbour or Visual FoxPro. It is to help developers retain their application knowledge while taking advantage of HarbourNova's own architecture.

## From generating code to developing applications

Code generation is only one part of application development. A useful development agent also needs to be able to work with an existing project over time.

The same skill can help an agent understand an unfamiliar HN module, explain a compiler diagnostic, identify an inappropriate datatype, review a function's result contract, reorganize a set of source files, or prepare a focused regression check. It can help investigate a debugging problem without assuming that the most recently built executable is necessarily the one the application is intended to run.

The HN project model is particularly useful here. Project and workspace files describe the application's sources, targets, profiles, dependencies, resources, and execution settings. The command line and editor workflows use these shared definitions. An AI agent can work with them without constructing an independent, agent-only build system.

This matters when a developer returns to a project after several months, switches from Windows to Linux, or changes AI development environments. The application configuration and its selected HN release remain the reference points. The agent's role is to understand and operate within those constraints.

A conversation may end, but the project and its knowledge resources remain available for the next session.

## Official language knowledge and application-specific knowledge

The HarbourNova skill tells an agent **how to develop with HN**. It cannot tell the agent **how a particular business operates**.

For example, the skill can explain how to represent an exact decimal value or use an applicable rounding operation. It cannot decide whether a particular company rounds each invoice line, the subtotal, or the final total. That is an application requirement.

Official examples and templates use the HarbourNova Application Coding Standard. It explains conventions such as `par_iCount` for an Integer parameter and `l_iCount` for a local Integer. The language accepts other naming styles. When assisting with an existing application, an agent should follow the project's chosen conventions while preserving the public interface.

I expect developers to combine the official skill with project-specific instructions and documentation. Those instructions can record the application's architecture, naming conventions, database schemas, transaction boundaries, coding guidelines, and business rules.

A team's own reusable development skills may complement the official HN skill. One might explain how its organization structures accounting modules or how its application validates customer records. Such guidance belongs to the application or organization, rather than to HarbourNova's language contracts.

This separation allows a new agent to acquire both kinds of knowledge without confusing a local project convention with a rule of the programming language. Application instructions can narrow permitted operations, but cannot make an unavailable HN API exist or change the semantics enforced by the compiler and runtime.

## Why this can be particularly effective for AI-driven development

I believe that the combination of an expressive language, explicit language contracts, integrated development tools, and release-matched AI knowledge can make HarbourNova an especially productive environment for AI-assisted business application development.

| Design characteristic | Potential advantage for AI-assisted development |
| --- | --- |
| **Explicit language and API contracts** | The agent can look up actual parameter, result, and behavior requirements rather than relying on plausible guesses. |
| **Optional explicit datatype declarations** | Application intent can be more visible to both the compiler and the agent, while dynamic programming remains possible where appropriate. |
| **Business-oriented native datatypes and data operations** | The agent can express important application concepts using the language's own abstractions instead of recreating them repeatedly. |
| **A common project and build model** | The agent and developer can build and inspect the same application using the same configuration. |
| **Release-matched reference material** | Maintenance work can respect the older application target instead of inadvertently introducing newer interfaces. |
| **Focused, local knowledge** | The agent can consult the relevant subject without repeatedly searching the Internet or filling its context with unrelated documentation. |
| **Executable verification** | Proposed solutions can be checked against the actual HN compiler, runtime, and application expectations. |
| **A portable skill format** | Developers can select an AI environment appropriate to their needs without redesigning their HN knowledge resources for each vendor. |

These characteristics are mutually reinforcing. Good documentation alone cannot verify a program. A compiler alone cannot infer the developer's business requirements. A powerful AI model alone cannot guarantee knowledge of a particular release. Combining all three with the application's own requirements gives an agent a much better foundation for useful work.

This can reduce the time spent correcting invented APIs, explaining language differences, and reconciling project configurations. It can also allow more of a developer's interaction with an agent to take place at the level of application requirements and architectural decisions.

The potential is not limited to generating the first version of an application. Maintaining and improving existing applications may be an equally important use of the skill.

## Verification and responsibility

I want HarbourNova's official skill to be maintained with the same emphasis on correctness that applies to the language and its development tools.

The design uses several complementary forms of verification:

- Check that the skill's release information and API references agree with the authoritative HN contracts and the selected toolchain.
- Compile and execute representative examples and check their expected behavior, not merely their appearance as source code.
- Verify that the relevant agent environments can discover and load the skill and use its supporting resources.
- Evaluate representative development tasks with and without the skill under comparable conditions, measuring actual compilation, functional correctness, invented or unsupported APIs, corrective iterations, target selection, and available time and usage information.

This distinguishes a skill that is structurally valid from one that genuinely improves an agent's performance. It also distinguishes successful application development from the correct refusal to use a capability that is not admitted for the selected target.

No language skill can guarantee that an AI-generated application is correct, secure, maintainable, or suitable for production. An agent can misunderstand a requirement or fail to follow the information it has been given. A successful compilation does not establish that invoice calculations, access controls, concurrent operations, or database transactions are correct.

The application developer remains responsible for the requirements, architecture, review, and acceptance of the resulting software. Application-specific checks remain necessary; HNTest's qualification of HarbourNova itself should not be confused with testing every application developed using HN.

The official skill also does not grant permissions. It does not authorize an agent to disclose credentials, execute unreviewed downloaded scripts, change production data, perform destructive operations, or send application source to an external service. Those capabilities are governed by the chosen agent environment, its permissions, and the developer's instructions. The agent's actions should remain within the scope of the authorized task.

## A different development relationship with AI

HarbourNova is a single-developer initiative, and AI plays a substantial role in how I develop the language and its tools. I make the architectural decisions, define the intended behavior, and direct and review the development work.

I want HarbourNova application developers to be able to benefit from a similar relationship with AI: one in which the developer expresses the application requirements and makes the important technical and business decisions, while a capable agent helps translate those decisions into working software.

Agent Skills provide a way to preserve and distribute the knowledge the agent needs to participate in that process. They make HN's language and tooling knowledge available to the agent directly, rather than expecting each developer to teach the language anew in every conversation.

I see this as one of the most promising ways to develop HarbourNova applications with AI. It combines the productivity of an expressive, data-oriented programming language with the reasoning capabilities of modern development agents and a development workflow that can be checked against real tools and real application behavior.

**My objective is not simply to make AI capable of writing HarbourNova source code. It is to make HarbourNova a programming environment in which developers and AI agents can work together to design, develop, verify, and maintain dependable applications.**

## Related reading

- [Building HarbourNova applications: hnmake, projects, and editor integration](HarbourNova_Build_Toolset_Developer_Overview.md)
- [Testing HarbourNova: HNTest, hnmake, and dependable results](HarbourNova_HNTest_Developer_Overview.md)
- [Multiple return values in HarbourNova](HarbourNova_Multiple_Returns_Developer_Overview.md)
- [HN1 Number datatype](HarbourNova_HN1_Number_Data_Type.md)
- [HN1 temporal datatypes](HarbourNova_HN1_Temporal_Data_Types_Developer_Overview.md)
- [Local SQL in HarbourNova](HarbourNova_Local_SQL_Developer_Overview.md)
- [Agent Skills specification](https://agentskills.io/specification)
- [OpenAI Codex skills](https://developers.openai.com/codex/skills)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Agent Skills in Visual Studio Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [Cursor skills](https://cursor.com/docs/skills)
- [Gemini CLI skills](https://geminicli.com/docs/cli/skills/)
- [OpenCode skills](https://opencode.ai/docs/skills/)
- [Browse the public HarbourNova design articles](.)
- [HarbourNova users community](https://groups.google.com/g/harbournova-users)
