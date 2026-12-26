# Notes: *335. Initial families (star-335)

PDF pages 404–406 (printed 390–392). The entry begins at its heading on PDF 404 and runs to
the foot of PDF 406; *336 begins on a fresh page (PDF 407).

## What was done

- Pass 1: read the three pages with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; every formula read from zooms
  (300 dpi, 600 dpi for doubtful glyphs). Markup follows star-333 (the nearest finished
  entry): the summary is a `paragraphs`, each definition or proposition a `paragraphs`
  titled with its printed number and `xml:id` `star-335-NN`; proof hints kept as text;
  proof lines labelled with `\tag{n}`. The summary's references to *335·16, ·17, ·18, ·3
  are `xref`s with `text="custom"`.
- Page comments for pages 390, 391, 392.
- Display count checked against the page: PDF 404 seven, PDF 405 fourteen, PDF 406 nine;
  the file has the same.
- Pass 3: `./scan validate` clean, every reference has its target.

## Looks wrong in the original (kept as printed)

- PDF 404, *335·11 Dem. line (3): the last term is printed ṡ‘κ∂‘a with ∂ full size on the
  line (zoomed at 600 dpi), not κ_∂ as everywhere else. Transcribed `\kappa\partial`.

## Faint or broken marks (sensible reading kept, comment in the file)

- PDF 405, *335·17 Dem. line (1): the inverted comma after T is printed overlapping the T;
  read T‘init‘κ.
- PDF 405, *335·18 Dem.: label "(2," with the closing bracket broken; read (2). A speck after
  the ":" in line (3); not transcribed.
- PDF 406, *335·24: the dots after ⊢ are worn; read ":." (the line ends in ":").
- PDF 406, *335·26 Dem. line (2): a speck after D‘S; not transcribed.
- PDF 406, *335·3: the n of "init" damaged; read init.

## Judgments for the reviewer

- PDF 404, summary: the sign between (+ₛX) and C‘H′ (three times) is an upright stroke with a
  barb at the top and at the foot, both pointing right (zoomed at 600 dpi): written
  `\fieldlim` (relation with limited field, *36), as the conventions describe that sign.
- PDF 404, *335·01: the iota with a breve over it is `\breve{\iota}` (as star-250 ff.).
- PDF 406, *335·26: "D ↾ κ", hook with barb at top right, written `\restriction`.
- The arrows over ṡ‘κ cover "ṡ‘κ" (and the ∂ subscript), so `\overrightarrow{\dot{s}\desc\kappa}\desc a`,
  as in star-331. The dot on s under the arrow in *335·15 confirmed at 600 dpi.
- "≠" is printed as = with a vertical stroke: `\neq` (as star-333).
- Horizontal spacing inside proof displays imitates the page's alignment roughly with
  `\qquad`; not exact.

## Conventions to add

- Italic FM (the class of families): earlier entries differ (star-331 `\boldsymbol{FM}`,
  star-330/star-333 `\mathit{FM}`). I followed star-333: `\mathit{FM}`. The book should fix one.

## Renumbered divisions

None.

## References to other entries

None in the prose; the hints inside proofs (*334·05, *331·23, *71·162, ...) are kept as text,
as in star-333.
