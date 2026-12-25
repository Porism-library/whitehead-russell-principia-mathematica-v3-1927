# Notes: *314. Real numbers as relations (PDF 350-352, printed 336-338)

## What was done

- Pass 1: read the three pages and their OCR; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-314.ptx`, laid out like star-310 and star-313 (one `paragraphs` for
  each printed number, titled with that number; the summary is a titled `paragraphs`). Prose comes from the OCR,
  checked line by line against the page. Every formula was read from 300-dpi zooms, and doubtful glyphs at
  600-1200 dpi. Page comments for pages 336, 337, 338.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Display count: PDF 350 has 4 displays (the *310·32 display, *314·01, and *314·13 and *314·14 together in one
`md` of two rows, since the page sets them as consecutive lines). PDF 351 has 14 propositions/definitions and
4 Dem. blocks. PDF 352 has 10 propositions and 2 Dem. blocks. All are in the file.

## Macro added (source/main.ptx)

- `\newcommand{\msign}{\mathord{\text{♂}}}`: the sign defined in *314·03 and used in *314·04·05·4·42·51. It is
  printed as the Mars sign (a ring with an arrow rising to the right; zoomed at 1000 dpi, PDF 351).
  **For the PDF build:** the book's `latex-image-preamble` maps ♀ to wasysym's `\female` with a
  `\newunicodechar` line. ♂ needs the same, `\newunicodechar{♂}{\male}`, if the main LaTeX font lacks the glyph. I
  was not allowed to change that part of main.ptx, so the worker or reviewer should add it.

## Conventions to add

- The sign of *314·03 (Mars sign ♂) is `\msign`.
- "smor" with a bar over it (correlator, *314·4) is `\mathrel{\overline{\mathrm{smor}}}`.
- The dotted cup (*314·03) is `\mathbin{\dot{\cup}}`, as star-272 already writes it.
- Sections of a function such as "(C'H_n −)" and "(C'H_n ∪)" are written as printed: `(C\desc H_n -)`, `(C\desc H_n \cup)`.

## Judgments for the reviewer

1. **PDF 350, summary, "The series of real numbers is now ṡ;Θ_g".** The subscript is a broken glyph: an arch
   whose right stroke runs below the line, with no closed bowl. Zoomed at 1200 dpi, it looks somewhat like an
   italic n. I read it as g, because the same sentence goes on "instead of Θ_g" and *314·42 (PDF 352) has
   ṡ;♂;Θ_g smor Θ_g. A reading of n (Θ_n, the negative real numbers) would change the mathematics, so
   please check it. A comment in the file records this.
2. **PDF 350, "In consequence".** The page prints "Ir", with the n broken (its right stroke is missing). Read as
   "In", with a comment.
3. **PDF 351, *314·22.** The first R has a broken bowl and looks like K. Read as R, with a comment.
4. **PDF 352, *314·28 Dem., third line.** The σ in "(ρ ×_a σ)" has its bowl open on the right and looks like c.
   Read as σ, with a comment.
5. **PDF 352, *314·28 Dem., first line.** "ρ, σ τ" is printed without the second comma. There is no mark
   there at 1000 dpi, so I kept it as printed. This is the one true misprint I found.
6. **Specks not transcribed:** over the D of "Dem." in *314·13 (PDF 351); under the line after ṡ'ν in that Dem.;
   after Λ̇ in (2) of *314·28 (PDF 352); under the X of "X +_r Y" in the last paragraph (PDF 352). Each has a
   comment in the file.
7. **The hook ↾.** It is printed in two shapes: like ⌈ in "ṡ ↾ C'Θ_g", *314·03 and *314·41, and like a bracket with a
   small hook in *314·2 "R ↾ Rel num" and *314·4 "(ς'H_g) ↾ (...)". Both are written `\restriction`,
   following the conventions and star-310, which writes "(ṡ'μ) ↾ Rel num" the same way.
8. **The subscripts of +_σ and ×_σ** in *314·04·05·5·51 and the last paragraph are read as σ (small,
   round, with a top stroke). The OCR has a comma there.
9. **Spacing in hints.** "[*312·51.*313·43]" in *314·22 is printed without spaces round the dot, and is kept that
   way.

## References

- `*310` in prose is an `xref` to `star-310`. `*217·43` in prose is in Volume II:
  `<!-- XREF: Volume II, *217·43, not in this book -->`.
- `*314·13·14` in the last paragraph is two `xref`s, to `star-314-13` and `star-314-14`.
- References inside the formulae (the hints in square brackets, including "[The proof is analogous to that of
  *310·32]") are kept as text, as in star-313.

## Renumbered divisions

None.
