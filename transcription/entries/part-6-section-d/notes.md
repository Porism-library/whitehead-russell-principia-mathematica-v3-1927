# Notes: part-6-section-d (Section D: Cyclic families)

PDF 471–475, printed pages 457–461 (457 carries no printed number, only the signature mark "30", which is left out). Model: claude-opus-5-5.

## What was done
- Pass 1: read the five page images beside the OCR and wrote `manifest.md`. The OCR of PDF 472 and 473 jumbles the order of lines (it puts parts of each page in a "[set sideways ...]" block, and on PDF 473 it mixes in the figure's labels), so the order of the text there was taken from the image.
- Pass 2: wrote `source/entries/part-6-section-d.ptx`. Like part-6-section-a, it holds one titled `paragraphs`, "Summary of Section D", with the italic heading recorded in an `Original` comment. The prose comes from the OCR, checked against zooms of every paragraph. The formulas were read on zooms of 265 to 600 dpi. The notation follows conventions.md and the sibling entries star-370, star-371 and star-375: `\restriction` for the hook before a class, `\upharpoonleft` for κ_∂ ⌉ U_κ, `\mathbin{|}\pmsemi` and `\relsum` in the definition of W_κ, and `\dot{\exists}!` and `\mathbin{\dot{\cap}}` as in other entries. Page comments mark 457–461. The entry ends at the foot of PDF 475; *370 begins on PDF 476.
- Pass 3: `./scan validate` reports the book clean, and every reference has its target.

## Counts
- Displays: PDF 471: 0; PDF 472: 5; PDF 473: 2; PDF 474: 6; PDF 475: 1. That is 14, and the file has 14.
- One figure (PDF 473), cropped as `assets/part-6-section-d-figure-1` (points 248, 126, 129 × 123). It has no number or caption in the original, so its `caption` is empty. It has a `description`.
- One ordered list: the conditions (1)–(4) on PDF 472, with marker "(1)".
- Cross-references: *336·6 and *334·21 point to `star-336-6` and `star-334-21`. The numbers *371 to *375 point to their chapters. *160 is in Volume II, not in this book, and has an XREF comment.

## Figure
star-370 cites this figure as "figure, p. 459" (with an XREF comment naming part-6-section-d). The figure's id is `part-6-section-d-figure-1`, if the linking script wants it. The original prints the figure at the right of the text, beside the definition of W_κ. I put it after the paragraph that ends with that definition.

## OCR errors corrected (not misprints)
"lence" → "hence" (PDF 473), "tak3"/"tak2" → "take" (PDF 472; the e is broken in print), "aud" → "and", "inember" → "member" (the page shows a speck before the m, PDF 474), "Just" → "just", and all the formulas.

## Readings for a reviewer to check
- PDF 471: "∃̇! X↾κ ∩̇ Y↾κ": the ∃ has a dot over it and so has the ∩. Written `\dot{\exists}!` and `\mathbin{\dot{\cap}}`.
- PDF 471: "θ = 2νπ + θ" is printed so (θ on both sides). Kept as printed.
- PDF 473: "μ ×₀ ν" and "μ −₀ ν": the subscripts print as small closed rounds, unlike the clear c of "+_c" on the line above. Read as c (`\times_{\mathrm{c}}`, `-_{\mathrm{c}}`), as the book writes them everywhere. There is a comment in the file.
- PDF 474: "W̆_κ“ν_κ ⊂ ν_κ": a plain ⊂, with no dot. PDF 475: "(μ/ν)_κ ⊂ (μ/ν)↾κ_ι": the C has a dot inside, so it is `\mathrel{\dot{\subset}}`, as in star-375.
- PDF 474: "K_κ² = I_κ" and "I_κ^ν = I_κ": the exponent is set after the subscript, written `{K_\kappa}^2`.
- PDF 472: "Also K_κ|“κ_∂ consists of the converses of κ − ι‘K_κ" is printed so. Kept as printed.
- Every "Df." is printed with its full stop. Written `\mathrm{Df.}` (star-370 drops the stop in its own definitions).

## Faint marks (kept at the sensible reading, with a comment)
- PDF 471: in "“principal”.angle" a dot stands before "angle". I took it as a stray mark.
- PDF 472: "possiblè" has a speck over the final e. I read it as "possible".

## Line-end hyphens
"re-/appear" → "reappear", "con-/tinuing" → "continuing". "one-/one" (PDF 475) keeps its hyphen, because "one-one" is printed hyphenated mid-line in the entry.

## Looks wrong in the original
Nothing confirmed.

## Renumbered divisions
None.

## Conventions to add
- `\kappa_\partial \upharpoonleft U_\kappa` for the hook printed after a class (the limitation of the domain, κ_∂ ⌉ U_κ), as star-370 already writes it. conventions.md names only ↾.
