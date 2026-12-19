<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Temporal data types in HarbourNova

**Developer Design Overview — Revision 003, December 19, 2026**

HN has six temporal types. It uses explicit UTC offsets to resolve instants, preserves recorded time-zone information, and supports deterministic parsing and display. The distinction matters whenever a time appears twice on a clock or a database stores fewer fractional digits than the application.

| Current design | Planned extensions |
| --- | --- |
| Fixed offsets and preservation of a supplied zone name | Named-zone rules, historical conversions and daylight-saving resolution |
| Invariant ISO-oriented parsing and default Text | Regional temporal pictures, compatibility formats and CLDR localization |
| Native values, in-memory Cursor fields and ordinary projection | Versioned lossless interchange, advanced temporal SQL and backend reconstruction |
| Current local and UTC clock readings | Monotonic `ElapsedTimer` and its suspend-time policies |

## Why HarbourNova takes a different approach

Database applications frequently confuse three things that are not interchangeable: a *calendar date*, an *instant on the global timeline*, and a *calendar-relative period*. That confusion produces subtle defects around daylight-saving changes, historical time zones, month-end calculations, financial reporting, and database interchange.

HN uses nanosecond resolution and preserves details of the original timestamp that a PostgreSQL `timestamptz` column alone cannot retain.

## The six HN temporal types

| Type | Meaning | Typical use |
| --- | --- | --- |
| `Date` | Gregorian calendar day, without time or zone | Birth date, invoice date, holiday |
| `Time` | Time of day without date, offset, or zone | Opening time, daily cutoff |
| `Timestamp` | Calendar date and time, without a globally resolved instant | A scheduled local appointment before zone resolution |
| `TimestampTZ` | Resolved UTC instant plus recorded original offset and optional named zone | Events, audit timestamps, globally comparable transactions |
| `Duration` | Exact elapsed nanoseconds | Timeouts, elapsed execution time, measuring an event |
| `Interval` | Months, calendar days, and elapsed nanoseconds as distinct components | Add one calendar month, schedule the next billing date |

Zone names such as `America/Los_Angeles` are Text. HN can preserve a name supplied alongside an explicit offset. It has no separate public `TimeZone` or `TimeTZ` datatype.

## 1. `Date`: a calendar day, not an instant

`Date` uses a **proleptic Gregorian calendar** across its complete range, including dates before the Gregorian calendar was historically adopted. There is no region-dependent Julian/Gregorian cutover. HN supports BC dates and the familiar year sequence **1 BC → AD 1**, with no public year zero.

Finite dates range from **November 24, 4714 BC through December 31, 5,874,897 AD**. `Date` also supports negative and positive infinity. The constructor returns a Date and an Error in separate positions.

```harbour
local l_dInvoiceDate Date
local l_errDate      Error

l_dInvoiceDate,l_errDate := hn_NewDate(iYear = 2027,iMonth = 2,iDay = 28)
if l_errDate:!IsNotNull
    ? l_errDate:!Message
endif
```

February 28 is valid, so the Error is `NULL`. Changing `28` to `29` for 2027 returns a NULL date and a populated Error. The native property `:!IsNotNull` is safe in both cases. Read `:!Message` only when an Error exists.

A negative numeric year denotes BC. Zero is invalid. A numeric constructor takes the year literally, so `hn_NewDate(iYear = 51,iMonth = 11,iDay = 22)` specifies AD 51. Text input for the same date requires `0051-11-22`.

## 2. `Time`: a clock reading without a date

`Time` holds a time of day with nanosecond resolution and **no UTC offset**. It accepts ordinary times from `00:00:00` through `23:59:59.999999999`, as well as the **distinct exact endpoint `24:00:00`**. The latter is useful as the end of a day; invalid forms such as `24:00:01` are rejected.

```harbour
local l_tmCutoff Time
local l_errTime  Error

l_tmCutoff,l_errTime := hn_NewTime(iHour = 17,iMinute = 30,iSecond = 0)
```

`Time` has no infinity states. Adding a finite elapsed quantity wraps to the 24-hour clock. Subtracting one `Time` from another produces a **signed, non-wrapping difference**, represented as an `Interval` with zero calendar components. For example, `24:00 - 00:00` represents 24 elapsed hours.

## 3. `Timestamp`: a calendar time, not yet a resolved instant

`Timestamp` combines a date and time but intentionally contains **no zone or UTC instant**. `2027-11-07 01:30:00` is a valid local timestamp even where daylight-saving transitions make that clock reading ambiguous.

Finite Timestamps range from `4714-11-24 00:00:00 BC` through `294276-12-31 23:59:59.999999999`. A dated input at exactly `24:00:00` carries to the next midnight. Timestamp also supports positive and negative infinity.

```harbour
local l_dtMeeting  Timestamp
local l_errMeeting Error

l_dtMeeting,l_errMeeting := hn_NewTimestamp(iYear   = 2027,;
                                            iMonth  = 11,;
                                            iDay    = 7,;
                                            iHour   = 1,;
                                            iMinute = 30,;
                                            iSecond = 0)
```

A Timestamp alone cannot identify which occurrence of `01:30` the caller meant. To identify an instant in HN, supply the offset that applied to that occurrence.

### Fractional precision on assignment

`Time(p)` and `Timestamp(p)` accept a precision from 0 through 9. The default is 9. Precision controls rounding when a value enters the declared destination. For example, assigning `17:30:00.1236` to `Time(3)` stores `17:30:00.124`. The original precision of a Text input is not part of Time or Timestamp identity.

Halfway values round away from midnight for Time and away from the `2000-01-01` epoch for Timestamp. A Timestamp just before the epoch can therefore round to an earlier instant on the civil clock. A receiving conversion that would move outside the valid range fails.

## 4. `TimestampTZ`: an instant with recorded context

A finite `TimestampTZ` stores **four separate facts**:

1. The exact **UTC/POSIX instant**, including nanoseconds.
2. The **original recorded UTC offset**, in signed whole seconds, from `-23:59:59` through `+23:59:59`.
3. An optional original zone name and its naming system, preserving the supplied spelling.
4. The recorded **fractional-second precision**, from zero to nine digits.

This differs deliberately from PostgreSQL `timestamptz`, which normalizes an instant to UTC and does not retain the original input offset or zone identifier. HN can preserve the originally recorded local representation even if governments later revise time-zone rules.

For example, these three inputs represent the same UTC instant.

```text
2027-11-07 01:30:00-07:00 [America/Los_Angeles]
2027-11-07 01:30:00-07:00
2027-11-07 08:30:00+00:00
```

Write the offset immediately after the time, with one space before an optional bracketed name. Offsets can include seconds. HN uses the offset to identify the instant and keeps the supplied name as recorded information without verifying it against a time-zone database.

### Equality: same instant versus same recorded information

Two `TimestampTZ` values may have different offsets or names but represent the same instant:

- `==` and chronological ordering compare the **UTC instant**.
- `===` compares the **entire recorded representation**, including instant, original offset, zone identity/provenance, and fractional precision.

The three examples above compare equal with `==`. Each pair differs under `===` because the offset or the presence of a name differs. A change to the recorded number of fractional digits can also affect strict equality.

### Construction and conversion

Suppose the source supplies the offset `-07:00` for the meeting. The following function takes the local Timestamp and converts it to UTC. The constructor accepts the signed offset in seconds, so seven hours west of UTC gives `-25200`.

```harbour
function MeetingInUTC(par_dtMeeting Timestamp Required) returns (TimestampTZ,Error)
local l_dtzMeeting TimestampTZ
local l_dtzUTC     TimestampTZ
local l_errOffset  Error

l_dtzMeeting,l_errOffset := hn_NewTimestampTZFromOffset(par_dtMeeting,iOffsetSeconds = -25200)
if l_errOffset:!IsNotNull
    return NULL,l_errOffset
endif

l_dtzUTC,l_errOffset := hn_TimestampTZInOffset(l_dtzMeeting,iOffsetSeconds = 0)

return l_dtzUTC,l_errOffset
```

For the valid `l_dtMeeting` above, `MeetingInUTC(l_dtMeeting)` returns `08:30` UTC on the same day and a NULL Error. `hn_TimestampTZInOffset()` keeps the instant and recorded precision, replaces the offset and drops any recorded zone name from the new value. The original stays intact. `hn_TimestampTZToTimestamp()` returns the local Timestamp computed with the recorded offset, together with an Error result.

### When the clock repeats an hour

The same local `01:30` with offset `-08:00` denotes `09:30` UTC, one hour later. A zone name alone leaves HN without the offset it needs. A name-only parse returns an Error. HN never substitutes the machine's current offset for the missing information.

The planned extension uses the later occurrence for an ambiguous local time. For a nonexistent time in a spring gap the default is rejection. An explicit shift-forward policy advances by the actual size of the gap. An explicit offset remains authoritative when a name accompanies it.

## 5. `Duration`: elapsed time without calendar ambiguity

`Duration` represents an exact signed count of nanoseconds, using a logical **signed 128-bit** finite domain, plus ±infinity states.

A duration of 24 hours always means **86,400 elapsed seconds** on HN's POSIX-compatible timeline. It does *not* mean “the same local clock time tomorrow,” which can differ by an hour when daylight saving changes.

The default textual representation is ISO-oriented and elapsed-only:

```text
PT0S
PT1H30M
PT24H
-PT1.5S
PT0.000000001S
```

Use `hn_NewDurationFromSeconds()` or `hn_NewDurationFromNanoseconds()` to construct a finite Duration. Both return `(Duration,Error)`. The supplied quantity must represent an integral count of nanoseconds.

`Duration / Duration` produces a `Number` under the [decimal division rules](HarbourNova_Number_Data_Type.md). Scaling a Duration by a fixed integer or Number must yield an integral number of nanoseconds within range. For example, half of two nanoseconds is valid. Half of one nanosecond raises an error.

## 6. `Interval`: calendar-relative operations

`Interval` stores three independent components:

- Signed **32-bit months** (years normalize to months).
- Signed **32-bit calendar days** (weeks normalize to days).
- Signed **128-bit elapsed nanoseconds**.

A calendar day (`P1D`) is **not** the same as 24 elapsed hours (`PT24H`). Likewise, one calendar month is not interchangeable with 30 days. HN preserves mixed signs instead of silently converting calendar units to elapsed seconds.

```text
P1M             one calendar month
P1D             one calendar day
PT24H           24 elapsed hours, not one calendar day
P1Y2M3DT4H      14 months, 3 calendar days, 4 elapsed hours
P1M-3DT2H       mixed-sign components
```

The constructor `hn_NewInterval()` accepts optional year, month, week, day, hour, minute, second and nanosecond components. Omitted components default to zero.

```harbour
local l_itvBilling Interval
local l_errPeriod  Error

l_itvBilling,l_errPeriod := hn_NewInterval(iMonths = 1)
```

HN applies months first, calendar days second, and elapsed nanoseconds last. Month-end arithmetic clamps an invalid target day. Adding the interval above to January 31, 2027 yields a Timestamp at midnight on February 28.

Two finite Intervals compare equal when their three stored components agree. One year equals twelve months. One month differs from thirty days. Applying `<`, `<=`, `>` or `>=` to two distinct finite intervals raises an error. To compare their effects on a schedule, apply each to the same starting date and compare the results.

## 7. Arithmetic and infinities

For finite inputs, the principal operator results are as follows.

| Expression | Result and interpretation |
| --- | --- |
| `Date - Date` | `Integer`, signed difference in calendar days |
| `TimestampTZ - TimestampTZ` | `Duration`, exact difference between UTC instants |
| `Timestamp - Timestamp` | `Interval`, signed civil difference with zero months |
| `Time - Time` | `Interval`, signed non-wrapping elapsed component |
| `Time ± Duration` | `Time`, wraps on a 24-hour clock |
| `Time ± Interval` | `Time` only if calendar months and days are zero |
| `Timestamp ± Duration` | `Timestamp`, using nominal 86,400-second days |
| `Timestamp ± Interval` | `Timestamp`, applying the calendar components first |
| `Date ± Duration` or `Date ± Interval` | `Timestamp`, beginning from midnight |
| `TimestampTZ ± Duration` | `TimestampTZ`, using the UTC timeline under the offset rules below |
| `TimestampTZ ± Interval` | `TimestampTZ`, applying the calendar components at the recorded fixed offset |
| `Duration / Duration` | `Number`, subject to ordinary decimal division and its rounding policy |

A fixed-offset `TimestampTZ` retains that offset during arithmetic. For a finite timestamp carrying a zone name, a nonzero finite shift requires zone rules and raises an error in HN. Comparison, instant subtraction and a zero shift need no provider. A zero shift preserves every recorded detail. For an Interval, all three components must be zero.

`Date`, `Timestamp`, `TimestampTZ`, `Duration`, and `Interval` support genuine ±infinity states, distinct from `NULL` and from finite extrema. Indeterminate arithmetic raises structured errors. `Time` has no infinity state, and HN defines no temporal NaN.

## 8. Parsing and formatting

Each HN parser returns a typed value and an Error. Here are representative inputs and the first result on success.

| Call | First result |
| --- | --- |
| `hn_ParseDate("2027-02-28")` | A Date |
| `hn_ParseTime("17:30:00.125")` | A Time |
| `hn_ParseTimestamp("2027-11-07T01:30:00")` | A local Timestamp |
| `hn_ParseTimestampTZ("2027-11-07T01:30:00-07:00")` | A resolved TimestampTZ |
| `hn_ParseDuration("PT1H30M")` | A Duration of 90 minutes |
| `hn_ParseInterval("P1M3D")` | An Interval of one month and three days |

For example, receive both results even when the input is a literal.

```harbour
local l_dtzStart TimestampTZ
local l_errParse Error

l_dtzStart,l_errParse := hn_ParseTimestampTZ("2027-11-07T01:30:00-07:00 [America/Los_Angeles]")
if l_errParse:!IsNull
    ? hn_ValueToText(l_dtzStart)
else
    ? l_errParse:!Message
endif
```

`hn_ParseTimestampTZ()` accepts an optional `iGapPolicy`. HN still requires an explicit offset for a finite value even when a policy is supplied. Use a numeric offset or `Z` for UTC.

Native date entry uses at least four year digits. `22.11.51` has no inferred century, and `03/04/2027` has no inferred order. Regional settings and legacy `SET DATE`, `SET CENTURY` and `SET EPOCH` commands do not affect parsing. Year zero, leap seconds and fractions longer than nine digits are rejected.

Default human-readable temporal output uses unambiguous ISO-oriented forms. For `TimestampTZ`, the default preserves the offset and optional bracketed name, but the shortest-default fractional formatting is **not by itself a lossless serialization format** because the originally written number of fractional digits participates in strict identity.

The HN call `hn_ValueToText(l_dtzStart)` produces one invariant Text result for a valid input. Omit the format and locale parameters or supply `NULL`. Keep the typed value when the original precision matters.

### Regional formatting and zone rules in a later release

The **HarbourNova Format Standard (HNFS)** defines the design for picture-based presentation. The temporal design uses `yyyy` for the year, `MM` for the month, `mm` for minutes, `HH` for a 24-hour clock and up to nine `S` positions for fractional seconds. A short year, if used for display, cannot be treated as a full year on input.

The planned extension also provides for explicit PostgreSQL (`PG:`), Harbour (`HB:`), Visual FoxPro (`VFP:`) and Python (`PY:`) compatibility pictures. Output formatting leaves the stored value, instant and recorded metadata intact. Numeric formatting has its own release scope.

## 9. Local IANA/CLDR provider and deterministic behavior

HN can read a resolved instant and its stored offset independently of the installed time-zone database. It can also display the original zone spelling. The planned extension adds a versioned local provider for IANA history, aliases, daylight-saving transitions, Windows zone mappings and CLDR language data.

The provider design uses `hn_tzdb.dll` on Windows and `libhn_tzdb.so` on Linux. It loads on demand, stays fixed for the lifetime of a process and can be replaced between restarts. Missing rules produce an explicit failure. A provider update must leave facts already stored with a timestamp intact.

## 10. Clocks and elapsed timing

`hn_GetCurrentUTCDateAndTime()` and `hn_GetCurrentLocalDateAndTime()` each return one `TimestampTZ`. The UTC view has offset zero. The local view uses the numeric offset for the sampled instant. `hn_GetHNBuildTime()` describes the build.

A wall clock can change while a program runs. The proposed `ElapsedTimer` design measures monotonic elapsed Duration, with policies for including or excluding time spent suspended. It is distinct from the HN clock functions.

## 11. SQL, persistence, and interoperability

HN provides in-memory Cursor fields and ordinary [Local SQL projection](HarbourNova_Local_SQL_Developer_Overview.md) for all six types. Their field codes are `D`, `TM`, `DT`, `DTZ`, `DUR` and `ITV` respectively for Date, Time, Timestamp, TimestampTZ, Duration and Interval. Projection preserves the native value, including NULL state and recorded timestamp information.

Each SQL operator has its own type support. Field storage alone gives no guarantee that a predicate, grouping operation, sort or aggregate accepts that type. When comparing resolved timestamps by instant, two differently recorded representations may compare equal. A result that retains a representative must preserve its complete original value.

The planned integration allows one logical timestamp to span several backend fields. For example, a mapping for the logical field `OccurredAt` could use these three columns from an existing PostgreSQL table. The mapping preserves their physical names.

```sql
occurred_at              timestamptz,
occurred_offset_seconds  integer,
occurred_zone_name       text
```

The schema must explicitly describe companion fields. PostgreSQL `timestamptz` alone cannot recover the original offset or named zone; importing only it is an intentionally **lossy** mapping. Correct reconstruction of a fully preserved `TimestampTZ` also requires its fractional precision and any naming-system provenance. PostgreSQL's native timestamp precision is narrower than HN's nanoseconds, and full-range interoperability needs separate checks.

The planned extension specifies a versioned lossless binary representation for all six types. A backend mapping must also define how it handles missing companion fields, NULLs and differences in precision. A display string alone cannot carry all of these distinctions.

## 12. Returned errors and exceptions

Fallible temporal constructors, parsers, and fixed-offset conversions use [multiple returns](HarbourNova_Multiple_Returns_Developer_Overview.md). Success supplies a value and a NULL Error. An ordinary validation failure supplies a NULL value and an Error. Use `Error` for the receiving variable. Check `:!IsNull` or `:!IsNotNull` before reading details such as `:!Message`.

A call with two results cannot serve as an ordinary scalar expression. Receive both positions, using `_` for a deliberate discard. An operator can instead raise an exception, for example during an invalid interval comparison or a shift outside the representable range. A returned-Error check cannot catch an exception.

## References

- [PostgreSQL date/time types](https://www.postgresql.org/docs/current/datatype-datetime.html)
- [PostgreSQL date/time functions and arithmetic](https://www.postgresql.org/docs/current/functions-datetime.html)
- [PostgreSQL ambiguous/invalid local times](https://www.postgresql.org/docs/current/datetime-invalid-input.html)
- [Unicode CLDR](https://cldr.unicode.org/)
- [HarbourNova design repository](https://github.com/harbournova/harbournova)

---

*This article distinguishes the current language design from the planned extensions. The selected toolchain determines the capabilities available to an application.*
