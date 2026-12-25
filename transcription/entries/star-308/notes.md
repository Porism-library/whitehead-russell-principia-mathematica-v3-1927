# Notes: *308. Addition of generalized ratios (entry star-308)

Printed pages 299–308, PDF 313–322.  Source: `source/entries/star-308.ptx`.

## What was done

- Pass 1: read every page image with `./scan pagetext 313 322` beside it; manifest in
  `manifest.md` (60 numbered definitions and propositions, the summary, no figures, no
  bibliography).
- Pass 2: transcribed the whole entry, from the heading on PDF 313 to the foot of PDF 322
  (the rest of PDF 322 is blank).  Prose from the OCR checked against zooms; all
  mathematics read from zooms (full-width strips at about 250 dpi, and 600–900 dpi zooms of
  every doubtful subscript or sign).  Layout follows star-307 (the entry before): the summary is
  a `paragraphs` "Summary of *308"; each definition or proposition is a `paragraphs` titled
  with its printed number, `xml:id` `star-308-` plus the digits after the point; "Dem." is an
  `em` paragraph; proof hints are `[\text{*...}]`, proof-line labels `\tag{n}`.
- Page comments `<!-- page N (PDF M) -->` at each printed page; where a page turns inside a
  proof (PDF 319, 320, 321) the display is split there and the comment sits between the two
  `md`s.
- Running heads, page numbers and the signature mark at the foot of PDF 319 ("R. & W. III",
  cut off) are left out.
- Pass 3: `./scan validate` clean; every reference has its target.
- Display count: one `md` for each definition or proposition statement, one for each
  proof, plus the 13 numbered displays and the one unnumbered display of the summary;
  checked page by page against the scan.

## Cross-references

- In the summary, the prose references *308·22, *308·23, *308·12 are `xref text="custom"` to
  `star-308-22`, `star-308-23`, `star-308-12`.
- The numbers inside proofs and hints are kept as text, as in the other chapters of the
  book (star-304, star-305, star-307).

## Judgments for the reviewer

1. **The hooked stem before t_00‘μ and t_11‘μ** (*308·25, ·251, ·252, ·26, ·261 on PDF 315–316;
   *308·8, ·81 on PDF 322).  At 900 dpi (PDF 315) the sign is a vertical stem with a hook at the
   top and another at the foot, which fits the conventions' description of `\fieldlim`
   ("upright stroke with a barb at the top and at the foot").  But star-304 writes the very same
   glyph in "(μ/ν) ↾ t_11‘μ" of *304·261·262·28 (PDF 295, compared) as `\restriction`, and
   *308·25·26 cite *304·28.  I wrote `\restriction`, for agreement with star-304; if the
   reviewers decide it is the field limitation, both entries should change together.
   (Listed under "Conventions to add".)
2. **Subscript of the cardinal operations**: upright c (600 dpi, PDF 315), written
   `\times_{\mathrm{c}}`, `-_{\mathrm{c}}`, `+_{\mathrm{c}}` as in star-302–305.
3. **Summary displays**: the summary's restatements of propositions are displays with the number
   written in the display (`\text{*308·13.}\quad ...`), as star-307 does; they are not linked.
4. Alignment of the proof lines (where the hints and the continued lines begin) is approximated
   with `\qquad` spacing inside a left-aligned `md`, as in the other chapters.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 314, *308·14: the proposition prints "X ε Rat . X = Y", where its statement in the
  summary (PDF 313) prints "X ε Rat . Y = X".  Both kept.
- PDF 315, *308·24 Dem., third and fourth lines: "(λ ×c ρ) − (μ ×c ν)" with a plain minus (no
  subscript c), where the proposition has "−c" (600 dpi).
- PDF 316, *308·41 Dem., line hinted [*308·21]: "(X|Cnv ∪̇ Y|Cnv)|Cnv", the dotted cup where
  "+s" is expected (600 dpi).
- PDF 318, *308·47 Dem.: "(X −s Y) <r (X +s Z)" with subscript r (600 dpi).
- PDF 319, *308·52 Dem., line (8): ends "Z ε Rat_n" (600 dpi).
- PDF 320, *308·601 Dem.: the first line "⊢ . *308·323 . *307·12" has no "⊃".
- PDF 321, *308·602 Dem.: the minus signs inside the braces of the second and fifth lines have
  no subscript; the third line has "(μ ×c τ) −s (λ ×c σ)" with an italic s; line (5) has
  "λ/μ +c ν/ρ" with a c (all 600 dpi).

## Faint or broken marks (kept at their sensible reading, with a comment in the source)

- PDF 313: a speck over the final 1 of "*308·01"; the point of "*308·12" in the prose has a
  speck below it, like a colon.
- PDF 314: the "=" of *308·32 in the summary is small and broken; specks below the point after
  the second ⊃ of *308·13 and below the asterisk of "*308·13" in the proof of ·16.
- PDF 316: a speck above the point after "*307·25" in the hint of *308·323.
- PDF 317: a speck above the asterisk of *308·43.
- PDF 318: the point of "*308·32" in the second line of the proof of *308·51 is not printed;
  a speck over the point after "*306·52" in the proof of *308·47.
- PDF 319: a speck before the ⊢ of *308·53 and specks in its proof; a speck after "(∃Z)" in
  *308·56.
- PDF 320: a speck below the "+s" in the last line.
- PDF 321: the g of "Y +g Z" in the last line of the proof of *308·62 has lost its descender;
  the ν of "ν/ρ" in the proof of ·602 is broken; a speck in the proof of ·63.
- PDF 322: several subscripts g have lost their descenders; the first 6 of "*306·64" is broken;
  a speck over the point after the first ⊃ of *308·71.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- The hooked stem of "(μ/ν) ↾ t_11‘μ", "X ↾ t_00‘μ" (*304, *308): `\restriction`, as star-304
  wrote it; but its shape (hook at top and foot) is the one the conventions give for
  `\fieldlim`.  Please settle it for the book (PDF 295, 315).
- Operations on simple and generalized ratios: `\mathbin{+_s}`, `\mathbin{-_s}`,
  `\mathbin{\times_s}`, `\mathbin{+_g}` (star-305 writes `\times_s` without `\mathbin`; the
  rendering is the same).
- Substitution signs in proofs: `\frac{Z, Y}{Y, Z}` after the cited line.

## Files

- `source/entries/star-308.ptx` (the entry); no macros added to `source/main.ptx`.
- Zooms in `transcription/entries/star-308/zoom/` (`dummy.png` is an empty test zoom).
