# Notes: *334. Serial families (star-334)

Printed pages 383–389, PDF 397–403. Transcribed into `source/entries/star-334.ptx`.

## What was done

- Pass 1: read the seven page images with the OCR beside them; manifest in `manifest.md`.
  The entry runs from its heading on PDF 397 to the foot of PDF 403 (the rest of the page is
  blank); nothing of *333 or *335 shares its pages.
- Pass 2: prose from the OCR checked against zooms of every paragraph; every formula read from
  zooms (300 dpi, 600 dpi for single glyphs). The layout follows star-332 and star-333: the summary
  is a `paragraphs` titled "Summary of *334"; each definition and proposition is a `paragraphs`
  titled with its printed number, id `star-334-` + digits; numbered proof lines use `\tag{n}`;
  hints inside formulae are text. Running heads, page numbers and the signature mark "R. & W. III."
  (PDF 399) are left out. Page comments mark printed pages 383–389.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count per page (page / file): PDF 397 3/3; 398 7/7; 399 the summary's 4 (*334·04,
  *334·3 with *334·31 as one display of two lines, D‘‘κ = Ɑ‘‘κ, *334·42) and the 8 items after
  the rule; 400–403 one display per enunciation and one per proof.
- No new macros. No figures.

## References

- In prose: *331·23, *331·32, *331·4 are `xref`s to `star-331-23`, `star-331-32`, `star-331-4`
  (that file already holds them); *334·11, *334·4, *334·41 are `xref`s inside this entry.
- "the next Section but one" (PDF 399; Section D, cyclic families) and "Part VI" are kept as
  words, with no link.
- Hints inside formulae ([*331·23], *41·51, and so on) are text, as in the sibling entries.

## Looks wrong in the original (kept as printed)

- PDF 399, proof of *334·11, last two lines: "α ∈ s‘Ɑ‘‘κ" has Greek α where the rest of the
  proposition has italic a. At 600 dpi, beside "a ∈ trs‘κ" on the same line, the glyph is clearly
  α (round, open on the right, no hook at the top). Kept as `\alpha`, with a comment.
- PDF 398, summary: "any member s‘Ɑ‘‘κ is a transitive point" is printed without "of". Kept.

## Faint or broken marks (read at the sensible reading, with a comment)

- PDF 397: "constitute": the n is broken and looks like u.
- PDF 398, *334·27 in the summary: "counex" (a broken n) is read as connex, and the faint dot over
  Λ as Λ̇ (`\dot{\Lambda}`), as in the formal *334·27 and *334·31.
- PDF 399, *334·01 in the list of definitions: the ∂ of the first arrowed ṡ‘κ∂ sits on the
  line, not as a subscript. Written as a subscript, as the summary's *334·01 on PDF 397 prints it.
- PDF 400, *334·12: "tis‘κ" (a broken r) is read as trs‘κ.
- PDF 401, *334·27 proof; PDF 402, *334·44 proof; PDF 403, *334·5 proof: specks, not transcribed.

## Judgments for the reviewer

- PDF 401, proof of *334·253, line 1: "p‘C‘‘κ = s‘Ɑ‘‘κ" has no ι on the κ (checked at 600 dpi),
  though the hypothesis is about C‘‘κ_ι. Kept as printed. It is not obviously a misprint.
- PDF 397 and 399, *334·05: the definition has "κ ∩ Cnv‘‘κ ⊂ Rl‘I", while the prose speaks of
  members of κ∂. Kept as printed; not flagged as an error.
- PDF 399: the sign in "(+_g X) ⥏ C‘H_g" (three times) is the stroke with barbs at the top and
  the foot, read at 600 dpi: `\fieldlim`, as conventions.md describes it.
- PDF 402, *334·4 proof: "*33·2·21" is printed with two points (checked at 600 dpi). Kept.
- The summary's *334·3 and *334·31 (PDF 399), printed on consecutive lines, form one `md` with
  two `mrow`s.
- C with a point inside (`\mathrel{\dot{\subset}}`) and plain ⊂ were told apart on zooms:
  dotted in *334·09, *334·14 (1), *334·16, *334·3 (1), *334·5, and in the summary's "ṡ‘κ∂ ⋐ J"
  and "(ṡ‘κ∂)² ⋐ J"; plain in *334·01, *334·05, *334·11–·13, *334·131, *334·132, *334·15,
  *334·19 and *334·32.
- s is undotted in "s‘κ∂ |,,‘‘κ∂" (*334·11–·13) and "s‘κ |,,‘‘κ" (*334·15), and dotted in
  ṡ‘κ∂ everywhere else.

## Conventions to add

- **FM**: star-331 writes `\boldsymbol{FM}`; star-330, star-332 and star-333 write `\mathit{FM}`.
  This entry follows the majority, `\mathit{FM}`. The book should fix one.
- **Dotted s**: the sum of a class of relations is `\dot{s}`; with an arrow over ṡ‘κ∂, it is
  `\overrightarrow{\dot{s}\desc\kappa_\partial}` (as star-331).
- **Relative product of classes**: the stroke with ",," beneath it is `\dblop{|}` (as star-330,
  star-331).

## Renumbered divisions

None.
