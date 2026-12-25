# Notes: *253. Sectional relations of well-ordered series (star-253)

PDF pages 46-57 (printed 32-43). Transcribed into `source/entries/star-253.ptx`. No macro
added to `source/main.ptx`. `./scan validate`: clean, every reference has its target.
No HTML or PDF build was made (that is the worker's and the reviewer's job).

## What was done

- Pass 1: OCR of PDF 46-49 read beside the page images; each page looked at once whole;
  manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against zooms; every formula read from 256-dpi strips,
  with 450-600 dpi zooms for doubtful glyphs (dots on + and 1, the hook signs, the
  arrow letters, specks). Page comments at each printed page; two fall inside a display
  (PDF 48→49 in *253·12, PDF 47→48 in the summary).
- Markup follows *251 (and *250): each proposition a `paragraphs` with id
  `star-253-NNN` and the printed number as title; statement one `md`; "Dem." in `em`
  followed by the proof as one `md`, `\amp` at the start of each row, steps `\tag{n}`.
  Summary displays carry the number as `\text{*253·13.}\quad`. References in the prose
  are `xref`s (own entry, and *250·67 in star-250) or printed text with an XREF comment
  (*213, *121: Volume II; *261·38, *263: later chapters). References in the brackets of
  proofs are plain `\text{}`.
- Pass 3: `./scan validate` clean.

## Sign readings a reviewer should check

- **Two hook signs.** The sign in "P [ α" (printed like a bracket, with a barb at the top
  and at the foot) is written `\fieldlim`, as in the reviewed *250 (limitation of the
  field, *36); the upright hook with a barb at the top only (Nr ↾ C'P_s, *253·461;
  P-arrow ↾ convdom'P, *253·462; I ↾ convdom'P_1, *253·501; P_1 ↾ P'x, I ↾ P_*'x, P ↾ P_*'x
  in *253·522-53) is `\restriction`. Told apart at 600 dpi (PDF 54, 56). Note that the
  Section D summary (part-5-section-d.ptx, PDF 16) writes the sectional relation's terms
  with `\restriction`; by *250's rule they would be `\fieldlim`. Not my file: for the
  reviewer of that entry.
- The stroke with a barb at the top left before a relation ("(convdom'P_1) ↿ P", PDF 54;
  "P'x ↿ P̆_1", PDF 56) is `\mathbin{\upharpoonleft}`, as in *250·241.
- The turned semicolon (relative product with a function, P_1 ; P) is `\pmsemi`; the
  hairline relative-product sign is `\mathbin{|}`; ∪ with a point inside is
  `\mathbin{\dot{\cup}}`.
- The sum of relations Q ⧺ R (*253·4 etc.) is `\relsum`; Q +→ x is `\addterm`.
- The subscript of the sectional relation is `\varsigma` (as in part-5-section-d).

## Judgments for the reviewer (meaning)

- **PDF 54, *253·462, first clause**: printed "Nr · (P [) . P→ ↾ convdom'P ∈ 1→1", with only a
  faint tick after Nr and a point after the bracket. Read as two relative-product signs,
  `\mathrm{Nr} | (P \fieldlim) | \overrightarrow{P} \restriction \convdom\desc P`, since this
  fount prints | as a hairline that is broken elsewhere (*253·501, PDF 54). Please confirm.
- **PDF 51, *253·32**: the letter under the arrow is damaged (a blot at the foot of the
  stem); its shape is P, read P_s-arrow'R (as in *253·3).
- **PDF 54, *253·463, second clause**: "(P_s [ D'P )" is printed with a space and no
  subscript before ")"; kept as printed (D'P_s probably meant). Listed below as well.

## What looks wrong in the original (kept as printed)

- PDF 54, *253·463: "D'P )" without the subscript s (600-dpi zoom shows an empty space).
- PDF 50, *253·2 Dem., last line: "Nr'(P [ convdom'P) +̇ 1" with the 1 undotted, where
  the statement has 1̇. Same in *253·23 Dem. line (1): "Nr'Q +̇ 1". Both read at 600 dpi;
  could be a worn dot, kept undotted with a comment.

## Marks kept at their sensible reading (no question)

- PDF 46, summary *253·2: a small upright tick over the first P ("Ṗ"); speck. Same on
  PDF 50, in the prose after *253·21 ("Nr'Ṗ_s").
- PDF 46, *253·24 in the summary: "P ε.Ω"; speck.
- PDF 47: speck over "the" (the beginning). Summary *253·511: a point after "=" and a
  point over ∼; read as specks, since *253·511 itself (PDF 55) has neither.
- PDF 47, summary *253·573: the subscript 1 of the first P_1 broken.
- PDF 48: speck after "ordinals" (*253·574 prose); specks in *253·1 [*24·53] line and
  *253·11 Dem. (after a convdom'P; over "=").
- PDF 49, *253·13 Dem.: speck before "[*33·41"; *253·14 Dem.: speck under the reference.
- PDF 51, *253·32 reference: speck over the 1 of *253·13.
- PDF 52: speck over "*10·24·23"; specks in *253·402 Dem.
- PDF 53, *253·44 Dem.: specks under a bracket and after "(∃P, Q)".
- PDF 54, *253·5 Dem.: specks in the [*204·7] line and after "x" in the last line;
  *253·501: relative-product strokes broken in the first line, specks in the third.
- PDF 55: specks in the margin of *253·51 Dem.; over "min" in *253·52.
- PDF 56, *253·521: "∼ε.1"; *253·53: the last convdom'P damaged (P like Ψ).
- PDF 57, *253·571: "⊢.."; *253·573: specks.

## Conventions to add

- Two hook signs: `\fieldlim` for the bracket with barbs at top and foot (as *250 does),
  `\restriction` only for the upright hook with a top barb. conventions.md describes ↾ as
  "printed like a small ⌈ before a class" and could say so explicitly, since the
  bracket-shaped sign is the commoner one in Section D.
- `\mathrm{N}_0\mathrm{r}` for N₀r (*253·44, PDF 53).
- `\overleftarrow{P_*}` for the arrow over P_* (PDF 56); `\overrightarrow{P_1}`,
  `\overrightarrow{P_\varsigma}` with the arrow over the subscripted letter.
- Substitution in a proof step, "(2) R,P over Q,R": `\frac{R, P}{Q, R}` (PDF 51).

## Renumbered divisions

None.
