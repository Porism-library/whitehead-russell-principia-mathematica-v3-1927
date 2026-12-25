# Notes: *301. Numerically defined powers of relations

Printed pages 244-250, PDF pages 258-264. From the chapter heading (PDF 258) to the foot of PDF 264;
*302 starts on PDF 265.

## What was done

- Pass 1: read all seven pages with the OCR beside them; manifest in `manifest.md`.
- Pass 2: `source/entries/star-301.ptx`. Prose from the OCR, checked line by line against zooms
  (italic *i.e.*, *I.e.*, *Dem.* as `em`). Every formula read from zooms at 260-300 dpi, and at
  600 dpi where a superscript or a sign was in doubt (the t-exponents, *301·3, *301·242, *301·41,
  the Λ̇ of the summary, the (U_ξ) indices of *301·505). Markup follows star-262 and star-264: the summary is a `paragraphs`
  "Summary of *301"; each definition and proposition is a `paragraphs` titled with its printed
  number (`star-301-01`, `star-301-1`, `star-301-101`, ...); demonstration lines are `mrow`s with
  hand tags `\tag{1}` etc.; citations inside formulae are kept as text.
- References in prose: *301·41 and *301·01·02 are `xref`s with custom text; *300·48 (PDF 263) is
  text with `<!-- XREF: star-300, *300·48 -->`. The summary display labelled (1) (PDF 258) is an
  `mrow` with `xml:id="star-301-summary-eq-1"` and `\tag{1}`; "in (1)" points to it.
- Pass 3: `./scan validate`: clean; every reference has its target.
- No new macros; no figures.

## Signs (reviewer please check)

- `\fieldlim` for the bracket-like sign with barbs at the top and at the foot (U ⫡ t³‘R,
  (−c 1) ⫡ (NC induct − ι‘Λ), C‘U ⫡ (t²‘C‘R), (+c ξ) ⫡ C‘U), as in star-264. `\restriction` for
  the hook with one barb at the top (I ↾ C‘R).
- `\mathrel{\dot{\subset}}` for the C with a point inside (R ⋐ I, PDF 260, 263), as in star-259.
- `\mathbin{\|}` for the double bar ((|R) ‖ Ŭ₁); `(\mathbin{|} R)` for the bar used as an operator.
- The cup in the example of PDF 259 has a point inside: `\mathbin{\dot{\cup}}`.
- `+_{\mathrm{c}}`, `-_{\mathrm{c}}`, `\times_{\mathrm{c}}` as in star-262.
- Dotted ∃ (`\dot{\exists}!`) in *301·32, ·41, ·505, ·51; undotted elsewhere, each read on a zoom.

## What looks wrong in the original (kept as printed)

- PDF 259 vs 260: *301·02 has (0 ∩ t³‘R) in the summary (PDF 259) and (0 ∩ t²‘R) in the list of
  propositions (PDF 260); both read at 600 dpi.
- PDF 262: *301·242: the statement's exponent ends "σ −c μ +c ν +c" with no 1 (600 dpi); the
  demonstration ends with σ −c μ +c ν +c 1.
- PDF 262: *301·24: hypothesis "ν < μ", but line (1) of the demonstration has "ν ⩽ σ".
- PDF 263: *301·41: "R, S ε Rel num" in the hypothesis, then "R^μ ∩̇ R^ν".
- PDF 264: *301·52: D‘U in the statement, ꓷ‘U in the demonstration.

## Judgments

- PDF 259: "After this, R⁵ = R⁵ | R = R⁵ | R² = etc.": all three exponents look like the same
  5 at 600 dpi (one might expect R⁶ first); transcribed as printed.
- PDF 259: "Thus we now put R_p = (|R) ‖ Ŭ₁ Dft." is set on the line of its lead-in words; made a
  display, as the formula stands apart.
- PDF 258: the label of display (1) is followed by a full stop on the page ("(1)."), not kept.
- PDF 259: the three final definitions (*301·01-·03) are one `md` of three rows, without ids
  (the ids are on the propositions' own copies on PDF 260).
- Specks that do not change the meaning, noted in comments only: under the R of "(Q | R)"
  (PDF 258), after the a of the last "(a, x, y, z)" (PDF 259), over the 5 of "*301·504" (PDF 260),
  in the margins of *301·13 (PDF 261), *301·201 (PDF 262), *301·4 (PDF 263).
- The OCR's sideways lines at the foot of PDF 263 and 264 are not on the page images; ignored.
  The signature mark "17" (PDF 263) is left out.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- The cardinal signs +c, −c, ×c are `+_{\mathrm{c}}`, `-_{\mathrm{c}}`, `\times_{\mathrm{c}}` (as star-262 already writes them).
- Relational inclusion (C with a point inside) is `\mathrel{\dot{\subset}}` (as star-259).
- The double bar of *43 (R ‖ S) is `\mathbin{\|}`; the relative product is `\mathbin{|}`.
