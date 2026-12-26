# Notes: *354. Rational nets (star-354)

Printed pages 436–441, PDF 450–455. The entry runs from the heading at the top of PDF 450 to
*354·41 on PDF 455; the rest of PDF 455 is blank, and *356 begins on PDF 456.

## What was done

- Pass 1: read the six page images beside `./scan pagetext 450 455`; wrote `manifest.md`.
- Pass 2: wrote `source/entries/star-354.ptx`. Prose comes from the OCR, checked line by line
  against the page images. Every formula was read from zooms at 256–300 dpi, and the doubtful
  places at 500–600 dpi. The structure follows star-330 to star-351: the summary is a
  `paragraphs` titled "Summary of *354", each definition and proposition is a `paragraphs`
  titled with its printed number (`xml:id` star-354-NN), "Dem." is an `<em>` followed by a
  display, and the hints inside the formulae are kept as text. References in the prose to
  this entry's propositions are `xref text="custom"`; *352 is an `xref` to `star-352`; *353·27
  is printed text with `<!-- XREF: star-353, *353·27 -->` (that entry is not transcribed yet).
- Pass 3: `./scan validate` is clean, and every reference has a target.
- Displays counted page by page against the scan: PDF 450: 2, 451: 5, 452: 16 (counting each
  statement and each Dem. separately), 453: 14, 454: 10, 455: 4. The file has the same.
- No figures, no footnotes, no new macros.

## Looks wrong in the original (kept as printed)

- *354·31 Dem. (PDF 453): "P, Q ∈ κ" (twice) and "P, R ∈ κ", where the hypothesis is about
  λ. Confirmed at 500 dpi: the letter is κ.
- *354·33 Dem. (PDF 454): "P, Q, R, S ∈ κ" (twice) and "M, N ∈ κ", likewise κ for λ.
- *354·23 (PDF 453) has no point after its number. *354·32 as quoted in the summary
  (PDF 451) has none either: kept there (`\text{*354·32}`). The title of the paragraphs has
  no point in any case.

## Faint or broken marks (read at their sensible reading, with a comment in the file)

- *354·15 Dem., first line (PDF 452): the implication sign is broken (only its lower half
  shows). Read as ⊃.
- *354·15 Dem. line (1): a speck after S in "R̆, S ∈ κ". Left out.
- *354·313 Dem. (PDF 453): the bars of the relative product between the braces are broken.
  Read as |.
- *354·403 Dem. line (1) (PDF 455): the comma in "μ, ν ∈ NC ind" is worn to a point. Read as a
  comma.
- Summary (PDF 450), "member of C‘T_κ": a speck crosses the "f". Left out.

## Judgments for the reviewer

- Summary, PDF 451, and *354·02 (PDF 451, 452): the field-limiting sign (the stroke with barbs
  at top and foot) stands before a class with no relation in front of it:
  "⥏{A_a“(C‘T_κ)_ι}“C‘T_κ", "cx_a‘λ = ⥏(A_a“λ_ι)“λ". Written `{\fieldlim}` so that it is set as
  a prefix and not as a binary sign.
- *354·312 and the summary (PDF 451, 453): the three limitation signs are written `\fieldlim`
  (barbs at top and foot), `\mathbin{\upharpoonleft}` (the stroke with its barb at the top
  left, before S: domain limited) and `\restriction` (the barb at the top right), as in
  star-260 and star-336.
- *354·01 (PDF 450, 452): the D with a leftward arrow over it is `\overleftarrow{\mathrm{D}}`.
- *354·33 Dem., second line (PDF 454): breves only over R and P, "R̆‘S‘P̆‘Q‘a" (600 dpi); in the
  third line over R and P, "R̆‘P̆‘S‘Q‘a".
- FM is written `\mathit{FM}`, as in star-351 (star-331 uses `\boldsymbol{FM}`; the scan's FM
  is a heavy italic). Book-wide choice for the conventions file.
- "1 → 1" in *354·4 Dem. (1) is `1 \rightarrow 1`, as in star-330.
- The quotations in the summary of *354·41, *354·32 and the three definitions have no
  `xml:id` (the ids belong to the items themselves, after the rule).

## Renumbered divisions

None.

## Conventions to add

- FM: `\mathit{FM}` or `\boldsymbol{FM}`? The entries disagree (star-351 vs star-331).
- The field-limiting sign used as a prefix: `{\fieldlim}` (this entry).
