# Notes: *310. The series of real numbers (star-310)

Printed pages 316–319, PDF 330–333. Heading on PDF 330; the entry ends with *310·33 on PDF 333
(rest of that page blank); *311 begins on PDF 334.

## What was done

- Pass 1: read the four page images with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the images line by line; every formula read from
  zooms (`zoom/p330a`–`p333d`). Structure follows star-309: a `paragraphs` "Summary of *310"
  (italic run-in head), then one `paragraphs` per definition/proposition titled with its
  printed number (`star-310-01` … `star-310-33`), proofs as `<em>Dem.</em>` plus a display,
  proof lines labelled with `\tag{n}`. Page comments at 316 (PDF 330), 317 (331), 318 (332),
  319 (333).
- Pass 3: `./scan validate` clean; every reference has its target.

Display count: PDF 330 none; PDF 331 two in the summary (*310·01–011, *310·02–03) + five
definitions + *310·1 + *310·11 = 9; PDF 332 19 (with the Dem. of *310·13); PDF 333 3. The file
matches.

## References

- `*212` (twice, PDF 330, 331): Volume II, XREF comment, not in this book.
- `*275` → `xref` to `star-275`; `*314` → `xref` to `star-314`.
- `*310·15`, `*310·16`, `*310·33` in the summary → `xref` to `star-310-15`, `-16`, `-33`.
- Numbers in the brackets of proofs kept as text (as in star-309).

## Judgments for the reviewer

- **Θ** (bold capital theta, the series of real numbers) written `\Theta`; θ (relation-number of
  the continuum) `\theta`. The bold weight is not reproduced. (PDF 330–333)
- **Segment sign** ς'H written `\varsigma\desc H`, as in the rest of the book. The *relational
  sum* ṡ is `\dot{s}`; the italic *s* of *310·13 (`s'C'Θ`, sum of a class) is plain `s` (PDF 332).
- **Signs of *310·011, ·021** (arrowhead then +) are `\addtermleft`; in *310·15 the signs
  "+ then arrowhead" are `\addterm` and the reverse `\addtermleft`, read by shape, though here
  they join a class (C'H) rather than a term (PDF 331, 332).
- **Sign of *310·03** (+ with an upward arrow through it) is `\relsum` (PDF 331).
- **Dotted 1 and +** in "1̇ +̇ Nr'Θ +̇ 1̇ = θ" and "Nr'Θ' +̇ 1̇ = θ": dots seen on the zoom
  (PDF 331).
- The leading "−" in "(−ι'Λ − ι'D'H)" (*310·01, ·02) is the complement sign, kept as a bare
  minus (PDF 331).
- `|Cnv"ν` written `\mathbin{|}\mathrm{Cnv}\pdesc\nu`, following star-309's `X | Cnv`.
- Footnote "Chap. xxxiii" is printed in small capitals; written "Chap. XXXIII" (PDF 330).
- Line-end hyphenations joined: "inde-pendent", "con-venient", "corre-sponding".

## Faint marks (kept at their sensible reading, commented in the file)

- PDF 331, *310·11: a raised speck after the number, like an asterisk; there is no footnote.
- PDF 332, *310·14: a speck below the assertion sign.
- PDF 332, *310·18: a speck between "ν" and ". ≡".

## Looks wrong in the original

Nothing confirmed. (The Dem. of *310·13 proves only the first half explicitly; transcribed as
printed, not a misprint.)

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- Bold Θ of the real numbers (*310 onwards): `\Theta`.
- Relational sum ṡ: `\dot{s}` (already the practice in other entries); "smor" as
  `\mathrel{\mathrm{smor}}`.
