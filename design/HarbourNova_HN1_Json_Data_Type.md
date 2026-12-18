<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# JSON in HarbourNova 1

*Reading, editing, and sharing JSON with the native Json datatype.*

**Developer overview — December 18, 2026**

JSON (JavaScript Object Notation) is a text format that programs use to store and exchange data. This small JSON document contains a label and a list of two numbers.

```json
{
  "label": "A",
  "values": [1.20, 2]
}
```

The braces `{}` enclose an **object**. Each name is followed by a colon and a value. Here, `"label"` holds the text `"A"` and `"values"` holds an **array**, an ordered list enclosed in square brackets.

HarbourNova 1 (HN1) gives JSON a native datatype called `Json`. The `hn_ParseJson()` function reads the text and turns it into a `Json` value. This step is called **parsing**.

If the program stores the result in `l_jsonRoot`, it can read `1.20` directly with `l_jsonRoot["values"][1]`. The name `"values"` selects the array and `[1]` selects its first element.

Suppose the program appends `3` to the array. A **live view** now shows `[1.20, 2, 3]`. A **snapshot** taken before the edit still shows `[1.20, 2]`. When HarbourNova (HN) writes either version back to JSON text, it keeps both decimal places in `1.20`.

The examples below follow these steps and show how to compare documents, locate errors in the input, share values between Tasks, and store JSON in a database.

## Why a native datatype?

The [JSON specification](https://www.rfc-editor.org/rfc/rfc8259.html) defines how to write a value as text. Once a program has parsed that text, the language determines which changes the program can make to the value in memory.

Harbour Legacy (HL) provides [`hb_jsonDecode()` and `hb_jsonEncode()`](https://github.com/harbour/core/blob/master/src/rtl/hbjson.c). Decoding an object produces a Hash, and decoding an array produces a Harbour Array. Both are general-purpose collections. After decoding, a program can add a non-string key to a Hash or introduce a circular reference, for example. Neither change has a direct JSON representation.

In HN1, every successful edit leaves a valid `Json` value. An object member name must be Text, a number must be exactly representable, and a child cannot contain one of its ancestors. The operation that would break one of those rules reports the problem while the previous value is still intact.

A developer can choose among three representations.

| Keep this form | When it matters |
| --- | --- |
| The original `Text` | The spelling of numbers, whitespace, and escape sequences must remain available. Preserve the original `Raw` bytes as well if the byte sequence matters. |
| Native `Json` | Code needs to inspect, edit, compare, or share a value while keeping it within the JSON rules. |
| Ordinary HN values | Code needs the full behavior of a Hash, Array, or scalar and can take responsibility for any later conversion back to Json. |

```mermaid
flowchart LR
    Source["JSON in Text"] -->|"hn_ParseJson()"| Value["Native Json"]
    Input["HN values"] -->|"hn_NewJson()"| Value
    Value -->|":!ToText()"| Output["JSON in Text"]
    Value -->|":!ToValue()"| Converted["HN values"]
```

The arrows show successful conversions. Each operation returns a second result of type `Error`. A caller checks that result before using the first one.

## Creating a value and parsing a document

**`hn_NewJson()` constructs a value from HN data. `hn_ParseJson()` interprets Text as JSON source.** The difference is especially visible when the input is Text.

| HN expression | JSON written on success | Root kind |
| --- | --- | --- |
| `hn_NewJson()` | `{}` | Object |
| `hn_NewJson({})` | `[]` | Array |
| `hn_NewJson(NULL)` | `null` | Null |
| `hn_NewJson("null")` | `"null"` | String |
| `hn_ParseJson("null")` | `null` | Null |
| `hn_NewJson("[1,2]")` | `"[1,2]"` | String |
| `hn_ParseJson("[1,2]")` | `[1,2]` | Array |

In HN, `{}` is an empty Array literal. In JSON, `{}` denotes an empty object. Omitting the argument to `hn_NewJson()` creates the object.

Both functions return `(Json,Error)`. On success the Error is HN `NULL`. On an ordinary failure the first result is HN `NULL` and the second describes the problem.

In JSON, `null` is a value in its own right. In `{"label":null}`, the name `"label"` is present, but it has no text assigned to it. A document can also contain just `null`, as in the following example.

```harbour
#include "hnjson.hnh"

local l_jsonRoot Json
local l_errParse Error

l_jsonRoot,l_errParse := hn_ParseJson("null")
if l_errParse:!IsNotNull
    ? l_errParse:!Message
else
    ? l_jsonRoot:!IsNotNull                 // true
    ? l_jsonRoot:!Kind == #[HN_JSON_NULL]   // true
    ? l_jsonRoot:!ScalarValue:!IsNull       // true
endif
```

After a successful parse, all three expressions evaluate to `true`. The first checks that a document is present. The second identifies its JSON kind. The third checks the extracted HN scalar, which is `NULL`. The original `Json` remains present and can be written back as `null`. A `Json` variable containing HN `NULL` holds no document at all.

In HN application source, the prefix `json` identifies the datatype, as in `l_jsonRoot`. The prefix `c` identifies Text, as in `l_cSourceJSON`. A JSON array held in a single `Json` variable also uses `json`.

### Six possible roots

The root is the outermost value in a JSON document. Every kind can stand alone. The native `:!Kind` property returns an Integer. The symbolic constants in `hnjson.hnh` let the program test it without relying on numeric codes.

| JSON example | Kind constant | Result when read as a member or element |
| --- | --- | --- |
| `{"x":1}` | `HN_JSON_OBJECT` | A live `Json` object |
| `[1,2]` | `HN_JSON_ARRAY` | A live `Json` array |
| `"abc"` | `HN_JSON_STRING` | `Text` |
| `1.20` | `HN_JSON_NUMBER` | `Number` with scale 2 (two decimal places) |
| `false` | `HN_JSON_BOOLEAN` | `Boolean` |
| `null` | `HN_JSON_NULL` | HN `NULL` |

For a scalar root, `:!ScalarValue` gives the same scalar shown in the table. For an object or array, `:!Count` gives the number of immediate members or elements as a `BigInteger`. An object also provides `:!Keys`. Each property applies only to the indicated kinds.

### Which HN values can be used?

Construction accepts Text, Boolean, `SmallInteger`, `Integer`, `BigInteger`, finite `Number`, and HN `NULL`. It recursively converts HN Arrays and Hashes with Text keys. These rules also apply to values supplied during an edit.

A `Float` requires an explicit conversion. A Date or Timestamp needs a representation chosen by the caller, such as a particular Text format. Raw input needs an explicit decoding step before parsing. HN never guesses how to serialize an arbitrary application object.

An existing `Json` has special copying rules. `hn_NewJson(l_jsonRoot)` makes a new outer value, just like a shallow copy. Inserting `l_jsonRoot` as a child of another value keeps the existing child and its access restrictions.

## Finding a member

The next examples use a variation of the opening document. It has an extra member named `"Count"`, and `"label"` now contains `null`. Unless stated otherwise, each excerpt starts with this version in `l_jsonRoot`.

```json
{"Count":8,"values":[1.20,2],"label":null}
```

The name `"Count"` illustrates why HN uses separate syntax for a JSON member and a native property. The document can supply any valid name, including one that happens to match an HN operation.

| Expression or call | Result |
| --- | --- |
| `l_jsonRoot:!Count` | `3` immediate members |
| `l_jsonRoot["Count"]` | The `Number` value `8` |
| `l_jsonRoot["values"]:!Count` | `2` elements |
| `l_jsonRoot["values"][1]` | The `Number` value `1.20` |
| `l_jsonRoot:!Get("label","default")` | `(true,NULL)` |
| `l_jsonRoot:!Get("Label","default")` | `(false,"default")` |
| `l_jsonRoot:!Get("absent")` | `(false,NULL)` |

Object names are case-sensitive. HN compares the exact characters after JSON escape decoding, without trimming or Unicode normalization. A dot is an ordinary character in a name. `["a.b"]` selects one member and `["a"]["b"]` follows two successive members.

Arrays use **one-based positions**. Indexes must be positive values of type `SmallInteger`, `Integer`, or `BigInteger`. A JSON number read from the document is always an HN `Number`, even when its value is `2`. To use it as an index, first check that it is a positive whole number and convert it to one of the integer types.

### Required and optional lookup

Use brackets when a member must exist. A missing member or an out-of-range position raises an error. Use `:!Get()` when absence is an ordinary outcome.

```harbour
local l_cSourceJSON Text := '{"Count":8,"values":[1.20,2],"label":null}'
local l_jsonRoot    Json
local l_errParse    Error

l_jsonRoot,l_errParse := hn_ParseJson(l_cSourceJSON)
if l_errParse:!IsNotNull
    ? l_errParse:!Message
else
    local l_lFound Boolean
    local l_xValue Any

    l_lFound,l_xValue := l_jsonRoot:!Get("label","default")
    if !l_lFound
        ? "The member is absent."
    elseif l_xValue:!IsNull
        ? "The member contains JSON null."
    else
        ? l_xValue
    endif
endif
```

With the opening document, this lookup would print `A`. With the document shown here, it prints `The member contains JSON null.` If the sender omits `"label"` entirely, it prints `The member is absent.`

The two results of `:!Get()` are **found and value**. Neither position is an Error. The optional default expression runs once, only on a valid miss, and the lookup leaves the object unchanged.

A positive array position beyond the last element is a valid miss. Zero, an invalid key type, a scalar receiver, or an absent receiver raises an error. A default cannot hide any of those mistakes.

## Editing an object or array

A newly parsed object or array is mutable. Reading a nested object or array gives the caller a live reference to that child. An edit through a writable reference is visible in the parent immediately.

Here the program appends one number to the nested array. It then reads the count through the parent.

```harbour
local l_jsonValues Json := l_jsonRoot["values"]
local l_errEdit    Error

l_errEdit := l_jsonValues:!Append(3)
if l_errEdit:!IsNotNull
    ? l_errEdit:!Message
else
    ? l_jsonRoot["values"]:!Count   // 3
endif
```

A saved reference continues to identify the same child if the parent later removes or replaces its `"values"` member. The saved reference never switches to the replacement.

| Method | Effect | Results |
| --- | --- | --- |
| `:!Set(xKey,xValue)` | Add or replace an object member, or replace an existing array element. | `Error` |
| `:!Append(xValue)` | Add one array element at the end. | `Error` |
| `:!Insert(xIndex,xValue)` | Insert at positions 1 through the current count plus one. Later elements move up one position. | `Error` |
| `:!Remove(xKey)` | Remove a member or element. Later array elements move down one position. | `(Boolean,Error)` |
| `:!Clear()` | Empty a container while keeping its identity and kind. | `Error` |

The Error is HN `NULL` on success. Removing a valid but missing key returns `(false,NULL)`. Removing a member that contains JSON `null` returns `(true,NULL)`. Assigning HN `NULL` to an object member stores JSON `null` and keeps the member present.

An array cannot acquire gaps through `:!Set()`. Appending an array adds one nested element. Each intermediate container in a nested assignment must already exist. To change the kind of a child, replace its slot in the parent. To replace the root, assign a new value to the variable.

### When a change fails

A bracket assignment such as `l_jsonRoot["Count"] := 9` uses the same checks as `:!Set("Count",9)`. The two forms give the caller different ways to handle failure. A rejected bracket assignment raises an error. The method returns an Error for an ordinary rejection after it has received its arguments. Failure while navigating to the method's receiver can still raise.

HN checks the complete proposed change before applying it. For example, appending the parent to its own `"values"` array would create a cycle. HN rejects that edit and leaves the array intact. **The guarantee applies to one edit at a time.** Earlier successful changes remain in effect.

A caller can prepare several related changes on a deep copy and replace the original binding only after all the changes succeed. The same principle applies to parsing. Both result variables receive their new values even on failure, so parse into a candidate when an earlier document must survive a rejected input.

## Who sees a later edit?

Assignment, a read-only view, a shallow copy, a deep copy, and an immutable snapshot answer different questions. The difference is easiest to see by changing an outer member and a nested element separately.

The object begins with `"Count"` equal to `8` and its first array element equal to `1.20`. The following excerpt keeps five references for comparison.

```harbour
#include "hncollection.hnh"

local l_jsonAlias    Json := l_jsonRoot
local l_jsonView     Json := l_jsonRoot:!AsReadOnly()
local l_jsonShallow  Json := l_jsonRoot:!Copy()
local l_jsonDeep     Json := l_jsonRoot:!Copy(#[HN_COPY_DEEP_COLLECTIONS])
local l_jsonSnapshot Json := l_jsonRoot:!AsConst()
local l_jsonValues   Json := l_jsonRoot["values"]

l_jsonRoot["Count"] := 9
l_jsonValues[1]     := 7
```

| Read through | `["Count"]` | `["values"][1]` | Reason |
| --- | ---: | ---: | --- |
| `l_jsonAlias` | 9 | 7 | Both names refer to the original object. |
| `l_jsonView` | 9 | 7 | The view can see both changes. It cannot make them. |
| `l_jsonShallow` | 8 | 7 | The outer object is new. The nested array is shared. |
| `l_jsonDeep` | 8 | 1.20 | The outer object and the nested array were copied. |
| `l_jsonSnapshot` | 8 | 1.20 | The snapshot captured both levels and made them immutable. |

**Use `:!AsReadOnly()` for a live view and `:!AsConst()` for a value that must stay as it was.** Both protect descendants reached through the result. The original writer keeps its existing rights.

A deep copy preserves sharing within the copied value. If two members refer to the same array, both copied members refer to one new array. Two distinct arrays that happen to contain the same elements stay distinct.

Copying an immutable snapshot can produce new, editable containers. A receiving `ReadOnly` restriction continues to apply through copying. This matters when a function receives a value with restricted access. Making a copy cannot silently increase the permissions that the caller supplied.

### Iteration and membership

`for each` visits the immediate values of an object or array. Arrays follow ascending positions. Objects follow the order in which members were read or added. `descend` reverses the order. Replacing a member leaves its position unchanged. Removing it and adding the name again puts it at the end.

During a loop, the control variable refers to the current entry. Assigning to it replaces that entry under the usual checks. The container being traversed cannot gain or lose entries until its last active iterator exits. The restriction applies through every alias of that container.

The object property `:!Keys` makes a fresh HN Array of names. Iterating over this Array makes it possible to remove members from the original object. For example, the following excerpt removes the members whose values are JSON `null` from a writable object.

```harbour
local l_acNames Array := l_jsonRoot:!Keys
local l_cName   Text

for each l_cName in l_acNames
    if l_jsonRoot[l_cName]:!IsNull
        local l_errEdit Error

        _,l_errEdit := l_jsonRoot:!Remove(l_cName)
        if l_errEdit:!IsNotNull
            ? l_errEdit:!Message
            exit
        endif
    endif
endfor
```

For the three-member object this removes only `"label"`. The list of names remains stable. The code discards the Boolean result of `:!Remove()` because it has just read the member successfully.

A CodeBlock that captures the loop variable during direct iteration over a Json array keeps a reference to that entry. If other positions shift later, the reference follows the same entry. Removing that entry detaches it from the array.

## What counts as equal?

Two JSON values can describe the same data yet behave differently when a program edits them. HN offers three comparisons.

| Comparison | Operation | What matters |
| --- | --- | --- |
| Identity | `==` and `!=` | Whether both variables refer to the same root |
| Strict equality | `===` and `!==` | Kinds, values, decimal scale, and which containers are shared |
| Content equivalence | `:!Equivalent(jsonOther)` | Kinds and values, allowing different decimal scales and different sharing |

The last two comparisons match object members by exact name regardless of member order. Array positions matter. Strings compare character for character. There is no conversion between the string `"1"` and the number `1`, or between an absent member and a member containing `null`.

Consider the following pairs of values. Except in the first row, the two roots were created independently.

| Pair | `==` | `===` | Equivalent on success |
| --- | --- | --- | --- |
| One object and its read-only view | true | true | true |
| `{"a":1,"b":2}` and `{"b":2,"a":1}` | false | true | true |
| `1.20` and `1.2` | false | false | true |
| `[1,2]` and `[2,1]` | false | false | false |
| `{}` and `{"x":null}` | false | false | false |
| Two present JSON `null` roots | false | true | true |

Suppose `l_jsonLeft` and `l_jsonRight` hold one of the pairs in the table. The method returns `(Boolean,Error)`. Check the Error before interpreting a false result, since a comparison can fail before it reaches a conclusion.

```harbour
local l_lEquivalent Boolean
local l_errCompare  Error

l_lEquivalent,l_errCompare := l_jsonLeft:!Equivalent(l_jsonRight)
if l_errCompare:!IsNotNull
    ? l_errCompare:!Message
elseif l_lEquivalent
    ? "The JSON content is equivalent."
else
    ? "The JSON content differs."
endif
```

### What a text round trip can change

Suppose `l_jsonRoot["left"]` and `l_jsonRoot["right"]` both refer to the same array. A write to its first element through `"left"` is visible through `"right"`. Serializing the object writes the content at both positions.

```json
{"left":[1,2],"right":[1,2]}
```

Immediately after parsing, the new document is **equivalent** to the original. Strict comparison returns `false` because the parser created two independent arrays. Editing one of them will leave the other unchanged. A deep copy of the original would have kept the sharing and would compare strictly equal.

HN1 defines no ordering for Json values. A Json can be a Hash value or an Array element. It cannot be a Hash key, a Set member, or a CountedSet member, even inside an immutable composite key. An explicitly extracted scalar follows the rules of its own datatype.

## Converting the result

### Writing JSON text

`:!ToText()` returns `(Text,Error)`. The default form is compact. The named argument `lPretty = true` requests two spaces per nesting level, LF line endings, and one member or element per line in a nonempty container.

```harbour
local l_cOutputJSON Text
local l_errWrite    Error

l_cOutputJSON,l_errWrite := l_jsonRoot:!ToText(lPretty = true)
if l_errWrite:!IsNotNull
    ? l_errWrite:!Message
else
    ? l_cOutputJSON
endif
```

For the original three-member object, the returned Text contains the following layout.

```json
{
  "Count": 8,
  "values": [
    1.20,
    2
  ],
  "label": null
}
```

Both formats produce complete UTF-8 Text with no byte order mark or final newline. They preserve member order, array positions, and the scale of each [HN Number](HarbourNova_HN1_Number_Data_Type.md). They also use the same rules for quoting and escaping characters.

**HN preserves the decimal value and its scale.** The original spelling can change. For example, `1.25e2` becomes `125`, while `1.20` keeps its trailing zero. Numeric output uses plain decimal notation. It never passes through a Float or a regional display format.

Two strictly equal objects can produce different text when their member order differs. Compare native values when the question is about content. Keep the original input when the question is exactly what arrived.

### Returning to HN collections

`:!ToValue()` returns `(Any,Error)`. It recursively converts objects to new Hashes, arrays to new Arrays, and scalars to their HN values. A member read through brackets can still be a live `Json` child. A successful `:!ToValue()` conversion replaces every container in the result with its HN counterpart.

The new Hashes have case-sensitive Text keys and can hold mixed values. They are unordered, so converting back to Json can change member order. Array positions and repeated references to the same container survive the conversion. Changes to the new collections leave the original document intact.

A present JSON `null` converts successfully to `(NULL,NULL)`. The first result is the extracted HN value. The second says that no error occurred. A conversion failure instead produces `(NULL,Error)`.

## When input cannot be accepted

`hn_ParseJson()` reads one complete JSON value. It accepts surrounding JSON whitespace. Comments, trailing commas, and a second value after the first are errors. The parser reports the first problem it detects and returns no partial document.

### Two names that look different

[RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.html#section-4) recommends unique names within each object. HN1 requires them. Consider this input.

```json
{"a":1,"\u0061":2}
```

Both names decode to the same character. HN reports a duplicate at the opening quote of the second name. Choosing either value would discard information. The same name can appear in different objects, and `"A"` and `"a"` are distinct names.

For a parser-generated input diagnostic, `l_errParse:!Cargo` is an immutable Hash. Its three entries describe the original input before JSON escapes are decoded.

| Rejected input | `["Position"]` | `["Line"]` | `["Column"]` | Problem |
| --- | ---: | ---: | ---: | --- |
| `{"a":1,"\u0061":2}` | 8 | 1 | 8 | Opening quote of the duplicate name |
| `[1,]` | 4 | 1 | 4 | Closing bracket where another value was required |
| `[1` | 3 | 1 | 3 | End of input before the array was closed |

All three coordinates are one-based `BigInteger` values. Positions and columns count Unicode code points. A tab advances one column, and a CRLF pair counts as one line break. The two characters spelling `\n` inside a JSON string stay on one source line.

These coordinates answer “Where is the problem in the JSON?” The Error's native `:!SourceLineNumber` and `:!SourceColumnNumber` answer “Where was the HN program executing?” A propagated runtime Error retains its own information and may have no parser coordinates.

### Syntax, representation, and resources

A syntactically valid document can still contain a value that HN cannot represent. The JSON string `"\u0000"` is a legal spelling of a character that HN Text excludes. A JSON number must fit the finite exact Number range of up to 131,072 digits before the decimal point and 16,383 places after it. HN reports such failures without substituting a character, rounding the number, or converting it to Float.

Available storage and the limits of the operation also matter. A small set of shared arrays can expand into a large amount of output because each occurrence must be written in full. A failed serialization leaves the original Json available and returns no partial text. HN1 imposes no separate fixed Json depth or document-size limit.

## Sharing a document across Tasks

Within one execution context, assigning a Json variable can give two names to one mutable object. Passing a value to another Task raises a different question. Which state of the document should the receiver observe?

HN captures mutable Json data as a recursively immutable snapshot for Task inputs, successful Task results, and Queue messages. The sender can continue editing the original. When the same child occurs in several arguments or results of one transfer, the receiver sees that sharing within the captured data.

A Queue may be full when `:!Send()` is called. Capture takes place after capacity becomes available and before the message is accepted. To preserve the state at an earlier instant, take a snapshot with `:!AsConst()` before calling `:!Send()`.

Error Cargo offers a separate choice. By default, `hn_NewError()` retains the supplied reference and its access rights. With `lSnapshotCargo = true`, the Error records a snapshot. This distinction matters when the Error must describe the value as it was at the time of failure. The existing Error method `:!ToJson()` returns **Text**.

## One Json datatype for two database representations

[PostgreSQL](https://www.postgresql.org/docs/current/datatype-json.html) offers both `json` and `jsonb`. PostgreSQL `json` stores the input text. PostgreSQL `jsonb` stores a decomposed representation that supports indexing and can change the order of object members. A program can use the same HN operations with either one.

HN1 records the distinction on the **field or result column**. Both Cursor field codes expose the same native datatype. There is no separate HN `JsonB` datatype.

| Cursor field code | PostgreSQL mapping | `Type` in the description | `JsonRepresentation` |
| --- | --- | --- | --- |
| `JS` | `json` | `"Json"` | `"Json"` |
| `JSB` | `jsonb` | `"Json"` | `"JsonB"` |
| Other field types | Depends on the field | Its declared type | HN `NULL` |

`hn_CursorDescribe()` and `hn_SQLDescribe()` report `JsonRepresentation` on each field or column description. The answer is available for an empty result and for a column in which every row contains SQL `NULL`. Once a value is read into a variable, its origin in a `JS` or `JSB` field cannot be inferred from the value alone.

### Writing and reading a Cursor field

A Cursor stores an immutable snapshot when a Json field is assigned. Parse any incoming Text explicitly before writing the field. Subsequent edits to the source leave the stored value alone. A saved field read continues to identify that snapshot after navigation, field replacement, or release of the Cursor.

To edit stored content, take an independent deep copy where permitted, make the changes, and assign the complete replacement to the field. The write checks the usual Cursor permissions. A failed write leaves the earlier field intact. A successful `FieldPut()` returns the supplied value. Read the field again to obtain the stored snapshot.

With no explicit default, a nullable Json field starts with HN `NULL`. A required field starts with an immutable empty object. **A present JSON `null` is valid in either field.** A required field demands a present document. The application can impose a further rule that the root must be an object.

### What Local SQL counts

Suppose a WorkArea named `ListOfDocuments` contains three rows. Its nullable `Payload` field holds SQL `NULL`, a present JSON `null`, and a present empty object.

| Field contents | `Payload is null` | Counted by `count(Payload)` |
| --- | --- | --- |
| SQL `NULL` | true | No |
| JSON `null` | false | Yes |
| JSON `{}` | false | Yes |

The following [Local SQL](HarbourNova_Local_SQL_Developer_Overview.md) projection counts the rows and the documents separately.

```sql
select count(*)                       as RowCount,
       count(ListOfDocuments.Payload) as DocumentCount
  from ListOfDocuments
  into object
```

The resulting row has `RowCount` equal to **3** and `DocumentCount` equal to **2**. If `l_oCounts` receives the row, the projected value is `l_oCounts:DocumentCount`. A row property uses `:`. The native property on a Json value uses `:!`, as in `l_jsonRoot:!Count`.

HN1 Local SQL can project Json fields, accept present Json bindings, test SQL presence, count values, and combine results with `union all`. A binding entry containing a present JSON `null` is valid. An HN `NULL` value in a bindings Hash is rejected. Query inputs and retained results use snapshots.

A direct projection preserves `JsonRepresentation`, including through a column alias. Combining `JS` and `JSB` with `union all` gives a Json column with representation `"Json"`. Combining two `JSB` columns retains `"JsonB"`.

Queries can filter, join, group, or order by other supported columns. HN1 rejects SQL comparisons, ordering, grouping, and duplicate elimination on the Json value itself. A program that needs to compare the contents of two documents can retrieve them and choose the appropriate HN comparison.

## What validity means in HN1

The parser establishes that the input describes a value HN can represent. Construction and editing preserve that guarantee. A program can still require a particular root, a set of names, or a restricted range of values.

In the opening example, appending `3` to the array produces valid JSON. If the program requires exactly two numbers, it must check that rule itself. Likewise, `{"Count":"8"}` is valid JSON even if the caller expects a number.

**JSON Schema validation belongs to HN2.** HN1 also leaves JSONPath, JSON Patch, streaming parser interfaces, and automatic serialization of arbitrary application objects outside the native Json interface.

## Related reading

- [Exact decimal values in HN1](HarbourNova_HN1_Number_Data_Type.md)
- [Multiple return values in HarbourNova](HarbourNova_Multiple_Returns_Developer_Overview.md)
- [Classes and native member access](HarbourNova_HN1_Classes.md)
- [Local SQL in HarbourNova](HarbourNova_Local_SQL_Developer_Overview.md)
- [Browse the public HarbourNova design articles](.)
- [HarbourNova users community](https://groups.google.com/g/harbournova-users)
