# Notes: star-350 (*350. Ratios of members of a family)

Printed pages 412-417, PDF 426-431. File: `source/entries/star-350.ptx`.

## What was done

- Pass 1: read the six pages and the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed the summary (prose from the OCR, checked on zooms) and all 31
  propositions with their demonstrations, every formula from zooms of the page images
  (300 dpi strips, 400-600 dpi for doubtful marks). Page comments at the start of each
  printed page. Zooms kept in `zoom/`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count: PDF 426 has 7 displays in the summary and the file has 7. PDF 427 has 1
  summary display (*350·66) and the file has 1. On PDF 427-431 every proposition and
  demonstration is set as displays, and the file has them all as `md`.

## Markup choices (no other entry was transcribed yet, so these are new; see "Conventions to add")

1. **Propositions.** Each numbered proposition is a `paragraphs` with `xml:id`
   `star-350-<digits>` (*350·331 → `star-350-331`), whose `title` is the printed number
   (`*350·331`, ASCII asterisk and U+00B7 middle dot), so the bold number stands at the left
   as on the page and PreTeXt numbers nothing. The assertion is a `p` holding one `md`; the
   demonstration is a `p` beginning `<em>Dem.</em>`, followed by an `md` with one `mrow` per
   printed line. I chose `paragraphs` over `proposition` because the conventions say PreTeXt
   must number none of these items. The standing rule asks for theorem blocks, but a
   `proposition` is always numbered. A reviewer should check this choice.
2. **Proof layout.** Each `md` is aligned: the bracketed reference (or "Similarly") is in the
   left column, and the rest of the line starts at `&`. Printed continuation lines are set
   further in with `\qquad`. The print's right-justified continuations become indents.
3. **Step labels** (1), (2) ... are `\tag{n}`.
4. **Right-hand references in the summary** ("(*350·4)", "(*350·41),", ...) are `\tag*{...}`
   with the printed punctuation. They are references, not labels, but this is the only way to
   set them at the right margin as printed.
5. **References inside formulas** (`⊢ . *333·101 . ⊃`, `[*350·41 . *332·53]`) are plain
   mathematics (`{*}333{\cdot}101`), because an `xref` cannot stand inside `md`. They are not
   linked and have no XREF comments: a comment inside an `mrow` would make the link script
   put an `xref` inside mathematics. References in the prose are linked:
   `*303`, `*333`, `*351` go to the entries, `*350·5`, `*350·51`, `*350·511`, `*350·63` to
   this entry's paragraphs, and `*333·47·48` and `*333·53` have XREF comments.
6. **Dot groups** are written `.`, `{:}`, `{:}.`, `{::}`, with thin spaces where they stand
   between terms. The number of dots is kept exactly.

## Glyph readings (each settled on zooms)

- The "[" with barbs at top and foot in `(μ/ν) [ κ_ι`, `X [ κ_ι`, `(X +_g Y) [ κ_ι‘N` is the
  field-limiting sign, `\fieldlim`. The thinner hook in `I ↾ s‘ꓷ“κ` is `\restriction`.
  (PDF 426b zoom.)
- A rotated E with a dot over it (relations: `∃̇! M^ν ∩̇ N^μ`) is `\dot{\exists}!`. It is
  undotted where it applies to classes (`∃! κ_ι∂`, `∃! C‘M ∩ C‘N`, `∃! FM ap conx − 1`).
  Kept as printed in each place.
- The C-shaped sign with a dot (relational inclusion, `L_po ⊂̇ J`, `M ⊂̇ I`, `... ⊂̇ (μ/ν) [ κ_ι`)
  is printed with the dot **inside** the C. Following the conventions' rule for dotted signs,
  I wrote it `\mathrel{\dot{\subset}}`. The plain bold C between terms (`κ_ι ⊂ Rel num id`,
  *350·1) is `\subset`.
- `κ_ι∂` (subscript iota and ∂) in *350·1, ·2, ·31, ·44 (statement and proof) and in the
  summary's *350·44. Plain `κ_ι` everywhere else. (PDF 427i zoom.)
- `x ⊢⊣ y` in *350·2 (PDF 427): a bar at both ends, so the interval of *121, `\ivlboth`.
- `ρ ‡ 0` (a double-barred slash) is `\neq`.
- The subscript c of ×_c and +_c is roman (`\mathrm{c}`); s and g in ×_s, +_s, −_s, +_g are
  italic.

## Faint or broken marks (kept at their sensible reading, with a comment in the file)

- PDF 426, summary, displays (*350·56) and (*350·6): the relative-product bar between the two
  limited relations is not visible. I supplied `|`: the propositions themselves print it
  (PDF 430), and nothing else makes sense there. In display (*350·63) the bar in `(L | M)` is
  faint.
- PDF 427, *350·1 Dem., line [*300·325]: the dot after ⊃ is printed low, like a comma. Read
  as ".".
- PDF 429, *350·5 Dem., last line: a speck above the dot before ⊃. Read as ".".
- PDF 429: specks over the 5 of "*350·52", over "=" in the [*333·47] line of *350·53, and
  under 2 in "[*332·22]" of *350·54. Ignored.
- PDF 430, *350·61: a speck over ε. Read as plain membership.
- PDF 431, *350·65: a small dot over S in `(R̆ | S)`, where the R has a clear breve. Read as a
  speck, not a breve. **A reviewer may want to confirm this one.**

## What looks wrong in the original (kept as printed)

- PDF 427, *350·31, first line of Dem.: `⊢ . *303·1.. (*302·02·03)`. There is a small full
  stop after "1" as well as the separating dot (zoom p427l). Kept as `{*}303{\cdot}1.\,.`.
- PDF 430, *350·55, Dem., lines [*333·47] (first) and [*333·21]: `∃̇! L ∩ M^μ` and
  `∃̇! L ∩ (rep_κ‘N^ν)^μ` have an undotted ∩. The line before and the analogous lines
  elsewhere have ∩̇. Checked at 600 dpi (zooms p430f-h), and no dot is visible. Kept undotted.

## Judgments for the reviewer

- The chapter title is kept as the placeholder gives it, "Ratios of members of a family". The
  star number is only in the `Original` comment, as the job set it up.
- The summary is a `paragraphs` titled "Summary of *350" (the print sets it as an italic run-in
  heading). The paragraph that begins "We then prove similar results" at the top of PDF 427 is
  set flush left on the page, so I took it as continuing the last summary paragraph. The page
  comment is inside that `p`.
- *350·64's closing sentence, "Thence the proof proceeds as in *350·63.", is prose after the
  display, in the same `p`.
- *350·43's justification is a substitution: `[*350·42 (I↾s‘ꓷ“κ, I↾s‘ꓷ“κ)/(Q, S)]`. It is
  written as a `\dfrac` inside square brackets, with Q and S spaced under the two numerator
  items.

## Renumbered divisions

None.

## Conventions to add

- Star-numbered propositions as `paragraphs` titled with the printed number, `xml:id`
  `<entry>-<digits>`. "Dem." as `<em>Dem.</em>` at the head of the proof's `p`.
- References inside formulas stay unlinked mathematics, `{*}333{\cdot}101`.
- Proof steps as `\tag{n}`. The right-hand references of summaries as `\tag*{(*350·4)}`.
- Dot groups as `.`, `{:}`, `{:}.`, `{::}`.
- The relational inclusion sign (C with a dot inside) as `\mathrel{\dot{\subset}}`. The dotted
  ∃! as `\dot{\exists}!`. The dotted ∩ as `\mathbin{\dot{\cap}}`.
- The cardinal subscript as `\times_{\mathrm{c}}`, `+_{\mathrm{c}}`. Prm as
  `\mathrel{\mathrm{Prm}}`. `FM` italic with `\mathrm{ap\,conx}`.
- ‡-like not-equal as `\neq`.
