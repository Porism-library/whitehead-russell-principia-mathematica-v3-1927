# Notes: *275. Continuous series (star-275)

PDF pages 232–234 (printed 218–220). From the heading "*275. CONTINUOUS SERIES." at the top of
PDF 232 to *275·33 at the foot of PDF 234; *276 begins on PDF 235.

## What was done

- Pass 1: manifest written (`manifest.md`).
- Pass 2: `source/entries/star-275.ptx`. Prose from `./scan pagetext`, checked against the page
  images; every formula read from zooms at 250–600 dpi. The layout follows star-273 and
  star-271: the summary is a titled `paragraphs` (`star-275-summary`); each proposition is
  a display whose first `mrow` carries the printed number written by hand and the `xml:id`
  (`star-275-01`, `star-275-1`, ... `star-275-33`); proofs ("*Dem.*") are displays with
  `\tag{n}` for the printed step numbers. References inside the mathematics are not linked
  (as in the neighbouring entries); references in the prose are `xref`s with `text="custom"`.
- The anticipatory statements of *275·21, *275·32 and *275·33 in the summary (PDF 232) are
  displays with no `xml:id`; the ids are on the numbered propositions on PDF 234.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Display count: PDF 232: 3; PDF 233: 10 (7 propositions, 3 proofs); PDF 234: 14 (9
  propositions, 5 proofs). The file has the same.
- No new macros, no figures.

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 232, summary: "the next type (275·22)" is printed without the star; linked to
  `star-275-22` with the printed text.
- PDF 234, proof of *275·22, last line: "∃! θ ∩ t¹¹‘x" where the statement has "t¹¹‘α"
  (600 dpi zoom).
- PDF 234, proof of *275·22: line 2 has "C‘P ∈ t‘α" where the lines around it have "⊂";
  confirmed on the zoom, and it may be intended (*63·371); kept.

## Faint or damaged marks (sensible reading, with a comment in the file)

- PDF 233, *275·2: the second "C‘P" of the statement has a blot over its inverted comma;
  read C‘P, as in line (3) of the proof.
- PDF 233, *275·13: a speck between R and ε in "R ε η"; specks in the proof by "[*275·1]"
  and over the ⊢ of line (2).
- PDF 234: specks after P in *275·21, over the ε in *275·31 ("P ε θ"), a hairline over ℵ₀ in
  the proof of *275·25. PDF 232: speck over the s of "sense", under the l of "rational".

## Judgments for the reviewer

- PDF 233, *275·01: a breve is printed over "med" (the converse of med): `\breve{\mathrm{med}}\pdesc\aleph_0`.
- "med" as a relation between terms ("α med P") is `\mathrel{\mathrm{med}}` as in star-271;
  "med‘P" with an arrow over med is `\overrightarrow{\mathrm{med}}\desc P`.
- The limitation sign in "P ⥏ α", "P ⥏ β" (PDF 232–234) is `\fieldlim`, as in star-271.
- Relational inclusion "R ⋐ P" (a C with a point inside; PDF 233, 234) is `\mathrel{\dot{\subset}}`, as in star-273.
- Superscripts and subscripts of t read at 600 dpi (PDF 234): t₀₀‘α, t₀‘α, t‘α, t¹¹‘α,
  t²²‘x, t⁴⁴‘x, t²‘x, t²²‘t²‘x.
- "*275·12": "∃! α ∩ P(x − y)" written `P(x - y)` as printed.
- Horizontal placement of continuation lines in proofs is approximated with `\qquad`.

## Renumbered divisions

None.

## Conventions to add

None (all choices follow conventions.md and the neighbouring entries star-271, star-273).

## References to other entries

All prose references resolve to existing ids: star-271-31, star-271-39, star-273-4, and
this entry's own star-275-13, -21, -22, -25. References in brackets inside the mathematics
(*271·…, *273·…, *274·44, *256·54, and Volumes I–II numbers *37, *63, *64, *65, *123,
*204, *214) are kept as printed text and not linked, as in the neighbouring entries.
