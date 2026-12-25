# Notes: star-273, *273. Rational series

Printed pages 199-206, PDF 213-220. The entry fills its pages: it begins at the heading on
PDF 213 and ends with the last line of PDF 220; star-274 begins on PDF 221.

## What was done

- Pass 1: read the OCR text (`./scan pagetext 213 220`) and every page image, and wrote
  `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/star-273.ptx`. The prose is from the
  OCR, checked line by line against zooms. All the mathematics is from zooms (256-300 dpi,
  433-600 dpi where a sign or a misprint was in doubt). The layout follows star-271: a titled
  `paragraphs` for the summary, then one `p` per proposition, with the printed number written by
  hand at the head of the first `mrow`, which carries the `xml:id` (`star-273-01` ...
  `star-273-43`). Each proof ("Dem.") is one `md`, one `mrow` per printed line, with the step
  numbers as `\tag{n}`. Every `mrow` of a proposition or proof begins with `\amp`, so that the
  lines are set flush left, as in star-259; continuation lines are indented with `\qquad`.
  Page comments mark printed pages 199-206.
- Pass 3: `./scan validate`: clean, and every reference has its target.
- Display count, page by page: PDF 213: 2 (the fractions, Σ 2^μ); PDF 214: 5 (R_lc ⥏ ...,
  T;R_cl ⥏ ..., T ∪̇ seq ..., W = ..., W_A ∈ 1→1 ...); PDF 215: 9 (x = min ..., x = seq ...,
  seq_S‘Ɑ‘T = ... (set after "We then have to prove" on the same line, with a wide space: taken as
  a display), T ⋐ U ..., the two cases, the two (∃z) lines, xPu ⊃ ..., P ⥏ D‘U = U;Q ...);
  PDF 216-220: every proposition and every proof line is a display, plus Ɑ‘T_RSPQ = C‘Q (PDF 218)
  and the four closing formulae (PDF 220). The file has the same counts.
- No macros were added to main.ptx. There are no figures or footnotes.

## References

- In the prose: *259 (twice) is an `xref` to `star-259`; *259·13, ·15, ·16, *263·47, *250·121
  are `xref`s to `star-259-13`, `-15`, `-16`, `star-263-47`, `star-250-121`.
- *272·51, *272·34, *272·43 and *272·2 (twice) (PDF 214-215) are written as printed with
  `<!-- XREF: star-272, ... -->`; star-272 is not yet transcribed.
- "the following number" (PDF 214) means *274; left as words.
- References inside the mathematics (the bracketed ones, and "Hp *273·2") are not linked, as in
  star-271.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 218, *273·28: "Hp *272·26"; *273·26 is meant (600 dpi).
- PDF 220, *273·34 Dem., first line: "Ɑ‘R_{SQP}‘U"; elsewhere R_{SPQ} (600 dpi).
- PDF 216, *273·22 Dem. line (2): "Ɑ ↾ (A_W*A) ∈ 1 → 1", without the "‘Λ̇" of the statement
  (600 dpi).
- PDF 217, *273·25: the conclusion is "D‘T_{PQ} = C‘P . Ɑ‘T_{PQ} = C‘Q" (T_{PQ}, not T_{RSPQ}).
  Perhaps intended; kept.
- PDF 215: "because xT_{PQ}y" ends without a full stop before "Hence".
- PDF 220, last line: "Tbus". At 600 dpi the second letter has a closed bowl like a b; it may be a
  damaged h. Kept as printed, with a comment. Reviewer: correct to "Thus" if you read a broken h.

## Faint or broken marks (kept at their sensible reading, each with a comment)

- PDF 213: "first" printed as "f.rst" (dot of the i displaced).
- PDF 214: an ink blot over the u of "sub-classes".
- PDF 218, *273·272: the 6 of "*273·26" is damaged and looks like a C.
- Specks that are not part of the text: after "rational series." (PDF 216); under the point of
  "273·1" (PDF 216); under "X ∈" in *273·21 (2); before ⊃ in *273·212; after "[*273·26]" in
  *273·27; under the 2 of "*273·2" in *273·271; before "(∃z)" in the second-case display
  (PDF 215); over the second 2 of "*272·2·42" in *273·32 (2); a damaged P in "zPu" of *273·32 (10).

## Judgments for the reviewer

- Field sign versus hook, read on each zoom: in "M_cl ⥏ (Cls induct − ι‘Λ)" (PDF 213),
  "R_lc ⥏", "T;R_cl ⥏" (PDF 214), "P ⥏ D‘W_A", "P ⥏ D‘U", "P ⥏ D‘T", "P ⥏ D‘Ă_W‘T",
  "P ⥏ D‘T_RSPQ" the sign has a barb at the top and at the foot: `\fieldlim`. In
  "D ↾ (A_W*A)‘Λ̇" (*273·212) and "Ɑ ↾ (A_W*A)..." (*273·22) it has a single barb at the top:
  `\restriction`.
- Relational inclusion (a C with a point inside: T ⋐ U, U_PQ ⋐ T_PQ, Q ⋐ J, T_RSPQ ⋐ W_A) is
  `\mathrel{\dot{\subset}}`; plain inclusion is `\subset`.
- "T ∪̇ seq_R‘D‘T ..." (PDF 214, *273·02): a cup with a point inside, `\mathbin{\dot{\cup}}`
  (600 dpi). "α ẋ η" (PDF 220): `\mathbin{\dot{\times}}`. "∃̇! P" (*273·25 (2)): `\dot{\exists}!`.
- Arrows: left arrows over T_PQ (min_S‘T←_PQ, written `\overleftarrow{T}_{PQ}`), U_PQ, R
  (p‘R←“D‘T) and (R_1)_* (*273·272 (6)); right arrows over T_PQ in min_R‘T→_PQ (PDF 215,
  *273·31, ·32), over S, R and (R_SPQ)_* (*273·03). Each read on a zoom.
- "(RS)_PQ = (R_SPQ)_*‘Λ̇" (*273·03): the arrow spans "(R_SPQ)"; written
  `\overrightarrow{(R_{SPQ})_*}`, as `\overrightarrow{(P_1)_*}` in earlier entries. The ancestral
  star as a subscript is `_*`; between A_W and A it is `\ast`, as in star-259.
- "R_lc" (first display, PDF 214) and "R_cl" (second display, and M_cl on PDF 213) are as printed;
  the two differ (last and first differences).
- "x ↓ ;Q" (PDF 220): `x \downarrow \pmsemi Q`.
- The fractions on PDF 213 are `\tfrac`; the four-dot ellipsis after 1/6 is `\ldots`.
- "≠" (x ≠ z, PDF 215) is printed as = crossed by a vertical stroke; written `\neq`.
- The bracketed references at line starts, "[*273·2.(*273·03)]" and the like, keep the printed
  point without spaces.

## Conventions to add

- An arrow over a suffixed relation covers the letter only, the suffix following it:
  `\mathrm{min}_S\desc\overleftarrow{T}_{PQ}\desc\mathrm{seq}_R\desc\mathrm{D}\desc T`.
- The cup with a point inside: `\mathbin{\dot{\cup}}` (as star-259).
- Subscripts "lc" and "cl" upright: `R_{\mathrm{lc}}`, `R_{\mathrm{cl}}`, `M_{\mathrm{cl}}`.

## Renumbered divisions

None.
