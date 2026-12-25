# Notes: star-271, *271. Median classes in series

Printed pages 186-190, PDF 200-204.

## What was done

- Pass 1: read the OCR text (`./scan pagetext 200 204`) and every page image, and wrote
  `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/star-271.ptx`. The prose comes from
  the OCR, checked line by line against the image. All the mathematics comes from zooms
  (256-464 dpi; 600 dpi where a sign was in doubt). The layout follows the finished
  entries (star-265 above all): a titled `paragraphs` for the summary, then one `p` per
  proposition, with a hand-numbered first `mrow` that carries the `xml:id`. Each proof step
  is its own `md`, and its step number is a `\tag{n}`. Page comments mark printed pages
  186-190.
- Pass 3: `./scan validate`: clean, and every reference has its target.
- Display count: PDF 200 has 7 displays (two in the opening sentence, the definition,
  *271·15, ·16, ·2, ·39) and the file has 7. On PDF 201-204, every proposition and every
  proof step the page sets on its own line is a display.
- No macros were added to main.ptx. There are no figures or footnotes.

## References

- In the prose, (*271·31), (*271·18) and (*271·37) are `xref`s to `star-271-31`, `-18` and
  `-37`.
- "*275·3·31" (PDF 201) is written as printed with
  `<!-- XREF: star-275, *275·3 and *275·31 -->`, because star-275 is not yet transcribed.
  It stands for two propositions.
- References inside the mathematics (the bracketed ones in proofs) are not linked, as in
  star-265.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 204, *271·39, Dem. line (1): "{ς'(P ⥏ β)}". Line (2) has "Q ⥏ β". Confirmed at 600 dpi.
- PDF 201, *271·14: "C'P ⥏ α med (P ⥏ α)", in the statement and in the last line of the
  proof. The sign between C'P and α is the one with barbs at the top and the foot, the
  same as in P ⥏ α. Transcribed `C\desc P \fieldlim \alpha`. It may be meant as ∩;
  reviewer, please check.
- PDF 203, *271·332, Dem. line 4: "∼E! max_P'(α ∩ P→'x)", with no arrow over max, although
  line (1) has one. In the same way, *271·35's statement (PDF 204) has "ꓷ'max_P" with no
  arrow.
- PDF 202, *271·32, Dem. line (1): "max_P(α ∩ β)", with no inverted comma after max_P.

## Faint or broken marks (kept at their sensible reading, each with a comment)

- Specks that are not part of the text: over the 1 of "271·13" (PDF 201 and PDF 202); after
  the closing bracket of *271·31 (PDF 202); before the first ⊢ of the *271·33 proof
  (PDF 203); over the second α in *271·34 (3) (PDF 203); over a β in *271·3 (PDF 202);
  under the 1 of the last "[*271·1]" (PDF 204); at the right margin of PDF 200.
- PDF 204, *271·35 (2): the subscript of "⊃_x" is a damaged x.
- PDF 204, *271·4 (1): the bar of "(P ↾ S“β) | P" is faint.

## Judgments for the reviewer

- Single hook versus field sign, read on each zoom. In "P ↾ α | P" (definition, *271·1,
  *271·17), "lt_P ↾ ..." (*271·321, ·37) and "Q ↾ β", "P ↾ S“β" (*271·4) the sign has a
  single barb at the top: `\restriction`. In "P ⥏ α", "Q ⥏ β" and "C'P ⥏ α" it has a barb
  at the top and at the foot: `\fieldlim`.
- Relational inclusion (a C with a point inside) is `\mathrel{\dot{\subset}}`, as in star-265
  and others.
- P_ε, R_ε, (P ⥏ α)_ε are written with the subscript `\epsilon`, the segment relation of *211,
  not membership.
- "P_ε ∩̇ I" (PDF 202, *271·3 (1)): a cap with a dot over it, `\mathbin{\dot{\cap}}`
  (conventions: dotted signs).
- The semicolon in "lt_P ; ς'R" and "S ; Q" is `\pmsemi`.
- "≠" is printed as = crossed by a vertical stroke, and written `\neq`.
- Arrows over letters were read one by one. Only *271·1 and *271·16 have the left arrow
  (P←'x); every other arrow points right.
- On PDF 200 the "i.e." between the two opening displays is set as text between two `md`s.

## Conventions to add

- The median-class relation "med" is `\mathrel{\mathrm{med}}`, and its arrowed form
  `\overrightarrow{\mathrm{med}}\desc P`.
- The arrowed maximum "max→_P" is `\overrightarrow{\mathrm{max}}_P` (the arrow over "max"
  only).
- The segment subscript is `P_\epsilon`. The dotted cap is `\mathbin{\dot{\cap}}`.

## Renumbered divisions

None.
