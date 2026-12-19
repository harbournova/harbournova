<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# DataObjects in HarbourNova

*Working with named, typed values when the set of fields comes from a query or a description read at run time.*

**Developer overview — December 19, 2026**

A single projection explains much of the reason for a DataObject. Ask Local SQL to return a column called `ClassName`. How does an HN program read the column and still find out what kind of object it received?

```harbour
? l_oRow:ClassName
? l_oRow:!ClassName
```

The first expression reads the column. The second reads the runtime class name, `"DataObject"`. Even when the column contains NULL, the two expressions keep their separate meanings.

**A DataObject is a system class.** The class supplies the behavior common to these objects. An instance supplies its set of data properties. Two rows can have different sets of fields and still belong to the same class. The compiler needs no new class declaration for every SQL projection.

This article covers two ways of obtaining an instance. The Local SQL examples use its read-only result contract. The later sections describe the design for constructing, typing and sealing application-owned instances. They identify the parts of the creation interface that are still being specified.

## Reading one row and detecting duplicates

Use the page and link index from the [Application Coding Standard](HarbourNova_Application_Coding_Standard.md). Supply the populated Cursor with fields `pk` and `Title` and a non-NULL Integer key. The routine opens its own WorkArea under the available alias `ListOfPages`. The following routine looks up one heading. It deliberately projects the heading as `ClassName` to keep both meanings visible.

```harbour
// Return the row count, the row and the SQL Error, in that order.
function ReadPage(par_curPages Cursor Required,par_iPagePk Integer Required) returns (Integer,Object,Error)
local l_waPages   WorkArea := hn_CursorUse(par_curPages,"ListOfPages")
local l_cSQL      Text
local l_hBindings Hash     := {"PagePk" => par_iPagePk}
local l_oRow      Object
local l_iRows     Integer

text to l_cSQL
    select ListOfPages.pk    as PagePk,
           ListOfPages.Title as ClassName
      from ListOfPages
     where ListOfPages.pk = :PagePk
      into object
endtext

l_iRows := hn_SQLSelect(l_cSQL,hBindings = l_hBindings,xResult = @l_oRow)

if l_iRows == -1
    return -1,NULL,hn_SQLLastError()
endif

return l_iRows,l_oRow,NULL
```

The local `l_waPages` keeps the source view open while the query runs. A local WorkArea alias in the caller would be outside this invocation. Passing the Cursor gives the function its own position on the same data. The binding supplies the key by value. The SQL engine resolves `:PagePk` through the Hash, independently of the HN parameter name.

The result count is the first thing to inspect.

| Final rows | Return from `hn_SQLSelect()` | Effect on the destination |
| --- | ---: | --- |
| None | `0` | Assigns NULL. |
| One, with a heading | `1` | Assigns a row. `:ClassName` yields the heading. |
| One, with a NULL heading | `1` | Assigns a row. `:ClassName` yields NULL. |
| More than one | `-1` | Reports a cardinality error. The engine leaves the receiving variable unchanged. |
| Other recoverable SQL failure | `-1` | Retrieve `hn_SQLLastError()` immediately. The old value is not a result of this call. |

This is why a test on `l_oRow:!IsNull` alone cannot replace the count check. A successful empty result clears a previous reference. A failed query can leave that same reference in place. The routine returns an explicit NULL in the row position on failure to keep callers from using an earlier result.

If the requirement is “at most one row,” leave off `limit 1`. A duplicate in a join then surfaces as a failure. To choose one row deliberately, specify an order that resolves ties and apply the limit after ordering.

## Reading several rows

Several links on a page can point to the same target. Keep one result per occurrence. This excerpt assumes an open `ListOfPageLinks` WorkArea in the current invocation and a non-NULL Integer key in `par_iPagePk`. Select the occurrence key and target in key order.

```harbour
local l_cSQL      Text
local l_hBindings Hash := {"PagePk" => par_iPagePk}
local l_aoLinks   Array
local l_oLink     Object
local l_iRows     Integer

text to l_cSQL
    select ListOfPageLinks.pk     as LinkPk,
           ListOfPageLinks.Target as Target
      from ListOfPageLinks
     where ListOfPageLinks.fk_Page = :PagePk
     order by ListOfPageLinks.pk
      into objects array
endtext

l_iRows := hn_SQLSelect(l_cSQL,hBindings = l_hBindings,xResult = @l_aoLinks)

if l_iRows == -1
    local l_errSQL Error := hn_SQLLastError()

    ? l_errSQL:!Message
else
    for each l_oLink in l_aoLinks
        ? l_oLink:LinkPk
        ? l_oLink:Target
    endfor
endif
```

The exact plural spelling is `into objects array`. With zero rows the destination is an empty Array. Each returned object is a **read-only snapshot**. The program can continue reading the projected fields after the source WorkArea closes. Repositioning that WorkArea does not move a DataObject to a different record. Updating a source record does not refresh an earlier result.

Projection names become part of the receiving code's interface. Give a calculated expression an explicit alias. When joining two sources that both have `pk`, choose distinct aliases such as `PagePk` and `LinkPk`. Changing just the letter case does not distinguish two result columns. The Local SQL object projection also reserves `ClassH`, `ClassSel` and names beginning with `__`.

## Creating a working object

A read-only result gives the caller a stable account of what was read. For the link checker, the destination and the result of checking it have different owners. Keep the reference from the query and record the outcome on a separate object.

The following listings show the application-creation design. `DataObject()` creates a fresh instance with no data properties. Assignment to a new name creates a property while the instance is open.

```harbour
local l_oCheck Object := DataObject()

l_oCheck:LinkPk := l_oLink:LinkPk
l_oCheck:Target := l_oLink:Target
l_oCheck:Status := NULL
l_oCheck:Detail := NULL

l_oCheck:!Seal()
```

The four names now exist. The last two fields hold NULL. An unknown name and an existing field whose value is NULL have different consequences. After sealing, assigning `l_oCheck:Status := "Valid"` updates a known field. Assigning `l_oCheck:Statsu := "Valid"` attempts to add a field and raises an error.

**The first value does not declare the type.** Automatic creation leaves a property unconstrained. An initial Integer can later be replaced by Text or NULL. Sealing does not change that rule. Even an explicit initial value alone supplies no datatype declaration.

## Putting a contract on a field

Explicit creation lets the caller declare a type independently of the value. The property name can be computed at run time. When the datatype is known in source, use the named `ValueType` operand. HN resolves the type expression during compilation.

```harbour
local l_oCheck Object := DataObject()

l_oCheck:!AddProperty("Target",ValueType = Text)
l_oCheck:!AddProperty("State","OK",ValueType = Text(ASCII,MaxLength = 2))
l_oCheck:!AddProperty("Attempts",0,ValueType = Integer)
l_oCheck:!AddProperty("Detail")
l_oCheck:!Seal()
```

These calls illustrate the agreed property definitions. The complete method signature, return convention and result of repeated sealing are still open. The examples use no return value and seal each instance once.

The following operations start from the declared `State` property. Read the rows in order, handling each expected failure before continuing.

| Operation | Result | Value afterwards |
| --- | --- | --- |
| Assign `"OK"` | Both characters meet the ASCII constraint. | `"OK"` |
| Assign `"BAD"` | The new value exceeds the maximum length. | `"OK"` |
| Assign `"É"` | One character can still violate ASCII. | `"OK"` |
| Assign NULL | The field retains its declaration. | NULL |
| Assign `"NO"` | The original contract still applies. | `"NO"` |

Validation also applies at creation. A rejected initial value leaves the name absent. A rejected update leaves the existing name, value and declaration intact. These are separate guarantees. Code that retries an update must use assignment, since `AddProperty` always rejects a duplicate.

### When field information comes from a Cursor

A metadata reader can receive its field definitions after compilation. In the design, the nested `TypeContract` Hash returned by `hn_CursorDescribe()` can supply a complete supported definition directly. The input here is a nonempty Cursor schema. An empty Cursor can still have a schema.

```harbour
local l_ahFields Array  := hn_CursorDescribe(l_curPages)
local l_oDraft   Object := DataObject()
local l_hField   Hash

for each l_hField in l_ahFields
    l_oDraft:!AddProperty(l_hField["Name"],hTypeContract = l_hField["TypeContract"])
endfor

l_oDraft:!Seal()
```

This is a schema operation. It copies no current record values. The definition is validated and copied when the property is added. Editing the Hash afterwards cannot weaken the contract. An unsupported or incomplete definition fails before that field is added. If a later field fails, abandon the incomplete draft or handle the failure before exposing it. There is no implication that the entire loop is one atomic operation.

| Compiler declaration | Runtime definition | Property |
| --- | --- | --- |
| Omitted | Omitted or NULL | Unconstrained |
| Present | Omitted or NULL | Uses the declaration |
| Omitted | Valid Hash | Uses a copy of the validated definition |
| Present | Non-NULL Hash | Error even if both definitions agree |

The property accepts NULL regardless of the source column's `Nullable` setting. A database write still has to meet the database's nullability and other constraints. Copying a type definition does not recreate a database schema, its indexes, a relationship or an update policy.

## Names, spelling and native operations

The first creation records the spelling. Lookup, assignment and duplicate checks follow HN member-name matching. Creating `Target`, writing `target` and then reading `TARGET` addresses the same field. Inspection retains `Target`. Trying to add `TARGET` explicitly a second time fails even if the old value is NULL.

A name can coincide with the name of a native operation.

```harbour
local l_oRow Object := DataObject()

l_oRow:ClassName := "Page"
l_oRow:Seal      := NULL
l_oRow:!Seal()

? l_oRow:ClassName
? l_oRow:!ClassName
? l_oRow:Seal:!IsNull
```

The results are `"Page"`, `"DataObject"` and `true`. The `:Seal` field has no effect on `:!Seal()`. A missing application member never retries in the native namespace. On a chain such as `l_oRow:Seal:!IsNull`, the second selector applies to the value just read.

## What sealing protects

| Change | Open application object | Sealed application object | SQL result row |
| --- | --- | --- | --- |
| Create another field | Allowed | Rejected | Rejected |
| Assign a permitted value to a writable field | Allowed | Allowed | Rejected |
| Change a field’s declared constraints through the input Hash | No effect | No effect | No effect |
| Write through to a database by assignment | No | No | No |

Sealing permanently fixes the names on the receiving instance. Removal and renaming are also prohibited after sealing. A nested DataObject keeps its own sealing state. A second reference to the outer object observes edits to writable fields. Programs that need an immutable result must choose a contract that provides one. A sealed object alone gives no concurrency guarantee.

## Choosing the representation

- Choose a **DataObject** when callers benefit from named properties and the projection or imported schema determines those names.
- Choose a **class** for a stable domain interface with constructors, methods, visibility, calculated properties and coordinated invariants.
- Choose a **Hash** for key-based lookup, dynamic keys and collection operations. A key that is arbitrary external text need not make a useful member name.
- Choose **Json** when the document's structure, JSON null, case-sensitive names and interchange semantics matter.
- Keep a **Cursor** when the next step is a join, a scan in a separate WorkArea or another relational operation.

A useful boundary is the next consumer. A heading display needs one row. A link report needs a sequence of rows. A second SQL query needs a table. Select the representation at the point where the result is produced.

## Related reading

[Local SQL](HarbourNova_Local_SQL_Developer_Overview.md) · [Classes](HarbourNova_Classes.md) · [The type system](HarbourNova_Type_System.md) · [JSON](HarbourNova_Json_Data_Type.md) · [Native collections](HarbourNova_Native_Collections.md)
