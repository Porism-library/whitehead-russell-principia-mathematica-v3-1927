# Notes: *374. Principal submultiples (star-374)

## What was done
- Pass 1: read PDF 499–500 (printed 485–486) with the OCR text; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-374.ptx`. Prose from the OCR, checked against zooms; all
  mathematics read from zooms (278–600 dpi). Markup follows star-370 (each proposition a
  `paragraphs` titled with its printed number, `xml:id` star-374-<digits>, proofs as
  `<em>Dem.</em>` plus a display with \tag{n} step labels; hints in formulae kept as text).
- Pass 3: `./scan validate` clean; every reference has its target.
- Display count: PDF 499 has 2 displays, PDF 500 has 11; the file has 2 and 11.

## Judgments for the reviewer
- PDF 499 and 500, *374·21: the arrow is printed over "(W_κ)" and the asterisk subscript stands
  outside it: written `\overleftarrow{(W_\kappa)}_\ast`. In the proof's line (3) and the line above
  it, `(W_\kappa)_\ast` has no arrow, as printed.
- PDF 499 and 500: the description sign in "(℩R)" is the inverted iota (`\tiota`), zoomed at 600 dpi.
- PDF 500, *374·11 (2): "min (W_κ)‘(Pot‘T ∩ W⃖_κ‘Q)" — (W_κ) is printed on the line, not as a
  subscript of min; kept as printed. The arrow there covers W only: `\overleftarrow{W}_\kappa`.
- PDF 500, *374·11, line after (1): "Pot‘T ∈ ν." — ν printed bare, without a subscript κ (zoomed at
  600 dpi); kept as printed.
- PDF 500, *374·11 (1): "Q ≠ T^σ", the = with a vertical stroke, written `\neq` as in star-370.
- Summary, PDF 499: the converse breve stands over T in "T̆^σ | Q": `\breve{T}^\sigma`.
- The quoted *374·21 in the summary is set as a display with its number as text, without an
  `xml:id` (the proposition itself is `star-374-21` on PDF 500).
- Alignment of the proof columns is approximated with \qquad spacing (typography only).

## Faint marks (kept at their sensible reading, commented in the source)
- PDF 499: speck under the κ of the last I_κ of the quoted *374·21; "adopted" with a broken o.
- PDF 500: specks before "Dem." and after "[*371·25]" in *374·12; the point of "*374·13" broken
  like an apostrophe in *374·14's proof; specks at the ends of *374·14's last line; specks over the
  p of "Hp" in *374·21 (1) and inside the label (3).

## Looks wrong in the original
Nothing confirmed as a misprint.

## References
- "*373" (twice, summary) → `xref` to star-373 with text "*373".
- "*372·33" (twice), "*372·28" (summary) → text plus `<!-- XREF: star-372, ... -->`.
- References inside formulae kept as text, as in the other entries.

## Renumbered divisions
None.

## Conventions to add
None new (followed star-370 for `\breve`, `\neq`, `\tiota`, `\overleftarrow`, proof layout).
