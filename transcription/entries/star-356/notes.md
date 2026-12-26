# Notes: *356. Measurement by real numbers (star-356)

Printed pages 442–451, PDF 456–465. The whole entry is transcribed in
`source/entries/star-356.ptx`, from the heading on PDF 456 to the end of *356·63 at the foot of
PDF 465. The next entry, *359, begins on PDF 466. `./scan validate` is clean, and every
reference has its target.

## What was done

- Pass 1: read the ten pages and their OCR, and wrote `manifest.md`.
- Pass 2: prose taken from the OCR and checked line by line against zooms. Every formula read
  from zooms at 250–600 dpi. The layout follows star-350 to star-353: the summary is a titled
  `paragraphs`, then each definition or proposition is its own `paragraphs`, titled with its
  printed number. Each has an `md` for the enunciation and one for the Dem.
- Pass 3: `./scan validate` is clean. I did not build HTML or PDF (left to the worker and the
  reviewer).
- No macro was added to `main.ptx`. There are no figures and no footnotes.

## Display count, by page

- PDF 456: 2 (T_κ = Ŭ_κ ⌈ C‘T_κ; S = κ ↿ A_T‘X . x = …).
- PDF 457: 7 (prec(U_κ)‘(κ ∩ A_T“ξ); *356·01; P̆ = U_κ . Q̆ = ṡ‘κ_∂; *356·13 and ·14 as one
  `md` of two rows; *356·21; *356·22; *356·221).
- PDF 458: 4 (*356·26, ·33, ·43, ·54).
- PDF 459: 2 in the summary (X ⌈ κ‘R = prec(U_κ)‘Z⃗‘R; *356·63). Then one `md` for each
  enunciation and each Dem.
- PDF 460–465: one `md` for each enunciation and each Dem., as printed.

## Judgments for the reviewer

1. **Three hooks**, told apart on zooms at 600 dpi:
   - The square bracket with a barb and a foot (X ⌈ κ‘R, P ⌈ C‘R_κ, Z ⌈ κ ⁏ P) is `\fieldlim`,
     as in star-351 and star-353.
   - The hook with a single barb at the top right is `\restriction`: X⃗ ↾ κ (*356·01, ·17),
     I ↾ C‘Q (*356·22), X_κ ↾ κ (*356·26), (ṡ‘μ) ↾ κ and M ↾ κ (*356·3, PDF 463).
   - The "1"-shaped hook with its barb at the top left (κ ↿ A_T, (C‘H′) ↿ Ă_R) is
     `\upharpoonleft`, as in star-353.
2. **C with a point inside** in *356·19, ·191 (PDF 460) and *356·25 (PDF 462) is
   `\mathrel{\dot{\subset}}`, checked at 600 dpi. Every other inclusion sign is a plain ⊂.
3. **Referential arrows** over a compound are set over the whole compound, as printed:
   `\overrightarrow{\dot{s}\desc\lambda}` (*356·5, ·53), `\overrightarrow{\mathrm{max}}_P`
   (*356·15, ·16), and `\overleftarrow{\kappa \upharpoonleft A_R \pmsemi H}` (*356·2 Dem.).
4. **Dotted and plain s.** The s is undotted where the page prints it so: s‘ꓷ“κ (*356·12, ·13),
   s‘Pot“κ (*356·3, ·31), ṡ‘s‘μ (*356·3 (1)), seq_P‘s‘λ (*356·51, ·52), lt_Q‘s‘α̂ (*356·53).
5. **Subscripts.** ×_r, +_r, ×_s, +_s, +_a are italic (as star-314 and star-351). The c of
   ×_c, +_c, −_c is upright. The sign with ",," below (×_s, +_s, |) is `\dblop`.
6. **R |“λ** (stroke followed by inverted commas, *356·221, ·23) is `R \mathbin{|}\pdesc\lambda`.
   It differs from seq_P‘s‘λ |“μ with ",," under the stroke (*356·51, ·52), which is `\dblop{|}`.
7. **ζ and ξ.** *356·212 prints ζ and *356·213 prints ξ (read on zooms). Both kept.
8. **ν/1** in the summary (PDF 459) is read as Greek ν: the glyph has the curved arm.
9. **Quotation marks.** "rational coordinate" opens with a single inverted comma on PDF 456 and
   closes with a double one. It is set as `<q>` like "rational measure" before it.
10. **Line breaks and indentation** of long formulae follow the page as far as `\qquad` allows.
    This is typography only.

## Faint or broken marks (kept at their sensible reading, each with a comment in the source)

- PDF 456: a speck below the x of "of x".
- PDF 457: a dot in the margin before "we put".
- PDF 459: a speck above "be" in the first line. In *356·12, a speck over κ_∂. In *356·13, a speck
  inside "C‘H′", and the closing bracket of "[*356·12]" is broken.
- PDF 460: a speck after X in *356·16, below ⊃ in *356·19, and round lines (2) and (4) of the
  *356·21 Dem.
- PDF 461: in *356·212 line (1), the c of ν −_c 1 is faint (read as c). Specks over the number
  *356·215, and the point after "(1)" in its Dem. looks like ";". A speck in "[Hp]" of *356·221.
- PDF 462: specks over P and M in line (2) of *356·221. In *356·26 (1), the point after "R = S" is
  set high.
- PDF 463: in *356·3, the bar of "(ṡ‘μ) ↾ κ | (ṡ‘ν)" is broken. In *356·31, "⊢ ;" (read as "⊢ :")
  and "[*S56·3]" (read as 356·3). In *356·32, a damaged κ. In *356·4 (3), the last α is damaged
  (read as α, as at the end of (2)).
- PDF 464: in *356·41, a damaged ∂. A speck over a in *356·42. In *356·52, a speck over the
  number, and "{*41·11]" (read as "[*41·11]").
- PDF 465: a speck between Y and ∈ in *356·54.

## Unreadable

- PDF 460, *356·211, Dem. line (2): after the last bracket "(σ^ν ×_c τ)" stands a raised mark
  like a small c or e, which may be an exponent. I zoomed it at 600 dpi and it does not settle.
  It is left out, with an `UNREADABLE` comment. This changes the mathematics, so a person should
  read it on the scan.

## What looks wrong in the original (kept as printed; each zoomed to confirm)

- PDF 460, *356·211 Dem. (1): "(σ ×_c τ)² = σ² +_c (2 ×_c σ ×_c τ) +_c τ²". The right-hand
  side is the square of σ +_c τ.
- PDF 462, *356·24 Dem.: line 3 has "NC induct" for "NC ind". The last line is
  "X_κ‘R ≠ Y_κ‘R", where the enunciation has X_κ‘R ≠ X_κ‘S.

## References

- Own propositions in the summary are `xref`s with `text="custom"`. Each range "*356·1—·191"
  and the like is two `xref`s joined by `<mdash/>`.
- "*314" (PDF 456, 458) is an `xref` to `star-314`. "*352" (PDF 456) is an `xref` to `star-352`.
- "*351·31", "*351·43" (PDF 458) are `xref`s to `star-351-31` and `star-351-43`.
- "*352·72" (PDF 456): `<!-- XREF: star-352, *352·72 -->`, because star-352 is not yet transcribed.
- "*206·131" (PDF 457): `<!-- XREF: Volume II, *206·131, not in this book -->`.
- Star numbers inside formulae (proof hints, and the right-hand "(*356·13)" of the summary's
  displays) are text, as in star-350 to star-353.

## Renumbered divisions

None.

## Conventions to add

None new. This entry uses the choices that star-336, star-351 and star-353 listed: `\fieldlim`
for ⌈, `\restriction` for ↾, `\upharpoonleft` for ↿, `\pmsemi`, `\dblop`,
`\mathrel{\dot{\subset}}`, `\neq`, and the italic r, s, a and upright c subscripts.
