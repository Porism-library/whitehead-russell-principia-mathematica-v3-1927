# Notes: *353. Rational families (star-353)

Printed pages 431–435, PDF 445–449. Whole entry transcribed into
`source/entries/star-353.ptx`, from the heading on PDF 445 to *353·45 on PDF 449 (the next
entry, *354, begins on PDF 450). `./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: read the five pages and their OCR; wrote `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against zooms; every formula read from
  zooms (250–600 dpi). Layout follows star-336 and star-337: summary as a titled
  `paragraphs`, then one `paragraphs` per definition or proposition, titled with its
  printed number, with an `md` for the enunciation and one for the Dem.
- Pass 3: `./scan validate` clean. No build (left to the worker and reviewer).
- No macro added to `main.ptx`; no figures.

## Display count, by page

- PDF 445: 4 displays (*353·01; *353·02 and ·03, one `md` of two rows; the
  ṡ‘λ_∂ = … display).
- PDF 446: 2 in the summary (*353·44, ·45: one `md` of two rows); then one `md` for each
  enunciation (·01, ·02, ·03, ·1, ·12, ·13, ·14, ·15, ·2) and each Dem. (·13, ·14, ·2).
- PDF 447–449: one `md` for each enunciation and each Dem., as printed.

## Judgments for the reviewer

1. **Hooks.** λ ↿ A_T (barb at the top left) is `\upharpoonleft`; the hook in
   "A_T ↾ C‘H′" (*353·44 line (3), PDF 449) has its barb at the top right and is
   `\restriction`, as star-336 distinguishes them.
2. **Sign of *150** in A_a ; λ and A_T ; H̆′ is `\pmsemi`; the stroke with two commas below
   in s‘λ |“λ (*353·23, ·25, ·26, PDF 447) is `\dblop{|}`.
3. **⊂ with a point inside** in "R^{μ+_cν} ⊂̇ I" (*353·2 (2), PDF 446), "R^{…} ⊂̇ I" and
   "Pot‘R ⊂̇ J" (*353·22 (1), (2), PDF 447) is `\mathrel{\dot{\subset}}`; zoomed at 600 dpi.
   "Pot‘R ⊂ Rl‘J" in *353·2 (3) (PDF 446) is a plain ⊂ (zoomed at 600 dpi).
4. **Λ with a dot over it** in *353·22 (2) (PDF 447) is `\dot{\Lambda}` (null relation).
5. **Subscript c of ×** in the hypothesis of *353·32 line (3) (PDF 448) is a small round,
   nearly closed letter; read as c, as in the exponents of the same line.
6. **λ_{ι∂}** in *353·4 and *353·41 (PDF 448, 449): subscript ι followed by ∂, written
   `\lambda_{\iota\partial}`.
7. **ν/v**: all ν in exponents and quantifiers have the curved arm (Greek); the
   disjunction in *353·32 (2) is the upright v (`\vee`).
8. **κ/λ subscripts** read glyph by glyph at 600 dpi; see "looks wrong" below.
9. **Specks and faint marks**, kept at their sensible reading with comments:
   - a dot in the margin before the display on PDF 445;
   - "(∃μ. ν, ρ, σ)" in the Dem. of *353·13 (PDF 446): the mark after μ is like a point;
     read as a comma;
   - specks round tags (1)–(3) of *353·2 (PDF 446);
   - a speck below the number *353·26 and a dot before line (3) of *353·31 (PDF 447);
   - a speck before tag (3) of *353·4 (PDF 448);
   - a speck over the ⊃ in line (1) of *353·43, a dot before "Dem." of *353·44 (PDF 449).
10. **Line breaks and indentation** of long formulae follow the page as far as `\qquad`
    allows; typography only.

## What looks wrong in the original (kept as printed; each zoomed to confirm)

- Summary, PDF 445: "then if a is a member of the field and T ∈ κ_∂" — the family is
  called λ in this sentence, but the page prints κ.
- *353·32 Dem. (PDF 448): lines (2), (6) and the line after (6) print H′ without the breve
  that the enunciation has (λ ↿ A_T ; H̆′); line (4) prints rep_κ, and lines (5)–(8)
  print U_κ, though the enunciation has U_λ.
- *353·4 (PDF 448): enunciation rep_λ, but Dem. lines (2), (3) print rep_κ, and (3) ends
  "Cnv“κ".
- *353·41 Dem. (PDF 449): rep_κ.

## Unreadable

Nothing.

## References

- Own propositions in the summary: `xref`s with `text="custom"`; "*353·22·23", "*353·25·27"
  are two `xref`s each.
- "*352" (PDF 445): `xref` to `star-352`.
- "*331·42·24", "*331·54·33" (PDF 445): `xref`s to `star-331-42`, `star-331-24`,
  `star-331-54`, `star-331-33` (all present in star-331.ptx).
- Star numbers inside formulae (proof hints, "Hp *353·13", "(*353·32·33)" in the summary
  display) are text, as in star-330 to star-337.

## Renumbered divisions

None.

## Conventions to add

None new; this entry uses the choices star-336 and star-337 listed (↿ `\upharpoonleft`,
↾ `\restriction`, `\pmsemi`, `\dblop{|}`, `\mathrel{\dot{\subset}}`, smor
`\mathrel{\mathrm{smor}}`, subscript c `\mathrm{c}`).
