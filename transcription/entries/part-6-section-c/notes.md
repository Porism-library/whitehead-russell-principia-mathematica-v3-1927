# Notes: part-6-section-c (Section C: Measurement)

Printed pp. 407–411, PDF 421–425. The section starts at the head of PDF 421 and runs to the
foot of PDF 425; star-350 starts on PDF 426 with its own heading.

## What was done

- Pass 1: read all five page images with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from `./scan pagetext`, checked line by line against zooms; all mathematics
  read from 256–300 dpi zooms of every paragraph and display (zooms in `zoom/`). Signs were
  written as in the neighbouring entries already transcribed (star-350 to star-359), whose
  definitions this summary repeats, and as in `conventions.md`.
- Pass 3: `./scan validate` — clean; every reference has its target.

Structure: the whole text is one `paragraphs` (`part-6-section-c-summary`) titled
"Summary of Section C" (the italic heading), as in part-6-section-a. Items (1)–(4) are
paragraphs beginning with the printed label, as the page sets them (run-in, indented, no
list layout).

Displays per page, all present as `md`: PDF 421: 3 (the first of two lines joined by "or");
422: 6; 423: 4; 424: 4; 425: 3 (the first of three lines). No numbered items, no figures,
no footnotes.

## Cross-references

All references to propositions in star-350 to star-359 are `xref`s to the existing ids
(`star-350-44`, `star-351-43`, ...). A double citation such as "*352·56·57" is two `xref`s
(`*352·56` and `·57`), likewise *353·32·33 and *354·14·16. References to whole numbers
(*307, *314, *332, *336, *351–*356, *359) are `xref`s to those chapters; "Section A/B/D" are
`xref`s to `part-6-section-a/b/d`.

References printed inside displays, in the right margin ("(*350·62)" PDF 422;
"(*356·31)", "(*356·33)", "(*356·54)" PDF 425) stay as text inside the mathematics and are
not linked; a comment beside each names the target id. A reviewer may prefer `\tag*` (as
star-350's summary uses for its own propositions); I kept them as text because here they are
citations, not labels.

## Judgments for the reviewer

- **Hooks** (PDF 421–425): X ⌈ κ (barbs at top and foot) `\fieldlim`; κ ⅂ A_T (barb top
  left) `\upharpoonleft`; A_T ↾ C‘H' and X⃗ ↾ κ, X_κ ↾ κ (barb top right) `\restriction`; as
  star-352, star-354, star-356. The prefix ⌈ with no relation before it (cx_a‘κ, PDF 424;
  ⌈κ_∂“H_*‘(1/1), PDF 425) is `{\fieldlim}` as in star-354.
- **Dotted subset** in X⌈κ_ι | Y⌈κ_ι ⋐ (X ×_s Y)⌈κ_ι (PDF 421): C with a point inside,
  `\mathrel{\dot{\subset}}`. The plain C in "κ ⊂ A_T“C‘H'" (PDF 423) is `\subset`.
- **H_* with a leftward arrow** (PDF 425): the arrow stands over H only;
  written `\overleftarrow{H}_{*}`.
- **Arrow over ṡ‘ξ** (PDF 424): the arrow spans "ṡ‘ξ", so `\overrightarrow{\dot{s}\desc\xi}\desc R`.
- **"or" display** (PDF 421): one `md` of two `mrow`s with "or" at the left, as printed.
- **Display punctuation** kept as printed (comma or full stop after each display; "Df."
  with its full stop).
- **"semi-Dedekindian"** (PDF 425) is hyphenated at a line end and printed nowhere else in
  the entry; kept with the hyphen (the compound prefix form). "vector-families" (PDF 422,
  424, 425, broken at "vector-") kept hyphenated since the entry prints "vector-family"
  mid-line; "sub-multipliable" (PDF 423, 425, line end) joined as "submultipliable", which
  the entry prints mid-line; "sub-family" (PDF 423) is printed mid-line and kept.
- **(a), (b)** (PDF 422): the letters are italic; written `(<em>a</em>)`.

## Faint or broken marks (kept at their sensible reading, comments in the file)

- PDF 421: an extra speck on the last hook of "(X ×_s Y) ⌈ κ_ι." — read `\fieldlim`; a speck
  before "cheese".
- PDF 422: a speck before the bracket of "(∃X) . X ∈ C‘H' . RXT"; a speck like an inverted
  comma before A_T in the last line "κ ⅂ A_T ↾ C‘H'"; a speck beside the inverted comma of
  "(X ⌈ κ‘T)" in (b); "ratios, and T" comma with a speck.
- PDF 423, 424, 425: specks in the prose and an accent-like speck over X in "Then X_κ is"
  (PDF 424); a speck in "vector, and" (PDF 425).
- PDF 425: the κ of "(1/1) ⌈ κ_∂" is broken (a small stroke only); read κ, as the sense and
  the neighbouring "κ_∂" require.

## Looks wrong in the original

Nothing confirmed.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- References printed in the right margin of a display inside a summary (citations, not
  labels) are kept as `(\text{*356·31})` inside the math, unlinked, with a comment naming the
  target id. (Neighbouring entries also do this, e.g. star-353's `(\text{*353·32·33})`.)
- A double citation "*352·56·57" is two adjacent `xref`s, `*352·56` and `·57`.
