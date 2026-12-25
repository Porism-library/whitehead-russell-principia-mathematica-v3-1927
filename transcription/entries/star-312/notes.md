# Notes: star-312 (*312. Algebraic addition of real numbers)

PDF pages 341–346, printed pages 327–332. File: `source/entries/star-312.ptx`.

## What was done

- Pass 1: I read all six page images alongside the OCR (`./scan pagetext 341 346`) and wrote
  `manifest.md`.
- Pass 2: I transcribed the whole entry, from the heading on PDF 341 to *312·58 on PDF 346
  (the rest of PDF 346 is blank; *313 begins on PDF 347). I read the prose from the OCR and
  checked it against zooms. I read every formula from zooms at 263 dpi, and the doubtful signs
  at 600–1200 dpi. The layout follows star-308 and star-310: one `paragraphs` for each printed
  number, titled with the number; `<em>Dem.</em>` followed by an `md`; the hints are kept as
  text inside the formulae; proof lines carry `\tag{n}`.
- Pass 3: `./scan validate` is clean, and every reference has a target.
- No macros were added to `main.ptx`. There are no figures.

## Settled signs (for the reviewer to check)

- **Dotted cup**: every Θ ∪ Θ_n (summary, PDF 341; *312·18, ·181 on PDF 342; *312·22, ·23 on
  PDF 343; *312·43, ·44, ·451 on PDF 344) has a dot inside the cup, checked at 600 dpi on
  PDF 341, 342 (twice), 343 and 344. I wrote it `\mathbin{\dot{\cup}}`, as star-307 and
  star-308 write the cup with a dot inside. The cup of *312·02 (PDF 341, both places) and
  *312·3 (PDF 343) is plain, written `\cup`.
- **Breve**: *312·22 and *312·23 (PDF 343) print Θ̆_n, with a breve, inside the dotted cup.
  The same expressions elsewhere have no breve; I kept each as printed.
- **+_a in the summary's *312·02 (PDF 341)**: the subscript is a broken "a" with a tail, which
  looks a little like α. I read it as a, the subscript of the algebraic sum throughout the entry,
  including the repeat of *312·02 below. There is a comment in the file.
- **Dot group in *312·21 Dem., first line (PDF 343)**: after "μ, ν ε C‘Θ_g" the page shows a
  colon and a period (":."), with one more dot set well above them. At 1200 dpi the extra dot
  sits higher than the colon's top dot, so I read it as a speck and transcribed ":.". This
  matches the ":." that closes the same scope at the end of the third line. The reading matters
  for the bracketing, so please check it.

## Looks wrong in the original (kept as printed)

- *312·1 (PDF 342): the hint reads "[(*311·01)]" (confirmed at 600 dpi). The definition being
  used is *312·01.
- *312·55 Dem., second line (PDF 345): "Cuv" for "Cnv". The n is turned; confirmed at 600 dpi.
  Kept as `\mathrm{Cuv}`, with a comment.

## Faint marks (kept at the sensible reading, with a comment in the file)

- PDF 341: a speck over the ν of "λ, μ, ν ε" in the summary's *312·01, and a speck below
  "axiom".
- PDF 342: specks in *312·18 (over the bracket and over the reference); a speck below the
  assertion sign of *312·201.
- PDF 343: the opening bracket of "[*310·16]" in the *312·22 Dem. is broken and looks like a
  brace; transcribed as "[".
- PDF 344: a speck below the colon after the assertion sign of *312·43; the period of that
  "Dem." is faint.
- PDF 345: a speck after the closing bracket of *312·47.
- PDF 346: a speck below a period in the *312·56 Dem.

## References

- "As in *308" in the summary is an `xref` to `star-308`.
- References to *312 propositions inside the formulae (summary, hints) are kept as text,
  following the book's practice. All propositions have ids `star-312-<digits>`, for other entries
  to link to.
- Hints that cite *310, *311 and Volume II are kept as text inside the formulae, as the
  neighbouring entries do.

## Renumbered divisions

None.

## Conventions to add

- The sum, difference and algebraic sum of real numbers (+_p, −_p, +_a, from *311 and *312)
  are written `\mathbin{+_p}`, `\mathbin{-_p}`, `\mathbin{+_a}`, in the pattern of star-308's
  `\mathbin{+_s}`.
- "concord(…)" is `\mathrm{concord}(\ldots)`; "Infin ax" is `\mathrm{Infin\,ax}`, as in star-310.
