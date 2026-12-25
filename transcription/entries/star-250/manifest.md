# Manifest: *250. Elementary properties of well-ordered series

Entry `star-250`, chapter; printed pages 4–17, PDF 18–31 (PDF = printed + 14).
Begins at the heading on PDF 18 (the page holds nothing of Section D's summary);
ends at the foot of PDF 31 (the next entry, *251, begins on PDF 32).

## 1. Front matter

Heading: "*250. ELEMENTARY PROPERTIES OF WELL-ORDERED SERIES." No byline (Whitehead and
Russell's book; the chapter prints none). No footnotes in the entry.

## 2. Divisions

| division | id | pages |
|---|---|---|
| chapter *250 | `star-250` | PDF 18–31 |
| italic heading "Summary of *250." (a `paragraphs`) | `star-250-summary` | PDF 18–20 |
| the propositions (blocks directly in the chapter, after a short rule) | — | PDF 20–31 |

No renumbered divisions.

## 3. Numbered items

Every proposition keeps its printed star number, written by hand at the head of its
display (`\text{*250·1.}`), per `conventions.md` ("printed numbers"). PreTeXt numbers none
of them. Each has an `xml:id` on the first `mrow` of its display: `star-250-` + the digits
after the point (*250·01 → `star-250-01`, *250·101 → `star-250-101`). (The schema does not
allow `mrow` inside an `md` that carries an `xml:id`, so the id is on the `mrow`.)

Definitions (Df): *250·01, ·02 (PDF 20).

Propositions, by page:

- PDF 20: ·1, ·101, ·102 (Dem.), ·103, ·104 (Dem.), ·105, ·11, ·111 (Dem., continues on 21)
- PDF 21: ·112, ·113, ·12, ·121, ·122 (all with Dem. except ·12, ·121)
- PDF 22: ·123 (Dem.), ·124 (Dem.), ·125, then an informal proof (a), (b), (c) running onto 23
- PDF 23: ·126, ·13, ·131, ·14, ·141, ·142
- PDF 24: ·15, ·151, ·152, ·16, ·17, ·2
- PDF 25: ·21, ·22, ·23, ·24, ·241, ·242
- PDF 26: ·243, ·3, ·301, ·31
- PDF 27: ·32, ·33, ·34, ·341, ·35, ·36 (Dem. continues on 28)
- PDF 28: ·361, ·362, ·4, ·41
- PDF 29: ·42, ·43, ·44, ·5, ·51, ·52, ·53, ·54
- PDF 30: ·6, ·61, ·62, ·63, ·64, ·65, ·651
- PDF 31: ·652, ·653, ·66, ·67, ·7

The summary (PDF 18–19) quotes ·103, ·105, ·125, ·121, ·13, ·141, ·17, ·21, ·242, ·33,
·35, ·5, ·51, ·54 as displays with their numbers; these carry no id (the body's
displays are the targets).

Proof step numbers (1), (2), … are `\tag{n}` on their line, at the right as printed.
The paragraph (b) of the informal proof after *250·125 has id `star-250-125-b` (cited
"by (b)" on PDF 23).

## 4. Numbering scheme

Printed star numbers by hand; no PreTeXt numbering of displays.

## 5. Macros and notation

Existing book macros used: `\desc` (‘), `\pdesc` (“), `\convdom`, `\fieldlim`.
No macros added. Glyph readings, beyond `conventions.md`:

- relational inclusion (⊂ with a dot inside): `\mathrel{\dot{\subset}}`
- dotted union, intersection, minus: `\mathbin{\dot{\cup}}`, `\mathbin{\dot{\cap}}`, `\mathbin{\dot{-}}`
- ∃! with a dot over (existence of a relation): `\dot{\exists}!`
- E!! : `\mathrm{E}!!`
- limitation of the field (stroke with barbs at top and foot): `\fieldlim`; restriction of
  the converse domain (barb at top only): `\restriction`; limitation of the domain (stroke
  with a barb at the top left, *35): `\mathbin{\upharpoonleft}`
- =|= : `\neq`
- arrows over abbreviations: `\overrightarrow{\mathrm{min}}_P`, `\overrightarrow{\mathrm{seq}}_P`,
  `\overrightarrow{\mathrm{prec}}_P`, `\overrightarrow{\mathrm{max}}_P`, `\overrightarrow{\mathrm{limax}}_P`,
  `\overrightarrow{\mathrm{limin}}_P`, `\overrightarrow{B}`, `\overrightarrow{P_*}`; ←P `\overleftarrow{P}`
- converse breve: `\breve{P}`, `\breve{P}_1`, `\breve{P}_*`, `\breve{C}`, `\breve{\iota}`
- smor with a bar: `\mathrel{\overline{\mathrm{smor}}}`; smor `\mathrel{\mathrm{smor}}`
- substitution in a reference: `\left[\text{*250·361}\,\frac{\breve{P}}{P} . \text{*121·26}\right]`

## 6. Bibliography

None.

## 7. Figures and tables

None.

## 8. Render risks

`\upharpoonleft`, `\dot{\exists}`, `\overrightarrow{\mathrm{min}}_P` (subscript after an arrowed
group), `\fieldlim` inside `\mathord`. Long proof lines may be wider than the text block.

## 9. Unreadable

PDF 26: the scan cuts off the right edge of the page: the end of "mathematical", the last
σ of *250·301 and the last symbol of *250·31 are lost (supplied; see notes).

## 10. Looks wrong in the original

See notes.

## 11. Judgments

See notes.

## 12. Advice for the authors

Not applicable (a book of 1927).
