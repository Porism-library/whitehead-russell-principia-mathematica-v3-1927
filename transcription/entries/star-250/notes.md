# Notes: star-250 (*250. Elementary properties of well-ordered series)

PDF 18–31, printed pages 4–17. File: `source/entries/star-250.ptx`.

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md), `conventions.md`,
  `survey.yml`, and the finished sibling entry `part-5-section-d.ptx`, whose way of writing
  a star-numbered display (`\text{*258·34.}\quad ...`) I followed.
- Pass 1: manifest in `manifest.md`.
- Pass 2: prose from `./scan pagetext`, checked against the image; every formula read from
  zooms (263 dpi, and 600–1200 dpi for single glyphs). Note: the page image shown to me is
  scaled, so zoom boxes were placed from `./scan lines` (points × 150/72 = pixels).
- Pass 3: `./scan validate` clean; every reference has its target.

## Markup scheme (for the reviewer and for conventions)

- Summary: a `paragraphs` titled "Summary of *250" (the italic run-in heading).
- The propositions follow the summary directly in the chapter (no division), as in the
  original, where a short rule separates them.
- Each proposition is a `p` holding its display; the printed number is written by hand
  at the head of the display (`\text{*250·102.}\quad`), with the justification in
  brackets at the end of the line as printed. The `xml:id` (`star-250-102`) is on the first
  `mrow`, since the schema refuses `mrow` inside an `md` with an `xml:id`.
- "Dem." is `<em>Dem.</em>` (italic in the print), followed by one `md` per proof step;
  a step of several lines is aligned at the relation where its continuation lines begin
  (`\amp`), with the bracketed reference at the left of the continuation. Step numbers
  (1), (2), … are `\tag{n}`. This is a typographic approximation of PM's layout
  (in PM the bracketed references sit at the far left).
- The propositions are not `theorem` blocks: the conventions require that PreTeXt number
  none of them, and a theorem block cannot be unnumbered.
- References inside the mathematics (bracketed justifications, "*250·1 . *205·15") are
  text and are not linked; references in the prose are `xref`s (own entry), or printed
  text with `<!-- XREF -->` (other entries, other volumes).

## Conventions to add

- Relational inclusion (⊂ with a dot inside, e.g. P_po ⊂̇ J): `\mathrel{\dot{\subset}}` (PDF 18, 20, 23).
- Dotted union / intersection / minus: `\mathbin{\dot{\cup}}`, `\mathbin{\dot{\cap}}`, `\mathbin{\dot{-}}` (PDF 19, 25, 26, 24, 29).
- Dotted existence sign ∃̇! (of a relation): `\dot{\exists}!` (PDF 22, 23, 30).
- Domain limitation (*35, a stroke with a barb at the top left, "α ↿ P"): `\mathbin{\upharpoonleft}` (PDF 25 *250·241, PDF 26 *250·243). Distinct from `\restriction` (barb at top right only, PDF 19 *250·5, PDF 30 *250·61) and `\fieldlim` (barbs at top and foot).
- =|= (not equal with a vertical stroke): `\neq` (PDF 19, 21, 22, 23, 25, 29, 31).
- E!! : `\mathrm{E}!!`.
- Arrows over abbreviations cover the abbreviation only: `\overrightarrow{\mathrm{min}}_P`, `\overrightarrow{\mathrm{seq}}_P`; P_* with an arrow: `\overrightarrow{P_*}`.
- A barred "smor": `\mathrel{\overline{\mathrm{smor}}}` (as in the Section D summary).
- "Dem." as `<em>Dem.</em>`; step numbers as `\tag{n}`; proposition numbers as `\text{*250·1.}` at the head of the display (as in part-5-section-d).
- Substitution in a citation, P̆ over P: `\left[\text{*250·361}\,\frac{\breve{P}}{P} . \text{*121·26}\right]` (PDF 28).

## Unreadable, supplied (PDF 26)

The scan cuts off the right edge of PDF 26 (tight binding). Each is marked `UNREADABLE` in the file:
- "mathematic[al]" at the end of the first line of the paragraph before *250·3: supplied.
- *250·301: the line ends at "seq_P‘α ⊂", the last symbol lost; "σ" supplied, since the proof ends "x ∈ σ".
- *250·31: the line ends at "P ∈", the last symbol lost; "Ω" supplied, since the last step cites *250·113 (connex ∩ Bord = Ω), and (3) has already given P ∈ Bord. **Reviewer: please confirm against another copy if possible** (the reading changes the statement; "Bord" is the alternative).

## Readings a reviewer should check

- PDF 29, *250·42 Dem. line (1): "x = 2_P . ≡ . x = P̆₁‘B‘P". The sign between the dots looks like two heavy bars, perhaps three run together, at every zoom up to 1200 dpi; read as ≡ (equivalence). The last letter is broken (looks like Γ); read as P.
- PDF 31, *250·7 Dem., line "[*205·27] ⊃_{x,α} . E! min_P‘α :": the dot group after ⊃_{x,α} is a full stop with a speck above it (it looks like a colon); read as a full stop, matching the line above.
- PDF 19, 20, 24, 25, 26, 29, 31: the field-limitation sign (barbs at top and foot) was checked at 600 dpi wherever it occurs and written `\fieldlim`; in the display on PDF 24 (P ↾ ; →P ; P ↾ ꓷ‘P) both signs have barbs at top and foot. (The Section D summary, another entry, writes this same display with `\restriction`; that may deserve a look.)
- PDF 25, *250·24: "P² | P̆₁ = P ↾ D‘P" with field-limitation (barbs top and foot), checked at 600 dpi.

## Looks wrong in the original (kept as printed)

- PDF 25, *250·24 Dem., step (3), second line: "⊃ . (∃z) . yPz . zP̆₁y ." (checked at 600 dpi). From xPy and yP₁z one expects "xP²z . zP̆₁y", which the next line, x (P²|P̆₁) y, needs.
- PDF 27, *250·34 Dem., first line cites "*250·11" (checked at 600 dpi); *250·101 (as in *250·3) would fit the hypothesis P ∈ Bord better. Possibly a misprint.

## Faint or broken marks (read at the sensible reading, with a comment in the file)

- PDF 21, *250·122: specks near ∃! and under the line.
- PDF 22, *250·124 Dem. (2): a speck before β.
- PDF 23, *250·131 Dem.: the last ⊃ is damaged.
- PDF 26, *250·31: the α of "seq‘α" is damaged.
- PDF 29, *250·44 Dem.: the x of "x ↓ y" in the first line is broken (only a ι-like stroke remains).
- Specks elsewhere (PDF 20 after *250·104, PDF 27 above *250·36, PDF 31 before (3)) are ignored.

## Other choices

- (a), (b), (c) of the informal proof after *250·125 are paragraphs beginning "(<em>a</em>)"; the citation "by (b)" on PDF 23 is an `xref` to paragraph (b).
- The heading's small capitals are typography; the title is in ordinary case.
- The signature mark "R. & W. III." at the foot of PDF 31 is not transcribed.
- "existence-theorem" (PDF 29) is hyphenated at a line end; kept as a hyphenated compound, as PM writes it.

## Renumbered divisions

None.

## Cross-references to other entries

- `*258` → `xref` to `star-258` (PDF 19); `*258·47` (PDF 30) and `*256·3` (PDF 31) as printed with XREF comments.
- Volume II (*204·16, *208, *211·17, *164·44): printed text with XREF comments "not in this book".
