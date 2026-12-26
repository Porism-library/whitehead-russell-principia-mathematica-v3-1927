# Notes: *375. Principal ratios (star-375)

## What was done
- Pass 1: read PDF 501–505 (printed 487–491) with the OCR text; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-375.ptx`. Prose from the OCR, checked against zooms; all
  mathematics read from zooms (237–600 dpi). Markup follows star-370 and star-374: each
  definition/proposition a `paragraphs` titled with its printed number (`xml:id`
  star-375-<digits>), proofs as `<em>Dem.</em>` plus a display with `\tag{n}` step labels, hints
  in formulae kept as text. The summary quotes *375·01 as a display with its number as text (the
  definition itself is `star-375-01` on PDF 502), as star-374 does for *374·21.
- Pass 3: `./scan validate` clean; every reference has its target.
- Display count per page (page / file): PDF 501 12/12, PDF 502 15/15, PDF 503 7/7,
  PDF 504 7/7, PDF 505 8/8.
- No macros added.

## Judgments for the reviewer
- PDF 501 (summary, first line, and footnote): the hook in "(μ/ν) ↾ κ_ι" written `\restriction`
  (conventions: hook printed like a small ⌈, limitation of the converse domain); zoomed at 600 dpi.
- PDF 501: the footnote (mark * after "κ_ι") is `star-375-fn-1`, attached at the mark. It is set in
  small bold type in the scan (typography, not reproduced).
- PDF 502 (*375·12), PDF 504 (*375·25 (3), (5); *375·3): the C with a point inside written
  `\mathrel{\dot{\subset}}`, as in star-370; each zoomed at 600 dpi.
- PDF 503 (*375·21, *375·23): ∃ with a dot over it, and ∩ with a dot over it, written
  `\dot{\exists}!` and `\mathbin{\dot{\cap}}` (conventions: dotted signs).
- PDF 504 (*375·26 (2)), PDF 501 footnote: Λ with a dot over it, `\dot{\Lambda}`.
- PDF 501 footnote: "I_κ ↓ I_κ", the couple, `\downarrow`.
- PDF 501, 503, 505: `\overleftarrow{(W_\kappa)}_\ast` where the arrow is printed over "(W_κ)";
  `(W_\kappa)_\ast` without arrow where none is printed (*375·22 proof, *375·31 Dem.).
- "Prm" (PDF 504) written `\mathrel{\mathrm{Prm}}`; `\times_s`, `\mathbin{+_s}`, `\lt_r` as in star-305–309.
- The "+" in "(μρ + νσ)_κ" (PDF 505) is a plain +, as printed.
- Substitution hint of *375·221 (PDF 503) written `\left[\text{*375·22}\,\dfrac{\nu,\mu}{\mu,\nu} \,.\, \text{*375·13}\right]`.
- Column alignment in proofs is approximated with \qquad spacing (typography only).
- PDF 505: the printer's imprint at the foot of the page ("CAMBRIDGE: PRINTED BY PHOTOGRAPHIC
  PROCESS FOR THE UNIVERSITY PRESS.") is left out, with a comment; it is not part of the entry.
  The OCR's "[set sideways on the page: ...]" lines on PDF 504–505 are noise (nothing is printed
  sideways in the entry).

## Faint marks (kept at their sensible reading, commented in the source)
- PDF 501: speck below the H of "(Here"; speck over the μ of "(μ/ν)_κ‘S"; speck below "or".
- PDF 502: speck after ∈ in *375·01; speck over the v of the second "Cnv" in *375·141.
- PDF 503: speck below the l of "Similarly" in *375·21; the point after "subm" in *375·23 printed
  low like a comma (read as the point); speck before "The cases" after *375·24 (not a footnote mark;
  no footnote on the page).
- PDF 504: speck after "(μ/ν)_κ" in *375·25 (5); speck below the 7 of "*375·27"; dot before the
  label (5) of *375·3.
- PDF 505: speck between "ρ," and "σ" in *375·31; speck over the μ of "(μ/ν)_κ‘" and a stray point
  after "R," ending a display; "i.e. if" before the last display of *375·31 printed with a broken f,
  looking like "ir", read "if" (as "i.e. if" two lines above); speck at the left of the second line of
  *375·32; speck like a comma after "follows".

## Looks wrong in the original (kept as printed)
- PDF 503, *375·21 proof: "T = R^ν" at the end of the line after [*372·28], and "(νρ)_κ" in line (2)
  (where the lines above have "(νσ)_κ"). Both zoomed at 600 dpi: the page prints them so. Not
  certain these are misprints; recorded for the reviewer only.

## References
- "*374·2" (summary) → `xref` to `star-374-2`.
- "*372·15" (summary) → text plus `<!-- XREF: star-372, *372·15 -->` (star-372 not yet transcribed).
- "*375·24" (after *375·24) → `xref` to `star-375-24`.
- References inside formulae (hints, and the "(*375·27)" etc. labels in the summary's displays)
  kept as text, as in the other entries.

## Unreadable
Nothing.

## Renumbered divisions
None.

## Conventions to add
None new (followed star-370/374 for `\mathrel{\dot{\subset}}`, `\overleftarrow{(W_\kappa)}_\ast`, proof layout).
