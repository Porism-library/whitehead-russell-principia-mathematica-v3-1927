# Notes: star-332 (*332. On the representative of a relation in a family)

Printed pages 367–375, PDF 381–389. File: `source/entries/star-332.ptx`.

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), the book's `transcription/conventions.md`, and the finished
  neighbour `star-330.ptx` to match its layout. Layout used here: summary as a titled `paragraphs`; each definition
  and proposition a `paragraphs` titled with its printed number (`*332·24`), `xml:id` `star-332-24`; statement as an
  `md`; proof as a `p` beginning `<em>Dem.</em>` followed by an `md`, each printed line an `mrow`, with hand tags
  `\tag{1}` and so on; references inside the formulae kept as printed text.
- Prose from the OCR checked against the page image; every formula read from zooms at 270 dpi, strip by strip over
  each page, with 600 dpi zooms for the doubtful places listed below.
- Page comments `<!-- page N (PDF M) -->` at 367/381 through 375/389. Two fall inside a display, between `mrow`s
  (the summary's list runs from PDF 381 onto 382; the proof of *332·64 runs from PDF 387 onto 388).
- Running heads, page numbers, the signature mark "R. & W. III." (PDF 383), and the OCR's "[set sideways on the page: ...]"
  lines (PDF 383, 385, 386, 388, which are the OCR reading the page's own formulae again) left out.
- `./scan validate`: clean, and every reference has its target.

## Counts

59 numbered items (*332·01 and 58 propositions), all present. Displays: the summary has 2 `md` (*332·01; the list
of six propositions, 4 on PDF 381 and 2 on PDF 382, as one `md` of 8 rows); every item has its statement display and,
where printed, its proof display.

## References

- In prose: *303·01 is an `xref` to `star-303-01` (that file holds it). *331·56 and *331·42 (star-331 not yet transcribed)
  are written as printed with `<!-- XREF: star-331, *331·56 -->` and `<!-- XREF: star-331, *331·42 -->`.
  References to *332·21, ·22, ·241, ·37 in the summary are `xref`s with `text="custom"`.
- Inside formulae (brackets of proofs, "*330·6 ." and so on) references are kept as printed text, as star-330 does.

## Doubtful places (all settled on zooms; none unreadable)

- PDF 384, *332·33, second line: a speck over the Q of "(rep_κ‘P) | Q" (600 dpi). It is smaller than the dots of the
  dotted signs and Q̇ means nothing here: read Q, with a comment.
- PDF 386, *332·45, line marked [*332·31·43]: the bar in "rep_κ‘(L | M)" has a blob on its right side (600 dpi), looking
  a little like the hook ↾. It lacks the hook's flag and the argument needs the relative product (L | M): read |, with a comment.
- PDF 386, *332·52, line (2): the bars in "Q̆ | S̆ | P | R" after ⊂̇ are broken (600 dpi). Read as bars, with a comment.
- PDF 386, *332·46: the point after ⊃ in "[*332·43.*330·43] ⊃ . L" is set low, like a comma; read as the point.
- PDF 388, *332·71, last line: "⊢ ⸴ (1)" — the point is printed like a raised comma; read as the point.
- PDF 389, *332·75: the colon after ⊢ has its lower point like a comma; read as the colon.
- PDF 389, *332·82, first Dem line: the superscript after the brace is a ν with its first stroke broken (600 dpi); read ν.
- Specks with no meaning noted in comments: *332·1 (PDF 382, right of the bracket line), *332·36 (PDF 384, before ⊢),
  *332·41 (PDF 385, between L̆ and the bar), *332·63 (PDF 387, after ⊂, below "22", before "Prop"), *332·242 (PDF 383,
  the point after "*332·22" is faint).

## Looks wrong in the original (kept as printed)

- **PDF 387, *332·63**: the subscript of rep in the statement "rep_k“Pot‘P ⊂ κ_ι" is an italic k with an ascender
  (zoomed at 600 dpi), not the κ printed everywhere else. Transcribed `\mathrm{rep}_k`, with a comment. A reviewer may
  prefer κ under the conventions' "κ / k: always kappa"; I kept the print because the glyph is plainly a different letter.
- **PDF 389, *332·82**, first line of the Dem.: "Hp . rep_κ‘(L|M)^ν = {rep_κ‘(L|M)}^ν" — the statement has
  rep_κ‘{rep_κ‘(L|M)}^ν on the right; here rep_κ‘ before the brace is missing. Kept as printed, with a comment.

## Judgments for the reviewer

- **Dotted versus plain signs**, read one by one on zooms: ∃̇ (relation existence) against ∃ (class existence, e.g.
  ∃!(κ_ι ∩ ←⊂̇‘P)); Λ̇ (null relation: *332·13, ·16, ·2, ·22, ·231, ·241, ·62, ·64, ·65, ·67, ·71) against Λ (null class:
  *332·23 line (1)); ṡ in *332·01, ·1, ·13, ·231, ·244 against plain s in s‘ꓷ“κ and s‘Rl“; ∩̇ in *332·26, ·27 and the
  summary (L^σ ∩̇ M^ρ) against plain ∩ in κ_ι ∩ ←⊂̇‘P (no dot seen there at 256–270 dpi).
- **⊂̇ against ⊂**: the C with a point inside (relations) and the plain heavy C (classes: rep_κ“Potid‘L ⊂ κ_ι,
  Pot‘P ⊂ s‘Rl“..., rep_κ“Pot‘P ⊂ ...), read on zooms.
- **←⊂̇‘P**: the C with a point inside, with a left-pointing arrow over it, followed by an inverted comma; written
  `\overleftarrow{\dot{\subset}}\desc P`.
- **Rl** (*332·65, ·73) is set as upright roman "Rl": `\mathrm{Rl}`.
- **Layout of proofs**: as in star-330, every `mrow` starts with `\amp` and continuation lines are indented with
  `\qquad`; the printed alignment of "⊃" and "=" columns is approximated, not reproduced.
- **Summary list**: the six propositions quoted in the summary are one display (`md` with a row each, the two long ones
  in two rows), with the printed number as `\text{*332·32.}` as in star-330's summary.

## Conventions to add

- rep with subscript κ and inverted comma: `\mathrm{rep}_\kappa\desc P`.
- The class of relations containing P (C with a point inside under a left arrow, then ‘): `\overleftarrow{\dot{\subset}}\desc P`.
- "FM conx" (connected families): `\mathit{FM}\,\mathrm{conx}`; "FM conx − 1" likewise.
- Rl: `\mathrm{Rl}`.
- Dotted s (sum of a class of relations): `\dot{s}` (already in use elsewhere in the book); dotted cap `\mathbin{\dot{\cap}}`.
- The relation sign Prm between numbers: `\rho \mathrel{\mathrm{Prm}} \sigma`.

## Renumbered divisions

None.

## Effort

One session: survey and reading of nine pages by zoom strips, then writing, validation, and these notes.
