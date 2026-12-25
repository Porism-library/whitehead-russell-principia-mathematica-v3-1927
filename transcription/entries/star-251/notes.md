# Notes: *251. Ordinal numbers (star-251)

PDF pages 32-40 (printed 18-26). Transcribed into `source/entries/star-251.ptx`; six macros
added to `source/main.ptx`. `./scan validate`: clean, every reference has its target.
No HTML or PDF build was made (that is the worker's and the reviewer's job).

## What was done

- Pass 1: read every page's OCR beside the page image; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against zooms; every formula read from zooms
  (about 250-300 dpi, 600 dpi for doubtful glyphs). Page comments at each printed page,
  including two that fall inside a proof display (PDF 36 in *251·25, PDF 40 in *251·65).
- Pass 3: `./scan validate` clean.

## Structure (a reviewer should check this choice)

No star chapter of this book had been transcribed before this one, so the markup of a
proposition was settled here:

- Each proposition or definition is a `paragraphs` with `xml:id="star-251-NNN"` (digits
  after the point: *251·111 is `star-251-111`) and the printed number as its `title`
  (`*251·111`; PreTeXt adds the full stop). This keeps the printed number, lets PreTeXt
  number nothing, and gives each an id for `xref text="custom"`. A `theorem` would have
  carried PreTeXt's own number, against conventions.md.
- The statement is one `md`; "Dem." (italic, `em`) is followed by the whole proof as one
  `md`, one `mrow` per printed line, each row beginning with `\amp` so that the lines sit
  flush left as in the print. The step labels (1), (2), ... are `\tag{n}` at the end of
  their rows (hand labels, restarting in every proof). **Please check in the PDF build
  that `\tag` inside these `mrow`s comes out** (no clash with a `\notag` added by PreTeXt).
- Justifying references in a proof or after a statement are written inside the formula as
  `\text{*205·8}`, without links and without XREF comments (a link cannot sit inside
  mathematics). References in the prose are `xref`s (own entry) or printed text with an
  XREF comment (Volume II: *183·14, *185·12 on PDF 39).
- The summary is a `paragraphs` titled "Summary of *251"; its displayed propositions are
  written with `\text{*251·61.}\quad` as in part-5-section-d.

## Conventions to add

- `\addtermleft` for z ←+ P (mirror of `\addterm`), PDF 34.
- `\tdesc` for the triple inverted comma (S̆‘‘‘Cl ex‘C‘P), PDF 33.
- `\pmsemi` for the semicolon-shaped sign of ↓Λ_x ; ι ; P and P ↓ ;Q. The fount prints it
  as a turned semicolon (comma above, point below; PDF 34 at 600 dpi). Written as a plain
  semicolon (`\mathbin{;}`), by the "plain, standard rendering" rule.
- `\relsum` for the sum of two relations (P ⧺ Q, an upward arrow crossed by a bar),
  PDF 35-36. Built as + overlaid with ↑ (negative kern, as `\addterm`); check it renders.
- `\pmdarrow`: ↓ with a point and comma under it (P ↓ ;Q), PDF 37-39.
- `\pmarcarrow`: the same arrow with an arc over it, PDF 35, 39, 40. These two are the
  printed forms of the signs of *165/*176 and *182; the reviewer may know their usual
  Volume II rendering and prefer another construction.
- ⊂ and ∪ with a point *inside* the curve (relational inclusion and union, PDF 36, 37):
  written with a dot accent over the sign, as the "dotted signs" rule says.
- ≠ printed as = with a vertical stroke: `\neq` (scans.md).
- →min: `\overrightarrow{\mathrm{min}}_Q`; P_cl, P_lc, P_df, P_fd with `\mathrm` subscripts.
- Hand tags `\tag{n}` for proof steps; `paragraphs` per proposition (above).
- A footnote inside quotation marks: `lq`/`rq` instead of `q`, since PreTeXt allows no `fn`
  inside `q` (PDF 32, "order-types*.").

## Judgments for the reviewer

- PDF 40, *251·7: the last term ∃!2_α. The subscript is a small glyph like a roman a; it is
  the same glyph as the subscript of ⊃_α on PDF 33 (*251·11), where the bound variable is
  α. Read as α (also the notation of *65·01, cited at the end of the proof). Shape alone
  does not settle it.
- PDF 38, *251·6: both ι's of the last line of the statement and of lines (1), (2) of the
  proof carry breves (ῐ); the breves are printed low, under the line above, which makes
  them look attached to the wrong line. Settled at 600 dpi.
- PDF 39, *251·621 line (1): the first sign is the arc-arrow followed by ↾ (no turned
  semicolon): "↓̂ ↾ C‘P". As printed.
- PDF 39, *251·621 line (2): the closing brace is broken (looks like ")" with a tail);
  the opening "{" requires "}", so written `\}` with a comment.
- PDF 39, *251·63 proof: "(P × Q) smor Σ‘P" as printed.
- PDF 37, *251·4 proof: the first line reads "⊢ . *251·2 . ⊃ : Hp" (no ⊢ after ⊃), as printed.

## Marks kept at their sensible reading (no question)

- PDF 32: speck after "ordered" ("ordered· series"); mark after "*251·24" display.
- PDF 33, *251·13 line (6): speck after ε ("P ε.Bord"), read P ∈ Bord.
- PDF 34, *251·16: the point between the references has a speck under it (like a comma).
- PDF 35, *251·22: speck in "*162·3"; *251·24: speck before the first ↓ and in "*180·12·11".
- PDF 37, *251·36: the first α in the [*205·14] line is worn (like an x).
- PDF 37, *251·4 Dem.: a dot above the P of Σ‘P in the first line, read as a speck.
- PDF 37, *251·44: a reader's pencil underlining of the statement and proof; not transcribed.
- PDF 38, *251·61: speck after ⊃ ("⊃':"), read ⊃ :.
- PDF 39: signature mark "3" at the foot; omitted.

## What looks wrong in the original

Nothing confirmed as a misprint.

## Renumbered divisions

None.
