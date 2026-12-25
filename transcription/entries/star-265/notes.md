# Notes: *265. The series of alephs (star-265)

Printed pages 169-178, PDF 183-192.  The entry runs from the chapter heading at the head of PDF 183 to
the end of PDF 192 (the next entry, Section F, begins on PDF 193).

## What was done

- Pass 1: read every page image with the OCR text beside it.  Manifest written
  (`manifest.md`).
- Pass 2: the summary prose comes from the OCR, checked against the page images.  Every formula was
  read from zooms at 270–300 dpi, and every doubtful sign at 600 dpi.  The markup follows star-263
  and star-256: a `paragraphs` "Summary of *265", then one `p` per proposition.  Each proposition's
  printed number is written by hand (`\text{*265·xx.}`) on the first `mrow`, which carries the
  `xml:id` `star-265-xx`.  The "Dem." lines are displays, with the step labels (1), (2), … as
  `\tag{n}` and the bracketed references as printed, not linked.  Prose references to *265·xx are
  `xref`s with `text="custom"`.  References to whole chapters (*254, *256, *262) are `xref`s to those
  entries.  *254·401 has an XREF comment to star-254, and *152·71 and *113·32 are marked as being in
  Volume II.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Signs (each read on a zoom)

- `\fieldlim`: the bracket-like sign with a barb at the top and at the foot (600 dpi, PDF 186,
  *265·13).  It is used wherever this sign appears: N = M ⌈ {…}, M ⌈ M→‘α, P ⌈ ꓷ‘P, less ⌈ C̆“Cl‘α,
  P ⌈ P→‘x, P ⌈ P(x⊢y), and so on.  This matches star-256's reading of the same sign.
- `\restriction`: the upright stroke with a barb at the top only, in R = S ↾ S←*‘B‘Q (*265·45, PDF
  190, 600 dpi) and S = R ↾ R←*‘B‘Q (*265·5, PDF 191).
- `\lessdot` (<·): the summary (PDF 183), *265·05 and *265·3.  `\lesseqdot`: the slanted ≤ with a
  point, in *265·44 (PDF 189, 600 dpi).
- `\geqslant`: *265·31 (PDF 187, 600 dpi).  *265·34 has a plain `>`.
- `\dot{+}` (ordinal sum): *265·36, ·361, ·44 (600 dpi; the dot shows on every one).  `+_{\mathrm{c}}`
  is the cardinal sum.
- `\mathrel{\dot{\subset}}` (C with a point inside): *265·431, ·441, ·45, ·5 (600 dpi on PDF 189).
- `\ivlleft` for the interval P(x ⊢ y) (PDF 189-191).
- The ≠ printed as a slashed equals sign (ǂ) is `\neq`: *265·32, and the proof of *265·4.
- `P_{\ast}` is P with an asterisk subscript.  The arrows sit over the letter only:
  `\overleftarrow{P}_{\ast}`, `\overleftarrow{P}_{\mathrm{fn}}`.  `N_\varsigma`, `P_\varsigma` are the
  final-sigma subscript, as in star-256.
- `\nabla` for the derivative sign ∇ in *265·54, ·55.

## Looks wrong in the original (kept as printed)

- PDF 183: no full stop after "series of ℵ0 terms" before "For notational convenience" (600 dpi
  zoom: nothing printed).
- PDF 190, proof of *265·44: "α = Nr‘P ⌈ (x ⊢ y)", with no P before the interval (compare the
  line above, "Nr‘P ⌈ P(x ⊢ y)").
- PDF 190, proof of *265·45: step (4) has P“C‘R = P“C‘Q, while the proposition asserts
  P“C‘R_po = P“C‘Q.
- PDF 191-192, *265·5 (3), (5) and the Transp line: Q←*‘x ⊂ P→*‘x.  The arrow over P points right
  each time, as printed.
- PDF 186 vs 187, proof of *265·26: step (2) has N0r“(ℵ0)r, while (5) and (6) have Nr“(ℵ0)r.  Both
  are as printed.

## Faint or broken marks (kept at the sensible reading, with a comment in the source)

- PDF 183: "..e." and "thar" in the last line.  These are a broken i and a broken n: read as
  "i.e." and "than".
- PDF 186: a raised point after the last N of *265·21: a speck, not transcribed.  The Ω of
  "Ω fin" in *265·22 has a damaged foot.
- PDF 187: the converse C̆ in the last line of the proof of *265·26 is broken and looks like Ŭ.
- PDF 188: in *265·35 (2) the assertion sign is broken and looks like "+".  The "Dem." of *265·36 is
  printed with a broken D ("Γem.").  The inclusion sign in *265·4 has a stray mark under it.
- PDF 191: the label is printed "*265·46:", read as "*265·46.".  In *265·48 the point after the
  last ⊃ is broken.
- Specks and stray marks (PDF 183 after ω1, under ω1 in *265·27; PDF 184 after "number." and
  above "Df,"; PDF 185 before "Df" of *265·01; PDF 187 under ⊃) are not transcribed.

## Judgments for the reviewer

- PDF 185: the footnote prints the paper's title in italic and the journal's name in roman.
  Following the standing rule, both are `pubtitle`.
- PDF 187: in the proof of *265·28, "t‘t³‘x" and "t^{11}‘t_{00}‘t³‘x" are read as the superscript
  3, followed by the inverted comma (600 dpi).
- PDF 185: *265·1 sets its bracket "[(*265·01)]" on a second line, and it is kept there.
- Alignment in the proofs is approximate (`\amp` placed before the ⊃ or = that continues a chain).

## Renumbered divisions

None.

## Conventions to add

- The bracket-like sign with barbs at top and foot that appears before a class or a relation
  (M ⌈ M→‘α, P ⌈ P(x⊢y)) is `\fieldlim`.  The sign with a barb at the top only is `\restriction`.
  Star-256 already reads them so; the conventions file's "↾ … printed like a small ⌈" entry could
  say which is which.
- The slashed equals sign (ǂ) is `\neq`.
- `P_{\ast}` (asterisk subscript, *121/*205) with the arrow over the letter only:
  `\overleftarrow{P}_{\ast}`.
