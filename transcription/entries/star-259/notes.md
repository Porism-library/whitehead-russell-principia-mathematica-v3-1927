# Notes: *259. Inductively defined correlations (star-259)

Printed pages 102-107, PDF 116-121. File `source/entries/star-259.ptx`.

## What was done

- Pass 1: read the six pages with the OCR text beside them. Wrote `manifest.md`. The entry
  fills its pages: heading at the top of PDF 116, last display at the foot of PDF 121. No
  shared page with *258 or with Section E.
- Pass 2: prose from the OCR, checked line by line against the page images; every formula read
  from zooms (250-300 dpi), with 450-600 dpi zooms for the inclusion signs, the hooks, the
  breves and the dotted Λ. Followed the layout of star-258: summary as a titled `paragraphs`,
  each definition and proposition a `paragraphs` titled with its printed number and given the id
  `star-259-<digits>`, `Dem.` as an italic word, lines of a proof as `mrow`s with `\tag{n}`,
  references inside the formulae as printed text, prose between propositions as plain `p`.
- Pass 3: `./scan validate` clean; every reference has its target.
- Display count per page checked against the page images (PDF 116: 6; 117: 7 counting each
  proposition's statement and Dem. separately as on the page; 118-121 one display per
  statement and per Dem., plus the closing display on 121).
- No macros added; no figures.

## Cross-references

- Links made (target already in the book): *258·14 (`star-258-14`), *254·37 (`star-254-37`),
  whole entries *258, *254, *273 (`star-258`, `star-254`, `star-273`), and the entry's own
  *259·2—·25, *259·121·13, *259·25.
- Left as `<!-- XREF -->` comments (targets not yet transcribed): *257·27, *257·02
  (star-257); *273·23, *273·22·212 (star-273).

## Kept as printed (checked on zooms)

- PDF 119, *259·17 Dem., first line: the reference is printed "*250·242" (500-dpi zoom).
  The parallel proofs of this number cite *258·242; possibly a misprint for *258·242. Kept.
- PDF 118, *259·122 Dem., lines 5-8: "A_W‘ṡ‘λ" is printed without the breve (500-dpi zoom),
  although by *259·02 the term meant is Ă_W‘ṡ‘λ, as the summary (PDF 116), *259·14 (1),
  *259·16, *259·17 and *259·21 (7) write it. Kept without the breve.
- PDF 119, *259·16, second line: "P ⫯ (Ă_W‘T) = (Ă_W‘T);Q", without the D‘ that the first and
  third lines have (P ⫯ D‘T). Kept.

## Judgments for the reviewer

- Dotted versus plain inclusion: read on zooms at each place. Between relations (S ⊂̇ T,
  M ⊂̇ S, A_W ⊂̇ A, W_A ⊂̇ ṡ‘W“..., T;Q ⊂̇ P, Q² ⊂̇ J, W‘T ⊂̇ T) the C has a point inside and is
  written `\mathrel{\dot{\subset}}`; between classes (λ ⊂ (A_W*A)‘Λ̇, D‘W_A ⊂ C‘P,
  D“λ ⊂ sect‘P, Ɑ‘W‘S ⊂ Ɑ‘T, ṡ“Cl‘... ⊂ ...) it is a plain C, `\subset`. The points are small;
  PDF 117-120.
- The hooks: P ⫯ D‘T (*259·16, PDF 119) and Q ⫯ β, P ⫯ α (*259·25, PDF 121) have barbs at top
  and foot (600-dpi zooms) and are `\fieldlim`; Ɑ ↾ (...) and D ↾ (...) in *259·17·171 (PDF 119)
  have a barb at the top only and are `\restriction`.
- PDF 119, *259·17 Dem., second line: the mark over the first A_W is short and worn; read as the
  breve printed over the second A_W of the same line.
- PDF 116: the arrow of ṡ‘(A_W)_*‘Λ̇ (twice) is printed over "(A_W)" only; written
  `\overleftarrow{(A_W)}_\ast`, where the arrow stands.
- PDF 116: "*259·2—·25" is printed with a long dash; written `<mdash/>` between two xrefs.
- PDF 120, *259·21 (6): the sign between the two classes is an upward arrow, written
  `\mathbin{\uparrow}`; the relative product is `\mathbin{|}`.
- The subscript of C‘P_ς, C‘Q_ς (PDF 120, 121) is written `\varsigma`, as star-254 writes P_ς.
- Λ with and without the point: Λ̇ (null relation) wherever the point is printed; the plain Λ in
  "D‘S ∩ D‘W‘S = Λ" and the like (PDF 118-119) has no point on the zooms.
- "S ≠ T" is printed with the old sign (= with an upright stroke); written `\neq`, as the
  neighbouring entries do.

## Faint marks (kept at their sensible reading, commented in the file)

Specks before the display W_A = ... Df (PDF 116); over the "=" of the W display, the e of
"explained" and the i of "essential" (PDF 117); under the B of B‘Cnv in *259·11 (PDF 117); over
the implication sign and a comma-like point after "(3)" in *259·122 Dem. (PDF 118); after "Cls"
in *259·14 and before S in its Dem. (PDF 118); in *259·16 Dem., *259·17 Dem., *259·171 and
*259·2 Dem. (PDF 119); beside "Dem." of *259·22 (PDF 120). The signature mark "8" at the foot of
PDF 119 is left out.

## Renumbered divisions

None.

## Conventions to add

- Relational inclusion (the C with a point inside) as `\mathrel{\dot{\subset}}` (already the use
  of star-258); the dotted product and sum of relations as `\mathbin{\dot{\cap}}`,
  `\mathbin{\dot{\cup}}`.
- The relative product's stroke as `\mathbin{|}`.
