# Notes: *257. The transfinite ancestral relation (star-257)

PDF pages 95-109 (printed 81-95). Transcribed into `source/entries/star-257.ptx`. No macros
added to `source/main.ptx`. `./scan validate`: clean, every reference has its target. No
HTML or PDF build was made (that is the worker's and the reviewer's job).

## What was done

- Pass 1: OCR of PDF 95-109 read beside the page images; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against 243-278 dpi zooms of every part of every page;
  every formula read from those zooms (the OCR of the formulae is useless), with 430-600 dpi
  zooms for each doubtful glyph listed below. Page comments at every printed page.
- Markup follows *255: the summary is one `paragraphs` ("Summary of *257"); each
  definition and proposition is a `paragraphs` with id `star-257-NNN` and the printed number
  as its title; statement one `md`; "Dem." in `em`, then the proof as one `md`, steps
  `\tag{n}`. References to propositions of this entry in prose are `xref`s; references
  inside the brackets of proofs are plain `\text{}`, as in the earlier entries. Other
  references: *216, *216·1, *95 (Volume II), *250·123 (star-250) with XREF comments; "*258"
  (PDF 96) is an `xref` to the chapter `star-258`.
- Lines where a word ("Let us put", "provided", "Hence", "Also obviously", "Hence putting",
  "we have", "i.e.", "whence", "It remains to prove", "We have then to prove") stands at
  the left margin on the line of a display are written as the word in the paragraph
  followed by the display; the `i.e.` at the head of the second line of the display on
  PDF 100 is kept inside that display.
- The four conditions on PDF 100 ("(1) P is transitive." ...) are an `ol` with
  `marker="(1)"`.
- Pass 3: `./scan validate` clean.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 99, summary: "(Q∗R)‘x" (twice in "Hence R̆“{(Q∗R)‘x ∩ Q“μ} ⊂ (Q∗R)‘x ∩ Q“μ", once in
  "ρ = (Q∗R)‘x ∩ ...") where (R∗Q)‘x is expected.
- PDF 99, summary: "Hence δ_Q‘μ ⊂ μ. Hence μ is transfinitely hereditary" (600 dpi), where
  ρ is expected.
- PDF 100, summary: "(Q∗R)‘x" three times ("δ_Q‘(Q∗R)‘x", and twice in the display of the
  last term), where (R∗Q)‘x is expected.
- PDF 102, *257·13 Dem., last line: "y ∈ (R∗Q)‘μ" (590 dpi), where (R∗Q)‘x is expected.
- PDF 105, *257·241: "... ⊂ Q_Rx“μ ⊂ (Q̆_Rx)_*“→lt_Q‘μ" (443 dpi): the second sign is an
  inclusion sign where ∪ is expected.
- PDF 106, *257·28, second line: the arrow over the first lt_Q points left
  ("(Q̆_Rx)_*“←lt_Q‘μ", 464 dpi); *257·251 has →lt_Q. Kept as `\overleftarrow{\mathrm{lt}}_Q`.
- PDF 107, *257·34 Dem. step (2): "seq_P‘Λ = x" (590 dpi), where seq (Q_Rx)‘Λ is expected.
- PDF 109, *257·551 Dem.: "{(R∗Q)‘x ∩ μ}" twice (590 dpi); kept, not obviously wrong.

## Judgments for the reviewer

- PDF 97 (and PDF 99, 100, 106): "Cl ex‘(R∗Q)‘x" is printed with a single inverted comma
  after "ex" each time I checked; kept as `\mathrm{Cl\,ex}\desc`. In *257·51 (PDF 108) the
  form is "lt_Q“Cl ex‘..." (double comma after lt_Q).
- PDF 101, *257·01: the final σ ("y ∈ σ") is broken and looks like an o; read σ (the
  summary's statement of the same definition, PDF 96, prints σ).
- PDF 105, *257·242, second line: the type is smudged ("∃ !α", a comma-like mark after the
  second α, the ⊃ and the lt all damaged). Read "α ⊂ ρ . ∃!α . ∼∃! →max_Q‘α . ⊃ . →lt_Q‘α ⊂ ρ",
  which is the hypothesis stated in words and symbols on PDF 99.
- PDF 108, *257·52: the second intersection sign ("C‘P ∩ ŷ (...)") is filled in on the page
  (looks like a heavy ∧); read ∩. The class abstract is printed in parentheses, not braces;
  kept.
- PDF 96: diversity is printed as = with a vertical stroke ("α ≠ β", "M ≠ N"); written `\neq`.
- PDF 101: "(⊂ ∩̇ J)" — the cap carries a dot; written `\mathbin{\dot{\cap}}`.
- PDF 108, *257·5: "P ∸ P²" with the dotted minus; written `\mathbin{\dot{-}}`.
- Arrows over letters (←, →, ↔) and breves were each read on the zooms; where an arrow
  spans a bracketed group ("(Q_Rx)_*" with arrow over the whole) it is written over the
  whole group, `\overleftarrow{(Q_{Rx})_*}`; where a breve sits over Q of "(Q̆_Rx)_*" it is
  `(\breve{Q}_{Rx})_*`.

## Marks kept at their sensible reading (no question)

- PDF 96: broken hyphen in "existent sub-classes" (like a comma after "existent").
- PDF 97: stray point at the left of the first hypothesis display; stray mark before σ1
  ("member of σ1"); the x of one subscript Rx broken in the last display.
- PDF 98: stray mark in the margin after "whence, since"; stray points at the left of two
  displays.
- PDF 99: stray point at the left of the display "z ∈ Q_Rx“μ ...".
- PDF 100: stray point after "so that"; stray mark in the margin by the "first derivative"
  paragraph.
- PDF 102: stray point in *257·13 Dem. (2), mark after (3); comma-like speck after "⊃ ." in
  *257·14 Dem. (2); stray mark by "Dem." of *257·14.
- PDF 103: stray points by *257·16 Dem.; damaged 7 in "*37·62" (*257·2 Dem.).
- PDF 104: stray point and margin mark in *257·22 Dem.
- PDF 106: stray mark in the margin by *257·27; speck over the 2 of "*257·121".
- PDF 107: speck over μ in *257·281; speck under "*257·141" in *257·3 Dem.; stray marks by
  *257·33 and *257·34 (3).
- PDF 108: speck over ι in *257·35 Dem.; stray point after "*257·51."; speck over "*257·5"
  in *257·51 Dem.; stray mark by *257·5 Dem.; stray comma before σ in *257·52.
- PDF 109: point missing in "*201·18" (printed "*201 18"); damaged final μ in *257·521;
  stray mark on the second P of *257·53; stray point before "*257·54".
- Signature marks "R. & W. III." (PDF 95) and "7" (PDF 103) omitted.

## Displays

Every formula set on its own line is an `md` (consecutive lines with no words between them
are one `md` with several `mrow`s: the restatements *257·111-·123 and *257·13-·14 on PDF 97,
the "either ... or" pair on PDF 96, the three sequent lines on PDF 100). The propositions'
statements and proofs are displays as in *255. The displays were checked against each page
as it was written; the file has 140 `md` elements in all.

## Conventions to add

- The binary sign of *257, "(R∗Q)‘x": `(R \ast Q)\desc x`; `Q_{Rx}`, `Q\,(R, x)`.
- `\mathrm{lt}_Q`, `\mathrm{tl}_Q`, `\delta_Q`; as a relation between terms
  `y \mathrel{\mathrm{lt}_Q} \mu`; with an arrow `\overrightarrow{\mathrm{lt}}_Q`.
- Arrows over a subscripted or bracketed relation cover the whole: `\overleftarrow{Q_{Rx}}`,
  `\overrightarrow{(Q_{Rx})_*}`, `\overleftrightarrow{Q}`.
- Dotted cap `\mathbin{\dot{\cap}}`, dotted minus `\mathbin{\dot{-}}` (as `\mathbin{\dot{\cup}}`
  in *255).
- "Hp *257·2" in a hypothesis: `\mathrm{Hp}\,\text{*257·2}`; "[Proof as in *257·25]" as
  `[\text{Proof as in *257·25}]`.

## Renumbered divisions

None.
