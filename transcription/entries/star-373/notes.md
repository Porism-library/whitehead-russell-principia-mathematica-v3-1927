# Notes: *373. Submultiples of identity (star-373)

PDF pages 489–498, printed pages 475–484.

## What was done

- Read the job, the conventions, the skill (SKILL.md, scans.md, pitfalls.md), and the finished
  chapter star-370 for the book's markup of propositions (each a `paragraphs` titled with its
  printed number, `<em>Dem.</em>`, proof lines in one `md` with `\tag{n}` for the line
  numbers, hints in `[\text{...}]`).
- Pass 1: manifest.md (58 numbered items, the summary, no figures, no bibliography).
- Pass 2: the whole entry in `source/entries/star-373.ptx`, prose from the OCR checked against
  the page image, every formula read from zooms (243 dpi for each block, 450–900 dpi for every
  doubtful glyph). Page comments for printed pages 475–484.
- Pass 3: `./scan validate` is clean, and every reference has a target.
- No macro added to main.ptx. No figure.

## Displays

Every formula the page sets on its own line is an `md`. Summary: 3 displays on PDF 489, 4 on
PDF 490. Each proposition, with its proof, is one or two `md`s. The proof of *373·24 crosses from
PDF 492 to 493, *373·44 from 494 to 495. The page comment sits between the `mrow`s at the
page turn.

## References

- To propositions of this entry: `xref` with `text="custom"` and the printed number. Where the
  page runs several numbers together (*373·14·13, *373·21·22·23, *373·63·64, *373·2·21), one
  xref for each number, the later ones printed as "·13" and so on.
- *372·28 in the prose of the summary (PDF 491): written as printed with
  `<!-- XREF: star-372, *372·28 -->` (star-372 is not transcribed yet).
- References inside formulae (proof hints, "Hp *373·521") are kept as text in `\text{}`, as in
  star-370.

## Readings a reviewer should check

1. **PDF 492, *373·2, exponents.** The print does not clearly separate 2^ν+1 from 2^(ν+1). On a
   zoom the enunciation clearly has S^(2^ν+1) = P and S^(2^(ν+1)) = Q (the "+1" of the second is
   raised to the level of ν). Elsewhere in the proposition the two levels look the same; they are
   read as the proof needs (P^(2^ν) = K_κ by *373·1): conclusion Q^(2^ν+1) = I_κ; (1)
   Q^(2^ν+1) = P^(2^(ν+1)) = I_κ; P^(2^ν+1) in the lines of (2); Q = (S^(2^ν+1))^2 | S̆^2 in the
   line before (3). Recorded in a comment there.
2. **PDF 493, *373·31, UNREADABLE.** The term before "= R^ν = I_κ" is broken (fragments only).
   Supplied as R^μ, which *373·3 (cited) and the conclusion ~(μ Prm ν) force. The UNREADABLE
   comment is kept.
3. **PDF 495 and 496, subscripts of × and −.** Printed small and closed, like an o. Read as the c
   of cardinal multiplication and subtraction (`\times_{\mathrm{c}}`, `-_{\mathrm{c}}`), as in
   *373·02 (PDF 491), where the c is clear. Places: *373·441 (ξ ×c 1, ξ ×c β), *373·451
   (D‘×c γ^α twice), *373·5 (R^(ρ −c σ)), *373·521 (R^(ν −c 1)).
4. **PDF 491, *373·141.** The sign between M̆_2κ and (M→_2κ)_* is a small ⌈-shaped hook with its
   barb at the top right; read as `\restriction`, which the conventions name for that shape.
5. **PDF 491, *373·12, ·13.** The C with a dot inside is `\mathrel{\dot{\subset}}`, as in
   star-370 (*370·11).
6. **PDF 495, *373·441.** The letter in "ρ = ξϖ . δ = ηϖ" has the curly pi shape; written `\varpi`.

## Looks wrong in the original (kept as printed)

- PDF 491, *373·16: the second ⊃ of the enunciation has the subscript μ, though the variable it
  binds is ρ (zoomed at 600 dpi: the print has μ).

## Faint or broken marks kept at their sensible reading (no question raised)

- PDF 491, *373·15 (2), and PDF 498, *373·62 (second and fifth lines of the proof): the subscript
  ∂ of κ is broken, like a small o with a mark over it; read as ∂.
- PDF 492, *373·24 (1): the C of "NC ind" is printed like an O; read as NC ind.
- PDF 492, *373·24 (3): the full stop before "(3)" is heavy, like a bullet; read as a full stop.
- PDF 494, *373·42 (1): the subscript of the last I is broken, like an r; read as κ.
- PDF 494, *373·44 (7): the dot after "ξ Prm η" is printed low, like a comma; read as a full stop.
- PDF 495, *373·45: the 0 of the hint [*370·33] before R^βτ is broken.
- PDF 492, *373·2: the S^(2^ν+1) of the third line of (2) is faint and broken.
- Specks not transcribed (each noted in a comment): a dot in the margin of the display on PDF
  489, under the ⊢ of *373·46 (PDF 490), before (2) of *373·16 (PDF 491), before the hint of
  *373·404 (PDF 493); specks on PDF 490 (after "is"), 492 (under the 2 of *373·21, over the κ of
  *373·22), 493 ((1) of *373·3; under *373·33's hint), 494 (*373·42, *373·44), 495 (*373·441,
  Hp of *373·451), 496 (*373·46, *373·5, *373·521), 497 (*373·531, *373·56), 498 (*373·62, ·63).
- Signature mark "R. & W. III." at the foot of PDF 495: not transcribed.

## Choices made (conventions to add)

- "Dft [*373—5]" (*373·01, ·03): the range note keeps the printed long dash inside `\text{}`.
- Cardinal subtraction is `-_{\mathrm{c}}` (as most of the book already writes it).
- `\mathrm{max}\,(W_\kappa)\desc` for "max (W_κ)‘", following star-250's `\mathrm{max}`.

## Renumbered divisions

None.

## Effort

One session: pass 1 and 2 together page by page (about 60 zooms), validation once, clean.
