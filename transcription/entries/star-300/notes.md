# Notes: *300. Positive and negative integers, and numerical relations

Entry `star-300`, printed pages 235–243, PDF pages 249–257. The file is `source/entries/star-300.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext 249 257`) and every page image, and wrote `manifest.md`.
  The entry runs from the heading on PDF 249 to *300·572 at the foot of PDF 257. *301 begins on PDF 258.
- Pass 2: took the prose from the OCR and checked it against zooms. Read every formula from zooms at
  250–300 dpi, one zoom per block of propositions; the doubtful glyphs got closer zooms (the limiting signs,
  *300·25, the labels *300·181 and *300·57). Followed the layout of star-262/star-263: the summary is a
  `paragraphs`, each proposition or definition is a `paragraphs` titled with its printed number
  (id `star-300-` plus the digits after the point), proofs are `<em>Dem.</em>` followed by a display
  of one `mrow` per printed line, with `\tag{n}` for the steps (1), (2), …. References inside the formulae
  are plain text, as in the other entries.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays: the summary has 1 (PDF 249) + 4 (PDF 250) + 3 (PDF 251) displays, and the file has the
  same 8. Each of the 61 numbered items (3 definitions and 58 propositions) has its statement display, and each printed proof has a display.

## Signs (reviewer, please check)

- **Two limiting signs, told apart by shape.**
  - Stroke with a barb at the top and one at the foot, like "[": `\fieldlim` (limitation of the field, *36).
    It appears in *300·01 (PDF 249, 251), *300·16, ·17, ·18, ·181, ·232 (proof too), ·26, ·53, ·54.
  - Stroke with a single barb at the top: `\restriction`. It appears in `I ↾ C‘P` (PDF 250), `I ↾ C‘R`
    (*300·311, ·32, ·323, ·326, ·43, ·48, ·481, ·571), and in the proof of *300·2 (PDF 252):
    `{(+c 1) ↾ (+c 1)*‘0}po`.
- C with a dot inside (inclusion between relations): `\mathrel{\dot{\subset}}`, as star-250 has it.
  The plain heavy C is `\subset`.
- `∃` with a dot over it (PDF 251, 253, 254, 256, 257): `\dot{\exists}!`. The dotted cap is
  `\mathbin{\dot{\cap}}`, and the dotted minus in *300·313 is `\mathbin{\dot{-}}`.
- Intervals: `R(x ⊢⊣ y)` (*300·322, ·47, ·48) and `U(0 ⊢⊣ μ)` in the remark after *300·26 are `\ivlboth`.
  `Ŭ(0 ⊢ μ)` in *300·25 (PDF 253) has a bar on the left only and is `\ivlleft`.
- *300·25 (PDF 253): the arrow over the U of `U‘μ` (pointing left) has a dot under it, between the
  arrow and the U. I read it as `\overleftarrow{U}‘μ` with a speck. It is not a breve, because
  `NC induct ∩ ν̂(ν < μ)` is `ν̂(μUν)`.
- *300·18, ·181 (PDF 252): `2^μ` (superscript μ on 2), as printed in both.
- `t²‘α` and `t²‘σ` have a superscript 2. `t₀‘σ` has a subscript 0.
- The slanted `⩾`/`⩽` in *300·231, ·24 and ·48 are `\geqslant`/`\leqslant`. `<` and `>` are plain.
- The positions of the bracketed references in proof lines are only approximate (spacing with `\qquad`).

## Faint or broken marks, kept at their sensible reading (comments in the file)

- PDF 249: a speck after "Df" in *300·01.
- PDF 250: a speck in "played a"; a speck after "cardinal".
- PDF 251: a stray point after the label "*300·02.".
- PDF 252: the label *300·181 is printed with a broken first figure (it looks like "*800·181").
- PDF 253: in line (2) of *300·232 the minus before ι‘Λ is printed short, like a hyphen. Also a speck
  before ⊢ in *300·25, and a speck under the point after `R₀ = R` in *300·311.
- PDF 254: a malformed opening bracket of "(1)" in the last line of *300·322.
- PDF 255: the first proof line of *300·45 ends ". ,". Transcribed as the point alone.
- PDF 256: the ⊢ that opens the proof of *300·49 is broken (it looks like an arrow). Two specks before the
  last line of *300·47's proof.
- PDF 257: the label *300·57 is printed with a worn second figure (it looks like "*360·57").

## What looks wrong in the original

Nothing found that is a true misprint. "as was done with "N" in *123" (PDF 249) is printed so, while
*300·2 cites *263·02 for N. Kept as printed. It is probably not an error.

## References

- Within the entry: `xref text="custom"` to `star-300-…`.
- Other entries in the book: the definition of N, *263·02 → `star-263-02` (xref); *262·03 → `star-262-03`
  (xref); *262·211 → `<!-- XREF: star-262, *262·211 -->`; "Section B" → xref to `part-6-section-b`.
- Outside the book: *121, *121·02, *123, *126 (Volume II); Part I, Section D (Volume I). Each has an
  XREF comment saying it is not in this book.

## Renumbered divisions

None.

## Conventions to add

- The two limiting signs and how to tell them apart: the stroke with barbs at top and foot is `\fieldlim`,
  the stroke with one barb at the top is `\restriction` (both in *300).
- The dotted existence sign: `\dot{\exists}!`. The dotted cap: `\mathbin{\dot{\cap}}`. The dotted minus:
  `\mathbin{\dot{-}}`.
- The C with a dot inside (inclusion of relations): `\mathrel{\dot{\subset}}`. star-250 already uses it.
- Cardinal arithmetic: `+_{\mathrm{c}}`, `-_{\mathrm{c}}`, `\times_{\mathrm{c}}`, as star-263 has them.
- The substitution bracket `[*300·571 ξ,ν / η,μ]`: `\left[\text{…}\,\dfrac{\xi, \nu}{\eta, \mu}\right]`.

No macro was added to main.ptx.
