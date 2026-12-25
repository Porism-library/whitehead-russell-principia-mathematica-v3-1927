# Notes: *311. Addition of concordant real numbers

Printed pages 320-326, PDF 334-340.  File: `source/entries/star-311.ptx`.

## What was done

- Pass 1: read the seven pages with the OCR text beside them; manifest in `manifest.md`.
- Pass 2: the summary (prose from the OCR, read against the image; five displays) and every
  definition and proposition from *311·01 to *311·75 (52 items), each a `paragraphs` titled
  with its printed number and given the id `star-311-` + the digits after the point, as in
  the finished entries star-305 to star-309.  All mathematics read from zooms (250-300 dpi,
  600 dpi where a letter was in doubt).  Proof lines keep their hand labels (1), (2), ... as
  `\tag`.  Page comments at each printed page.
- Pass 3: `./scan validate` clean; every reference has a target.

## Macro added to `source/main.ptx`

- `\dblop{#1}` = `\mathbin{\underset{,,}{#1}}`: an operator sign with the double inverted
  comma set beneath it (*38's notation), here `s‘μ +_g‘‘ν` with ",," under `+_g`
  (PDF 334, 335, 336, 337, 338, 340), and `ξ +_g Y` with ",," under the sign (*311·26, PDF 336).
  Its look in the built PDF and HTML should be checked by the worker.

## Unreadable

- **PDF 337, top of the page.**  The scan masks the top of the page: the running head shows
  only "SEC", the first proposition's number only "*31", and its enunciation (and the
  "Dem." line, if any; only a few dots show) are lost.  I supplied the number *311·31 (the
  page begins with its proof, and *311·32 and *311·33 cite *311·31); the enunciation is not
  supplied.  `UNREADABLE` comments are in the file.  A clean copy of p. 323 is needed to
  complete *311·31.

## Broken letters (kept at the sensible reading, with a comment)

- PDF 336, *311·25: "Intin ax" (the f broken), transcribed "Infin ax".
- PDF 338, *311·6: "Iufin ax" (the n broken), transcribed "Infin ax".
- PDF 334, summary: a speck after "member" ("is not a member, of ξ" in the OCR), left out.

## What looks wrong in the original (kept as printed)

- PDF 336, *311·26 Dem., second line: "H_*‘‘η" is printed without the arrow that the first
  line's "→H_*‘Y" has.  Kept without an arrow.
- PDF 337, *311·51 Dem.: the first hint is "*38·13" (zoomed); kept.

## Judgments for the reviewer

- `+_p`, `+_g`, `-_s`, `-_g`, `\times_s`, `\Theta_n`, `\Theta_g` written with italic subscripts
  (as printed, and as star-308/309 write them); the cardinal `+_c` in *311·51 as
  `+_{\mathrm{c}}`, as star-306 writes it.
- The arrow over "H_*" (PDF 335, 336) is written `\overrightarrow{H_*}` (the arrow spans the
  letter and the star, as star-300 writes `\overrightarrow{R_*}`); the left arrow over H is
  `\overleftarrow{H}`.
- `H_ε` (PDF 337, 338) as `H_\epsilon`.
- The struck identity sign (PDF 336 *311·27, PDF 337 *311·45) as `\neq`.
- "C‘H′" in the summary (PDF 334): the prime read on the image.
- The summary's references "*311·12·121", "*304·49·34", "*311·621·64" are split into two
  `xref`s each (the second with the text "·121" and so on).
- *40·7 (PDF 334) is in Volume I: `XREF` comment.

## Display count

PDF 334: 2 (summary).  PDF 335: 3 summary displays + *311·01 to *311·21.  The file has one
`md` per enunciation and one per proof, as in the neighbouring entries.

## Renumbered divisions

None.

## Conventions to add

- The operator with ",," beneath it (*38's notation, s‘μ +_g‘‘ν with ",," under +_g): the
  macro `\dblop{...}`.
