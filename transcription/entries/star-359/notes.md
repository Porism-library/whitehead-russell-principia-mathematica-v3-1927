# Notes: *359. Existence-theorems for vector-families (star-359)

Printed pages 452–456, PDF 466–470. File: `source/entries/star-359.ptx`.

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), `transcription/conventions.md`, and the
  finished neighbours star-330, star-350, star-351, star-353, whose markup this entry follows:
  summary as a titled `paragraphs`; each proposition a `paragraphs` titled with its printed
  number (`*359·1`, ...), `xml:id` `star-359-1`, ...; enunciation and Dem. as `md` with one
  `mrow` per printed line and the printed line labels as `\tag{n}`; hints kept as text.
- Prose from the OCR checked against the page image; every formula read from zooms
  (300–600 dpi). Page comments for pages 452–456.
- Pass 1 manifest: `manifest.md`. Validation (`./scan validate`): clean, every reference has a target.
- Display count: PDF 466 none (summary has no displays); PDF 467 *359·1, ·11, ·12, ·2 (enunciation
  + Dem. each); PDF 468 *359·21 (2), ·22–·25 (1 each), ·31 (2, Dem. runs to PDF 469); PDF 469
  ·32, ·4 (2), ·401 (2), ·41, ·411 (2), ·412; PDF 470 ·413 (2), ·414, ·415 (2), ·42, ·43, ·44.
  All present.

## References

- Within the entry: `xref` to `star-359-N` with `text="custom"`.
- *308·54 (PDF 468, prose after *359·22): `*308·54<!-- XREF: star-308, *308·54 -->`.
- Hints inside formulae kept as text, as in the neighbouring entries.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

1. PDF 466, summary: generalized additions of ratios are said to be "(*359·25)"; the proposition
   is *359·22. Multiplications of ratios are said to be "(*359·22)"; the proposition is *359·23.
   Kept as printed and linked to the printed numbers (*359·25, *359·22). A reviewer may prefer
   to link them to *359·22 and *359·23.
2. PDF 466, last paragraph: "it S is a correlator" — the page prints "it" (600 dpi), not "if".
3. PDF 467, *359·1 Dem. lines (4), (5): "finid‘P" without breve, though the enunciation and line
   (1) have finid‘P̆.
4. PDF 468, *359·21 enunciation: "ṡ‘κ_∂ = H′" without breve (cf. *359·2, H̆′).
5. PDF 467, *359·12: "Dem" without full stop.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 469, *359·411 Dem. line 2: small dots over the first "S‘a" and over "=" — specks.
- PDF 469, *359·411 enunciation: last inverted comma worn like a point — read as ‘.
- PDF 469, *359·4 Dem. line 2: speck under the dagger.
- PDF 469, *359·31 line (7): "subm" with worn m. PDF 468 *359·31 line (5): broken Θ.
- PDF 470, *359·413: speck after "1 → 1"; faint bars of the relative products in the second Dem.
  line and line (3), supplied.
- PDF 470, *359·415 line (2): dot over S — speck. *359·42: second "fm" worn ("fın").
  *359·44: broken "init", faint ∂.
- Margin dots (PDF 469 above *359·412; PDF 470 before the hint of *359·43; PDF 468 before tag (4)
  of *359·31): not transcribed.

## For the reviewer to check

- **PDF 468, *359·25**: a small dot stands above and right of × in "(×_s X)" (500 dpi). *359·23
  prints plain ×_s; a dotted ×_s is not a sign of this Part. Read as a speck (`\times_s`). If the
  reviewer reads it as printed dot, it would be `\dot{\times}_s`.
- **Arrows over ṡ‘κ** (PDF 467 *359·12 line (1), PDF 468 *359·21 line (1), PDF 469 *359·411): the
  arrow is set over "ṡ‘κ" as a whole (clearest on PDF 469), so written
  `\overrightarrow{\dot{s}\desc\kappa}` everywhere. On PDF 467/468 it sits mostly over the κ.
- **PDF 468, *359·25**: "(1/1) H_* X" — H with an asterisk subscript, written `H_{*}`.
- **PDF 468, *359·31 line (3)**: "ι‘0_q ⥏ C‘Θ′ = init‘κ" transcribed as printed with `\fieldlim`.
- **PDF 469, *359·32**: the subscript of "+_a" is italic a (narrow, hooked top; 600 dpi), not α.

## Conventions to add

- The dagger of *150 (S†P, S†“κ) is `\dagger` (`S\dagger\pdesc\kappa`).
- sm and smor with a bar over them are `\mathrel{\overline{\mathrm{sm}}}`, `\mathrel{\overline{\mathrm{smor}}}`.
- An arrow printed over ṡ‘κ is `\overrightarrow{\dot{s}\desc\kappa}` (left arrow `\overleftarrow`).
- The dotted 1 and dotted + of *359·43·44 are `\dot{1}` and `\mathbin{\dot{+}}`.

## Renumbered divisions

None.
