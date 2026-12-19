<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# HarbourNova Application Coding Standard

*Naming, layout, and interface conventions for HarbourNova applications, examples, and generated code.*

**Developer overview — updated December 19, 2026**

Take the files in this repository’s `design` directory. Each article has a title and can link to several other articles. For the following exercises, use one Cursor row per Markdown page, with its heading in the `Title` field. One line of HarbourNova (HN) code opens a WorkArea over that Cursor and gives the view a name.

```harbour
local l_waPages WorkArea := hn_CursorUse(l_curPages,"ListOfPages")
```

The Cursor contains the data. `l_waPages` holds a reference to a view with its own record position. `ListOfPages` is the registered alias the application uses to select the view, scan its records, or refer to it in Local SQL.

Follow the title of this page, `HarbourNova Application Coding Standard`, from the current record into application code.

| Where the developer sees the title | Example |
| --- | --- |
| Current record in a named WorkArea | `ListOfPages->Title` |
| Source field in a Local SQL expression | `ListOfPages.Title` |
| Local Text variable | `l_cTitle` |
| Text parameter inside a function | `par_cTitle` |
| Instance property on a page object | `l_oPage:p_cTitle` |

**The spelling tells the reader where to look for the value.** A change to the current record, a change to a local variable, and a change to an object's property can have quite different consequences.

That distinction is one of the reasons for the HarbourNova Application Coding Standard (ACS). It draws on conventions used in the DataWharf application and extends them to HarbourNova's datatypes, native classes, multiple return values, Tasks, and local data processing.

## Where the standard applies

HarbourNova uses the standard for official examples, demonstration applications, source listings in developer documentation, and generated application templates. The same conventions give [HarbourNova Agent Skills](HarbourNova_Agent_Skills_Developer_Overview.md) a consistent way to write application code when this style is selected.

Developers can choose their own conventions for independent applications and personal examples. For a team adopting the standard, it helps to distinguish a language rule from a coding convention or a recommendation.

| Kind of decision | Example | What it means |
| --- | --- | --- |
| HN language or API rule | `:!Scale` reads a native Number property. | The selector determines which operation HN performs. |
| Required coding convention | A local Integer name starts with `l_i`, as in `l_iCount`. | A conforming name identifies its scope, datatype, and purpose. |
| Recommended practice | Align related declarations and use a named WorkArea such as `ListOfPages`. | Use the convention where it helps express the operation and the interface permits it. |

The language and the published interface always determine what a program can do. Preserve existing database identifiers, external parameter names, inherited members, and literal data. An example showing earlier syntax or an intentional error should identify it explicitly.

For quick reference, see [datatype prefixes](#datatype-prefixes), [Json values](#json-values-and-json-text), [alignment](#source-layout), [blank lines](#line-spacing-and-blank-lines), [divider lines](#divider-lines), [comments](#comments-and-callable-documentation), and [preprocessor symbols](#preprocessor-symbols-and-constants).

## Reading a variable name

Consider `par_iMinimumLinks`. The `par_` prefix identifies a formal parameter, `i` identifies an Integer, and `MinimumLinks` describes its purpose. Each part answers a different question.

### Scope and role

| Declaration | Prefix | Example |
| --- | --- | --- |
| Local, including a block local | `l_` | `l_iLinkCount` |
| Formal parameter | `par_` | `par_iMinimumLinks` |
| Instance property | `p_` | `p_cTitle` |
| Class property | `sp_` | `sp_iNextNumber` |
| Static variable | `s_` | `s_hCache` |
| Global variable | `g_` | `g_cApplicationName` |
| Task static variable | `ts_` | `ts_iRequestCount` |

The descriptive part uses PascalCase. Familiar abbreviations can improve a name. For example, `l_cSQL` holds SQL text, `par_iPagePk` receives a page's primary key, and `l_errSQL` holds an Error associated with a query.

Class, function, and method names also use PascalCase. A function group can use a meaningful underscore, as in `Page_GetLinkCount()`. The `hn_` prefix belongs to HarbourNova core functions.

### Datatype prefixes

The datatype prefix describes the value the application expects. A developer familiar with Harbour will recognize several of the traditional prefixes. HN distinguishes more types, including Integer, BigInteger, Number, and Float.

| Datatype | Prefix | Example | Datatype | Prefix | Example |
| --- | --- | --- | --- | --- | --- |
| Text | `c` | `l_cTitle` | Boolean | `l` | `l_lAvailable` |
| Json | `json` | `l_jsonPage` | Text containing JSON | `c` | `l_cPageJSON` |
| Integer | `i` | `l_iLinks` | SmallInteger | `si` | `l_siFloor` |
| BigInteger | `bi` | `l_biCount` | Number | `n` | `l_nPrice` |
| Float | `f` | `l_fDistance` | Any | `x` | `l_xValue` |
| Date | `d` | `l_dRevision` | Time | `tm` | `l_tmClosing` |
| Timestamp | `dt` | `l_dtRevision` | TimestampTZ | `dtz` | `l_dtzArrival` |
| Duration | `dur` | `l_durElapsed` | Interval | `itv` | `l_itvRefreshPeriod` |
| Array | `a` | `l_aRow` | Hash | `h` | `l_hBindings` |
| Tensor | `tn` | `l_tnGrid` | Set | `set` | `l_setValues` |
| Stack | `stack` | `l_stackHistory` | Queue | `queue` | `l_queueRequests` |
| Deque | `deque` | `l_dequeEvents` | CountedSet | `cset` | `l_csetEntries` |
| Cursor | `cur` | `l_curPages` | WorkArea | `wa` | `l_waPages` |
| Object or known class instance | `o` | `l_oPage` | Error | `err` | `l_errDate` |
| CodeBlock | `cb` | `l_cbEligible` | Callable | `fn` | `l_fnDisplay` |
| Raw | `r` | `l_rPayload` | UUID | `uuid` | `l_uuidRequest` |

These are common entries from the HN datatype registry. Use the prefix and type spelling for the target release. A registered name alone says nothing about the availability of an operation on that type.

For a collection whose elements all have a known datatype, the standard recommends adding **one** element prefix. `l_acTitles` is an Array of Text values, `l_aiLinksPerTitle` is an Array of Integers, and `l_tnnPrices` is a Tensor used for Number values. A collection with mixed or unknown elements keeps its simple prefix. A Hash uses `h` because its keys and values have separate roles.

The name communicates intent. Declaring `l_aiLinksPerTitle Array` tells HN to expect an Array. Only the actual collection contract can restrict its elements to Integers.

### Json values and JSON text

HN has one native `Json` datatype. Use the lowercase prefix **`json`** after the scope prefix, as in `l_jsonPage` for a local, `par_jsonPage` for a parameter, and `p_jsonPage` for an instance property. The prefix stays the same whether the JSON value is an object, an array, a string, a number, a Boolean, or JSON `null`.

Read the heading of the Classes article from a JSON record. The original Text and the parsed value can coexist, so a caller can retain both the input spelling and the typed value.

```harbour
local l_cPageJSON Text
local l_jsonPage  Json
local l_errParse  Error

text to l_cPageJSON
    {
        "Title": "Classes in HarbourNova"
    }
endtext

l_jsonPage,l_errParse := hn_ParseJson(l_cPageJSON)
if l_errParse:!IsNotNull
    ? l_errParse:!Message
else
    ? l_jsonPage["Title"]
endif
```

In `l_cPageJSON`, the `c` identifies Text and `JSON` describes its contents. In `l_jsonPage`, `json` identifies the datatype itself. The key `"Title"` keeps the spelling used by the sender. In this example the lookup returns the Text value `"Classes in HarbourNova"`.

The order of the prefixes matters for collections. Use `l_jsonPages` for a single Json value whose root is an array. For an HN Array whose elements are Json values, the recommended compound name is `l_ajsonPages`. The `a` identifies the outer Array and `json` identifies each element.

The database representation does not change the prefix. Cursor fields with either the `JS` or `JSB` field code supply native Json values. Both use `json` in application variable names.

## A complete source example

Count relative Markdown links to other design articles, counting each occurrence including links to sections. In this set of five pages, JSON has 6, Native Performance has 0, Number has 3, Tensors has 2 and Classes has 4. These are the input counts for the exercise. Which pages meet a minimum of four, and how many links occur on those pages in total?

The complete `Main.hnp` below starts with the five counts in that order. It needs no files or database connection. The routine accepts any nonnegative counts supplied under the same contract.

```harbour
//======================================================================================================================
function Main()
local l_aiLinksPerTitle Array := {6,0,3,2,4}
local l_iTitleCount     Integer
local l_iLinkCount      Integer

l_iTitleCount,l_iLinkCount := SummarizePageLinks(l_aiLinksPerTitle,iMinimumLinks = 4)

? l_iTitleCount   // 2
? l_iLinkCount    // 10

return NULL
//======================================================================================================================
// Supply one non-NULL, nonnegative Integer count per title.
// Return the number of qualifying titles, then the sum of their links.
// A NULL argument or a minimum below one gives two NULL results.
function SummarizePageLinks(par_aiLinksPerTitle Array Required,;
                            par_iMinimumLinks   Integer = 1) returns (Integer,Integer)
local l_iTitleCount Integer := 0   // Count each qualifying title once.
local l_iLinkCount  Integer := 0   // Add every link on the qualifying pages.
local l_iLinks      Integer

if par_aiLinksPerTitle:!IsNull or par_iMinimumLinks:!IsNull
    return NULL,NULL
endif

if par_iMinimumLinks < 1
    return NULL,NULL
endif

for each l_iLinks in par_aiLinksPerTitle
    if l_iLinks >= par_iMinimumLinks
        l_iTitleCount++
        l_iLinkCount += l_iLinks
    endif
endfor

return l_iTitleCount,l_iLinkCount
//======================================================================================================================
```

JSON and Classes qualify at four. Their six and four links contribute ten in all. Change only the threshold to check the boundary cases.

| Call | Title count | Link count |
| --- | ---: | ---: |
| `SummarizePageLinks(l_aiLinksPerTitle)` | 4 | 15 |
| `SummarizePageLinks(l_aiLinksPerTitle,iMinimumLinks = 4)` | 2 | 10 |
| `SummarizePageLinks(l_aiLinksPerTitle,iMinimumLinks = 7)` | 0 | 0 |

The last call illustrates a useful distinction. The application knows the answer is zero. If it lacks the input data, the function returns two NULLs instead. That choice belongs to this function's documented contract.

## Source layout

### Indentation and block alignment

Use **four spaces per indentation level**. Tabs are prohibited in both indentation and alignment.

The body of a function or method starts in the same column as its declaration. In `SummarizePageLinks()`, the `local` declarations, the `for each` loop, and the final `return` all begin in column one. The `if` inside the loop moves four spaces to the right. The statements it controls move another four.

| Construct | Alignment |
| --- | --- |
| `if`, `elseif`, `else`, `endif` | Align all four keywords. Indent the body of each branch one level. |
| `do case`, `case`, `otherwise`, `endcase` | Align the case labels with `do case`. Indent the statements under each label one level. |
| `try`, `catch`, `finally`, `endtry` | Align the clauses and indent their bodies one level. |
| Loops and scans | Align each closing keyword with its opener, including `until` with `repeat` and `endscan` with `scan`. |
| Class declarations | Indent visibility sections four spaces and their members eight spaces from the class declaration. |

### Aligning related columns

The standard recommends aligning variable names, datatypes, and assignment operators within a group of related declarations. In `SummarizePageLinks()`, `l_iTitleCount` is one character longer than `l_iLinkCount`. One extra space after the shorter name lines up the two `Integer` annotations, the `:=` operators, and the inline comments.

Apply the same principle to a group of assignments, the `=>` separators in a Hash, related named arguments, and values in a set of `#define` directives. Start a fresh alignment group after a blank line. A long name in one group need not move the columns in the rest of the routine. Preserve intentional alignment when editing.

### Line spacing and blank lines

Use blank lines to show where one step ends and the next begins. The following spacing is recommended for a substantial routine.

- Start the first declaration or statement immediately below the function or method signature.
- Leave one blank line after the local declarations, between distinct steps, and before the final `return`.
- Keep closely related statements together. In the Json example, the error check immediately follows the call that produced the Error.
- Keep the body of a block close to its opening and closing keywords. A blank line between substantial `case` branches or class visibility sections can help the reader.

A short routine can put its result directly below its declaration. Avoid consecutive blank lines. Leave ordinary blank lines empty and remove insignificant trailing spaces. Preserve spaces and line breaks that belong to literal Text.

### Long lines and continuations

Aim for 120 columns where practical. A longer signature, SQL statement, or literal is acceptable when wrapping would make it harder to read or change its value. Break a long expression where its parts are easiest to recognize.

For a continued parameter list, **align each continued parameter directly under the first parameter**. The declaration of `SummarizePageLinks()` shows this rule. At a call site, use the first argument as the alignment point. Here is the same call from `Main()` with both arguments named.

```harbour
l_iTitleCount,l_iLinkCount := SummarizePageLinks(aiLinksPerTitle = l_aiLinksPerTitle,;
                                                 iMinimumLinks   = 4)
```

The comma separates arguments and the semicolon continues the statement. Write `,;` together at the end of the line. Here `iMinimumLinks` starts directly under `aiLinksPerTitle` and both equals signs line up. Prefer one parameter or argument per continued line and align related types, defaults, or named arguments within the group.

### Divider lines

Between callable implementations and class definitions, use a divider of **exactly 120 characters**. It consists of `//` immediately followed by 118 equals signs. Copy the line below as a single source line.

```harbour
//======================================================================================================================
```

Use the divider between a class and its separate method implementations, and between successive implementations. The `Main.hnp` listing also shows the recommended dividers before the first implementation and after the last. Leave the routine name in its declaration and keep the divider free of labels and trailing spaces.

Inside a long routine, a shorter divider made with hyphens, such as `//---`, is optional. A blank line is usually enough for a change of step. The exact width applies only to the full divider.

### Comments and callable documentation

Start an ordinary comment with `//` followed by **one space**. For an inline comment, leave **at least three spaces** between the code and `//`. Align related inline comments where useful. The equals signs and hyphens of divider lines begin immediately after `//`.

Prefer consecutive `//` lines for a longer explanation. Record the reason for a decision, a constraint on the input, or a side effect that a caller could easily miss. Remove obsolete commented-out code. Preserve license notices and any comment-like text inside a literal.

Document reusable public functions and methods and keep the explanation current when the contract changes. Include the purpose, input constraints, meaning and order of results, NULL behavior, and possible errors. Describe side effects, ownership, and concurrency obligations where they apply. The standard leaves the choice of documentation tags to the project.

For example, `returns (Integer,Integer)` cannot tell the caller which result counts titles and which counts links. The three lines above `SummarizePageLinks()` supply that information, state the input assumption, and explain when both results are NULL. A self-explanatory private helper may need no introductory comment.

### Keyword case and horizontal spacing

Use lowercase language keywords, including `function`, `returns`, `local`, `if`, `true`, `false`, `and`, and `or`. Preserve `NULL`, `Required`, datatype names, and the published spelling of APIs and predefined symbols.

| Operation | Application source |
| --- | --- |
| Assignment and arithmetic | `l_nTotal := l_nUnitPrice*l_iQuantity` |
| Accumulation | `l_iLinkCount += l_iLinks` |
| Ordinary comparison | `l_iLinkCount == 0` or `l_iLinkCount != 0` |
| Boolean test | `l_lAvailable and !l_lReserved` |
| Indexed access | `l_aiLinksPerTitle[l_iPosition]` |
| Two arguments | `FindPage(l_cTitle,l_iYear)` |
| Named argument | `FindPage(l_cTitle,iYear = 2026)` |

Keep arithmetic, Text concatenation, indexing, and member access compact. Use spaces around assignment, comparison, word operators, and the `=` in a default or named argument. Ordinary argument commas have no following space. Use `===` and `!==` only when the operation calls for strict comparison. Test Boolean values directly when possible. A count requires an explicit comparison such as `l_iLinkCount > 0`.

### Local declarations and loops

Declare a local at the start of the narrowest practical block, before executable statements in that block. Declare a result in the enclosing scope if later statements need it after the block ends. Avoid hiding an outer local with a second variable of the same name.

Use `for each` to visit collection elements, a counted `for` when the index matters, and `endfor` to close either form. Use `while` with `endwhile` for a test before the body and `repeat` with `until` for a test afterward. A local declared in a `repeat` body remains available to its `until` condition. Declare loop variables before the loop header.

## What a caller can learn from a declaration

A reusable public function or method declares its parameter types, which arguments must be supplied, and its result types wherever the interface supports them. Explicit datatypes are also the usual choice for properties, local variables, and retained state. Use `Any` when a value deliberately admits different datatypes. Omitting a type annotation does not by itself make `x` the appropriate prefix.

In the link count example, `par_aiLinksPerTitle Array Required` requires the caller to supply the Array argument. `par_iMinimumLinks Integer = 1` supplies an immutable default for the optional minimum. Prefer required parameters first. HN permits no default on a reference parameter or a parameter marked `Required`.

**Omission and an explicit NULL carry different information.** Passing `NULL` satisfies `Required`. Passing `iMinimumLinks = NULL` supplies NULL and bypasses the default. The function checks both inputs and defines the outcome. Use `:!IsNull` and `:!IsNotNull` for presence tests. An empty Array, zero, `false`, and an empty Text value are all present values.

HN normally derives the caller-visible name by removing one leading `par_`. The caller writes `iMinimumLinks = 4` and the function uses `par_iMinimumLinks`. An explicit external name takes precedence. Keep positional arguments first and use named arguments where a flag, an optional setting, or several values of the same type could be misread.

This also matters when maintaining a public interface. Renaming a parameter inside a function can change the name used by its callers. Check named calls before changing a published declaration.

### Results and references

Every normal path through an ordinary routine has an explicit return. Use `return NULL` when there is no meaningful result and the contract permits it. A [multiple-result function](HarbourNova_Multiple_Returns_Developer_Overview.md) declares its entire result list and supplies every position on each normal path.

A report that needs only the number of links can say so directly.

```harbour
_,l_iLinkCount := SummarizePageLinks(l_aiLinksPerTitle,iMinimumLinks = 4)
```

The underscore accounts for the first result. Each retained position needs a distinct, writable variable. Document the result order, especially when several positions have the same datatype.

Prefer returned results when the caller needs independently produced values. Use a reference when changing the caller’s variable is the purpose of the operation. Reserving one slot in a private work list decrements its remaining capacity.

```harbour
// Reserve one slot in the caller's working count.
// Leave the count unchanged if it is NULL, zero, or negative.
function TryReserveSlot(@par_iAvailable Integer Required) returns Boolean
if par_iAvailable:!IsNull
    return false
endif

if par_iAvailable <= 0
    return false
endif

par_iAvailable -= 1

return true
```

The caller makes the possible change visible with `@`.

```harbour
local l_iAvailable Integer := 2
local l_lReserved  Boolean := TryReserveSlot(@l_iAvailable)
```

A successful call leaves `l_iAvailable` at 1. Write `@` in both the declaration and the call for a reference parameter, including calls where an API permits the marker to be omitted. An object or collection passed by value may still refer to mutable data. Document changes to that data as well.

## Application members and native members

A property can store a value or calculate one. Its name follows the same convention in either case. A method names an operation. An instance property begins with `p_` and a class property with `sp_`. Use the owning class name for a class member, as in `IndexSettings:sp_cLanguage`.

The `Page` constructor takes the heading as supplied. The display method substitutes a label when the heading is unknown, leaving the stored value intact.

```harbour
//======================================================================================================================
class Page
    public
        property p_cTitle Text write init

        constructor New(par_cTitle Text Required)
        ::p_cTitle := par_cTitle

        return
        endconstructor

        method DisplayTitle() returns Text
endclass
//======================================================================================================================
method Page:DisplayTitle() returns Text
if ::p_cTitle:!IsNull
    return "(untitled)"
endif

return ::p_cTitle
endmethod
//======================================================================================================================
```

Visibility sections begin four spaces inside the class. Members begin eight spaces inside it. When several sections are needed, the preferred order is `private`, `protected`, then `public`. Group properties before operations and place the constructor before ordinary methods.

A constructor finishes its stage with a bare `return`. The expression `Page("Classes in HarbourNova")` supplies the completed object. A separate method implementation names its owner, repeats the declared signature, and ends with `endmethod`. Keep a small class in one file, such as `Page.hnp`. The class has one authoritative declaration even when its implementations occupy several files.

The expression `::p_cTitle:!IsNull` makes two choices. First, `::p_cTitle` reads an application property on the current instance. Then `:!IsNull` asks HN whether the resulting Text value is NULL. An empty string passes through unchanged.

| Expression | Meaning |
| --- | --- |
| `l_oPage:p_cTitle` | Read the application's title property. |
| `l_oPage:DisplayTitle()` | Call the application's display method. |
| `l_oPage:!ClassName` | Read the runtime class name. |
| `l_oPage:!IsNull` | Test whether the page reference is NULL. |
| `l_oAccount:p_nBalance:!Abs():!Scale` | Read the application's Number balance, call its native absolute-value method, and read the result's native scale. |

**Choose the selector at each step.** An application member uses `:`. A native member uses `:!` with the two characters together. A property has no parentheses. A method call always has them. HN looks only in the selected namespace.

For a field whose external name is `ClassName`, preserve that spelling. `l_oRow:ClassName` reads the field and `l_oRow:!ClassName` reads the runtime class name. The [classes article](HarbourNova_Classes.md) covers inheritance, separately implemented members and access restrictions.

### Saving an operation

A named method can be saved in a Callable. A short expression can be packaged in a CodeBlock. The distinction is visible in the prefixes `fn` and `cb`.

```harbour
local l_oPage     Page     := Page("Classes in HarbourNova")
local l_fnDisplay Callable := @l_oPage:DisplayTitle()
local l_cCaption  Text     := l_fnDisplay:Exec()
```

Here `@l_oPage:DisplayTitle()` saves a method bound to this page. The invocation occurs on the next line. Callables and CodeBlocks use the special invocation syntax `:Exec(...)`.

```harbour
local l_iMinimum   Integer   := 2
local l_cbEligible CodeBlock := {|par_iLinks| par_iLinks >= l_iMinimum}
local l_lEligible  Boolean   := l_cbEligible:Exec(3)
```

The block accepts 3 because the minimum is 2, so `l_lEligible` is `true`. The CodeBlock parameter has its own `par_` prefix. The captured local retains the name `l_iMinimum`. Keep parameters compact and put one space after the closing parameter bar. A block without parameters can use `{|| l_iMinimum}`. Give substantial reusable logic a named function or method.

## Returning an Error and handling an exception

When a new application interface returns a value and an Error together, put the Error last. Preserve the published order of an existing interface. The [HN date parser](HarbourNova_Temporal_Data_Types_Developer_Overview.md) can check a revision date before it is stored.

```harbour
local l_dRevision Date
local l_errDate   Error

l_dRevision,l_errDate := hn_ParseDate("2027-02-29")
if l_errDate:!IsNotNull
    ? l_errDate:!Message
else
    ? l_dRevision
endif
```

February 2027 has 28 days. The parser returns NULL in the Date position and an Error explaining the invalid date. The caller inspects the second result just as it would inspect any other returned value.

An exception transfers control to a handler. In this excerpt, three application routines save a batch, record which batch failed, and close the import session. The calling operation still needs to receive the original exception.

```harbour
try
    SaveImportBatch(l_oSession,l_iBatchId)
catch l_errFailure HNError
    RecordImportFailure(l_iBatchId,l_errFailure)
    throw
finally
    CloseImportSession(l_oSession)
endtry
```

Use `Error` for an ordinary Error variable and `catch l_errFailure HNError` for the catch binding. The operandless `throw` preserves the original occurrence. Catch an exception where the application can recover, add useful context, or report it. Use `finally` for cleanup and document any deliberate suppression.

## Database names and application names

To index the links, keep one row per page and one per link occurrence. These names describe the indexing exercise. The repository itself stores Markdown files. Use a singular PascalCase table name. Ordinary columns use PascalCase. The conventional surrogate primary key is `pk`. A foreign key begins with `fk_` followed by the referenced entity or role.

| Name | Meaning in the page index |
| --- | --- |
| `Page.pk` | Identifies a page. |
| `Page.Title` | The first heading of that page. |
| `PageLink.pk` | Identifies one occurrence of a link. |
| `PageLink.fk_Page` | Identifies the page containing the link. |
| `PageLink.Target` | Stores the destination, including any fragment. |
| `PageTag` | Associates a page with a tag. |

A role such as `fk_TargetPage` distinguishes a resolved destination from the referring page. Database columns carry no HN variable prefixes. Preserve the physical names, case and quoting rules of existing databases.

### A named WorkArea stays recognizable

Return to the opening example. Assume `l_curPages` holds a populated Cursor with a Text field named `Title` and the alias `ListOfPages` is available. The following excerpt uses the `Page` class to display a label for any missing title.

```harbour
local l_waPages WorkArea := hn_CursorUse(l_curPages,"ListOfPages")

select ListOfPages

scan all
    local l_cTitle Text := ListOfPages->Title
    local l_oPage  Page := Page(l_cTitle)

    ? l_oPage:DisplayTitle()
endscan
```

`hn_CursorUse()` normally selects the new view when it opens it. The explicit `select` shows how the program can select that view again. Keep `l_waPages` alive while using its alias. Registering a name alone does not keep the view open.

**Prefer descriptive PascalCase aliases such as `ListOfPages` and `ListOfPageLinks`.** Use the registered alias in `select`, qualify fields with `->` in record-processing code, and use the alias with a period in Local SQL. Use the WorkArea variable for operations on the view itself, such as `l_waPages:!RecordCount`.

An ordinary `scan` suits most traversal. Choose `scan prescan` when membership and visit order need to be established before the first iteration. On editable data, field values can still change after that preparation.

### A query result starts with a receiving variable

Suppose `ListOfPageLinks` is open in the current invocation. The enclosing routine receives a non-NULL Integer page key in `par_iPagePk`. It needs only the identifiers and targets of links on that page.

```harbour
local l_cSQL      Text
local l_hBindings Hash := {"PagePk" => par_iPagePk}
local l_waLinks   WorkArea
local l_iRows     Integer

text to l_cSQL
    select ListOfPageLinks.pk     as PageLinkPk,
           ListOfPageLinks.Target as Target
      from ListOfPageLinks
     where ListOfPageLinks.fk_Page = :PagePk
      into cursor
endtext

l_iRows := hn_SQLSelect(l_cSQL,hBindings = l_hBindings,xResult = @l_waLinks)

if l_iRows == -1
    local l_errSQL Error := hn_SQLLastError()

    ? l_errSQL:!Message
else
    ? l_iRows
endif
```

`ListOfPageLinks` identifies the source. `:PagePk` names a value supplied through the Hash. `xResult = @l_waLinks` identifies the writable HN variable that receives the new WorkArea. The SQL ends at `into cursor`. HN supplies an anonymous WorkArea through the reference. An `as` name in the projection labels a result column and registers no WorkArea alias.

A successful query can return zero rows and still supply a valid WorkArea. A recoverable failure returns `-1` and leaves the destination unchanged. Check the row count before using the destination, particularly when it may contain a result from an earlier query.

If the next operation needs a named view, the application can open one explicitly. This continuation assumes the alias `ListOfLinksForPage` is available.

```harbour
if l_iRows >= 0
    local l_waNamedLinks WorkArea := hn_CursorUse(l_waLinks:!CursorHandle,"ListOfLinksForPage")

    select ListOfLinksForPage
    scan all
        ? ListOfLinksForPage->Target
    endscan
endif
```

The new view shares the result's Cursor and has its own record position. The local reference keeps the named view open for the scan. The [Local SQL article](HarbourNova_Local_SQL_Developer_Overview.md) explains source visibility, bindings, and result ownership in more detail.

### SQL and ORM operations

Use lowercase SQL keywords, align projections and aliases, and qualify the source fields. Request the columns and rows the application needs. Bind runtime values wherever the interface permits it. A table name or sort direction has a different role from a value. Choose dynamic identifiers from approved names and apply the database's identifier rules.

For a substantial ORM operation, a `with` block can group operations on a query object such as `l_oDB_ListOfPages`. Put one operation on each line. A useful reading order is source, projections, joins, filters, grouping, ordering, execution, and result processing. Follow the actual API's call order, transaction boundaries, and failure rules.

## Preprocessor symbols and constants

What developers sometimes call a *preprocessor variable* is a **compile-time symbol**. A definition gives the symbol a name and a value. The reference `#[SymbolName]` asks the preprocessor to resolve that name while compiling the source.

Use PascalCase for application-defined symbols, both in the definition and at every reference. A symbol needs no `pp_`, scope, or datatype prefix. Preserve the published spelling of predefined symbols and names supplied by other packages.

### Defining related values

Group the link states and the thresholds used to summarize results in `LinkIndex.hnh`. Give related symbols a common descriptive beginning, align the values within each group and leave a blank line between groups.

```harbour
#define LinkStatusPending 1
#define LinkStatusValid   2
#define LinkStatusBroken  3

#define MinimumLinksDefault 1
#define MinimumLinksReview  4
```

### Referring to a symbol in application code

A source file brings the definitions into scope with `#include "LinkIndex.hnh"`. A routine in that file can then initialize two local variables.

```harbour
local l_iStatus  Integer := #[LinkStatusPending]
local l_iMinimum Integer := #[MinimumLinksReview]
```

Write the symbol name without brackets in its definition. In an expression, `#[LinkStatusPending]` requests its value explicitly. The preprocessor supplies `1`. The local `l_iStatus` holds the state of a particular link at run time.

After resolving a link, assign `l_iStatus := #[LinkStatusValid]`. This changes only the local value. A change to `MinimumLinksReview` in the header takes effect when the sources that use it are recompiled.

Runtime variables keep their scope and datatype prefixes even when their values are constant, read-only, or immutable. Prefer names for business rules and status codes. An ordinary counter can still start at `0`.

## Text and source files

Use double quotes for ordinary Text. Another supported delimiter can make a string containing quotes easier to read. For substantial multiline content, the `text to` block in the SQL example keeps the statement readable in its original form.

Align `text to` with `endtext` and normally indent the content four spaces. HN removes the common leading spaces, preserves the remaining relative indentation, and uses `TextLF` for line endings, including the final line ending of a nonempty block. An indiscriminate whitespace cleanup can change the value of a literal.

| Project item | Convention |
| --- | --- |
| Program and include files | `Main.hnp`, `Page.hnp`, `LinkIndex.hnh` |
| Functional folders | PascalCase names such as `LinkIndex` and `Pages` |
| Infrastructure folders | Lowercase names such as `src`, `data`, `resources`, `docs`, and `tests` |
| Project and workspace | Use the normal `.hnproject.json` and `.hnworkspace.json` manifests where applicable. Keep generated files separate from maintained source. |
| Maintained source | UTF-8 without a byte order mark, LF line endings, and no insignificant trailing whitespace. |

Use ASCII source paths without spaces. Avoid names distinguished only by case and use the exact filename case in references. The ASCII convention applies to filenames. Inside a UTF-8 source file, [function names, parameters and variables can use Unicode](From_Harbour_Legacy_to_HarbourNova.md#unicode-source-and-identifier-length). Application Text and runtime paths can also contain Unicode. Use configured locations for portable applications and identify platform-specific requirements.

An editor configured for four spaces, UTF-8, LF, and a ruler at column 120 makes the source conventions easy to follow. Check how automatic whitespace trimming affects literal Text before enabling it.

Keep Text and Raw data distinct. Use `TextLF` for ordinary generated multiline Text. When a protocol specifies a particular line ending, choose the corresponding Text or Raw constant, such as `TextCRLF` or `RawCRLF`.

## When several Tasks use the application

The reservation example checks a count and then decrements it. It is suitable for a private working count. If two Tasks can reserve the last available slot, each could see 1 before either has recorded the reservation. The operation that needs protection includes both the test and the change.

Prefer local state. Use `task static` for retained state that belongs to an execution context. A `static` or `global` declaration determines how the variable is retained and accessed. The object or collection it contains still has its own ownership and sharing rules.

A read-only view can reflect later changes made through another reference. An immutable snapshot preserves its contents. Choose the one the reader requires. For example, a live link check and an archived report can require different views of the same data. The [Tensor examples](HarbourNova_Tensors_Developer_Article.md) show the distinction.

For shared updates, document the owner, the permitted readers and writers, and the synchronization or transaction protecting the entire operation. Respect the collection's rules for changes during iteration. Observe the same ownership and sharing rules for values captured by CodeBlocks and Callables.

## Using the standard in an existing application

A developer adopting these conventions can start with a single routine and its callers. Identify the published names first, then trace each value through the routine. A named WorkArea may supply a field, a local may hold a copy of it, and an object property may expose it to the rest of the application.

The same review works for code produced by an AI agent. Check which names belong to the application, which belong to the database or an external API, and which operations are native to HN. Check what happens when the input is NULL, the query succeeds with no rows, or an operation fails. Preserve the team's chosen conventions when extending an existing project.

Consider a change to the indexer’s policy for missing titles. The developer can change the label in the implementation of `DisplayTitle()` in `Page.hnp`. The database still stores `Title`, the scan still reads `ListOfPages->Title`, and the constructor still receives `l_cTitle`. The code makes it clear which part of the application owns that decision.

## Related reading

- [Classes in HarbourNova](HarbourNova_Classes.md)
- [Multiple return values in HarbourNova](HarbourNova_Multiple_Returns_Developer_Overview.md)
- [Local SQL in HarbourNova](HarbourNova_Local_SQL_Developer_Overview.md)
- [The HN Number datatype](HarbourNova_Number_Data_Type.md)
- [HN temporal datatypes](HarbourNova_Temporal_Data_Types_Developer_Overview.md)
- [HarbourNova Agent Skills](HarbourNova_Agent_Skills_Developer_Overview.md)
- [Building HarbourNova applications](HarbourNova_Build_Toolset_Developer_Overview.md)
- [Browse the public HarbourNova design articles](.)
- [HarbourNova users community](https://groups.google.com/g/harbournova-users)
