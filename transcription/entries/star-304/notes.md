# Notes: *304. The series of ratios (star-304)

## What was done
- Pass 1: read PDF 292–296 (printed 278–282) against the OCR; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-304.ptx`. Prose comes from the OCR, checked against the page images. Every formula was read from zooms (256 dpi, and 600 dpi for the doubtful glyphs). The layout follows star-302 (the finished Part VI neighbour): a summary `paragraphs`, then one `paragraphs` per printed number, titled with that number. Proofs ("Dem.") are aligned `md` displays with `\tag{n}` for the step numbers. References inside the formulae are kept as text, as in star-302.
- References in the summary's prose are `xref text="custom"` to this entry's propositions. "*273" is an `xref` to `star-273` (the whole entry).
- Page comments: 278 (PDF 292) to 282 (PDF 296). The page-282 comment sits inside the proof of *304·32, which runs across the page turn.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added; no figures.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)
- PDF 293, *304·1: the right-hand side has no "σ ≠ 0", which the definition *304·01 has (on both PDF 292 and 293).
- PDF 294, *304·21 Dem., line (1): "Y = (ρ/σ) ↾ t₁₁‘u" prints an italic u, not μ (600 dpi zoom: no descender).

## Judgments for the reviewer
- PDF 293 and elsewhere: the hook before t₁₁‘μ, and before Rel num in *304·5, is written `\restriction`, per the conventions.
- PDF 296, *304·51 and its line (1): the hook is printed in a different shape, a thin upward harpoon ↾, not the bracket-like hook. I took it as the same sign in another fount and also wrote `\restriction` (with a comment in the source).
- PDF 295–296, *304·27, ·43, ·5, ·51: the ∃ before H, H′, X and 0_q has a dot over it. Written `\dot{\exists}!`.
- PDF 296, *304·47: "1̇ +̇ η", with a dot over both the 1 and the + (600 dpi). Written `\dot{1} \mathbin{\dot{+}} \eta`.
- PDF 296, *304·46: the sign in "0_q ←+ H" is written with the book macro `\addtermleft`.
- PDF 293, *304·2: the dotted inclusion "H ⊂̇ J" is written `\mathrel{\dot{\subset}}`, as in star-250.
- PDF 293, summary: "t₀₀‘λ"; the subscript is two zeros (600 dpi).
- Relation signs read on zooms: *304·27 Dem. has "μ ⩾ 1" (slanted) and "ν > 1"; *304·251 and *304·32 have slanted ⩽ and ⩾; *304·28 (1) has "μ > 1"; *304·22 has "<", "=", ">".
- Line breaks inside displays follow the page.

## Faint marks (kept at the sensible reading, with comments in the source)
- PDF 293, *304·13 Dem.: a speck under the point before "*304·1".
- PDF 294, *304·211: a speck over the last <.
- PDF 294, *304·22: a speck over ν.
- PDF 296, *304·53: a speck below ⊢.

## Conventions to add
- "Less than" among ratios: `X \lt_r Y` (subscript r).
- The dotted existence sign: `\dot{\exists}!`.
- Cardinal subtraction: `-_{\mathrm{c}}`, beside star-302's `\times_{\mathrm{c}}` and `+_{\mathrm{c}}`.
- `t_{11}\desc\mu`, `t_{00}\desc\lambda`, `0_q`, `\infty_q`, `\mathrm{Rat\,def}`, `\mathrm{Rel\,num}`, `\mathrm{Infin\,ax}`.

## Renumbered divisions
None.

## References to other entries
- Inside the formulae, the brackets cite *303, *302, *300, *273 and Volume II numbers. They are kept as text, as in star-302, with no XREF comments.
- In the prose there is one, "*273", linked to `star-273`.
