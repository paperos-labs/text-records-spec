# text/records

DRAFT v1.0 — open decisions collected in §12.

`text/records` (working name: **records**) is a delimiter-separated data
format for tables, built on the ASCII Information Separators:

| Level | Separator | Spreadsheet analogy |
|-------|-----------|---------------------|
| Unit | US (0x1F) | cell |
| Record | RS (0x1E) | row |
| Group | GS (0x1D) | tab / sheet |
| File | (EOF) | workbook file |

Because the reserved bytes cannot appear in text data, the format needs no
quoting and no escaping — the two features that make CSV ambiguous,
injection-prone, and parser-hostile. Each group carries its own schema
(column names and types) in-band. Binary data is hex-encoded (`0x…`).
There are two wire formats: `transitional` (visible in any standard editor)
and `pure` (minimal bytes).

Design constraints, deliberate:

- No quoting. No escaping. No nesting (of groups; lists see §6).
- Text is UTF-8. Arbitrary bytes go in `0x` hex units.
- Schema travels with the data: names and types are records in the group.
- Lenient reads for malformed bytes (§8), strict writes.

## 1. Terminology

A **file** is the completeness boundary: everything needed to represent the
data is in the file. More data means more groups (or more files) — there is
no container level above groups. FS (0x1C) is reserved and carries no
structural meaning in v1.0.

A **group** is one logical table: a type name, a two-record header (column
names, column types), and zero or more data records, terminated by GS.

A **record** is one or more **units**. A unit is text or binary.

## 2. Control characters

### The reserved set

The format claims **0x00–0x06, 0x08, 0x0E–0x1A, 0x1C–0x1F**, plus **DEL
(0x7F)**. No byte in this set may appear in a text unit as data, in either wire
format: readers substitute SUB on sight (§8), writers hex-encode such
bytes in a `bin` column. Most set members have no v1.0 role — they are
soft-reserved for future use, and a future version that assigns one a role
declares a new `v=`.

The line is drawn at legitimate use: a byte is claimed only when it has no
useful job in data. What is left claims the bytes that hide, get eaten, or
hijack:

- **BS (0x08) can hide or erase information depending on the display** —
  renderers vary, and some let it overwrite what came before. A spoofing
  vector with no legitimate job.
- **DEL (0x7F) is the canonical erase** — the classic line discipline's
  erase character is `^?`, and many renderers treat DEL as overwrite too.
  Claiming BS while leaving DEL would protect against the exotic erase and
  not the standard one.
- **DC1/DC3 (0x11/0x13) are XON/XOFF** — flow-control stacks silently eat
  them on serial lines.
- **NUL (0x00) is blacklisted** — end-of-string to C-family tools.

Deliberately outside the set:

- **BEL (0x07)** — left out on purpose; a beep is harmless, and it is the
  fun one.
- **ESC (0x1B)** — left in place: ANSI-colored terminal and log text
  legitimately contains ESC sequences, and banning them would force real
  data into hex. A viewer that executes data as terminal commands is a
  viewer bug, not a format bug.
- Also permitted: TAB (0x09), LF (0x0A), VT (0x0B), FF (0x0C), CR (0x0D,
  tolerated in transitional — §7), and everything above C0 except DEL.

Use care with the permitted ones: BEL beeps, FF pages some viewers, VT
nudges the cursor, ESC sequences steer terminals. Line-splitting tools
(e.g. Python's `splitlines`) treat VT (0x0B) and FF (0x0C) as line
boundaries — a minority-tool hazard, tolerated.

### Bytes with a v1.0 role

| Byte | Name | Role |
|------|------|------|
| 0x00 | NUL | blacklisted — legal only decoded from `0x` hex (§3) |
| 0x09 | TAB | decoration before US (transitional only, §7) |
| 0x0A | LF | structural line ending (transitional only); data in pure |
| 0x0D | CR | tolerated before ignored LF (transitional, §7); data otherwise |
| 0x15 | NAK | null marker when it is an entire unit (§6); transitional face `\N` |
| 0x1A | SUB | substitution marker (default) |
| 0x1C | FS | soft-reserved — not structural in v1.0 |
| 0x1D | GS | group terminator |
| 0x1E | RS | record terminator |
| 0x1F | US | unit separator |

NUL and FS never appear as literal stream bytes in v1.0: NUL only decoded
from `0x` hex binary (§3); FS is soft-reserved like the rest of the set.

**SUB** must not be TAB, LF, CR, ESC, or any byte of the reserved set:
a substitution must never introduce structure or display semantics.
Declaring `SUB=NUL` (or any such byte) is a hard error — NUL would silently
truncate data at every C-family tool boundary.

Text units must be valid UTF-8. Invalid UTF-8 is a hard error; hex-encode
arbitrary bytes in a `bin` column instead (§6).

## 3. Binary units: `0x` hex

A unit whose first two bytes are `0x` is binary:

```
binary := "0x" *HEXDIG ; even number of digits, no whitespace
```

- Digits: `[0-9a-fA-F]`, case-insensitive; decodes to those bytes.
- `0x` alone encodes zero bytes.
- Odd digit count or a non-hex digit ⇒ hard error.
- The `0x` prefix is **reserved** format-wide: a unit starting with `0x`
  must be valid hex, and is only legal in a `bin`-typed column (§6). A
  `0x`-prefixed unit in any other column is a hard error.
- Text that looks like hex (`0xDEAD`, `0x1`) cannot be written as text in a
  non-`bin` column. This is the one cost of "no escaping": one rule, no
  surprises.
- The prefix is lowercase `0x` only; `0X41` is ordinary text. A known
  asymmetry — reserve both cases if it ever bites.

Hex is chosen over base64 or raw bytes because it is visible to humans and
agents, greppable, and compresses well (small alphabet, lots of repeated
matches). The 2× expansion is recovered by any general-purpose compressor.

## 4. File structure

```
file  := decl LF group+
decl  := "text/records" *(";" *SP param)
group := typename RS names RS types record* GS
```

- **Declaration** — the first line, LF-terminated, exactly one per file:

      text/records; v=1.0; format=transitional; US=TAB,US; RS=RS,LF; GS=GS,LF,LF; NUL=\N,NAK; SUB=^,SUB; SCHEMA=https://example.invalid/additional-schema

  - `v` is required. An unknown major version ⇒ hard error; minor/patch ⇒ ignore.
  - `format` is `transitional` (default) or `pure` (§7).
  - Unknown parameters: ignore (forward compatibility).
  - Parameters are `key=value`; whitespace around `;` and `=` is tolerated;
    a value splits on its first `=` and must not contain `;` (percent-encode
    in URLs).
  - The per-character parameters document the format's fixed decorations
    (§7); see OPEN #1.
  - The file must start with `text/records` at byte 0; a UTF-8 BOM ⇒ hard error.

- **Groups** — at least one. A group not terminated by GS (EOF reached)
  ⇒ hard error.
- **End of file** — after the final group, only LF/blank lines may follow.
  Anything else ⇒ hard error.

## 5. Groups, records, units

A group is one logical table, in this order:

1. **Type name** — a single-unit record naming the table (`person`,
   `invoice-lines`, …). Opaque string, case-sensitive. Names need not be
   unique within a file (OPEN #3).
2. **Names record** — column names, one unit per column, at least one
   column. Names are positional; they need not be unique.
3. **Types record** — column types (§6), one unit per column, positionally
   matched to the names record. A count mismatch ⇒ hard error.
4. **Data records** — zero or more. Every data record must have exactly the
   header's unit count (OPEN #2 confirms strictness).

A record with no US contains exactly one unit (possibly empty). n US bytes
mean n+1 units.

## 6. Types

The types record declares the type of each column. A data unit's value MUST
conform to its column's type. The in-band schema is the format's promise:
there is no external validation step, so readers reject non-conforming
values (OPEN #2). Substitution (§8) is a different layer — malformed bytes,
not schema violations.

### v1.0 types

| Type | Value syntax | Notes |
|------|--------------|-------|
| `utf8` | the unit's bytes, as UTF-8 | no `0x` prefix allowed |
| `ascii` | UTF-8, 7-bit only | every `ascii` value is valid `utf8`, not vice versa |
| `u<n>` | unsigned decimal integer, 0 … 2^n − 1 | n ≥ 1, no leading zeros |
| `i<n>` | signed decimal integer, −2^(n−1) … 2^(n−1) − 1 | n ≥ 1, no leading zeros |
| `bin` | `0x` hex (§3) | the only type that may use the `0x` prefix |
| `list<T,C>` | elements joined by `C` | see below |

`u7` — the design's worked example — is an unsigned integer whose value
fits in 7 bits (0–127): `40` conforms, `200` is a hard error.

### Null: NAK, shown as `\N`

A data unit whose entire content is the single byte NAK (0x15) is **null**
— no value — and is valid for every column type. Null short-circuits type
conformance: a null unit is never a type error.

In transitional format the null is written `\N` + NAK: the two printable
characters `\N` are decoration before the NAK, exactly like TAB before US
(§7). Readers strip exactly one `\N` before each NAK; writers emit one. In
pure format the null is the bare NAK byte.

Null is distinct from the empty unit, which remains a real value:

| Column type | empty unit | null (NAK) |
|-------------|------------|------------|
| `utf8` / `ascii` | empty string `""` | null |
| `u<n>` / `i<n>` | invalid | null |
| `bin` | invalid — `0x` is the empty value | null |
| `list<T,C>` | empty list | null |

- NAK is a reserved byte (§2): it is the null marker only when it is an
  entire unit. A NAK anywhere else in text is substituted (§8).
- Because the marker is a control byte, literal `\N` is ordinary text in
  both formats — no reserved-prefix cost, unlike `0x` (§3). In transitional,
  `\N` is stripped only when immediately followed by NAK, which text data
  can never contain, so stripping is unambiguous.
- Null is unit-level. List elements have no null; an empty element is `""`.
- Null applies to data records only. The type-name, names, and types
  records are text like any other: `\N` in them is ordinary text, and NAK
  is substituted (§2, §8).

Why NAK, and not a printable marker or an empty cell? Real data contains
words — see the "Christopher Null problem,"
https://www.wired.com/2015/11/null/ — and a printable marker like `\N`
would have to be reserved, making that exact text unrepresentable. NAK is
not a word and cannot occur in text at all, so null collides with nothing.
The `\N` face borrows the NULL marker from MySQL's mysqldump and
PostgreSQL's pg_dump text-format COPY, and makes the invisible control
byte visible in editors — the same job TAB does for US in transitional.

### Integers

- `u` unsigned, `i` signed, `<n>` the maximum size in bits — the value's
  bit budget. The width is a packing hint: a binary serializer MAY pack
  columns by declared width; the text encoding uses it only for range
  checks. n is a positive decimal integer, no leading zeros; v1.0 sets no
  upper bound (implementations validating n > 64 need big integers).
- Values are decimal: an optional `-` (i types only), then digits. No `+`,
  no whitespace, no leading zeros (`0` and `40` conform; `040` does not),
  no `-0` (zero has one representation), no thousands separators, no hex,
  no exponents.
- Out of range ⇒ hard error (subject to OPEN #2 strictness).
- An empty unit is not a valid integer; null (NAK, above) is how a cell
  says "no value".

### `list<T,C>`

- `C` is exactly one byte in 0x21–0x7E, excluding `<`, `>`, and `,`
  (those delimit type syntax). TAB/LF/CR are excluded by the range — list
  separators never collide with wire-format decorations.
- `C` must not occur in any valid element value: for `utf8`/`ascii`
  elements, the element text must not contain `C` — a writer that joins
  such an element produces a value that splits wrong (conformance
  violation). When `T` is `u<n>`/`i<n>`, `C` may not be a digit or `-`
  (otherwise e.g. `list<u7,1>` could not represent the element `12`). When
  `T` is `bin`, `C` may not be a hex digit — relevant only if
  `list<bin,…>` is un-deferred (OPEN #5).
- The value is parsed by splitting on `C`. Empty elements are preserved:
  `a::b` is three elements (`a`, ``, `b`); a trailing separator yields a
  trailing empty element.
- An empty unit is the empty list; null (NAK, above) is unit-level only.
- `T` is `utf8`, `ascii`, `u<n>`, or `i<n>` in v1.0. Nested lists and
  `list<bin,…>` are deferred to v1.1 (OPEN #5).

### Type grammar

```
type      := "utf8" | "ascii" | "bin" | int-type | list-type
int-type  := ("u" | "i") NONZERO-DIGIT *DIGIT   ; n ≥ 1
list-type := "list" "<" elem-type "," SEP ">"
elem-type := "utf8" | "ascii" | int-type
SEP       := %x21-7E, excluding "<" ">" ","
              ; and excluding digits and "-" when elem-type is int-type
DIGIT        := %x30-39
NONZERO-DIGIT := %x31-39
```

A types record whose unit is not a valid type per this grammar ⇒ hard
error.

## 7. Wire formats

Both formats encode the same data. Pick per audience.

### transitional — for editors, debug tools, humans

Decorations, all ignorable by readers:

- One TAB immediately before each US is decoration. Readers strip exactly
  one TAB before each US; writers emit one. A unit whose data ends with TAB
  is written with two (`data<TAB><TAB><US>` decodes to `data<TAB>`).
- One `\N` immediately before each NAK null marker is decoration. Readers
  strip exactly one `\N` before each NAK; writers emit one. The null in
  pure format is the bare NAK byte (§6).
- One LF immediately after each RS, and `GS LF LF` after each group
  (`GS=GS,LF,LF`): the LF ending the GS's own line, then a blank line so
  groups are visually separated in editors. Readers ignore the LF after
  GS; the blank line falls under the blank-line rule (§9). No special
  reader rule is needed.
- Readers also tolerate CR from CRLF-saved files: a CR immediately before
  an ignored LF, and CR among blank-line bytes (§9). Writers emit LF only.
- Comments and blank lines (§9) are skipped.

TAB is decoration only before US. A TAB before RS, or anywhere else, is
data. Likewise `\N` is decoration only before NAK; anywhere else it is
text.

Writers must not emit LF inside unit text — it is parseable, but it breaks
the line-oriented tools that motivated this format. Readers treat it as
data.

### pure — minimal bytes

- No TAB decorations, no LF after RS, no LF after GS.
- No comments, no blank-line skipping: `#` is an ordinary character, and a
  bare `<RS>` is a record with one empty unit.
- The declaration is still the first line, LF-terminated (the only
  structural LF at the head of the file).
- LF, CR, and TAB inside unit text are permitted (data).

## 8. Substitution — the lossy safety net

If a reader encounters a reserved-set byte (§2) inside unit text
(outside hex-encoded binary, and outside a bare NAK null marker, §6), it
replaces the byte with SUB (default 0x1A) and continues. This is
recovery for malformed input, not a feature:

- Writers must never emit reserved bytes in text units — hex-encode them in a
  `bin` column or reject the input.
- SUB is itself reserved: a SUB found in text is a no-op substitution —
  indistinguishable from a byte that was substituted into it. Writers
  hex-encode 0x1A in a `bin` column; there is nothing left to distinguish
  them with.
- SUB may not be TAB, LF, CR, or any reserved-set byte (§2).

## 9. Comments and blank lines (transitional only)

Wherever a record or group may begin — after the declaration LF, after a
record's RS+LF, after a group's GS+LF:

- A line whose first byte is `#` is a **comment**: skip through the
  following LF. RS or GS inside a comment line ⇒ hard error.
- **Blank**: at record start, consume SP/TAB/CR bytes; if the next byte is
  LF, the line was blank — skip through that LF. (This swallows the second
  LF of `GS LF LF`, and the CR tolerates CRLF-saved files — §7.) If RS or
  GS comes first, the consumed whitespace is data: parse a record.
- All other whitespace is significant data. Only whole blank lines and
  `#`-initial lines are skipped; field content is never trimmed.

Deliberate collisions, transitional-only — use pure to express these:

- A data record whose first unit begins with `#` is eaten as a comment.
- A record that is one empty unit is a blank line, and is skipped.

Pure mode has no comments and no blank-line rule.

## 10. Error summary

Hard errors:

- missing or unknown media-type declaration; unknown major version; UTF-8 BOM
- `SUB` declared as TAB, LF, CR, ESC, or a reserved-set byte
- `0x` unit with invalid hex (odd digit count, non-hex digit)
- invalid UTF-8 in a text unit
- names/types record count mismatch; zero columns
- data record unit count ≠ header count (OPEN #2)
- value not conforming to its declared type, including a `0x`-prefixed unit
  in a non-`bin` column, or a types record unit that is not valid type
  grammar (§6)
- EOF inside a group (missing GS); zero groups
- non-whitespace content after the final group
- RS or GS inside a comment or blank line

Lenient:

- reserved-set bytes in text ⇒ SUB substitution (§8)
- unknown declaration parameters ignored
- CR before an ignored LF tolerated in transitional
- LF inside unit text in transitional treated as data (writers must not emit)

## 11. Examples

Logical view (decorations hidden; `<us>` = US, `<rs>` = RS, `<gs>` = GS,
`<nak>` = NAK null marker):

```
text/records; v=1.0; format=transitional; US=TAB,US; RS=RS,LF; GS=GS,LF,LF; NUL=\N,NAK; SUB=^,SUB; SCHEMA=https://example.invalid/additional-schema
# People table
person<rs>
name<us>age<us>location<us>tags<rs>
utf8<us>u7<us>utf8<us>list<ascii,:><rs>
AJ<us>40<us>Provo, UT<us>friend:father:hero<rs>
Grace<us><nak><us>Provo, UT<us><rs>
<gs>
# Files table — bin column
files<rs>
filename<us>content<rs>
utf8<us>bin<rs>
logo.png<us>0x89504e470d0a1a0a<rs>
<gs>
```

Grace's age is null — a bare NAK in pure format, `\N`+NAK in transitional;
her tags unit is empty (the empty list).

Real bytes: `examples/example-transitional.tr` (TAB before every US, `\N`
before every null, LF after every RS, GS LF LF after each group) and
`examples/example-pure.tr` (same data, minimal bytes).

Pure view of the first group — declaration line, then raw bytes with no
decorations:

```
text/records; v=1.0; format=pure
person<rs>name<us>age<us>location<us>tags<rs>utf8<us>u7<us>utf8<us>list<ascii,:><rs>AJ<us>40<us>Provo, UT<us>friend:father:hero<rs>Grace<us><nak><us>Provo, UT<us><rs><gs>…
```

## 12. Open decisions

1. **Declaration character parameters.** `US=TAB,US; RS=RS,LF;
   GS=GS,LF,LF; NUL=\N,NAK` document decorations that `format=` already
   fixes. Keep them as documentation, or drop them and keep only `SUB=`
   when non-default? Also: what does `SUB=^` mean — a display alias for
   viewers (e.g. render 0x1A as `^Z`), or a wire token? And the null
   parameter is named `NUL` while §2's NUL is the 0x00 character — two
   meanings, one name; `NULL=\N,NAK` (or `NAK=`) would disambiguate.
   Recommendation: drop per-character params in v1.0; `^Z`-style rendering
   is a viewer concern.
2. **Strictness.** Draft says readers hard-error on type violations and
   unit-count mismatches (§5, §6, §10). Confirm? Alternative: parsers MUST
   parse, validation is opt-in. Recommendation: strict — in-band schema is
   the format's whole point.
3. **Duplicate group type names** within one file: allow or error?
   Recommendation: allow; groups are independent.
4. **`SCHEMA` parameter purpose.** With names/types in-band, `SCHEMA` can
   only mean external/extended schema — e.g. semantic constraints (ranges,
   uniqueness) or cross-file type definitions. Recommendation: informational
   in v1.0; group type names stay opaque local strings.
5. **List nesting and `list<bin,…>`.** Deferred to v1.1 in the draft.
   Confirm? (Hex digits a–f can collide with a list separator; nesting
   needs a stricter type grammar.)
6. **File extension / registration.** `.tr`? `.trows`? Recommendation:
   `.tr`, media type `text/records`.
7. **Declaration terminator.** LF (as drafted, matching "the first line")
   vs RS (uniform with records, zero structural LF in pure mode)?
   Recommendation: LF.
8. **`0x` strictness.** Strict (every `0x`-prefixed unit must be valid hex
   or error) vs lenient (invalid hex ⇒ treat as text)? Recommendation:
   strict — one rule, no surprises.

Resolved: null semantics — a bare NAK unit (shown `\N`+NAK in
transitional) is the null marker for every type; the empty unit stays a
real value (§6).

## 13. Prior art and rationale

- The Information Separators (FS/GS/RS/US) come from the ANSI X3.64
  lineage — they exist for exactly this job: hierarchical, quoting-free
  data streams.
- CSV's quoting and escaping are the root of its ambiguity: embedded
  delimiters, embedded newlines, type coercion, formula injection. A format
  whose structural bytes cannot appear in text needs none of it.
- TOON-like goals (compact, agent-friendly, no escaping) come from the same
  discipline: make the common case trivial, refuse the pathological case.
- Formats like Parquet/Arrow carry schema out-of-band or in separate
  metadata; here the schema is two records in the group — self-contained,
  no sidecar files, no version handshake.
- Hex over base64: visibility, greppability, compressibility.
- NULL is NAK (0x15) — a control byte that can never occur in text — with
  `\N` as its visible transitional face, borrowing the marker MySQL's
  mysqldump and PostgreSQL's pg_dump use in text-format COPY. Never the
  word `null`, never an empty cell: empty stays a value and null stays
  explicit, so neither a surname nor a sentinel word can be mistaken for
  missing data (the "Christopher Null problem," §6).
- The reserved set (0x00–0x06, 0x08, 0x0E–0x1A, 0x1C–0x1F, 0x7F) claims
  the bytes with no legitimate job that hide, get eaten, or hijack — BS and
  DEL erase on some displays, DC1/DC3 are flow control, NUL truncates C
  tools. Bytes with real use stay out: BEL beeps harmlessly, ESC carries
  ANSI color.
