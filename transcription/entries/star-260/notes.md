# Notes: *260. On finite intervals in a series (star-260)

## What was done

- Read job.yml, conventions.md, the skill (SKILL.md, scans.md, pitfalls.md), and star-258 /
  star-257 / star-256 as models for the house markup (summary as a titled `paragraphs`, each
  proposition a `paragraphs` titled with its printed number, Dem as `em` plus an aligned display
  with `\tag{n}`, references in proof brackets kept as text).
- Pass 1: manifest.md for PDF 123–131.
- Pass 2: source/entries/star-260.ptx. Prose from `./scan pagetext`, checked against zooms;
  every formula read from zooms at 270–300 dpi, with 500–900 dpi for doubtful glyphs (interval
  signs, hooks, Λ̇, ξ subscript, >, the missing star). Page comments for printed pp. 109–117.
  The OCR set a block of PDF 129 (*260·27 Dem (3)–(4)) "sideways"; it was read from the image.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays per page, checked against the scan: PDF 123: 1 (the Df). PDF 124: 6 summary
  displays (*260·27, ·12, ·15, ·22, ·33 of two lines, ·34), then *260·01, ·1, ·11 (+Dem), ·12 (+Dem).
  PDF 126: the list z₁, z₂, … PDF 127: the closing display "xR_ξ y …". PDF 128: four displays in
  the remark on Induct. Every proposition and every Dem is a display.

## References

- In-entry prose references are `xref`s (*260·1, ·202, ·3, ·32·4).
- *264 is an `xref` to the whole entry star-264.
- *121, *120·13, *120·11 → `<!-- XREF: Volume II, … not in this book -->`; *97·16 → Volume I.

## Judgments for the reviewer

1. **Interval signs (PDF 123–131).** Three signs are printed: a stroke with a bar at the left
   (P(x⊢y)), at the right (P(x⊣y)), and at both ends (P(x⊢⊣y)). New macros `\ivlleft`,
   `\ivlright`, `\ivlboth` (in main.ptx). Each occurrence was read on a zoom; they are not
   interchangeable.
2. **PDF 123, summary, "if in the interval P(x ⊣ y) there is any term …".** The sign has its bar
   at the right and a short raised slanted stroke over the left end, like an apostrophe, not a
   vertical bar. Read as ⊣ (x excluded, which fits "no immediate predecessor"). If a reviewer
   takes the stroke for a broken bar the sign would be ⊢⊣. Comment in the file.
3. **Hooks.** "[" with barbs at top and foot before a class: `\fieldlim` (P_fn ⫿ (ι‘x ∪ …),
   R_po ⫿ R_*‘x, P_1 ⫿ ↔P_fn‘x). Hook before a relation ("(R_*‘x) ⌉ R_po"): `\mathbin{\upharpoonleft}`,
   as in star-250, star-253 and star-254. Hook after a relation with one barb (R ↾ (R_po‘x), I ↾ C‘P):
   `\restriction`. The pairs in *260·43 (2)/(3) and *260·41 were compared at 600 dpi.
4. **Arrows over parenthesised relations** (PDF 129–131: ←(P₁)_*‘x, ←(P₁)_po‘x, ↔(P₁)_*‘x): the
   printed arrow spans "(P₁)"; written `\overleftarrow{(P_1)_*}`, following star-257's
   `\overleftarrow{R_*}`, with the subscript under the arrow.
5. **Λ̇ (PDF 130, *260·32 (2); PDF 129 remark on *260·28).** The dot is clear at 700 dpi: `\dot{\Lambda}`.
6. **PDF 128, *260·261 Dem:** "Nc‘P(x⊢⊣z) > Nc‘P(x⊢⊣y)" is a plain >, checked at 600 dpi.
7. **PDF 127, closing display:** the subscript of R is ξ (900 dpi).
8. **PDF 127, *260·24 Dem:** the 6 of "*260·22" is damaged and looks like "b"; read 260.
9. "P_0" (PDF 125, *260·14; PDF 129) is read with the subscript 0.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 128: "i.e. ν ∈ NC induct . ⊃ : xR_ν y . ⊃_y . R (x ⊢⊣ y)," — "P (x ⊢⊣ y) =" missing (375 dpi).
- PDF 131: "260·43" printed without the star (600 dpi): only two specks where the star belongs.
  The title is given as *260·43 with the fact in the Original comment.

## Faint marks (kept at their sensible reading, each with a comment)

Specks: after "*121)." (PDF 123); right margin of *260·01 and right of *260·12 (PDF 124); in
*260·13 (2) and around *260·131 Dem (PDF 125); under "Hp" in *260·2 Dem, margin of *260·201 (4),
under the ⊢ of its last line (PDF 126); over (2) of *260·21, after (P₁)_po in *260·22, over
the stars of *260·23/·24 (PDF 127); under the point in "ξ ∈ NC induct ." and margins of *260·251,
·261 (PDF 128); over the point after (2), over "ι‘0", after (P₁)_po in *260·27 (PDF 129); in
*260·32 (2), after *260·34 (PDF 130); several in *260·41 Dem (PDF 131). The closing bracket of
*260·29 is damaged (PDF 129).

## Renumbered divisions

None.

## Conventions to add

- Interval signs of *121: `\ivlleft` (⊢), `\ivlright` (⊣), `\ivlboth` (⊢⊣), written
  `P\,(x \ivlboth y)`.
- `P_{\mathrm{fn}}`, `\mathrm{NC\,induct}`, `\mathrm{Cls\,induct}`, `\mathrm{finid}`, cardinal
  `+_{\mathrm{c}}` and `-_{\mathrm{c}}`, `\overleftrightarrow{…}` for the family arrow.
