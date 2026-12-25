# Notes: *274. On series of finite sub-classes of a series (star-274)

Printed pages 207-217, PDF 221-231. File `source/entries/star-274.ptx`.

## What was done

- Pass 1: read the eleven pages with the OCR text beside them; wrote `manifest.md`. The entry
  starts with its heading on PDF 221 and ends at the foot of PDF 231. It shares no page with
  another entry.
- Pass 2: prose from the OCR, checked against the page images and zooms at 250-290 dpi. Every
  formula was read from those zooms, and doubtful signs (dots after ⊢, the interval signs, the
  bar over smor, the type indices, the arrow of (T_P)_*) again at 450-600 dpi. Layout follows
  star-272 and star-263: the summary is a titled `paragraphs`; each proposition is a display
  line beginning `\text{*274·N.}` with `xml:id="star-274-N"`; `Dem.` is an italic word
  followed by one display whose lines are `mrow`s, step numbers as `\tag{n}`; references in
  brackets and inside formulae are left as printed text.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted on each page against the images (a Dem. that runs on to the next page is
  counted on the page where it starts): PDF 221: 3; 222: 4; 223: 8; 224: 14; 225: 9; 226: 13;
  227: 13; 228: 7; 229: 9; 230: 11; 231: 16. The file has the same counts.
- No macros added; no figures; no footnotes.

## Cross-references

- Links in prose: *274·18, ·191, ·194, ·195 (twice), ·196 (twice), ·22 (twice), ·215, ·25,
  ·17 (twice), ·27, ·32, ·4 (twice), ·46, ·26, ·41, ·33 to their `star-274-*` ids;
  *261·33 (PDF 222) to `star-261-33`; *263·44 (PDF 223) to `star-263-44`.
- "*274·25·17" and "*274·17·27" are two xrefs each; "(*274·4—·46)" is two xrefs joined by an
  `mdash`.
- *170·01 (PDF 221) is in Volume II: `<!-- XREF: Volume II, *170·01, not in this book -->`.
- In the displays "(*274·25)" (PDF 229) and "(*274·33)" (PDF 230) the reference is inside the
  formula, so it stays plain text.

## Kept as printed (checked on zooms)

- PDF 222: "is equivalent to." has a full stop before the display (500 dpi).
- PDF 222: the summary sentence ending "whenever ∼E!B‘P̆" has no full stop.
- PDF 223 and 224 (*274·03): the definition is of "T̆_P‘κ", with the breve over T; *274·04 and
  the prose write the ancestral "(T_P)_*" and *274·211-212 "T_P(κ⊢λ)" without the breve.
- PDF 226, *274·191: the first clause has "B‘P̆_η = ι‘B‘P̆" with no arrow over B, the second
  "B⃗‘P̆_η = Λ" with one. *274·194 has "B‘P_η = C‘P" with no arrow, where *274·193 and ·195
  have B⃗‘P_η.
- PDF 226, *274·193 Dem. (2) ends "C‘P ∼∈ C‘P_η" (500 dpi).
- PDF 228, *274·212 Dem., line [*121·103]: "⊃ . . (∃λ)", with two dots after ⊃.

## Faint or damaged marks (kept at their sensible reading, with a comment in the file)

- PDF 221 and 224, *274·12: the first colon of "⊢ ::" has its lower dot printed like a comma.
- PDF 225: the 4 of "*274·11" in *274·18 Dem. is damaged; the Λ of "ι‘Λ" in *274·19 (4) is damaged.
- PDF 226, *274·203 Dem., last line: a broken mark like a backslash after "P_m‘κ", read as the
  dot before ≡_α.
- PDF 227, *274·205 (2): the last inverted comma of "s‘T̆_P‘λ" has a speck over it.
- PDF 228, *274·214 (1): the opening bracket of the step number is faint.
- PDF 231, *274·31: the point after ⊃ is printed low, like a comma.
- Specks that are not part of the text: PDF 223 below "follows"; PDF 225 over the C of
  "Cl induct" in *274·17 (1); PDF 226 under "induct" in *274·195 and over the 4 of [*274·2];
  PDF 227 after "Dem." of *274·206; PDF 230 after the ⊢ of a line in *274·25 Dem.; PDF 231 over
  the 2 of "*274·18", over the ℵ in *274·32 (3), and over "This".

## Judgments for the reviewer

- The bracket with barbs at top and foot in "P_cl ⫿ (Cls induct − ι‘Λ)" and "P_lc ⫿ (...)"
  (PDF 221-224, 229-231) is `\fieldlim` (the field is limited, as the summary says).
- Interval signs (450 dpi): "(κ ⊢ λ)" in *274·211 (PDF 227) and in the first line of *274·212
  Dem. (PDF 228) has a stroke at the left end only: `\ivlleft`. In the line [*121·103] of
  *274·212 Dem. both occurrences have strokes at both ends: `\ivlboth`.
- The C with a point inside ("P_η ⋐ P_η²", PDF 223; "P² ⋐ J", PDF 225-226) is
  `\mathrel{\dot{\subset}}`. The plain C is `\subset`.
- "∃̇! P_η" (*274·16, PDF 225) has a point over the ∃; "P_η = Λ̇" (*274·16 (3)) and
  "Ω − ι‘Λ̇" (*274·25 Dem., PDF 230; summary, PDF 223) have the dotted Λ.
- The arrow over "(T_P)" in M_P‘κ = P_m‘‘(T_P)_*‘κ (PDF 223-224, 227-228) spans "(T_P)", not the
  asterisk: `\overleftarrow{(T_P)}_{*}`. The arrow over min_P stands over "min" only.
- *274·4 (PDF 231): the bar over "smor" is `\overline{\mathrm{smor}}`; the ι of "ῐ‘P" has a breve.
- *274·44: the index is a subscript "00" on t (t_00‘α); *274·45, ·46 have superscripts 11 and 33.
- The subscript of x_ν and λ_{ν−1} (PDF 222-223) is Greek ν by its rounded shape.
- "E!!" in *274·22 Dem. (PDF 229) is printed with two exclamation marks: `\mathrm{E}!!`.

## Conventions to add

- `\mathrm{max}_P`, `\mathrm{min}_P` for max_P, min_P; `\overleftarrow{\mathrm{min}}_P` for the
  arrowed min_P.
- `P_{\mathrm{cl}}`, `P_{\mathrm{lc}}` (principles of first and last differences, *170).
- `(T_P)_{*}` for the ancestral, `\overleftarrow{(T_P)}_{*}` for its arrowed form.
- `\overline{\mathrm{smor}}`, `\mathrm{E}!!`, `\mathrm{Cl\,induct}`, `\mathrm{Cl\,ex}`.

## Renumbered divisions

None.
