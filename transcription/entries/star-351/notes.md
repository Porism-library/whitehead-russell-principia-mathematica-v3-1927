# Notes: *351. Submultipliable families (star-351)

Printed pages 418-422, PDF 432-436. The entry starts at its heading on PDF 432 and runs to the foot of
PDF 436; star-352 starts on PDF 437.

## What was done

- Pass 1: read all five pages next to the OCR; wrote `manifest.md`.
- Pass 2: wrote the prose from the OCR, checked against the page images. Read every formula from zooms
  at 260 dpi, with 600-900 dpi zooms for the hook sign and the damaged marks. The layout follows
  star-330 to star-337. The summary is a `paragraphs` titled "Summary of *351". Each definition and
  proposition is a `paragraphs` titled with its printed number, with an `xml:id` like `star-351-41`, and
  PreTeXt numbers none of them. Demonstration lines carry `\tag{1}` and so on.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, page by page: PDF 432 has 4 (the two-line summary *351·01, *351·2, *351·21, and the
  pair *351·31/*351·42 set as one `md` of two rows). PDF 433 has the summary displays *351·45 and *351·43,
  and every proposition's statement and Dem. Pages 434-436 have every statement and Dem. The file has
  them all.

## References

- In the prose, *337·27, *331·54, and this entry's own *351·11, ·22, ·221, ·42 and ·431 are `xref`s.
  The whole chapter *350 is an `xref` to `star-350`, and "Section D" is an `xref` to `part-6-section-d`.
- *334·132 (PDF 433): star-334 is not transcribed yet, so this is printed text with
  `<!-- XREF: star-334, *334·132 -->`.
- The hints in the formulae (*350·41, *37·62, *72·59 and so on) and the labels such as "(*351·2)" in
  the summary displays are kept as text inside the mathematics, as the other entries do.

## Judgments for the reviewer

1. **The hook sign before κ_ι‘L, κ‘R, λ‘S** (all pages; zoomed at 900 dpi on PDF 432). It looks like a
   square bracket: an upright stem, a top bar ending in a short downward barb, and a foot. I wrote it
   `\fieldlim`, which is how star-303 (judgment 1) and star-336 read this glyph. The hook with a single
   top barb in "I ↾ s‘ꓷ“κ" (PDF 433, 434, 436) is clearly different, and I wrote it `\restriction`.
   Note that star-304 and star-308 write a similar bracket-like hook as `\restriction`, and star-308
   asks for a book-wide decision (its "Conventions to add"). If the reviewers choose `\restriction` for
   this glyph, change every `\fieldlim` in this file.
2. **Subscripts.** The s of the ratio operations (+_s, −_s, ×_s) is italic, written `\mathbin{+_s}` and
   so on. The c of the cardinal operations is upright, written `\times_{\mathrm{c}}`, `-_{\mathrm{c}}`,
   `+_{\mathrm{c}}`, as in star-302 to star-308.
3. **"Not equal"** (= with a vertical stroke) is `\neq`, as in the other entries.
4. **Breves.** The breves over L (*351·44, ·441, ·45, and the summary's *351·45) and over Q and S
   (*351·2) are transcribed where the page prints them. The right-hand sides of *351·44 and ·441, and
   the last line of the *351·441 Dem., print L with no breve. The *303·19 line of that Dem. prints
   κ_ι‘L̆ (PDF 435-436). All kept as printed.

## Faint or broken marks (kept at their sensible reading, each with a comment in the source)

- PDF 433, summary: a speck between "Pot" and the inverted commas in "s‘Pot“κ". Not transcribed.
- PDF 433, *351·21 line (2): a comma-like speck after "Hp". Read as "Hp . μ = 0".
- PDF 434, *351·22: a stray dot in the middle of the page. Not transcribed.
- PDF 434, *351·221: a speck over the "=" of "λ = κ ∪ Cnv“κ". Read as "=", as *351·411 and ·431 print it.
- PDF 434, *351·3 statement: the bar of the relative product is broken, like ";". Read as "|".
- PDF 434, *351·4 line (3): a speck over the s of "+_s".
- PDF 435, *351·41 statement: the last κ is damaged.
- PDF 435, *351·44 Dem.: broken bars of the relative product, and a damaged "p" in "Hp(1)".
- PDF 436, *351·441: a speck over the D of "Dem.".
- PDF 436, *351·46: "Prop" is printed with a broken P.
- PDF 436, *351·47: in "(X ⌈ κ‘R)" the inverted comma is broken and looks like "(". Read as ‘, which
  is what the bracketing needs and how *351·46 prints the same term.

## Looks wrong in the original

Nothing beyond the broken marks above.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- The square-bracket hook with a barb at the top and a foot, used for ratios applied to a family
  (X ⌈ κ_ι‘L): `\fieldlim` here, as in star-303 and star-336. This needs the same book-wide decision
  that star-308 asks for (PDF 432 and following).
- Ratio operations: `\mathbin{+_s}`, `\mathbin{-_s}`, `\mathbin{\times_s}`.
