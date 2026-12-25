# Notes: *258. Zermelo's theorem (star-258)

## What was done

- Read job.yml, conventions.md, the skill (SKILL.md, scans.md, pitfalls.md), and star-256 /
  part-5-section-d as models for the layout of propositions and for the book's notation.
- Pass 1: manifest.md for PDF 110–115.
- Pass 2: source/entries/star-258.ptx. Prose from `./scan pagetext`, checked line by line
  against zooms; every formula read from zooms (256 dpi for each block; 600–1200 dpi
  for doubtful glyphs). Page comments for printed pp. 96–101.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Display count per page checked against the scan: PDF 110: 3 displays (the first has two
  lines); PDF 111: 3 summary displays + *258·1 with its Dem.; PDF 112–115: every proposition
  and every Dem. is a display. Nothing is missing.

## Structure

- The summary is a `paragraphs` (star-258-summary). Each proposition is a `paragraphs`
  titled with its printed number. This follows star-256.
- Proofs: "*Dem.*" is an `em` word followed by a display with `\amp`-aligned rows, and proof
  lines are tagged `\tag{n}` as in star-256. References inside formulae and brackets are
  kept as plain text. References in prose are `xref`s: in this entry (*258·1, ·11, ·101, ·111,
  ·12, ·14, ·21, ·22, ·301, ·32), to star-250-51, to star-255-73, and to the whole of star-257.
  *257·27 and *257·34 have XREF comments, because star-257 is not transcribed yet. *88·33 is
  Volume I.
- In "(*258·13·131)" inside the lt/tl display, the reference stays as text in the formula.

## Judgments for the reviewer

1. **Q_{Rα} subscript (PDF 110, 112, 113).** The small subscript after R looks like an
   italic *a* with a hooked top. But the subscript of ⊃_α in *258·1 Dem. (PDF 111, line 1),
   which has to be α because it is the bound variable, has exactly the same shape at
   1200 dpi. So it is read as α everywhere (`Q_{R\alpha}`).
2. **Minus with a point (PDF 113, *258·3, "α − ι‘S‘α"; PDF 114, *258·321, "β − ι‘S‘β").**
   Each minus has a small point near its right end: below it on PDF 113, above it on
   PDF 114. A dotted minus (−̇) is relational difference, but the terms here are classes.
   The points are off-centre and placed differently each time, so they are read as specks
   and the minus is the plain one. This could change the sign, so a reviewer should look.
3. **Hooks (PDF 113, 114).** Barb at top only (`\restriction`): s ↾, p ↾ (lt/tl), S ↾ C‘Q
   in *258·3 (3), and min_P ↾ Cl ex‘μ. Barb at top and foot (`\fieldlim`): R ⫿ C‘Q_{Rμ} in
   *258·3, and Q_{Rμ} ⫿ (−ι‘Λ) in *258·3 and *258·31. The pair in *258·3 Dem. (PDF 113) was compared at 800 dpi;
   the others were read at 256 dpi, where they have the same shapes.
4. **C‘R in the summary (PDF 110, last lines): "max_Q‘{C‘R ∩ (R∗Q)‘x}".** At 600 dpi it
   is the italic field-C with a speck over the inverted comma, so C (field) is kept. The
   sense might suggest ꓷ, but the page prints C.
5. **"maximum or" (PDF 110).** The r is worn and looks like "oı"; read as "or".
6. **Two points after (5)** in the last line of *258·301 Dem. (PDF 114): kept as printed,
   with a comment.
7. `\overleftarrow{\in}\desc x` renders the ε with a left arrow over it in *258·301.
   `\mathrel{\mathrm{max}_Q}` and `\mathrel{\mathrm{min}_P}` are used where max/min is a
   relation between two terms (γ max_Q κ, S‘α min_P α).
8. The breve over the second Q in *258·14 (PDF 112) was read on the page image; the zoom
   cut the top of the line off.

## Looks wrong in the original (kept as printed; each confirmed at 600 dpi)

- PDF 111, summary: "We have the e a class μ".
- PDF 111, summary: "because μ ∈ C‘Q_{Rx}", where the passage elsewhere has Q_{Rμ}.
- PDF 113, *258·24 Dem. (5): "β ∈ (R∗Q)‘x", where the other lines have α.
- PDF 114, *258·301 Dem.: ". ." after (5).

## Faint marks (kept at their sensible reading, each with a comment)

These specks are not part of the text: over the d of "connected" (PDF 110); before p‘κ and
over the comma after C‘Q_{Rμ} (PDF 111); in the right margin of *258·201 (PDF 112) and of
*258·32 (PDF 114); over the Q of lt_Q and under ε in *258·22 Dem. (PDF 113). The l of lt in
*258·21 (1) is broken on the page.

## Renumbered divisions

None.

## Conventions to add

- The transfinite ancestral of *257, printed R∗Q: `(R \ast Q)`.
- The relational inclusion sign (C with a point inside): `\mathrel{\dot{\subset}}`, as star-256 already does.
- In subscripts this fount's α looks like an italic a (compare the subscript of ⊃_α, PDF 111).
- `\mathrm{lt}_Q`, `\mathrm{tl}_Q`, `\mathrm{limax}`, `\mathrm{max}_Q`, `\mathrm{seq}_Q`, `\mathrm{prec}_Q`.
