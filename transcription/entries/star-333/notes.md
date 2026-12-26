# Notes: *333. Open families (star-333)

Printed pp. 376-382, PDF 390-396. The entry fills its pages: the heading opens PDF 390,
and *334 starts on a fresh page (PDF 397).

## What was done

- Pass 1: I read all seven page images next to the OCR (`./scan pagetext 390 396`) and
  wrote `manifest.md`.
- Pass 2: I wrote `source/entries/star-333.ptx` in the house style of star-330 and
  star-331. The summary is a `paragraphs` titled "Summary of *333". Each definition and
  proposition is a `paragraphs` titled with its printed star number, with `xml:id`
  `star-333-NNN`. Proof lines carry hand `\tag{n}`, and the hints in brackets are text.
  Prose comes from the OCR, checked against the page. All mathematics was read from zooms
  (300 dpi, and up to 600 dpi for superscripts and signs). Every printed page starts with
  a page comment.
- Pass 3: `./scan validate` reports "validation: clean" and says every reference has its
  target.
- No macros were added to `main.ptx`. There are no figures.

## Display count, by page

- PDF 390: 4 `md`. *333·01 and ·011 share one `md` with two lines, then *333·02, ·22 and ·41.
- PDF 391: 11. Seven in the summary (·42, ·43, ·44, ·47, ·48, ·51, ·53) and four
  definitions (·01, ·011, ·02, ·03).
- PDF 392 to 396: one `md` for each enunciation and one for each Dem., as printed.

## Judgments for the reviewer

1. **FM** is printed in heavy italic. star-330 writes it `\mathit{FM}` and star-331
   writes `\boldsymbol{FM}`. I followed star-330, under the rule to use the plain, standard
   form. (All pages)
2. **The hook after U** in "ꓷ‘U ⇂ t³‘P" (PDF 393, the prose after *333·24) and in
   "ꓷ‘(U ⇂ t³‘L)" (*333·32, *333·33, PDF 394) has its barb at the foot, pointing right.
   That is unlike the ↾ of I ↾ s‘ꓷ“κ on the same pages, whose barb is at the top. I wrote it
   `\downharpoonright`. In *333·33 the sign is broken in the print ("U!,"), and I read it
   as the same sign as in *333·32. Please check what this sign is in the book's notation;
   it may be an inverted ↿ or ↾.
3. **The domain-limitation hook** in *333·49, (D‘M^σ) ↿ L^ρ (PDF 396), has its barb at the
   top left. I wrote `\upharpoonleft`, as star-330 does.
4. **t²‘P and t³‘P**: the 2 and 3 are raised. I wrote them `t^2`, `t^3`, as star-301 does.
5. **The subscript c** of ×_c, +_c and −_c is `\mathrm{c}`, as in star-330. In *333·53
   (PDF 391, 396) the c is printed like a small o.
6. **Dotted and plain existence signs**: the dotted ∃ (`\dot{\exists}!`) is used
   throughout. A plain ∃! appears in *333·2 (PDF 392) and in the second existence sign of
   *333·24 and *333·25 and of the prose after *333·24 (PDF 393). Each was checked on a zoom.
7. **Inclusion**: the C with a point inside (`\mathrel{\dot{\subset}}`) is used between
   relations (L_po ⊂̇ J, P ⊂̇ rep‘P, S|L^ρ|M^σ ⊂̇ ...). The plain ⊂ is used between classes
   (rep“Pot‘L ⊂ κ_ι∂, Pot‘L ⊂ Rl‘J, κ_ι∂ ⊂ Rel num, and in *333·02).
8. **ν (Greek)** in *333·24, ·25 and ·53 has the curved right arm; it is not italic v.
9. **Speck and broken marks** that change nothing are kept at their sensible reading, each
   with a comment:
   - a comma-like speck in "open ,connected" (PDF 390);
   - a speck over the dot after ≡ in the summary's *333·42 (PDF 391);
   - a speck under "=" in line (4) of *333·24 (PDF 393);
   - specks after "Dem." in *333·23 (PDF 393) and *333·32 (PDF 394);
   - a speck over "*333·32" in the proof of *333·33 (PDF 394);
   - a speck over the last L of *333·34 (PDF 394);
   - a speck under "rep" in the proof of *333·41 (PDF 394).
10. **Line breaks of long enunciations** follow the page, with `\qquad` indents; this is
    typography only.

## What looks wrong in the original (kept as printed)

- **The breve in *333·14 and *333·16 (PDF 392).** The hypothesis prints "L ≠ M̆", with a
  breve over M. The conclusion and the proofs have "L | M" with no breve. The summary and
  *333·22 have the reverse: "L ≠ M" and "L | M̆". The breve may be misplaced in ·14 and ·16.
  I zoomed in at 325 dpi and the page does print it this way.
- **The brace in *333·41, Dem. line 3 (PDF 394).** The page prints
  "∼{rep‘L^σ | rep‘M̆^σ ⊂̇ I ↾ s‘ꓷ“κ}": the closing brace stands after the whole
  inclusion, not after the relative product.

## Unreadable

Nothing.

## References

- References to other entries outside the formulae: "cf. *300" is an `xref` to
  `star-300`. The others carry a comment: `*300·491<!-- XREF: star-300, *300·491 -->` and
  `*303·01<!-- XREF: star-303, *303·01 -->`.
- References to the entry's own propositions in the summary prose are `xref`s with
  `text="custom"`. "*333·47·48·51" is three `xref`s.
- Star numbers inside formulae (proof hints, Hp *333·41) are text, as in star-330 and
  star-331.

## Renumbered divisions

None.

## Conventions to add

- **FM**: the book should pick one form. star-330 and star-333 use `\mathit{FM}`; star-331
  uses `\boldsymbol{FM}`.
- **Hook with its barb at the foot, pointing right** (after U, before t³): `\downharpoonright`.
- **Domain limitation ↿**: `\upharpoonleft` (already used by star-330).
- **rep_κ**: `\mathrm{rep}_\kappa`. **κ_ι∂**: `\kappa_{\iota\partial}`. **po** subscript:
  `_{\mathrm{po}}`.
