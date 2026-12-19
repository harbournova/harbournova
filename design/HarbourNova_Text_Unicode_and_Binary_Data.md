<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Text, Unicode and binary data in HarbourNova

*Counting characters, preserving bytes and choosing an encoding at a file or database boundary.*

**Developer overview — December 19, 2026**

A write of `"éő"` in HarbourNova's UTF-8 file tests reports **four bytes**. The string contains two characters. Appending `"A"` reports **one byte**, and the file now holds five. All three answers are correct. The first two count the work done by individual writes. The last describes the resulting file.

Much Harbour code uses a character string for both human-readable text and uninterpreted bytes. The distinction can remain invisible while the program handles only ASCII. It becomes essential when the same program reads UTF-8, works with a Windows interface accepting UTF-16, or moves a binary field through a database driver.

HN has two root types for these purposes. **Text** represents Unicode content. **Raw** represents an exact byte sequence. Choose the type according to the operation that must preserve the value.

## One text, several measurements

A *code point* identifies a position in the Unicode codespace. Valid Unicode Text uses scalar values, excluding the surrogate range. A *code unit* is the encoding's basic storage unit. It occupies one byte in UTF-8, two in UTF-16 and four in UTF-32. A *TextChar* follows an extended grapheme cluster boundary. A cluster can comprise several scalar values.

The following table counts the payload alone, without any byte order mark or terminator. In the third row the accent follows the letter as a separate combining mark.

| Text | Scalar values | TextChars | UTF-8 bytes | UTF-16 units | UTF-16 bytes | UTF-32 bytes |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `A` | U+0041 | 1 | 1 | 1 | 2 | 4 |
| `é` | U+00E9 | 1 | 2 | 1 | 2 | 4 |
| `é` | U+0065 U+0301 | 1 | 3 | 2 | 4 | 8 |
| `ő` | U+0151 | 1 | 2 | 1 | 2 | 4 |
| `😀` | U+1F600 | 1 | 4 | 2 | 4 | 4 |
| `éő` | U+00E9 U+0151 | 2 | 4 | 2 | 4 | 8 |
| CR followed by LF | U+000D U+000A | 1 | 2 | 2 | 4 | 8 |

An interface asking for a UTF-16 unit count needs 2 for the single smiling face. A UTF-8 file needs four bytes. A cursor moving across one TextChar can cross the entire sequence at once. A terminal's display width is yet another measurement. A grapheme count cannot predict the number of columns occupied in every font or terminal.

A variable-sized encoding affects cost as well. The payload byte count can be available directly from stored metadata. Finding TextChar boundaries can require examining the contents. A read-only property can still perform significant work. Measure once outside a loop if the value stays unchanged.

## Declaring the intended contract

```harbour
local l_cHeading  Text
local l_cCode     Text(ASCII,MaxLength = 2)
local l_cLabel    Text(UTF8,MaxLength = 20,MaxStorageBytes = 48)
local l_rPayload  Raw(MaxLength = 4096)
```

The declarations express four different requirements.

- An ordinary Text value holds Unicode. A quoted source literal normally supplies UTF-8 Text.
- `Text(ASCII)` limits the allowed character repertoire. `"BE"` fits the code. `"BEL"` exceeds the length. `"É"` is short enough but outside ASCII.
- `l_cLabel` must fit both its TextChar limit and its encoded byte limit. Thirteen copies of `😀` occupy 52 UTF-8 bytes. They pass the 20-character check and fail the 48-byte check.
- `l_rPayload` can contain any byte including `00` and `FF`. Its limit is already measured in bytes. Raw uses `MaxLength` as its single payload limit.

`MaxLength` is a ceiling. It does not pad shorter values. `ReserveBytes` and `GrowBytes` describe allocation policy. They can improve the cost of building a large value incrementally, but they cannot make a value legal if it exceeds a declared limit. Reserved capacity does not contribute characters or bytes to an output file.

`UTF8`, `UTF16` and `UTF32` describe representations of Text. ASCII is a constraint on Text. Choosing ASCII never requests a machine-specific code page. At a legacy import boundary, require a known conversion from the source encoding or retain the original bytes as Raw. Guessing from a few printable characters can irreversibly change the data.

## Inspecting a value

```harbour
local l_cFirst  Text := "HN"
local l_cSecond Text := "éő"

? hn_TextEncoding(l_cFirst)
? hn_TextIsASCII(l_cFirst)
? hn_TextIsASCII(l_cSecond)
```

The first result is `"UTF8"`. The following tests give true and false. An ASCII-only value can have UTF-8 encoding. The encoding describes the representation, while the predicate describes the actual contents.

The mixed-encoding design permits lossless transcoding of valid Unicode Text during concatenation. The receiving slot then checks its own constraints. Concatenating `"HN"` and `"é"` produces content that cannot be stored under an ASCII-only contract. The operation must not replace the last character with a question mark to make it fit. Support for specific mixed-encoding operations depends on the installed runtime. The native Text replacement operation below has an explicit source-encoding rule.

## Counting occurrences

`hn_TextCountOccurrences()` searches within the original TextChar boundaries. Its first two arguments are the source and the needle. The optional controls are `lCaseInsensitive`, `biStartTextChar` and `lAllowOverlap`.

```harbour
? hn_TextCountOccurrences("aaaa","aa")
? hn_TextCountOccurrences("aaaa","aa",lAllowOverlap = false)
? hn_TextCountOccurrences("aaaa","aa",biStartTextChar = 2)
? hn_TextCountOccurrences("aaaa","aa",biStartTextChar = 5)
```

The results are **3, 2, 2 and 0**.

| Call | Starting positions accepted | Explanation |
| --- | --- | --- |
| Default | 1, 2, 3 | After each match the search advances one source TextChar from its start. |
| Overlap disabled | 1, 3 | The next match has to begin after the preceding one ends. |
| Start at 2 | 2, 3 | The position is one-based. |
| Start at 5 | None | The requested start is beyond the source. |

An empty present needle and a start below one are invalid. NULL in a required Text input propagates a NULL result. An explicit NULL in an optional control is invalid. Omitting that control selects the documented default.

### A case fold can change the number of scalars

```harbour
? hn_TextCountOccurrences("Straße","STRASSE",lCaseInsensitive = true)
? hn_TextCountOccurrences("ß","ss",lCaseInsensitive = true)
? hn_TextCountOccurrences("ß","s",lCaseInsensitive = true)
```

The values are 1, 1 and 0. The Unicode full case fold expands `ß` to `ss`. A match must still begin and end on boundaries of the original source. One of the two folded letters would end inside that expansion. The operation rejects the partial match.

The comparison is independent of the process locale. The search uses Unicode extended grapheme boundaries and default full folding for its case-insensitive mode. It performs no automatic Unicode normalization.

### Two spellings that look alike

The following literals are intentionally different. The first contains U+00E9. The second contains U+0065 followed by U+0301. Editors that normalize source on save can defeat this test.

```harbour
local l_cComposed   Text := "é"
local l_cDecomposed Text := "é"

? hn_TextCountOccurrences(l_cDecomposed,l_cComposed)
? hn_TextCountOccurrences(l_cDecomposed,"e")
? hn_TextCountOccurrences(l_cDecomposed,l_cDecomposed)
```

The results are 0, 0 and 1. The first pair has different scalar sequences. In the second call the letter alone would split a TextChar. The last call matches the complete cluster. If an application needs canonical equivalence, choose and apply a normalization policy at a defined boundary. Case folding alone cannot supply it.

## Replacing selected content

The count operation permits overlapping occurrences by default. Replacement consumes non-overlapping source spans from left to right.

```harbour
? hn_TextReplace("aaaa","aa","X")
? hn_TextReplace("aaaa","aa","X",biMaxReplacements = 1)
? hn_TextReplace("ab","a","aa")
? hn_TextReplace("a-b-c","-","")
```

| Input | Result | What the result demonstrates |
| --- | --- | --- |
| `aaaa` | `XX` | Two complete, non-overlapping source matches |
| `aaaa`, maximum one | `Xaa` | The untouched remainder is copied once. |
| `ab` | `aab` | Text just inserted is never searched again. |
| `a-b-c` | `abc` | An empty replacement deletes a match. |

The search must be nonempty. Zero as the maximum means unlimited replacement. A negative limit or explicit NULL control is invalid. A NULL source, search or replacement propagates NULL after control validation. An empty replacement and a NULL replacement therefore request different outcomes.

`hn_TextReplace()` compares exact scalar sequences and respects TextChar boundaries. It accepts valid Text in the supported native encodings, converting the replacement to the source encoding. The result preserves the source encoding. Untouched spans retain their original bytes. Neither the source nor the search argument is edited in place.

`hn_RawReplace()` applies the same limit and non-overlap rules to bytes. It can replace a zero byte and can match a byte that happens to fall inside a multibyte encoding. That ability is necessary for binary formats and can corrupt Text if used on encoded content indiscriminately.

A precise test for a binary reader is the input `41 00 FF 00 42`. Replacing the Raw sequence `00` with `01 02` produces `41 01 02 FF 01 02 42`. The first payload has five bytes, the second seven. Every byte survives except the two deliberately selected positions. The hexadecimal notation here describes the bytes, not HN source literals.

## Writing files and checking the result

The following routine takes an **absolute path to a disposable test file**. The first call replaces existing contents. Use a fresh path in a test directory. The second call appends. The return values are BigInteger byte counts.

```harbour
function CheckTextWrite(par_cTestPath Text Required) returns (BigInteger,BigInteger)
local l_biFirst  BigInteger
local l_biAppend BigInteger

l_biFirst := hn_TextToFile(par_cTestPath,"éő",false)
l_biAppend := hn_TextToFile(par_cTestPath,"A",true)

return l_biFirst,l_biAppend
```

The first write emits `C3 A9 C5 91`, with no UTF-8 byte order mark. The second adds `41`. Inspect the file as bytes when verifying this test. The editor can hide a byte order mark or display two different encodings identically.

| Operation | Resulting bytes | Count returned by that operation |
| --- | --- | ---: |
| Write `"éő"` | `C3 A9 C5 91` | 4 |
| Append `"A"` | `C3 A9 C5 91 41` | 1 |
| Replace with `"Z"` | `5A` | 1 |
| Replace with empty Text | Empty file | 0 |

Use `hn_RawToFile()` when the bytes themselves are the contract. The writer takes the supplied Raw payload unchanged. A zero count can be a perfectly successful write. A file error can leave external effects even if the HN call fails. When diagnosing an interrupted write, inspect the available path, operation and byte-progress information on the Error before deciding how to recover.

## Newlines and interchange

The Text constants `TextCR`, `TextLF` and `TextCRLF` express line endings in character data. `RawCR`, `RawLF` and `RawCRLF` supply their byte counterparts. Use the representation that matches the destination. A protocol requiring CRLF must receive the two specified bytes even on a Linux host.

In HN source, a nonempty `text to` block strips common leading indentation, preserves relative indentation and uses LF, including the final line ending. For a one-line payload containing exactly `HN`, a quoted literal gives two UTF-8 bytes. The same line in a multiline block contributes a third byte for LF. Inspect that last byte before attributing a length mismatch to Unicode.

At a database boundary, record whether a limit counts characters or encoded bytes. Preserve binary columns as Raw. For JSON, retain **Text** when the exact source spelling matters and **Json** for parsed operations. Keep the original **Raw** input as well if the external byte representation has to survive unchanged. Reformatting the same JSON value can legitimately change spacing and escapes.

## Related reading

[The type system](HarbourNova_Type_System.md) · [JSON](HarbourNova_Json_Data_Type.md) · [Application Coding Standard](HarbourNova_Application_Coding_Standard.md) · [Error handling](HarbourNova_Error_Handling_and_Exceptions.md)
