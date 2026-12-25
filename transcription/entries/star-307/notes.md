# Notes: *307. Generalized ratios (star-307)

## What was done
- Pass 1: read PDF 310–312 (printed 296–298) beside the OCR; manifest in `manifest.md`. The entry starts at the head of PDF 310 and ends on PDF 312, which has nothing after it.
- Pass 2: wrote `source/entries/star-307.ptx`. The prose comes from the OCR, checked against zooms. Every formula was read from zooms (256–300 dpi, and 500–600 dpi for the doubtful signs). The layout follows star-305: a summary `paragraphs`, then one `paragraphs` per printed number, titled with that number (`star-307-01` … `star-307-46`). Proofs ("Dem.") are aligned `md` with `\tag{1}`, `\tag{2}` for the step labels. References inside the formulae are kept as text, as in star-302/304/305.
- References in the prose: *307·21·22, ·26·27·31, ·41, ·46 are `xref text="custom"` to this entry's propositions.
- Page comments: 296 (PDF 310), 297 (PDF 311), 298 (PDF 312).
- Displays counted per page against the file: PDF 310 has 8 (in the summary), PDF 311 has 23 (8 definitions, 13 propositions, 2 proofs), PDF 312 has 12 (one proof). All present. The closing sentence's η +̇ 1̇ +̇ η = η is inline, as printed.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added; no figures.

## What looks wrong in the original
Nothing found. PDF 312, *307·45 prints "Nr‘H̆" (breve, no subscript n), where *307·05 defines H_g from H̆_n; this follows from *307·41, so it is not taken as a misprint. Kept, with a comment.

## Judgments for the reviewer
- PDF 311: the scan's left margin cuts off the asterisk of every number on the page (it prints "307·01", "307·1", …) and the first sign of some proof lines: the ⊢ at the head of the first line of the *307·24 proof, the opening "[" of its three hints (*303·21], *300·3], *303·21]), and the ⊢ at the head of lines 1, 2, 3 and 5 of the *307·25 proof (line 2 shows only ": μ, ν, …"). These are the printed book's, lost in the scan; supplied, with comments in the source.
- PDF 311–312, *307·15, ·16, ·3, ·43: the sign in "X ⫐ κ", "(X|Cnv) ⫐ Rel num" is a stem with a barb at top and at foot (600 dpi), i.e. the field-limitation sign of *36 (`\fieldlim`); it differs visibly from the ↾ ("⌈"-shaped, `\restriction`) after (X|Cnv) in *307·15 and in *307·26 Dem. The mirror sign in "κ ↿ (X|Cnv)" is `\upharpoonleft`, as in star-272 and star-303. The reading fits the mathematics (X⫐κ = κ↿X↾κ).
- The sign in "|Cnv⁏<_r", "|Cnv⁏H" (PDF 310, 311) is the raised semicolon of *150, written with the book macro `\pmsemi`.
- *307·05 (PDF 310, 311): the plus with an up-arrow through it is the book macro `\relsum`.
- *307·03: the two cups are dotted (`\mathbin{\dot{\cup}}`); the cups of *307·011 and *307·21·22 are plain. The ↑ of "(Rat_n − ι‘0_q) ↑ Rat" is the α↑β of *35, `\uparrow`.
- *307·24: "ρ ⩾ σ" with a slanted bar (`\geqslant`); "∸" a minus with a dot over it (`\mathbin{\dot{-}}`); in the proof "P_po ⊂̇ Q_po" a dotted inclusion and "P^σ ∩̇ Q^ρ" dotted caps; "≠" written `\neq`. The ∃ in "(∃P, Q)" and "(∃μ, ν, ρ, σ)" has no dot; the ∃! before relations has one (`\dot{\exists}!`).
- *307·26 Dem. (PDF 312): first line "C‘S̆" with a breve, second "C‘S" without (600 dpi), as printed.
- *307·45, closing sentence: the pluses and the 1 carry dots (ordinal sum, ordinal one), `\dot{+}`, `\dot{1}`.
- *307·25 (PDF 310, 311): the cap in "C‘H ∩ C‘H_n" is plain.
- Line breaks inside displays follow the page; *307·31's hint, printed on its own line, is a second `mrow`.

## Faint marks (kept at the sensible reading, with comments in the source)
- PDF 311, *307·23: the closing bracket of the hint has a damaged foot, read as "]".
- PDF 312, *307·26: the last bar in "Cnv | 0_q" is printed broken.
- PDF 312, *307·27: a speck between "=" and "∞_q" ("= .∞_q"), not part of the formula.
- PDF 310: a speck under the R of "RATIOS" in the heading, and a mark under "negative." — ignored.

## Conventions to add
- "|Cnv" (relative product with Cnv, as a function) as `\mathbin{|}\mathrm{Cnv}`; the ⁏ of *150 as `\pmsemi`.
- Field limitation X ⫐ κ as `\fieldlim` (already in the conventions); domain limitation κ ↿ R as `\upharpoonleft`.
- Dotted minus (relation difference) `\mathbin{\dot{-}}`; dotted inclusion `\mathrel{\dot{\subset}}`; ordinal sum and one `\dot{+}`, `\dot{1}`.
- Where a scan's margin cuts off a printed star or ⊢, it is supplied with a comment.

## Renumbered divisions
None.

## References to other entries
Only inside the formulae (brackets citing *71, *33, *150, *300, *302, *303, *304), kept as text with no XREF comments, as in star-305.
