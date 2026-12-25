# Notes: *256. The series of ordinals (star-256)

## What was done

- Pass 1: read PDF 87–94 (page images, OCR text), manifest in `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/star-256.ptx`, from the heading on
  PDF 87 to the foot of PDF 94 (*257 starts on PDF 95). Prose from the OCR checked against
  the image; all mathematics read from zooms (250 dpi strips, 500–800 dpi for single signs).
  Markup follows the finished neighbour star-254: summary as a titled `paragraphs`, each
  proposition a `paragraphs` titled with its printed number, Dem as `<em>Dem.</em>` and an
  aligned `md`, references inside formulae as plain `\text{*...}`.
- Page comments for printed pages 73–80 (PDF 87–94).
- Pass 3: `./scan validate` is clean; every reference has its target.

Display count checked per page: PDF 87: 3; PDF 88: 9; PDF 89: 5 in the summary plus *256·01,
·02, ·1 (+Dem); PDF 90–94: every proposition, every Dem, and the displays in the remarks
(Ω ∩ C̆“ν on PDF 91, N less N on PDF 94).

## Macro added to main.ptx

- `\lesseqdot` = `\mathrel{\underline{\lessdot}}`: the ordinal ≤, printed as a slanted ≤ with a
  point inside the angle (PDF 88, twice). The underline stands in for the slanted bar.

## Conventions to add

- **Ordinal less / greater** (*255, *256): printed as < (>) with a point inside the angle
  (PDF 87 line "the relation <", PDF 88). Written `\lessdot` / `\gtrdot`; the same sign with a
  bar below `\lesseqdot` (book macro). star-255, not yet transcribed, defines the sign and should
  use the same.
- **Relational sum** (dotted cup ⊍) `\mathbin{\dot{\cup}}`, distinct from the plain cup between
  classes; on PDF 88/89/92 the cups between relations are dotted, those between classes
  (ι‘1_s ∪ Ɑ‘M, ι‘0_r ∪ ι‘1_s) are not.
- **N₀O** written `\mathrm{N}_0\mathrm{O}` (by analogy with the existing `\mathrm{N}_0\mathrm{r}`).
- **Arrow over a subscripted relation** (M→ over M_*): `\overrightarrow{M_*}` (arrow spans the
  subscript in print).
- ↑ in (ι‘1_s) ↑ Ɑ‘M and t₀‘λ ↑ t₀‘λ: `\uparrow`; ←+ (*161): `\addtermleft`; + over ↑ (*160):
  `\relsum`; +→ (*161): `\addterm`.

## Renumbered divisions

None.

## What looks wrong in the original (kept as printed)

- PDF 92, *256·413: "N = 0_r ↓ 1_s ∪̇ 0_r ↓ 2_r ∪̇ 1_r ↓ 2_r": the third couple has 1_r, though
  1_s is expected; zoomed at 600 dpi, the subscript is clearly r (the 1_s earlier on the
  line has a clear s).

## Specks and marks read at their sensible reading (comment in the source each time)

- PDF 88, (A): a point above the = of "α = β". Read as a plain =, since points of the same
  kind stand over = signs where only = makes sense (PDF 91 *256·204 Dem; PDF 93 *256·44 Dem (3),
  and a mark over ≡ in (1)). **Reviewer may check**: if the point in (A) is taken as printed,
  the sign would be ≐; the transcription has =.
- PDF 89: "i.e. Ṅ ⊏ t‘t‘P": a point stands over the N. No dotted N occurs anywhere else; read
  as N. **Reviewer may check.**
- PDF 90, *256·2 Dem (1): the point after *256·101 has a second point above it (looks like ⁚);
  read as a single point. A mark under the last D‘P_s of the statement.
- PDF 90, *256·201: a point over ⊃; read as ⊃.
- PDF 91, *256·202: the N of the second Nr is broken. *256·22 Dem: comma-like mark before Nr.
- PDF 92, *256·43: Ω broken at the page foot.
- PDF 93, *256·53 Dem: the point after ⊃ in the second line printed low.
- PDF 94, *256·56: speck before "Dem."; a point inside the ⊏ after N in the second line.
- PDF 88: a mark after "since"; PDF 89: a speck before "*256·56" in the summary; PDF 88:
  the bracket after "Dft [*256" is broken.

## Other judgments

- The ⊏-like sign with barbs at top and foot (P_s ⊏ D‘P_s, M ⊏ M‘..., N ⊏ t‘N₀r‘P, N ⊏ λ) is
  `\fieldlim`; the hook with a barb at the top only (N₀r ↾ D‘P_s) is `\restriction`. Compared on
  a 300-dpi zoom of PDF 87 where both stand on one line.
- "⊢ : N ∈ Ω − ι‘Λ̇" (*256·43): two points after ⊢ as printed.
- The footnote's volume number "xi" is printed in small capitals; written as plain "xi"
  (`sc` is not allowed in a footnote here).
- The footnote's article title is `<q>`, the journal `<pubtitle>`.
- "reductio ad absurdum" (PDF 88) is printed roman, so not `<em>`.
- References to *255 propositions are `<!-- XREF: star-255, *255·nn -->` (star-255 not yet
  transcribed); *253·22 and *254·4 are xrefs (their targets exist); *153 and *65·12 are
  marked as outside this book (Volumes II and I).
