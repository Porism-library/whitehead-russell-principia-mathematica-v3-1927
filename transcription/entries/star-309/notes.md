# Notes: *309. Multiplication of generalized ratios

Printed pages 309-315, PDF 323-329. File: `source/entries/star-309.ptx`. Manifest: `manifest.md` beside this file.

## What was done

- Pass 1: looked at each page image (PDF 323-329) beside the OCR (`./scan pagetext 323 329`), and wrote the manifest.
  The entry starts at its heading on PDF 323 and ends with *309·51 at the foot of PDF 329. It shares no page with
  *308 or *310.
- Pass 2: transcribed the summary and all 41 numbered items (1 definition, 40 propositions) from zooms of every
  formula (237-256 dpi), with 600-dpi zooms on doubtful signs. The prose was checked against the image. I followed
  the layout of star-305 and star-307: each item is a `paragraphs` titled with its printed number (conventions:
  printed numbers kept), the proof is introduced by an italic *Dem.*, the steps of a proof are hand-tagged `\tag{n}`,
  and the hints in square brackets are text inside the mathematics.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, page by page: PDF 323: 12; PDF 324: 14 (the proof of *309·17 continues onto PDF 325 in a new `md`
  after the page comment); PDF 325-329 checked the same way. Each statement and each *Dem.* is one display.

## Cross-references

- In the prose: *308 → `star-308`, *305 → `star-305` (whole entries); *309·37 → `star-309-37`.
- The hints in brackets (*305·2, *307·25, *308·41, ...) are kept as text inside the mathematics, as in the
  neighbouring entries; they carry no XREF comments.

## Judgments for the reviewer

- Notation follows star-305/star-307: ×_s, +_s, −_s are written `\times_s`, `+_s`, `-_s` (an italic s, as printed).
  star-306 writes `\times_{\mathrm{s}}`, so the book is not consistent here (see "Conventions to add"). ×_g, +_g, <_g
  are written with an italic g; ×_c and −_c are written `\times_{\mathrm{c}}`, `-_{\mathrm{c}}`.
- The union in *309·01, *309·1, the proof of *309·131 and step (1) of *309·17 is the dotted cup (union of
  relations, `\mathbin{\dot{\cup}}`), read at 600 dpi on PDF 324. The union in the hypothesis of *309·17 (PDF 324)
  and in step (9) of its proof (PDF 325) is a plain ∪ (union of classes).
- *309·25 step (3) (PDF 326): the substitution sign "(1) A′, Ă over X, A" is written `(1)\,\frac{A', \breve{A}}{X, A}`.
- *309·32 (PDF 326): the bold double parentheses "((λ ×_c ρ) −_c (μ ×_c ν))" are written as plain nested parentheses.
- Alignment of the continuation lines ("= Z̆", "= 1/1") is approximated with `\qquad`, as in the neighbouring entries.

## Damaged or faint marks (kept at their sensible reading, with a comment in the file)

- PDF 323: a speck between "As" and "in" in the summary; a speck between "X," and "Y" in the summary *309·143; a speck
  over the "n" of "Cnv" in *309·101; the 0 of "*309·1" in the hint of *309·11 is broken.
- PDF 324: "Dem." of *309·131 is printed with a broken m (it reads like "Den.").
- PDF 325: a speck at the foot of the first ⊢ in the proof of *309·24. A dot that seems to stand over the X in step (9)
  of *309·17 is the breve of the line above (checked at 600 dpi).
- PDF 327: in the proof of *309·36 the point after "(1)" is printed low, like a comma; a speck under the Y of
  *309·361.
- PDF 328: in step (1) of *309·362 the closing parenthesis before "}|Cnv" is broken, with only a faint trace left. It
  is supplied, since the brackets require it. In *309·41 a speck stands over the Y of the first line, and the
  subscript of "+_g" in the [*305·31.*309·13] line is damaged (it reads like q); it is read as g.

## Looks wrong in the original (kept as printed)

- *309·33, PDF 327, the [*303·38] line: "{(λ ×_c σ ×_c ρ) − (μ ×_c ν ×_c σ)}". The minus between the brackets has no
  subscript c (600 dpi), where the line above has −_c.
- *309·32, PDF 326, step (1): "/μ ×_c ρ" without brackets round the denominator, as printed.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- Subscripts of the ratio operations: the italic s and g of ×_s, +_s, −_s, ×_g, +_g, <_g, written `\times_s`, `\times_g`
  and so on, as star-305 writes them. star-306 writes `\times_{\mathrm{s}}`, `+_{\mathrm{s}}`, so one of the two
  should be chosen for the book.
- The union of relations (a cup with a dot inside) is `\mathbin{\dot{\cup}}`, as star-307 writes it.
