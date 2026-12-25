# Notes: *331. Connected families (star-331)

PDF pages 374–380 (printed 360–366). From the heading on PDF 374 to the end of PDF 380. *332 begins on a new page, PDF 381.

## What was done

- Pass 1: read the OCR (`./scan pagetext 374 381`) and every page image; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against 270–300 dpi zooms of every paragraph; every formula read off zooms
  (600–1000 dpi for doubtful glyphs: the α of cr‘α, the dotted cups, the field-limiting sign, stray dots).
  Layout follows star-314: summary as a `paragraphs`, each definition and proposition a `paragraphs` titled
  with its printed number and `xml:id` `star-331-<digits>`; hints in square brackets kept as text inside the
  formula; numbered proof lines with `\tag{n}`.
- Pass 3: `./scan validate` clean; every reference has its target.
- Display count per page checked: PDF 374 five displays (one being *331·01, one *331·02); PDF 375 the list of ten
  propositions (one `md`, ten `mrow`s) and the two definitions; PDF 376–380 one statement display per proposition
  plus one `md` per proof.

## Cross-references

- Summary references to *331·2, ·22, ·23, ·24, ·33, ·4, ·42, ·43, ·54, ·56 are `xref`s with `text="custom"`.
- "*202" (PDF 374): Volume II, not in this book; `<!-- XREF: Volume II, *202, not in this book -->`.
- "*334·27" (PDF 375): `<!-- XREF: star-334, *334·27 -->` (star-334 not yet transcribed).
- References inside the proofs' hints (*330·5, *53·24, ...) are kept as text in the formulae, as in star-314.

## Renumbered divisions

None.

## Judgments for the reviewer

- **FM** is printed bold italic (PDF 374, 375 and throughout); written `\boldsymbol{FM}`. The survey lists FM among
  roman abbreviations, but the scan shows bold italic. "conx" is roman.
- **κ_ι** (PDF 375 onward): the subscript is read as iota (ι), the usual PM notation for the relations of a family
  together with their relative products; κ_∂ (PDF 374) as `\kappa_\partial`.
- **cr‘α** in *331·13, ·131 (PDF 376): the letter after cr‘ compared at 1000 dpi with the a of "a ∈ conx‘κ" beside it:
  rounder, with no top hook, so α.
- **Cups**: the cup in x(R ∪ R̆)a, x(S ∪ S̆)a, x(Q ∪ Q̆)a, (P‘Q‘a)(R ∪ R̆)a has a dot inside (zoomed at 1000 dpi,
  PDF 374, 376, 377): relational sum `\mathbin{\dot{\cup}}`. The cups between classes (ṡ‘κ‘a ∪ ..., κ ∪ Cnv“κ,
  Rl‘I ∪ Rl‘J) are plain.
- **⊂ with a dot inside** (R ⊂̇ I in *331·23, M ⊂̇ N in *331·47, ·55, ·56 and the summary): written
  `\mathrel{\dot{\subset}}`, as the earlier entries write the dotted inclusion.
- **↑** in *331·41 (PDF 378): the Cartesian-product arrow, `\uparrow`.
- **"(×₀ μ) ⥏ (NC induct − ι‘0)"** (PDF 375, prose): the sign is the upright stroke with barbs at top and foot (zoomed
  at 600 dpi), `\fieldlim`.
- **"|" with ",," under it** in *331·33 (PDF 375, 378): the book macro `\dblop{|}`, so `s\desc\kappa \dblop{|}\pdesc\kappa`.
- Arrows in *331·01 and the κ_∂ display span "ṡ‘κ" (resp. "ṡ‘κ_∂"), so the arrow is put over that whole group.

## Faint or broken marks (kept at the sensible reading, comments in the source)

- PDF 374: the s of "has" (last paragraph) is a blot; the c of the first "conx" in the κ_∂ display is broken; speck under
  "is" in "if κ is a family".
- PDF 375: speck over the 0 of "*331·02".
- PDF 376: specks before label (2) of *331·2 and around the proof of *331·22.
- PDF 377: specks in the margin and over "= R̆" in *331·31; speck beside (2) of *331·26.
- PDF 378: "[*330·56;Hp]" before (3) of *331·33 has a semicolon-like point, read as "."; speck under P; dash before (1)
  of *331·4; speck by "⊢ :" in the last line.
- PDF 379: the first "[*330·63]" has a broken 6; the final ". Prop" of *331·45 is printed with a faint dot above the
  point (like ":"), read as "."; the point after "conx" in *331·47 has a faint speck above it, read as ".".
- PDF 380: several specks (under the e of "Dem." of *331·5, after "T ∈ κ", under "[*331·24]", near "E! Q‘a .").

## Looks wrong in the original

Nothing found.

## Conventions to add

- FM (family) is bold italic: `\boldsymbol{FM}`; FM conx as `\boldsymbol{FM}\,\mathrm{conx}`.
- κ_ι, κ_∂ as `\kappa_\iota`, `\kappa_\partial`.
- Referential classes of a descriptive function: arrow over the whole group, `\overrightarrow{\dot{s}\desc\kappa}\desc a`.
- Cartesian product ↑ as `\uparrow` (already used in Part V entries).
