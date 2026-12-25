# Notes: *303. Ratios (star-303)

## What was done

- Pass 1: read PDF 274–291 against the OCR (`./scan pagetext`); manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-303.ptx` from the heading on PDF 274 to the end of
  PDF 291 (the next entry, *304, begins on PDF 292). Prose from the OCR checked line by
  line against zooms; every formula read from zooms (260–600 dpi). Layout follows star-302:
  the summary is one titled `paragraphs`; each definition and proposition is a `paragraphs`
  titled with its printed number, with `<!-- Original: ... -->`; proofs are `<em>Dem.</em>`
  and a multi-line `md`, step labels as `\tag{n}`; references inside proof brackets kept as
  text; references in prose are `xref`s (to *300, *301, *302, *262 and to this entry).
  Page comments at each printed page.
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays counted page by page against the scan (PDF 274: 1, 275: 1, 276: 5, 277: 6, 278: 7,
  279: 9 including the three repeated definitions; on PDF 280–291 every numbered item and
  every proof is a display).
- No macros added to `main.ptx`; no figures.

## References outside the book

- *121 (footnote, PDF 275): `<!-- XREF: Volume II, *121, not in this book -->`.
- *65·13 (PDF 282): `<!-- XREF: Volume I, *65·13, not in this book -->`.
- References in proof brackets (*13·12, *63·18, *64·51·55, *117·32, *121·26 …) are text,
  as in star-302.

## Kept as printed (checked on zooms; possibly misprints)

- PDF 278 (summary, p. 264): "R^η = Λ" — the Λ has no dot (600 dpi); elsewhere the null
  relation is Λ̇ (e.g. *303·51 (2), PDF 289).
- PDF 283, *303·3 Dem (1): "ρ ×_c σ ∈ C‘U ∩ t³‘R" although the proposition is about P.
- PDF 285, *303·34 Dem: (1) has "R = P_1 . S = Q_1", the next step "S = P_1 . R = Q_1".
- PDF 289, *303·5 Dem (2): ends "ι‘B‘P ∪ ι‘B‘Q" where the enunciation has "ι‘B‘P̆".
- PDF 284: "In order to the existence of (μ/ν) ⥏ Rel num …" (a word seems missing).
- PDF 286, *303·37 Dem: "ρ, σ ∈ ꓷ‘U" without the subscript λ.
- PDF 279/291, *303·76: "t_{11}‘ρ" with ρ, though the variables are X, Y.
- PDF 281, *303·18: "μ, ν ∈ D‘U ⥏ t³‘R" without brackets.
- PDF 282, *303·25 Dem: "C‘U ⥏ t³‘R" without the brackets of the enunciation's
  "C‘(U ⥏ t³‘R)".

## Faint or broken marks read at their sensible reading (comments in the file)

- PDF 274: specks over x in "xR^ν y" and over the R of "R^σ"; "mast" for "mass" (speck).
- PDF 275: worn subscript 2 in m_2, M_2.
- PDF 276: speck on the "=" of *303·03 (summary); plain "=" on PDF 279.
- PDF 277: the 0 of "ρ ≠ 0" broken (looks like "υ").
- PDF 280, *303·1: the colon after ⊢ printed like a broken colon; read ":".
  Same in *303·66 (1), PDF 290.
- PDF 284, *303·32 (1): a doubled low point "..", read as one point.
- PDF 286, *303·38: a broken point between the two negations, read "." (as in the summary).
- PDF 286, *303·39: "*300 18" with no visible point; read *300·18.

## Judgments a reviewer should check

1. **Two hook signs** (PDF 277, both in one sentence): the hook with barbs at top and foot
   ("(ρ/σ) ⥏ t‘R", "U ⥏ t³‘R", "X ⥏ Rel num") is `\fieldlim`, as star-300/301 write
   "U ⥏ t³‘R"; the hook with a top barb only ("I ↾ C‘S", "0_q ↾ (Rel num ∩ t_00‘λ)",
   "(0/σ) ↾ Rel num") is `\restriction`. The conventions file says "the hook ↾ (printed like
   a small ⌈ before a class) is limitation of the converse domain"; the glyph here that looks
   like ⌈ with a lower barb is read as ⥏. A reviewer should confirm against star-300/301.
2. **Domain limitation** "Rel num id ↿ ∞_q" (*303·621, PDF 289) and "(Rel num ∩ t_00‘λ) ↿ ∞_q"
   (*303·631, PDF 290): `\upharpoonleft`, as used elsewhere in the book.
3. **PDF 282, *303·253**: superscript of "t²‘λ" small and worn; read 2 (could be taken for 3).
   2 agrees with *303·252 (t²‘C‘R).
4. **PDF 282, display after "abbreviation for"**: the page sets the formula on its own line
   between quotation marks; kept as a display with “ ” as `\text{}` inside the math (a `q`
   element cannot hold an `md`).
5. **PDF 287**: the paragraph "Thus when α/β is used as a typically indefinite symbol …"
   (between *303·391 and *303·392) is placed as a closing `p` of *303·391's block.
6. **PDF 285, *303·341 Dem (6)**: the substitution "[(2).(3). ξ,η,ρ,σ / ρ,σ,ξ,η]" is a
   `\frac` inside `\left[ … \right]`.
7. **Term-adding arrows** in *303·5 (2), (3) (PDF 289): "B‘P ←+ S +→ B‘P̆" as
   `\addtermleft`, `\addterm` (zoom at 600 dpi).
8. "Section C" (PDF 276) is left as text (Section C of Part VI, another part of the book).

## Renumbered divisions

None.

## Conventions to add

- Ratio as a relation between relations: `R\,(\mu/\nu)\,S`; zero and infinite ratios
  `0_q`, `\infty_q`; classes `\mathrm{Rat}`, `\mathrm{Rat\,def}`.
- Cardinal subtraction `\sigma -_{\mathrm{c}} 1` (PDF 288), matching `+_{\mathrm{c}}`.
- Types `t_{00}\desc\lambda`, `t_{11}\desc\mu` (double subscripts as printed).
- The two hooks distinguished as in judgment 1.
