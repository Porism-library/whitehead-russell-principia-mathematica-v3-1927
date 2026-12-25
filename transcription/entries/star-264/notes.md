# Notes: *264. Derivatives of well-ordered series (star-264)

## What was done
- Pass 1: read PDF 170–182 (printed 156–168) with the OCR text; manifest in `manifest.md`.
  The entry fills its pages, from the heading on PDF 170 to the foot of PDF 182.
- Pass 2: wrote `source/entries/star-264.ptx`. Prose from the OCR checked against zooms of every
  paragraph; every formula read from zooms (each page in four bands at ~240 dpi, doubtful signs at
  600 dpi). The layout follows star-262: each proposition a `paragraphs` titled with its printed
  number, proofs as `<em>Dem.</em>` and an `md` with one `mrow` per printed line, `\tag{n}` for the
  line labels; bracketed references inside formulae kept as text. References in prose to this
  entry's propositions are `xref`s with `text="custom"`; references to other entries carry
  `<!-- XREF -->` comments (*263·49 → star-263; *251·63 → star-251; *216·611, *216·21 → Volume II).
- No macros added to `source/main.ptx`.
- Pass 3: `./scan validate` is clean, and every reference has its target. (One warning on the first
  run, a typographic apostrophe in "Zermelo's", was corrected.)

## Conventions to add
- **Derivative**: ∇‘P written `\nabla\desc P`.
- **Domain limitation α ↿ P** (hook after a class, PDF 173, *264·22 line (1)): `\upharpoonleft`, as
  star-261 writes it; distinct from the conventions' `\restriction` (R ↾ β) and from `\fieldlim`.
- **Field-limiting sign** in P ⫡ (P₁)*‘x, P ⫡ D‘P, P ⫡ ; κ, P ⫡ “κ (PDF 170–182): `\fieldlim`; the
  600-dpi zoom on PDF 170 shows the barb at top and foot. Same choice as star-253.
- **Intervals**: P(x ⊢⊣ y) `\ivlboth`, P(x ⊣ y) `\ivlright` (book macros), open interval P(x − y)
  with a plain minus.
- **Dotted relational inclusion and minus** (PDF 178, *264·372 ff.; zoomed at 600 dpi):
  `\mathrel{\dot{\subset}}`, `\mathbin{\dot{-}}`.
- **Posterity/ancestry arrows**: `\overleftarrow{(P_1)_*}`, `\overrightarrow{(P_1)_*}` (as star-261).

## Renumbered divisions
None.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)
- PDF 170 (summary): "by *216·611, C‘∇‘P = D‘P₁ − Ɑ‘P₁" (upright D, domain of P₁), where *264·14
  has C‘P − Ɑ‘P₁. Probably correct in the circumstances (cf. *264·15, = B⃗‘P₁); kept, not flagged.
- PDF 180, *264·42 Dem. line 3: "Nr‘P = ω +̇ B‘P̆_pr" (no "Nr‘" before B‘P̆_pr, unlike the statement).
- PDF 180, *264·421 Dem. line 1: "⊢ . *264·36 . ⊃ : Hp . ⊃ ..." with no ⊢ after the ⊃.
- PDF 174, *264·224 Dem.: "P(x − B‘P̆) ε Cls induct" (positive, as Transp of *264·223 gives).

## Faint or broken marks (kept at their sensible reading, with a comment in the source)
- PDF 175, *264·233: a speck beside the dot after ω (".‘x"); read as one dot.
- PDF 176, *264·3 and *264·321 line (3); PDF 178, *264·373 line (4): the asterisk of (P₁)* stands
  nearly level with the letter; read as the subscript *.
- PDF 180, *264·42: the = after Nr‘P is broken (looks doubled); read =.
- Specks noted in comments: PDF 170 (comma after "tag"), 174 (blot on "Prop"), 177 (after line (2)
  of *264·37; over the last 1 of *216·611 in *264·371), 178 (over the star of *264·38), 179 (over the
  star of *264·4), 180 (over "Prop" of *264·423), 182 (under × in *264·46 line (3)).

## Judgments for the reviewer
- ∃ with a dot (∃̇ !, existence for relations) where printed: *264·13 (PDF 170, 172), *264·11 and its
  Dem. (1), first part of (2), *264·12 Dem. (1). Undotted ∃! in *264·11 Dem. (2) ("∃ ! sect‘P ...",
  600-dpi zoom), *264·13 Dem. ("∃ ! Ɑ‘P − Ɑ‘P₁"), and elsewhere for classes.
- Λ̇ (dotted) vs Λ: *264·12 Dem. (2) "P = Λ̇ . ⊃ . Ɑ‘∇‘P = Λ . Ɑ‘P − Ɑ‘P₁ = Λ" (600 dpi, PDF 172);
  Λ̇ in *264·21 (1), ·252 (2), ·403 and the summary (B‘P̆_pr = Λ̇); Λ in *264·2, ·233 (1),
  ·321 (2), ·403 Dem. line 2.
- ṡ (dotted) in *264·37 and ·391 (3); s without a dot in *264·381 Dem. line 1 (PDF 178).
- The variable a in *264·37, ·371, ·372, ·373 is italic Latin a (narrow, hooked top), not α.
- Relation signs on PDF 182 read at 600 dpi: "μ < Nc‘D‘∇‘P ×c ℵ₀" (plain <), and ⩽ (slanted,
  `\leqslant`) in *264·452 (2) and *264·46 (3).
- The text "This definition is merely intended ..." under *264·429 (PDF 181) is a body paragraph (the
  OCR misplaced it as sideways text).
- "Dem." followed by "As in *264·422," (*264·423) and "As in *264·452," (*264·453) is set as two
  paragraphs, the second holding the words and the display.
- The summary's quoted statements (*264·13, ·14, ·12, ·23, ·233, ·39, ·391, ·36) are displays with the
  number as `\text{}`, as in star-262; not linked. Ranges "(*264·2—·261)", "(*264·3—·403)" and
  "*264·39·391" are linked at each number.
- B‘P̆_pr is written `B\desc\breve{P}_{\mathrm{pr}}` (breve over P, subscript pr).

## Display count
Every proposition statement and every proof is an `md` (57 numbered items; statements of two lines
are one `md` with two `mrow`s). Summary: PDF 170 2 displays (definition, *264·13); PDF 171 6
(*264·14, ·12, ·23, ·233, ·39–·391 as one group, ·36); PDF 172 none in the summary. Checked page by
page against the scan.
