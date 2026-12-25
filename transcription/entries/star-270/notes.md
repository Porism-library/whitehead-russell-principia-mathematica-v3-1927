# Notes: *270. Compact series (star-270)

Printed pages 180-185, PDF 194-199. File `source/entries/star-270.ptx`.

## What was done

- Pass 1: read the six pages with the OCR text beside them; wrote `manifest.md`. The entry
  begins with its heading on PDF 194 and ends at the foot of PDF 199 (*271 begins on PDF 200);
  no page is shared with a neighbour.
- Pass 2: prose from the OCR, checked line by line against zooms; every formula read from
  zooms at 240-256 dpi, with 600-dpi zooms of the hooks (PDF 196, 198) and of a mark on PDF 198.
  Layout follows star-250 and star-263: the summary is a titled `paragraphs`; each proposition
  is a display line beginning `\text{*270·N.}` with `xml:id="star-270-N"`; `Dem.` is an italic
  word followed by one display whose lines are `mrow`s, step numbers as `\tag{n}`; bracketed
  references and references inside formulae kept as printed text (book practice).
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays counted per page against the images: PDF 194: 12 (5 in the summary, 7 after the
  rule); 195: 17; 196: 17; 197: 6; 198: 8; 199: 2 (each statement and each Dem. one display).
  The file has the same numbers.
- No macros added; no figures; no footnotes.

## Cross-references

- Links made: *270·51 in the prose of PDF 197 (`star-270-51`).
- Left as a comment: *212 (summary, PDF 194), `<!-- XREF: Volume II, *212, not in this book -->`.
- References inside formulae and brackets (*205·25, *270·1, ...) are plain text, as in the other
  entries of the book.

## Kept as printed

Nothing that looks like a misprint was found. Checked on zooms:

- PDF 198, *270·541: "∼E!B‘P" without the breve (*270·54 has B‘P̆); this is what the
  proposition needs (x is added at the beginning), and is the page's reading.
- PDF 198, *270·53 (4)-(6) and PDF 199, *270·56 (4)-(6): "C‘Q↓;P", "C‘P↓;Q" without brackets,
  as printed.

## Faint or damaged marks (kept at their sensible reading, with a comment in the file)

- PDF 195, *270·22: the subscript of the last "lt" is cut off by the right edge of the scan;
  read as P (as in "D‘lt_P" earlier in the line). Likewise the r of "member" (PDF 195) at the
  right edge.
- PDF 195: the point after "*270·205" looks like a comma; a speck under the C of C‘P in *270·21;
  a speck in the margin before *270·212; "Hp" with a damaged p in *270·201 (2).
- PDF 197: the index 2 of (Σ‘P)² in *270·51 (5) is broken; "is" printed with a damaged s
  ("ir" in the OCR).
- PDF 198: a speck above the point after "excl" in *270·521.
- Various specks (PDF 194 over "manufacturing"; PDF 196 over *270·4 (1); PDF 199 after "β").

## Judgments for the reviewer

- Inclusion: the C with a point inside (P ⋐ P², S;Q ⋐ S;Q², Q ⋐ Q², P ✝ Q ⋐ (P ✝ Q)²,
  Σ‘P ⋐ (Σ‘P)², Π‘P ⋐ (Π‘P)², ṡ‘C‘P ⋐ ..., F;P ⋐ ...) is `\mathrel{\dot{\subset}}`; the plain bold
  C between classes (Nr‘P ⊂ comp, α ⊂ C‘P, C‘P ⊂ Ser ∩ comp, P“C‘P ⊂ D‘(...)) is `\subset`.
  PDF 194-198.
- Hooks: *270·42 (PDF 196) has barbs at top and foot (600-dpi zoom): `\fieldlim`. *270·55 (3),
  (4), (5) (PDF 198) has a barb at the top only (600-dpi zoom): `\restriction`.
- The cups in *270·5, ·51, ·52, ·54, ·55 (PDF 197-198) have a point inside: `\mathbin{\dot{\cup}}`;
  the cap in "P_ε ∩̇ I" (PDF 196) likewise `\mathbin{\dot{\cap}}`; "P ∸ P²" (PDF 195) is the
  dotted minus `\mathbin{\dot{-}}`.
- "∃̇!P" (PDF 198-199) has a point over the ∃: `\dot{\exists}!`. The plain "∃!" elsewhere.
- Λ̇ (dotted) in P_1 = Λ̇ (*270·15), ι‘Λ̇ (*270·23·24), P = Λ̇ (*270·53 (8), ·56 (1)); plain Λ in the
  other "= Λ".
- The arrow with ., under it of *165 (PDF 198-199) is `\pmdarrow`, followed by the semicolon
  `\pmsemi`: "Q \pmdarrow \pmsemi P". The plain couple arrow in "x ↓ (P̆_1‘Q)" (*270·55 (3)) has
  no marks under it: `\downarrow`.
- The subscript of P_ε (*270·3·31·32·321·322, PDF 195-196) is the Greek ε of *211, written
  `P_\epsilon` (not the membership sign). The ς of ς‘P (*270·34, summary) is `\varsigma`.
- The overlined "smor" in *270·4 (PDF 196): `\mathrel{\overline{\mathrm{smor}}}`; "N₀r" (PDF 196):
  `\mathrm{N}_0\mathrm{r}`; "exp_r" (PDF 194, 199): `\mathbin{\mathrm{exp}_r}`.
- The arrows over max, min, seq (PDF 195) stand over the word only: `\overrightarrow{\mathrm{max}}_P`.
- "überall dicht" (PDF 194) is in roman type, in quotation marks: `<q>`, not `<em>`.
- "Dede-/kindian" (PDF 196) at a line end joined as "Dedekindian", as printed in full twice
  in the same paragraph.

## Conventions to add

- `P_\epsilon` for the P_ε of *211 (the Greek letter, not membership).
- `\varsigma` for ς‘P (*212), as star-259 writes P_ς.
- `\pmdarrow \pmsemi` for the "↓;" of *165 (Q↓;P).
- `\mathrm{N}_0\mathrm{r}` for N₀r; `\mathbin{\mathrm{exp}_r}` for exp_r;
  `\mathrel{\overline{\mathrm{smor}}}` for the overlined smor.

## Renumbered divisions

None.
