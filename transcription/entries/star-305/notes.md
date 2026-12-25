# Notes: *305. Multiplication of simple ratios (star-305)

## What was done
- Pass 1: read PDF 297–302 (printed 283–288) beside the OCR; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-305.ptx`. The prose comes from the OCR, checked against the page images. Every formula was read from zooms (256 dpi, and 400–600 dpi for the doubtful glyphs). The layout follows the reviewed star-304: a summary `paragraphs`, then one `paragraphs` for each printed number, titled with that number. Proofs ("Dem.") are aligned `md` displays with `\tag{n}` for the step numbers. References inside the formulae are kept as text, as in star-302 and star-304.
- References in the prose: *305·11, ·41, ·51, ·52, ·142 are `xref text="custom"` to this entry's propositions. "*307" is an `xref` to `star-307` (the whole entry). "Section C" is an `xref` to `part-6-section-c` (the entry that opens Section C of Part VI, "Measurement"; the section itself runs on through *330–*337).
- Page comments 283 (PDF 297) to 288 (PDF 302). The page-288 comment sits inside the proof of *305·6, which runs across the page turn.
- Displays counted per page against the file: PDF 297 has 7 in the summary, PDF 298 has 4 in the summary and then the propositions, each proposition with its own display(s); all are present.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added; no figures.

## What looks wrong in the original (kept as printed, each confirmed at 600 dpi)
- PDF 299, *305·14 Dem., second line: "R (μ/ν ×_c ρ/σ) S", with the round subscript c of the cardinal product, where the statement and the rest of the entry have ×_s.
- PDF 299, the paragraph after *305·14: "whence μ/ν ×_c ρ/σ = Λ̇", again subscript c.
- PDF 302, *305·6 Dem., line (2): "= ξ/η ×_c Cnv‘(μ/ν)", again subscript c.

## Judgments for the reviewer
- PDF 297, summary: the second number is printed "*305·22" with the 3 broken (only a fragment of it prints). Read as *305·22, which is the proposition with that statement on PDF 300. Comment in the source.
- PDF 297–299 and later: the ∃ before (μ/ν ×_s ρ/σ) and before X ×_s Y has a dot over it; written `\dot{\exists}!`, as in star-304. The ∃ inside (∃μ, ν, ρ, σ) has none.
- The product of simple ratios is `\times_s` (italic s subscript, as printed); the cardinal product `\times_{\mathrm{c}}` as in star-302/304.
- PDF 298, summary: "The *formal* laws": "formal" is printed in italic, kept as `<em>`.
- PDF 300, *305·232 Dem. line (3): the exponent is "μ +_c 2" (400 dpi), the other exponents "μ +_c 1".
- PDF 300, *305·24 Dem. (4): the signs are slanted ⩽, written `\leqslant`. PDF 302, *305·7: "ξ > ν" and "… > ν ×_c ρ" read on a 450-dpi zoom; *305·71: "μ ×_c σ < ν ×_c ρ".
- PDF 301, *305·41: the citation is printed "[*305·4·2]", kept.
- PDF 301, *305·4: Greek λ, τ as printed. PDF 298/302, *305·7: Greek α (fish-tail shape, no top hook).
- Line breaks inside displays follow the page.

## Faint marks (kept at the sensible reading, with comments in the source)
- PDF 299, *305·14 Dem.: a speck by the σ in "ρ/σ" of the second line.
- PDF 301, *305·31: a speck before the bracket of the second line.
- PDF 301, *305·6 Dem.: a mark after the comma following ν ("ν,(ρ").
- PDF 302, head: a dot over the 5 of "*305·142".

## Conventions to add
- Product of simple ratios: `X \times_s Y` (italic subscript s).
- The struck sign ≠ as `\neq`, dotted Λ as `\dot{\Lambda}` (already used in star-304).

## Renumbered divisions
None.

## References to other entries
- Inside the formulae, the brackets cite *303, *304, *302 and Volume II numbers. They are kept as text, as in star-302 and star-304, with no XREF comments.
- In the prose: "*307" → `star-307`, "Section C" → `part-6-section-c`.
