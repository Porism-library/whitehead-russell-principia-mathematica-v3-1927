# Notes: Section D, Well-ordered series (part-5-section-d)

Printed pages 1–3, PDF 15–17. Transcribed from the heading "SECTION D. / WELL-ORDERED
SERIES." (top of PDF 15) to the end of PDF 17; `star-250` begins on PDF 18.

## What was done

- Pass 1: read the three page images with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the images; every formula read from
  300- and 600-dpi zooms. Page comments for pages 1, 2, 3.
- Pass 3: `./scan validate` clean, every reference has its target. (Five warnings about
  typed ’ in "σ's", "Zermelo's", "Burali-Forti's" were removed by using the ASCII apostrophe.)
- Displays: PDF 15 none, PDF 16 one, PDF 17 three; the file has four `md`.

## Structure

- The italic heading "Summary of Section D." is a `paragraphs` with that title
  (`part-5-section-d-summary`), holding all the prose. PreTeXt sets it as a bold run-in
  heading, the original as an italic line by itself.
- Chapter title kept as given ("Section D: Well-ordered series"); the scan prints
  "SECTION D." and "WELL-ORDERED SERIES." on two lines (comment in the file).
- The three propositions quoted from *258 (PDF 17) are displays with the printed number
  written as `\text{*258·34.}` at the start of the display. They are *258's items, not this
  entry's, so they have no `xml:id`. Their `XREF` comment stands just before each `md`, not
  directly after the number, because the number is inside the mathematics.

## Macros added to main.ptx (Conventions to add)

- `\desc` = `\mathord{\text{‘}}`, the single inverted comma (R‘y). conventions.md asks for a
  distinct operator sign but names none; this entry is the first to need one.
- `\pdesc` = `\mathord{\text{“}}`, the double inverted comma (R“β).
- `\addterm` = `\mathbin{{+}\mkern-14mu\rightarrow}`, the arrow with a vertical stroke (⇸)
  of P ⇸ C‘P (PDF 16). MathJax has no ⇸, so it is built by laying + over →. **Check it in
  the HTML and PDF builds.**
- Star numbers in prose are written with an ASCII asterisk and a middle dot U+00B7
  ("*206·14"), as survey.yml writes them.
- Dot groups are typed as `.` and `:` with thin spaces round them (`\,.\supset :\,`).
- `\varsigma` for the curly s of ς‘P_*, ς‘P and the subscript of P_ς (PDF 16).
- The hook after P in "P↾;→P;P↾ꓷ‘P", "P↾“→P“C‘P" and "min_P ↾ Cl ex‘μ" (PDF 16, 17) is
  `\restriction`, as conventions.md says. Here it is printed as a bracket with a tail at the
  foot; *253's summary (PDF 46) uses the same sign in the same expressions.
- "Cl ex", "min", "exp", "Nr", "Rl", "Rel² excl", "smor", "Mult ax", "Cls" are upright
  (`\mathrm`).

## Judgments for the reviewer

- PDF 15: "Hence C‘P, which is min_P“Cl ex‘C‘P, is a member of the multiplicative class of
  Cl ex‘C‘P". Zoomed at 300 dpi: the page does print C‘P (not min_P) both times. Kept as
  printed.
- PDF 15: there is a stray mark under "by" before *206·14. It is ink, not text, and was left out.
- PDF 16: the converse-domain sign in "P↾ꓷ‘P" is the reversed D (`\convdom`), checked at
  600 dpi. The domain of P_ς is printed "P↾“→P“C‘P" (with C, not the reversed D). Checked
  at 600 dpi.
- PDF 16: there is a speck over the s of "vanishes." It is ink and was ignored.
- PDF 16: in "μ exp_r ν" and "μ^ν", ν is Greek nu (rounded right arm). The sign in "μ > 1"
  is a plain >.
- PDF 17: "a well-ordered series. and that": the mark after "series" looks like a full stop,
  probably a comma with its tail broken. Transcribed as a comma, with a comment.
- PDF 17: in *258·36 the inverted comma of "ex‘μ" is damaged (it looks like a small y).
  Read as ‘, with a comment.
- PDF 17: α and β in "an ordinal number α as less than another β" are Greek (the fish-tail
  α).
- The 1 in "μ ∼ε 1" and "C“Ω ∪ 1" (PDF 17) is set as a plain 1, as the print shows it.

## Looks wrong in the original

Nothing confirmed as a misprint.

## Cross-references

- References to whole entries in this book (*251 to *259) are `xref`s to `star-251` …
  `star-259`.
- Outside the book, as `XREF` comments: *206·14, *208·41, *164, *164·45 (twice), *151·18
  (Volume II); *88·22, *90, *91 (Volume I).
- Into star-258: *258·34, *258·36, *258·37 (`XREF: star-258, *258·3x`).

## Renumbered divisions

None.

## Unreadable

Nothing.
