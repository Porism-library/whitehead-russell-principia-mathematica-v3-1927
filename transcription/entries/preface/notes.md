# Notes: Preface to Volume III (entry `preface`, PDF 11–12, printed v–vi)

## What was done

- Read the skill's SKILL.md, `references/scans.md`, `references/pitfalls.md`,
  `references/article-elements.md`, and `transcription/conventions.md`.
- Pass 1: manifest in `manifest.md`. Pass 2: prose from `./scan pagetext 11 12`, checked
  line by line against the page images, with zooms of the doubtful places
  (`zoom/p11a`, `p11b`, `p11bf` at 600 dpi, `p11c`, `p11fn`).
- Pass 3: `./scan validate` — clean; every reference has its target.

## Contents

- Five paragraphs, one footnote (`preface-fn-1`), the signature and the date. No
  displays on either page (0 on PDF 11, 0 on PDF 12; file has 0 `md`). Inline maths: `\aleph_0`.
- Page comments: `page [v] (PDF 11)` (unnumbered page, bracketed) and `page vi (PDF 12)`,
  the latter inside the paragraph that runs over the page turn ("...measurement is /
  applicable").

## OCR errors corrected (the page is clean)

- "yee present" → "The present" (the large initial T); "ze." / "7.e." → *i.e.*;
  "&," → ℵ₀; "dyaw" → "draw"; "v1" running head dropped.

## Looks wrong in the original (kept as printed)

- PDF 11: no full stop after "Burali-Forti" before the footnote mark; confirmed at 600 dpi
  (`zoom/p11bf.png`). Comment in the source.

## Faint marks (kept at their sensible reading, not questions)

- PDF 11: an ink blot over the "r" of "draw"; a speck above the "a" of "quantities"; a small
  mark under the comma of "vectors,". PDF 12: stray specks near "of measurement",
  "vectors, the", "ratios". None changes a word.

## Judgments for the reviewer

- (*257—8): two `xref`s, `star-257` ("*257") and `star-258` ("8"), joined by the dash (PDF 11).
- (cf. *265): `xref` to `star-265` (PDF 11).
- "Part VI" (PDF 11 and PDF 12): `xref text="custom"` to `part-6`.
- "Volume II" (PDF 11): outside this book, `<!-- XREF: Volume II, not in this book -->`.
- "the Errata" (PDF 12): no errata leaf in this scan; comment says so.
- "a special Section to cyclic families" (PDF 12) is left as plain text (a generic word,
  not a printed label), though it means Part VI Section D (`part-6-section-d`).
- Footnote: the volume number is printed as a small-capital roman numeral "I."; written "I."
  (clarity over typography). *Formulaire* as `<pubtitle>`.
- Signature: the scan sets "A. N. W." and "B. R." on two lines, flush right; written as one
  paragraph "A. N. W.  B. R." (no-break spaces between), with the date "15 *February* 1913"
  as its own paragraph. A reviewer may prefer another markup if PreTeXt offers one for a
  preface.
- Star numbers written with the ASCII asterisk "*", as `part-5-section-d.ptx` does.

## Conventions to add

- Ranges printed with a long dash (*257—8, pp. 28—57): written `<ndash/>` here. The book
  should fix one choice (ndash for ranges, or mdash as the glyph prints).

## Renumbered divisions

- None.
