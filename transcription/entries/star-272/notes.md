# Notes: *272. Similarity of position (star-272)

Printed pages 191-198, PDF 205-212. File `source/entries/star-272.ptx`.

## What was done

- Pass 1: read the eight pages with the OCR text beside them; wrote `manifest.md`. The entry
  starts with its heading on PDF 205 and ends at the foot of PDF 212. It shares no page with
  another entry.
- Pass 2: prose from the OCR, checked against zooms at 243-270 dpi. Every formula was read
  from those zooms, and doubtful signs (the hooks, a missing point, the breve of *272·332, the
  subscript of ≡ in *272·41) again at 433-600 dpi. Layout follows star-270: the summary is a
  titled `paragraphs`; each proposition is a display line beginning `\text{*272·N.}` with
  `xml:id="star-272-N"`; `Dem.` is an italic word followed by one display whose lines are
  `mrow`s, step numbers as `\tag{n}`; references in brackets and inside formulae are left as
  printed text, as elsewhere in the book.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted on each page against the images: PDF 205: 2; 206: 7 (5 in the summary, 2
  after the rule); 207: 11; 208: 12; 209: 11; 210: 5; 211: 8; 212: 8. (A Dem. that runs on
  to the next page is counted once, on the page where it starts.) The file has the same counts.
- No macros added; no figures; no footnotes.

## Cross-references

- Links made in prose: *272·18, ·2, ·21, ·212, ·34 (twice), ·42 (twice), ·51 and ·17 to their
  `star-272-*` ids; *273 (PDF 206) to the entry `star-273`.
- In the summary display "(*272·42)" (PDF 206) the reference is inside the formula, so it stays
  plain text.

## Kept as printed (checked on zooms)

- PDF 209, *272·3 Dem., last line: "Hp . xT_PQy . ⊃ xS_PQy". There is no point after ⊃
  (600 dpi).
- PDF 211, *272·41 Dem., lines [*72·243] and [*71·362]: "(T‘w) Px . ≡_z . w ∈ ꓷ‘T . wQy". The
  subscript is printed z (600 dpi), although the variable is w, and *272·4 prints ≡_w in the
  same step. Probably a misprint.
- PDF 211, *272·332: "T‘‘C‘P ⊂ ꓷ‘Q" has no breve on T (433 dpi). *272·331 and *272·34 print T̆.
- PDF 212, *272·43 Dem., third line: "⊢ . (2) .  ⊢ : Hp . ⊃ ." has no ⊃ before the second ⊢.
- PDF 207, *272·14 cites "[*272·111 . *40·18]", as printed (not *272·11).
- PDF 205-206: the definition and *272·01 end with "T⃗‘y", with a right arrow over T, as printed.

## Faint or damaged marks (kept at their sensible reading, with a comment in the file)

- PDF 211, *272·41: the P of "C‘P" is damaged (the OCR reads "C‘I'"). PDF 212, *272·43: the P of
  "ꓷ‘P" at the end of the first line is damaged too. Both read as P.
- Specks that are not part of the text: PDF 206 under the "=" of C‘P = D‘T_PQ; PDF 207 under the
  second ∩ of *272·15; PDF 209 under the ⊃ of *272·24 and between D‘T and ⋐ in *272·31; PDF 211
  under the P of p‘P⃗‘‘D‘T (*272·332); PDF 212 over the ⊢ of *272·51 (1) and in the last line of
  *272·43 Dem.

## Judgments for the reviewer

- Hooks (600 dpi): "(D‘T) ↿ T_PQ" (*272·16, ·161, ·17, PDF 206-208) and "C‘P ↿ T" (*272·161)
  have a barb at the top left, so they are `\mathbin{\upharpoonleft}` (domain limitation, as *250
  and *253 write it). "T ↾ C‘Q" (*272·161, PDF 208) has a barb at the top right only, so it is
  `\restriction`. "P ⫿ D‘T", "Q ⫿ ꓷ‘T", "T;Q ⫿ ꓷ‘T" have barbs at top and foot, so they are
  `\fieldlim`.
- The C with a point inside (T;Q ⋐ P, (D‘T)↿T_PQ ⋐ T, Q ⋐ J, S ⋐ T, T_PQ ⋐ S_PQ, ...) is
  `\mathrel{\dot{\subset}}`. The plain C is `\subset`.
- The cups in "x₁↓y₁ ∪̇ x₂↓y₂" (PDF 205), "T ∪̇ x↓y" and in *272·5 (1) (PDF 206, 212) have a point
  inside: `\mathbin{\dot{\cup}}`. The cups between classes in *272·111 and ·131 (PDF 207) have no
  point: `\cup`.
- "∃̇! Q" (PDF 206, 211) has a point over the ∃: `\dot{\exists}!`. "ι‘Λ̇" (*272·43) is the dotted Λ.
- In the left-pointing T_PQ‘x, the arrow stands over the T only: `\overleftarrow{T}_{PQ}`.
  T̆_PQ (*272·18, ·42) is `\breve{T}_{PQ}`.
- PDF 209, *272·221: "z, w ∈ D‘T" is printed on the line below, at the right, under the end of
  the formula. It is probably the subscript of the main ⊃, set below for want of room. It is
  kept where it is printed, as a second line after "[*272·22]".
- PDF 206: "P ⫿ D‘T ⋐ T;Q . T̆‘‘C‘P ⊂ C‘Q (*272·18)." starts a new line but is part of the
  sentence, so it is set inline, not as a display.
- "Q‘‘‘" (*272·11, ·111, ·14) uses the book's `\tdesc`. The substitution in *272·42 (2) is
  `\frac{\breve{T}, Q, P}{T, P, Q}`, as in the other entries.

## Conventions to add

- `\overleftarrow{T}_{PQ}` and `\breve{T}_{PQ}` for the arrowed and converse T_PQ (*272).

## Renumbered divisions

None.
