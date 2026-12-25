# Notes: *330. Elementary properties of vector-families (star-330)

PDF pages 364–373, printed pages 350–359. Source: `source/entries/star-330.ptx`.

## What was done

- Pass 1: read the job, the conventions, the survey, the skill's pitfalls and scans
  references, and the finished sibling chapters star-300, star-301 and star-310 for the house
  style (one `paragraphs` per printed number, printed number as title and `Original` comment,
  proof brackets kept as text, `\tag{n}` for numbered proof lines). Manifest in `manifest.md`.
- Pass 2: prose from `./scan pagetext`, checked against the page images; every formula
  read from zooms (300 dpi for each block, 600 dpi for breves, dots on Λ and ∃, the
  subscript c, and exponents). Page comments at each printed page. Running heads, page
  numbers and the signature mark "R. & W. III." (PDF 367) left out.
- Pass 3: `./scan validate` clean; every reference has its target.

Counts: 5 definitions, 62 propositions, each its own `paragraphs`; the summary repeats
*330·01–·05 as displays and lists eleven "most useful propositions" in one display of
twelve lines (*330·61 takes two lines, as printed).

## References

- `xref`: *330·1, ·21, ·22, ·23, ·32, ·4, ·43 (summary); Section B summary
  (`part-6-section-b`, "the summary of the present Section", PDF 364); *301·16 (`star-301-16`,
  PDF 373).
- Outside the book (comments): *208 (Volume II), *91·34 (Volume I), *121·352 (Volume II).
- No divisions renumbered.

## Looks wrong in the original (kept as printed, each confirmed on a 600-dpi zoom)

1. PDF 366, *330·22, Dem. line (1): the existence sign has a dot over it (∃̇!) although what
   follows, D‘(S|T) ∩ s‘ꓷ“κ, is a class (compare *330·21, line (1), undotted).
2. PDF 372, *330·7, Dem. line (2): the exponent reads "ρ + 1", with a gap and no subscript c
   after the plus sign (elsewhere ρ +_c 1). Written `\rho +\; 1`. A reviewer may decide that
   the c is a dropped sort and should be supplied.
3. PDF 373, *330·72, Dem.: lines (1) and (2) print the exponent σ on P and R
   (R^σ‘a, P^σ‘R^σ‘a, P̆^σ‘x, R̆^σ‘x), and the next line E! L^ρ‘x . E! M^σ‘x.
4. PDF 373, *330·73, Dem. line (2): the hypothesis is in x (Q‘P̆^{ρ−c1}‘x = P̆^{ρ−c1}‘Q‘x),
   the conclusion in y.

## Marks kept at their sensible reading (comments in the file)

Specks: after "of" in the summary (PDF 364); after "present" (PDF 364, like a comma, not
read as one); below the number *330·21 (PDF 366); below ⊢ in the last line of *330·32
(PDF 366); raised after "*330·4" (PDF 367); over κ in *330·561 and after "Dem." of *330·57,
over the dot after ⊢ in its line (4) (PDF 368); below *330·41 in the last line of *330·61
(PDF 368); over L in *330·622 Dem. and over R in *330·625 line (2) (PDF 370); below ⊢ in
*330·63 Dem. and after "Dem." of *330·642 (PDF 371); after the 2 of "(2)" in *330·72 Dem.,
over Q in *330·73 (PDF 373).

## Judgments for the reviewer

- PDF 364: the subscript of "+ μ" (twice) is printed like a small o; compared with
  "μ +_c ν" on PDF 249 it is the same glyph, so `+_{\mathrm{c}}`.
- PDF 364: the sign in "(+_c μ) ⫡ NC induct" has a barb at top and foot: `\fieldlim`
  ("with its field limited").
- PDF 364, 365: *330·01 is `\overleftarrow{\convdom}\desc\alpha` (arrow over the reversed D)
  and `\breve{\mathrm{D}}\pdesc\mathrm{Cl}\desc\alpha`.
- PDF 364: "P_po ⋐ J" and throughout (·562, ·563, ·62–·627): the C with a point inside is
  `\mathrel{\dot{\subset}}`, as in star-300 and star-301.
- PDF 366: "(D‘R) ↿ S" (*330·32) is `\upharpoonleft`, as star-307 writes κ ↿ R.
- PDF 367: *330·542 "sect‘ṡ‘κ": the s has a dot over it (600 dpi), `\dot{s}`.
- PDF 368: *330·562 "R;Q" is `\pmsemi`.
- Dots on Λ: Cl ex‘cr‘Λ in *330·15 is undotted, every ι‘ι‘Λ̇ and Λ̇ ∼∈ is dotted (600 dpi).
- Dotted ∃̇! read on each occurrence (e.g. *330·6, PDF 368, has a dot and a stray speck above).
- The heavy-looking M in *330·611 (PDF 369) is taken as ordinary italic M.
- The summary's list of useful propositions is one display (as printed, one block
  between the prose and the rule); the definitions inside the summary are displays with
  their numbers as text, as in star-310.

## Conventions to add

- Italic *FM* (the class of vector-families) is `\mathit{FM}`.
- The class of relations with given converse domain (arrow over the reversed D) is
  `\overleftarrow{\convdom}`; with breve, D̆ is `\breve{\mathrm{D}}`.
- The dotted s (ṡ‘κ, relational sum) is `\dot{s}`.
- κ_ι (*330·05) is `\kappa_\iota`; Cnv“κ is `\mathrm{Cnv}\pdesc\kappa`.

## Not done

HTML and PDF builds (left to the worker and reviewer, as the job says).
