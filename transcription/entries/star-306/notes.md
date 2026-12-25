# Notes: *306. Addition of simple ratios (star-306)

## What was done
- Pass 1: read PDF 303–309 (printed 289–295) against the OCR; manifest in `manifest.md`. The entry runs from the heading on PDF 303 to the foot of PDF 309; *307 begins on PDF 310.
- Pass 2: wrote `source/entries/star-306.ptx`. Prose comes from the OCR, checked against the page images. Every formula was read from zooms at 256–300 dpi, with closer zooms for the doubtful places listed below. The layout follows star-303 and star-304: a summary `paragraphs`, then one `paragraphs` per printed number, titled with that number (id `star-306-<number without the point>`). Proofs ("Dem.") are aligned `md` displays with `\tag{n}` for the step numbers. References inside the formulae are kept as text, as in star-303 and star-304.
- The OCR text of PDF 306 is out of order (it reports *306·4 as "set sideways on the page"). The page image is upright and *306·4 stands in its place between *306·31 and *306·41. The transcription follows the image.
- Prose between propositions: the remarks after *306·25 and *306·52 are a `p` inside that proposition. The two paragraphs that introduce a group ("The following propositions are concerned with…", PDF 308; "The following propositions are immediate consequences of *306·63", PDF 309) are `p`s in the chapter.
- References in the prose: `xref text="custom"` to this entry's propositions. "Section C" (PDF 303) is an `xref` to `part-6-section-c`.
- Page comments: 289 (PDF 303) to 295 (PDF 309).
- Display count, checked page by page: PDF 303 has 6 displays in the summary (*306·01, *306·13, *306·14, R(μ/ν)T…, *306·52, XH′Y…), and PDF 304 has 1 (*306·54). After that each proposition's statement is one display and each Dem. is one aligned display.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added; no figures.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)
- PDF 306, *306·4 Dem., first line: the hypothesis reads "μ ≠ 0 . ν ≠ 0 . σ ≠ 0", although the denominators are μ, ρ, τ.
- PDF 309, *306·63 Dem., line (5): "Hp . μ > ν . σ ⩽ μ". The case that is "similar" to (4) (ν < μ) would be ν > μ; as printed it says the same as ν < μ.
- PDF 308, *306·61 and *306·62: the sign before t₀₀‘μ is a cap ∩, written `\cap`. *306·63–·67 and the prose on PDF 308 print the hook (written `\restriction`) in the same position. A reviewer may decide whether this is the printer's substitution for the hook.

## Judgments for the reviewer
- Ratio sum and product: written `+_{\mathrm{s}}` and `\times_{\mathrm{s}}`, by analogy with star-302/304's `+_{\mathrm{c}}`, `\times_{\mathrm{c}}`. The page prints a small subscript s (italic-looking, like the c of the cardinal signs).
- PDF 304, *306·12; PDF 305, *306·25; PDF 306, *306·4, *306·51: the ∃ has a dot over it, written `\dot{\exists}!`.
- PDF 304, *306·13 Dem. (1) and (3): dotted inclusion `\mathrel{\dot{\subset}}`, as in star-303/304.
- PDF 303, summary: "∞_q +_s ∞_q = Λ̇". The Λ has a dot (zoom at 300 dpi), written `\dot{\Lambda}`.
- PDF 305, *306·16: the vincula over "μ ×_c σ", "ν ×_c ρ" and "ν ×_c σ" are kept as `\overline{...}`.
- PDF 305, *306·3 Dem., first line: the dot group after the second ⊃ is a colon (zoom), "⊃ :".
- PDF 305, *306·3 Dem., line [*113·43]: the inner brackets "((ν ×_c τ) +_c (ρ ×_c σ))" are set heavier. Written as ordinary parentheses.
- PDF 309, *306·622 Dem.: "*305·231 (μ −_c 1)/μ" is the substitution notation, a fraction set after the reference. Written `\dfrac{\mu -_{\mathrm{c}} 1}{\mu}`.
- PDF 309, *306·622 Dem.: the ⊢ at the start of all four lines is cut off at the inner margin; only its foot stroke shows. Supplied as ⊢ (comment in the source). The asterisks of the numbers *306·622 to *306·67 are partly cut off too.
- Relation signs read on zooms: *306·52 Dem. has "<" and ">"; *306·6 has slanted ⩽ and "<"; *306·621 has slanted ⩽ and ">" (σ > 1); *306·623, ·624 and ·63 have "<" and slanted ⩽; *306·63 (5) has ">".
- *306·23 is printed without the point after its number (title has no point anyway).
- Line breaks inside displays follow the page.

## Faint marks (kept at the sensible reading, with comments in the source)
- PDF 303 (summary) and PDF 304: a speck under the 6 of "*306·01" in the summary.
- PDF 304, *306·121 Dem., second line: the point before "ρ ×_c ν′" is set low.
- PDF 304, *306·141: a speck before "= 0" after σ.
- PDF 305, *306·15 Dem.: a stray mark after "[*303·66]".
- PDF 305, *306·17 Dem.: a speck under the point of "*303·6".
- PDF 306, *306·51 Dem.: the comma after X in the first line is set high. In the line [*113·671] a speck follows "=", and the + of "ν +_c 1" is broken.
- PDF 308, *306·6: the comma after μ is set low and hooked.

## Conventions to add
- Sum and product of ratios: `+_{\mathrm{s}}`, `\times_{\mathrm{s}}`.
- The substitution notation of a proof ("*305·231 (μ −_c 1)/μ"): `\dfrac{...}{...}` after the reference.
- Vincula used as brackets: `\overline{...}`.

## Renumbered divisions
None.

## References to other entries
- Inside the formulae, the brackets cite *305, *304, *303, *302 and Volume II numbers. They are kept as text, as in star-303/304, with no XREF comments.
- In the prose: "Section C" is linked to `part-6-section-c`.
