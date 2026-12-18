<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# HarbourNova Tensors: adaptable storage for real application data

*An introduction to the native Tensor collection in HN1.*

**Developer overview — updated December 18, 2026**

HN1 introduces **Tensor**, a native collection for data organized into an explicit shape. A Tensor can serve as a one-dimensional sequence, a two-dimensional table of values, or a higher-dimensional structure such as product × warehouse × month. A rank-0 Tensor represents a single scalar cell.

Its most useful feature is the separation between **the data your program sees** and **the representation HN uses to store it**. A Tensor has a defined shape and ordinary indexed access, while its storage can adapt to how much data is present and how often values repeat. The same Tensor can use dense or sparse storage, with direct values or dictionary encoding, without requiring the application to replace it with a different collection type. [1, 3]

For suitable workloads, this changes what is practical. A large coordinate space does not necessarily require a large allocation, and millions of repeated values do not necessarily require millions of full-sized value representations.

Tensors are useful for business applications, imported datasets, lookup structures, reporting, scheduling, and intermediate query results. Developers can use them without doing scientific computing or machine learning.

## 1. What a Tensor adds to an Array

An ordinary Array is a useful sequence. Nested Arrays can represent rows, trees, or other structures, including rows of different lengths.

A Tensor adds an explicit **rectangular coordinate space**. Its dimensions belong to one collection. The expression `l_tnGrid[l_iRow,l_iColumn]` uses both coordinates in a single operation to select a cell. [1]

For example, a Tensor with shape `[1000, 12]` has 1,000 positions along its first axis and 12 along its second. Every valid first-axis coordinate has the same second-axis extent, even when most cells contain no value.

| Requirement | Ordinary Array or nested Arrays | HN Tensor |
| --- | --- | --- |
| A simple sequence of items | A natural fit | Also supported through rank 1 |
| Rows with different lengths | A natural fit for nested Arrays | The outer coordinate space is rectangular |
| One shape covering several dimensions | Requires application conventions around nested collections | Part of the collection's own structure |
| A huge coordinate space with little populated data | Usually requires a separate sparse representation | Sparse storage is integrated |
| Many repeated immutable values | Savings depend on the Array's value representation and sharing | Dictionary encoding is an integrated option |
| Storage that adapts as data changes | Typically requires additional application logic | Managed by the Tensor runtime |
| Preserving coordinates during a resize | Requires careful handling across nested structures | Defined Tensor behavior |

Here, “Array” refers to HN's ordinary Array collection and conventional nested-Array usage. Other ecosystems also provide multidimensional arrays and specialized encodings: NumPy has an N-dimensional array type, and Apache Arrow documents dictionary encoding for repeated values. HN's advantage is bringing these storage choices into its native collection, type, ownership, and concurrency model. [6, 7]

## 2. Rank, shape, and coordinates

**Rank is the number of axes. Shape is the size of each axis.** In this context, rank does not mean the linear-algebra rank of a matrix.

| Rank | Example shape | Meaning |
| --- | --- | --- |
| 0 | `[]` | One scalar cell, with no axes |
| 1 | `[1000]` | A sequence of 1,000 cells |
| 2 | `[1000, 12]` | A rectangular grid with 12,000 cells |
| 3 | `[100, 20, 12]` | For example, product × warehouse × month |
| 4 | `[100, 20, 12, 5]` | The same structure with a fourth axis, such as scenario |

HN1 uses a general rank-N foundation. It is not restricted to matrices or rank 2. A matrix is a useful name for a rank-2 Tensor; it does not require a separate runtime type. [1, 2]

For a shape with at least one axis, the logical cell count is the product of its dimensions. A `[100, 20, 12]` Tensor therefore has 24,000 logical cells, whether all, some, or none are populated.

The zero-sized cases matter:

- `[0]` is an empty rank-1 Tensor.
- `[100, 0, 12]` is a rank-3 Tensor with no cells.
- `[]` describes a rank-0 Tensor with one cell.

The square-bracket shapes in this article describe the axes. An HN program supplies the shape as an Array. For example, `hn_NewTensor({1000,12})` constructs a grid with 1,000 rows and 12 columns. An empty shape Array describes a scalar Tensor.

Coordinates are **one-based**. Coordinate 1 means the first position on an axis, and coordinate 0 is invalid. Negative coordinates address existing positions from the end: `-1` means the last position and `-2` the next-to-last. Shape and coordinate arguments use exact integer-family values; a numeric value such as `3.0` or a Text value such as `"3"` is not implicitly accepted as an integer coordinate. [1, 2]

Arbitrary rank also does not mean unlimited physical resources. Shape arithmetic, index calculations, and allocation requests remain checked.

## 3. A rank-1 Tensor can be used like an Array

A Tensor does not need several dimensions to be useful.

A rank-1 Tensor has one coordinate per cell:

```harbour
local l_tncStatus Tensor := hn_NewTensor({3})

l_tncStatus[1] := "Queued"
l_tncStatus[2] := "Running"
l_tncStatus[3] := "Complete"
```

Each bracket expression selects one cell. In `l_tncStatus`, `tn` identifies a Tensor and `c` describes the Text values the application stores in it. The name documents the intended use. The cell contract determines which types the Tensor accepts.

A rank-1 Tensor is especially useful when:

- Index positions have meaning, and most positions are empty.
- A long sequence contains relatively few distinct values.
- The sequence grows as data arrives.
- You want the same collection model for both one-dimensional and multidimensional data.

For example, a sequence indexed by a large numeric identifier may contain only a small number of active entries. A sparse rank-1 Tensor can retain that coordinate model without materializing every preceding position.

A rank-1 Tensor retains its Tensor identity. Use `hn_TensorToArray()` when a routine needs an Array. The conversion produces independent data and rejects shapes a plain Array cannot represent faithfully. For the opposite direction, `hn_ArrayToTensor()` accepts rectangular input. Nested Arrays in that input describe dimensions. [1, 2]

## 4. Support for the HN value system

HN1 Tensor cells hold scalar values. The supported families include Boolean, the fixed-width integer types, Number, Float, Text, Raw and bit strings. Every cell can also hold NULL. A useful example is a grid of exact decimal prices in which a missing quote and a price of zero have different meanings.

**A Tensor with an `Any` cell contract** can mix supported scalar types. For example, one cell might contain a product code as Text, another an Integer count and a third a Number price. `Any` still respects the Tensor's cell rules. Arrays, Hashes, nested Tensors, application objects, Callables, CodeBlocks and handles cannot be stored as cells in this HN1 model.

**A Tensor with a specific cell type** applies that contract to all non-NULL cells. An alias or a storage-format change cannot bypass it. When calling `hn_NewTensor()`, an optional second Tensor supplies the cell contract. The shape comes from the first argument, and the new cells start at NULL. Omitting the prototype or supplying NULL selects Any.

Use a Cursor when each column requires its own name and datatype. In particular, support for temporal Cursor fields does not by itself make those fields eligible for conversion to Tensor cells. [2, 8]

### NULL is different from zero, false, or empty Text

Every Tensor cell may be NULL, including cells in a typed Tensor.

Newly admitted cells start as NULL. In sparse storage, an absent physical entry represents that logical NULL.

These remain distinct values:

| Cell value | Meaning |
| --- | --- |
| `NULL` | No value |
| `0` | A populated numeric value |
| `false` | A populated Boolean value |
| `""` | A populated empty Text value |

This distinction affects both correctness and storage. A grid full of numeric zeros is populated data; it is not automatically equivalent to an empty sparse grid. Repeated zeros may benefit from dictionary encoding, but they must retain their numeric meaning. [1, 2]

## 5. Two independent storage decisions

Tensor storage adapts along two different dimensions.

The first is **occupancy**: how many logical cells contain non-NULL values?

The second is **value repetition**: how many distinct eligible values occur among those populated cells?

These lead to four useful combinations. [1, 3]

| Occupancy and values | Suitable representation | What it saves |
| --- | --- | --- |
| Most cells populated; values mostly unique | Dense + Direct | Avoids sparse-coordinate and dictionary overhead |
| Few cells populated; values mostly unique | Sparse + Direct | Avoids allocating an entry for every logical cell |
| Most cells populated; many repeated values | Dense + Dictionary | Uses compact value identifiers across the dense coordinate space |
| Few cells populated; many repeated values | Sparse + Dictionary | Combines sparse coordinates with repeated-value encoding |

These are internal representations of one Tensor. The application continues to use the same coordinates and values.

### Dense storage

Dense storage provides physical coverage of the logical coordinate space. It is a good candidate when most cells are populated and regular access is useful.

A homogeneous cell contract can allow compact direct storage. Larger scalar payloads such as Text and Number still follow their own storage and lifetime rules.

### Sparse storage

Sparse storage records populated coordinates and their values without creating a full physical grid.

Reading an in-bounds coordinate with no stored entry returns NULL. The read does not allocate a value merely because the coordinate was examined.

Writing a non-NULL value populates a coordinate. Writing NULL can remove its sparse entry.

### Dictionary encoding

Dictionary encoding stores eligible distinct values in an internal value table. Cells then use identifiers referring to those values.

For example, ten million status cells might contain only `"Queued"`, `"Running"`, `"Complete"`, and `"Failed"`. The internal dictionary can represent those four values, while the cells hold compact references to dictionary entries.

The application still reads and writes the status values. It does not manage the identifiers. [1]

## 6. Huge sparse spaces: capacity is not allocation

Consider a Tensor whose shape is:

```text
[1,000,000, 10,000]
```

That describes **ten billion logical cells**.

Suppose only 20,000 cells contain values. The occupancy is 0.0002%.

For an illustrative dense representation using eight bytes per cell, the cell payload alone would require:

```text
10,000,000,000 × 8 bytes = 80,000,000,000 bytes
```

That is **80 GB in decimal units**, before metadata, allocation overhead, or separately stored payloads.

A sparse representation instead needs the shape, information locating the 20,000 populated coordinates, and their actual values. Its storage is driven primarily by populated data and indexing overhead, rather than ten billion individual cell slots.

This is a capacity calculation, not an HN benchmark or a promise of a particular sparse-entry size. Coordinates, indexes, reference ownership, and value payloads all consume memory.

The practical advantage is still substantial: the application can retain its natural coordinate model without paying the dense-grid cost.

Useful applications include availability maps, combinations of product and location, optional observations, configuration overrides, and event-position grids.

A Hash keyed by coordinates can also model sparse data. Tensor integrates the rectangular shape, coordinate validation, resizing, cell contracts, and representation changes that an application would otherwise need to implement around that Hash. [1, 3]

## 7. Repeated values: a different source of savings

Sparse storage helps when many cells are NULL. Dictionary encoding helps when many populated cells repeat the same eligible values.

A Tensor can therefore benefit even when every logical cell is populated.

Consider ten million statuses drawn from four values. As a simplified illustration:

| Representation assumption | Cell identifiers or references alone |
| --- | --- |
| One eight-byte reference per cell | 80 MB |
| One one-byte dictionary identifier per cell | 10 MB |

The second case also needs the dictionary, NULL representation where applicable, and other metadata. Actual HN storage chooses its own encoding; the example demonstrates the opportunity rather than promising one-byte identifiers or an exact compression ratio.

An ordinary Array may already share repeated Text payloads. It would therefore be misleading to assume that every Array element necessarily contains a separate copy of the entire string. Dictionary encoding can still reduce the representation needed for each cell and make repeated-value handling an explicit storage strategy.

### Which values can share a dictionary entry?

Dictionary encoding applies to eligible immutable scalars. A value can be eligible for storage in a Tensor without being eligible for dictionary encoding. HN must preserve every observable distinction. For example, `1.2` and `1.20` compare equal numerically, but their [retained scales](HarbourNova_HN1_Number_Data_Type.md#equality-retained-scale-and-numeric-keys) differ. Reading either cell must return the scale originally stored. [1, 8]

## 8. Storage can change while the Tensor stays the same

Real datasets change over time.

A Tensor may begin mostly empty, become densely populated during an import, and later lose many values. A column-like sequence may initially contain four statuses and later accumulate mostly unique text.

HN can move between supported sparse, dense, direct, and dictionary representations as the data changes. [1, 3]

For example:

1. A large, mostly empty Tensor starts with sparse storage.
2. Repeated values make sparse dictionary encoding attractive.
3. Greater occupancy makes a dense representation attractive.
4. Increasing value diversity makes direct storage preferable.
5. Clearing much of the data makes sparse storage attractive again.

This sequence illustrates possible choices, not mandatory thresholds or a guaranteed conversion after each write.

Representation changes preserve the Tensor's identity, shape, values, cell contract, and normal alias relationships. Applications do not need to replace every reference because the storage strategy changed.

The HN1 constructor takes a shape and an optional prototype. The runtime chooses the representation. More detailed storage hints and inspection belong to the wider Tensor design.

Automatic adaptation is a policy, not a claim that every Tensor always occupies the mathematically smallest possible number of bytes. Conversions have costs, and dense storage can be the better choice for dense workloads.

## 9. Automatic sizing and growth

Automatic sizing has two related meanings:

- The logical shape can grow to include newly assigned coordinates.
- Physical storage can grow or change representation to hold the actual data.

A write beyond a positive bound expands the affected existing axes. Here the grid starts with 10 rows and 5 columns.

```harbour
local l_tnGrid Tensor := hn_NewTensor({10,5})

l_tnGrid[25,8] := "Ready"
```

The write grows the grid to 25 rows and 8 columns, or **200 logical cells**. Previously stored values keep their coordinates. Newly admitted coordinates contain NULL, except for the cell receiving `"Ready"`.

A Tensor destination with a known Tensor contract can also establish its initial rank and minimum shape from its first indexed write. Once established, ordinary indexed writes can extend existing axes; they do not silently add axes. [1, 2]

The boundary rules are deliberate:

- Reads never grow a Tensor.
- Negative coordinates refer to the current shape and never request growth.
- Coordinate zero is invalid.
- Supplying extra coordinates does not turn a rank-2 Tensor into rank 3.
- Writing NULL beyond a positive bound still grows the logical shape.

That last case illustrates the difference between logical size and populated size. A NULL assignment can increase the number of valid coordinates without adding a populated value.

Growth and the assignment are committed as one mutation. A rejected value, invalid coordinate, or allocation failure must leave the previous Tensor intact. Automatic growth is not permission to weaken its type contract. [1, 2]

## 10. Resizing preserves coordinates

Explicit resizing changes the sizes of existing axes.

Suppose a Tensor has shape `[3, 4]`:

| Row | Column 1 | Column 2 | Column 3 | Column 4 |
| --- | --- | --- | --- | --- |
| 1 | A | B | C | D |
| 2 | E | F | G | H |
| 3 | I | J | K | L |

Resizing it to `[3, 2]` produces:

| Row | Column 1 | Column 2 |
| --- | --- | --- |
| 1 | A | B |
| 2 | E | F |
| 3 | I | J |

The surviving values keep their original multidimensional coordinates. HN does not simply preserve the first six entries of a flattened representation.

Values removed by shrinking are discarded according to normal ownership rules. If the Tensor later returns to `[3, 4]`, columns 3 and 4 contain new NULL cells; C, D, G, H, K, and L do not reappear.

Successful resize preserves Tensor identity. Other aliases to that Tensor see the resized collection. If a resize fails, the previous shape and values remain valid. [1, 2]

### Resizing and changing rank are different operations

Changing `[100, 12]` to `[200, 12]` changes a dimension's length while retaining rank 2.

Changing `[100]` into `[10, 10]` changes how coordinates describe the data. That requires an explicit structural transformation. The broader Tensor architecture distinguishes reshape, which preserves logical cell count, from resize, which preserves surviving coordinates.

HN checks rank, dimension sizes and allocation limits. An indexed write can grow existing axes. It cannot change the rank. More general reshape and axis operations belong to the wider Tensor design. [1, 2]

## 11. Native properties and methods

Use `:!` for a Tensor's native properties and methods. Properties have no parentheses. Methods always take parentheses, including methods with no arguments. The following example keeps one cell from the preceding grid so that the effect of resizing is easy to see.

```harbour
local l_tnGrid   Tensor     := hn_NewTensor({3,4})
local l_biRank   BigInteger := l_tnGrid:!Rank
local l_biCount  BigInteger := l_tnGrid:!Count
local l_abiShape Array      := l_tnGrid:!Shape

l_tnGrid[2,2] := "F"
l_tnGrid:!Resize({3,2})
```

The original rank is 2, the count is 12 and the shape Array contains `{3,4}`. After the resize, `l_tnGrid:!Count` is 6 and the cell at `[2,2]` still holds `"F"`. The independent Array `l_abiShape` still contains `{3,4}`. Changing that Array never resizes the Tensor.

| Native member | Meaning |
| --- | --- |
| `:!Rank` | Number of axes as a BigInteger. |
| `:!Shape` | An independent Array of BigInteger dimensions in axis order. |
| `:!Count` | Logical cell count, including NULL cells. A count outside the BigInteger range raises a range error. |
| `:!Resize(aShape)` | Resize the existing axes in place. The call returns no value. |
| `:!Copy()` | Produce an independent Tensor with the same shape, cell contract and current values. |
| `:!AsReadOnly()` | Obtain a protected live reference to the same Tensor. |
| `:!AsConst()` | Capture an independent immutable snapshot. |

A chain follows the result of each operation. For example, `l_tnGrid:!Copy():!Count` reads the count of a copy. Use `l_tnGrid:!Count` to read the same count without allocating a copy. A resize must stand on its own because it supplies no receiver for a following operation. [4, 8]

## 12. Iteration still has logical meaning

Sparse storage reduces what must be stored. It does not change the meaning of visiting every logical cell.

Ordinary Tensor iteration follows logical cell order and includes NULL cells. The default order is **last axis fastest**. For a rank-2 Tensor, that means visiting the columns of one row before proceeding to the next row.

For shape `[2, 3]`, the order is:

```text
[1,1], [1,2], [1,3], [2,1], [2,2], [2,3]
```

Changing the physical representation must not change that order. A rank-0 Tensor has one logical cell to visit; a Tensor with a zero-sized axis has none. [1, 2]

This is important for huge sparse spaces. A request to visit all ten billion logical positions is still a request for ten billion visits, even if storage contains only 20,000 populated entries.

The wider architecture distinguishes populated-only traversal and search from ordinary logical traversal. When designing algorithms for sparse data, use operations that work on populated coordinates or retain the known coordinates of relevant data. Do not assume a general full-grid loop becomes inexpensive merely because its backing storage is sparse. [1]

## 13. References, copies and immutable snapshots

Suppose a report needs the prices that were current when work began. A live view and a snapshot answer different questions.

```harbour
local l_tnnPrices   Tensor := hn_NewTensor({1})
local l_tnnLive     Tensor
local l_tnnSnapshot Tensor
local l_tnnDraft    Tensor

l_tnnPrices[1] := 19.95
l_tnnLive      := l_tnnPrices:!AsReadOnly()
l_tnnSnapshot  := l_tnnPrices:!AsConst()
l_tnnDraft     := l_tnnPrices:!Copy()

l_tnnPrices[1] := 21.00
l_tnnDraft[1]  := 18.50
```

| Expression | Price | Why |
| --- | --- | --- |
| `l_tnnPrices[1]` | `21.00` | The owner updated the original. |
| `l_tnnLive[1]` | `21.00` | Read-only access follows changes to the original. |
| `l_tnnSnapshot[1]` | `19.95` | The immutable snapshot retains the old value. |
| `l_tnnDraft[1]` | `18.50` | The draft has its own storage and can be edited independently. |

An ordinary reference to the Tensor keeps the collection alive. A reference to one cell identifies its logical coordinates. When a resize removes that cell, its old reference becomes invalid. Growing the Tensor again creates a new cell at those coordinates. [8]

## 14. Tensors, Jobs, Tasks, and multithreading

The central rule is **one owner while editing**. A live read-only alias restricts writes through that alias. It leaves the owner free to change the original. Neither that alias nor a `static` or `global` declaration gives a second Task permission to use a mutable Tensor.

The sharing design separates three operations.

1. **Private editing.** One execution builds the data and can resize it.
2. **Immutable publication.** Where supported by the Task and storage contracts, publication makes the completed identity permanently read-only for all aliases. Each admitted reader sees the same version.
3. **Revision.** To change a published dataset, edit a separate copy. Readers holding the earlier version continue to see it.

`:!AsConst()` makes a snapshot. It performs no cross-Task handoff. For example, a Task argument that uses an approved scalar Tensor capture preserves the shape, contract and values independently. Access to a single published identity by several Tasks requires separate lifetime and publication support. The HN1 Tensor member interface alone supplies no such permission. [5, 8]

A parallel import can divide the source into independent partitions. Each worker returns data through an admitted result type, and the owner assembles the final grid. This avoids simultaneous edits to the same shape or dictionary. HN1 has no shared-mutable Tensor mode. The HN2 design considers that mode separately and keeps previously published versions immutable.

## 15. Why this matters for application data and Cursors

A rank-2 Tensor is a useful rectangular data container. It can represent imported values, intermediate query results, report grids, or data being prepared for another processing stage.

A Cursor adds record-oriented semantics such as named columns, column metadata, record navigation, and indexes. A Tensor supplies coordinate-oriented storage and a common cell contract. The two are useful at different levels.

The HN1 Cursor engine reuses Tensor storage for eligible schemas. Application code still sees the Cursor's schema and the WorkArea's navigation state. Reusing storage does not expose a Cursor as a Tensor.

Use `hn_CursorToTensor()` for a positional snapshot of a supported Cursor or open WorkArea. The result has independent storage and follows live record storage order. It carries no field names, indexes or navigation position. Keep the [Cursor and WorkArea](HarbourNova_Local_SQL_Developer_Overview.md#cursor-data-and-workarea-navigation) when later steps need those features. [3, 8]

For developers converting code that uses rectangular Arrays, Tensor also provides a natural destination with explicit dimensions and predictable coordinate-preserving growth.

## 16. Serialization and reload: planned persistence

**Serialization and reload are part of the wider Tensor design. This capability is described here as planned; it is separate from the HN1 storage features above.**

The planned model converts a Tensor to an HN Raw byte representation and reconstructs a Tensor from those bytes. The bytes can then be used for file storage, caching, transport, or a suitable database binary field. [1]

The serialized form preserves logical information such as rank, shape, cell contract, values, and NULLs.

It can choose an appropriate compact encoding from the same broad combinations:

- Dense + Direct.
- Dense + Dictionary.
- Sparse + Direct.
- Sparse + Dictionary.

Reload does not have to reproduce the original in-memory layout. The runtime can choose a different live representation while preserving the same logical Tensor.

Advisory storage hints can travel with the data, but remain advisory after reload.

### In-memory eligibility and serialization eligibility differ

A Tensor can hold values that do not have a portable serialized representation.

The wider serialization design can describe nested collections with portable representations. The HN1 scalar cell rules still apply to every Tensor. An Array that contains a Tensor is different from a Tensor whose cell would contain an Array.

Class instances, executable values, database connections, file handles, WorkAreas, and similar runtime-bound values are excluded unless a future specification explicitly defines a safe portable encoding.

If an unsupported value occurs anywhere in the reachable contents, serialization fails as a whole. It does not silently omit that value.

When a larger serializable graph contains two references to the same Tensor, the design preserves that relationship on reload. [1]

## 17. Choosing between an Array and a Tensor

The useful question is which collection expresses the data and its expected growth most clearly.

| Situation | Usually the better starting point |
| --- | --- |
| A short, ordinary sequence of items | Array |
| A tree or nested structure with deliberately uneven child lengths | Array or other appropriate collections |
| A rectangular grid with explicit dimensions | Tensor |
| One-dimensional data with a very large, mostly empty index space | Rank-1 Tensor |
| Large volumes of repeated immutable values | Tensor, where dictionary encoding is beneficial |
| Several independent coordinate axes | Tensor |
| Records requiring named columns, metadata, navigation, and indexing | Cursor |
| Scientific tensor algebra or specialized accelerator workloads | Evaluate the specific numerical facilities required; rank-N storage alone does not supply them |

A Tensor can have more metadata and coordination cost than a small Array. Dense direct storage can also outperform a more elaborate representation when data is dense and mostly unique.

The strongest cases for Tensor are those where dimensions, sparsity, repetition, and changing data volumes are meaningful parts of the application. In those cases, HN provides a native collection that can adapt while the developer continues to work with stable coordinates and HN values.

## Design references

The HN1 scope and current member names reflect the later scalar-cell and ownership decisions. The sections on shared publication and serialization distinguish the broader design from the operations a program can use on a local Tensor.

1. **HarbourNova Tensor Architecture Review Checkpoint, October 7, 2026** — rank and shape, cell contracts, NULL, adaptive storage, growth, resizing, iteration, copy semantics, and planned serialization.
2. **HN1 Tensor Foundation specification, October 13–14, 2026** — rank-N foundation, indexing edge cases, coordinate-preserving resize, failure atomicity, and the per-Tensor synchronization direction.
3. **HN1 Tensor storage scope and Cursor sequencing decisions, October 19, 2026** — adaptive sparse/direct/dictionary storage in HN1 and Tensor-first Cursor integration.
4. **HN native value member decisions, October 2026 and December 17, 2026** — native properties, method calls, chaining, and separate application and native selectors.
5. **HN Concurrency Overall Architecture, September 30, 2026, and subsequent collection decisions** — Tasks, Jobs, communication, and short protected operations.
6. **NumPy: [The N-dimensional array](https://numpy.org/doc/stable/reference/arrays.ndarray.html)** — background comparison for multidimensional array terminology.
7. **Apache Arrow: [Dictionary-encoded layout](https://arrow.apache.org/docs/format/Columnar.html#dictionary-encoded-layout)** — background comparison for repeated-value encoding.
8. **HN1 Tensor scope and completion decisions, October 27–November 14, 2026** — scalar cells, protected aliases, snapshots, conversion, Cursor storage and deferred cross-Task integration.

The numerical storage examples in this article are illustrative calculations using stated assumptions, not measured HN performance results.

