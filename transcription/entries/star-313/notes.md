# Notes: *313. Multiplication of real numbers

Printed pages 333-335, PDF 347-349.  File: `source/entries/star-313.ptx`.

## What was done

- Pass 1: read the three pages with the OCR text beside them; manifest in `manifest.md`.
- Pass 2: the summary (prose from the OCR, read against the image; one display, *313·01)
  and every definition and proposition from *313·01 to *313·55 (32 items), each a
  `paragraphs` titled with its printed number, id `star-313-` + the digits after the point,
  as in star-305 to star-311.  The two prose paragraphs between propositions ("Proofs in
  this number ...", PDF 347; "The following propositions ...", PDF 348) are chapter-level
  `p`.  All mathematics read from zooms (260-280 dpi; 600 dpi for the doubtful places).
  Proof lines keep their hand labels (1), (2), (3) as `\tag`.  Page comments at each
  printed page.  References in the summary are `xref`s (*309, *311 to the chapters,
  *313·55 to its item); hints inside formulae are kept as text, as in the neighbours.
- Pass 3: `./scan validate` clean; every reference has its target.

No macro added; no figures.

## Unreadable

Nothing.

## Broken letters and specks (kept at the sensible reading, with a comment)

- PDF 348, *313·52: "Iufin ax" (the n broken), transcribed "Infin ax".
- PDF 349, *313·54: "Infiu ax" (the n broken), transcribed "Infin ax".
- PDF 347: a speck in the margin before "Thus if μ, ν ..."; left out.
- PDF 348, *313·51: a speck between "(ν ×_a λ)" and "+_a"; left out.

## What looks wrong in the original (kept as printed)

- PDF 348, *313·53 Dem., line (2): "= Cnv‘‘{(λ ×_a ν) +_a (μ ×_a ν)}" is printed without the
  bar before "Cnv" that line (1) and *313·25, ·26 have (zoomed at 600 dpi: no bar).
  Kept as `\mathrm{Cnv}` with a comment.

## Judgments for the reviewer

- The subscript of ×_a, +_a is read as italic Latin a (hooked top, narrow; 600-dpi zoom of
  *313·11, PDF 347), not α.
- ×_a, ×_g, ×_s, +_a, +_g written with italic subscripts, as star-309 and star-311 write
  ×_g, ×_s, +_g, +_p.
- The ",," set under ×_g (*313·01, ·12) and ×_s (*313·21 to ·24) is the book macro
  `\dblop`; in *313·24 the operator stands alone in brackets, `(\mu \dblop{\times_s})`,
  followed by ‘‘.
- The breve over Z' (PDF 348, *313·511) as `\breve{Z}'`.
- The struck identity sign in *313·41 (PDF 348) as `\neq`.
- *313·43 (PDF 348) dots read as "⊢ :. μ = ι‘0_q . ∨ . ν = ι‘0_q : μ, ν ∈ C‘Θ_g : ⊃ ."
- *313·54 Dem. (PDF 349): the line "= λ ×_a ν ." ends with a full stop, transcribed.
- The horizontal spacing of the proofs' continuation lines is approximate (`\qquad`s),
  as in the neighbouring entries.

## Display count

PDF 347: 14 (the summary's *313·01, then *313·01, ·11, ·12, ·21-·26, ·31-·34).
PDF 348: 18 enunciations/proofs (·35, ·351, ·36, ·37, ·38, ·41-·46, ·51, ·511 + Dem.,
·52 + Dem., ·53 + Dem.).  PDF 349: 3 (·54 + Dem., ·55).  The file has one `md` per
enunciation and one per proof: 35, matching 14 + 18 + 3.

## Renumbered divisions

None.

## Conventions to add

None new (×_a with italic subscript a, if the book wants it fixed).
