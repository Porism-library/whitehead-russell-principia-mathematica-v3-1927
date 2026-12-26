# Notes: *372. Integral sections of the series of vectors

PDF 484-488 (printed 470-474). From the heading at the top of PDF 484 (below a
blank upper third) to *372·33 on PDF 488; the rest of PDF 488 is blank.

## What was done

- Pass 1: read the OCR (`./scan pagetext 484 488`) and every page image; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked against zooms of every paragraph; all
  mathematics read from zooms (256 dpi), with 600-dpi zooms where a subscript or a
  superscript was in doubt (K in *372·12, K_κ² W_κ K_κ³ in *372·14, the hat in
  *372·18, the exponents in *372·24 Dem, "Q ∈ ν_κ" in *372·3 Dem, the breves in
  *372·31).
- Layout follows star-351 and star-359: the summary is a `paragraphs`
  (`star-372-summary`); each proposition is a `paragraphs` titled with its printed
  number, id `star-372-` + digits after the point; proof lines are `\tag{n}`; hints are
  `\text{*...}` inside the formula; the summary's references to the entry's own
  propositions are `xref text="custom"`.
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays per page (page / file): PDF 484 5/5, 485 16/16, 486 11/11, 487 11/11,
  488 3/3.

## Looks wrong in the original (kept as printed)

- PDF 485, *372·12: "R ∈ K|“κ_∂". The K has no subscript κ (zoomed at 600 dpi),
  though the summary (PDF 484) prints K_κ|“κ_∂.
- PDF 487, *372·3 Dem., last line: "⊃ : Q ∈ ν_κ :. ⊃ ⊢ . Prop" (zoomed at 600 dpi),
  where the enunciation's conclusion is Q ∈ (2σ)_κ.

## Faint or broken marks (read at the sensible reading, with a comment)

- PDF 484: "important.." with two points; transcribed with one full stop.
- PDF 485: a speck over the o of "of" ("upper section of"); "of".
- PDF 485, *372·17 Dem. line (6): a speck above "(5)".
- PDF 486, *372·18 Dem.: the point after ⊃ in line (3) is printed short, like a hyphen;
  a speck after the comma after P^{μ+1} in line (4).
- PDF 486, *372·24 Dem.: a speck makes the point of "[*371·12]" look like a comma.
- PDF 487: "*372·26.." with two points; the stem of the ⊢ after ⊃ in line (8) of its
  Dem. is broken off.
- PDF 487: specks in the margin by *372·31 Dem. (2) and below its enunciation.

## Judgments for the reviewer

- Signs as in star-351/star-359 and the conventions: FM `\mathit{FM}`, cycl, NC ind,
  Cnv, Hp, Prop, Transp, Induct, Df upright; ⩽ `\leqslant`; = with a stroke `\neq`;
  ∼ε `\mathrel{\sim\in}`; relative product `\mathbin{|}`; W̆_κ `\breve{W}_\kappa`.
- Where the summary quotes a proposition with its number (*372·01, ·27, ·28 on
  PDF 484; ·29, ·33 on PDF 485) the number is written as `\text{*372·27.}` at the head
  of the display, as in star-351; the formulas of ·17 and ·18 (PDF 484) carry the
  printed "(*372·17);" and "(*372·18)." as text at the end of the display, not as links.
- *372·2, ·21, ·23, ·26, ·32, ·33 have "ν ∈ NC ind" or "σ ∈ NC ind" without "− ι‘0",
  as printed; the others have it. Not flagged as misprints.
- Horizontal placement inside the Dem. displays (where the ⊃ of a continuation line
  stands) is approximated with `\qquad`; the line breaks are the page's.
- Greek/Latin: no doubtful letters; κ, ν, μ, σ, ρ, ξ, η are clear on the zooms.

## Renumbered divisions

None.

## Conventions to add

None new. (Reused from neighbouring entries: printed proposition numbers in the summary
as `\text{*...·..}` at the head of a display.)

## References to other entries

Only inside proof hints (*370·44, *371·…, *301·23, *117·…), kept as text inside the
formulae, as the other entries do.
