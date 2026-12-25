# Notes: *262. Finite ordinals (star-262)

## What was done
- Pass 1: read PDF 145–156 (printed 131–142) with the OCR text; manifest in `manifest.md`.
  The entry fills its pages, from the heading at the top of PDF 145 to the foot of PDF 156.
- Pass 2: wrote `source/entries/star-262.ptx`. Prose from the OCR checked against the page images;
  all formulae read from zooms (PDF 147 is a pale, blurred page and was zoomed throughout).
  The layout follows the finished entries star-251, star-255 and star-260: each proposition a
  `paragraphs` titled with its printed number, proofs as `<em>Dem.</em>` plus an `md` with one
  `mrow` for each printed line, and `\tag{n}` for the line labels. References inside formulae are
  kept as text; the two references in prose to this entry's propositions are `xref`s.
- Added one macro to `source/main.ptx`: `\addtermdot` = `\mathbin{\dot{+}\mkern-14mu\rightarrow}`.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Conventions to add
- **\addtermdot**: the sign of *181 (P +→ x with a dot over the plus, PDF 152–153: *262·34, ·341,
  ·35) differs from *161's undotted \addterm (compare *251·13 on PDF 33). Written `\addtermdot`.
- **Ordinal greater/less** (> or < with a dot): `\gtrdot`, `\lessdot`, and `\ordleq` for the
  dotted slanted ≤, as star-255 does. The dot on PDF 147 and 156 sits over/in the sign. The
  cardinal signs without a dot are `\gt`, `\lt`, `\leqslant`, `\geqslant`.
- **Relational inclusion** with a dot inside the C (PDF 156, *262·83 line (2)):
  `\mathrel{\dot{\subset}}`, as star-260.
- Struck-through identity "‡" written `\neq` (as the other entries do).
- Classes: `\mathrm{NO\,fin}`, `\mathrm{NO\,infin}`, `\Omega\,\mathrm{fin}`, `\mathrm{N}_0\mathrm{C\,induct}`,
  `\mathrm{Cls\,refl}`, `\mathrm{NC\,refl}`; `\mathbin{\mathrm{exp}_r}` for exp_r and `\mathbin{\mathrm{exp}}`
  for the relation P exp Q; `+_{\mathrm{c}}`, `\times_{\mathrm{c}}`.

## Renumbered divisions
None.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)
- PDF 151, *262·25, Dem. line (2): "⊢ . *264·24 . ⊃" (presumably *262·24).
- PDF 156, *262·7, Dem. line (5): "⊃ . μ_r = smor‘‘ν" (ν without the subscript r; zoom at 600 dpi).
- PDF 156, *262·81: "⊢ : α β ∈ N₀O" with no comma between α and β (written `\alpha\ \beta`).
- PDF 156, *262·83, line before (8): "α exp_r γ = (α exp_r β) ×̇ β" (×̇ α would be expected).
- PDF 156, *262·71 Dem. cites "*262·11" (perhaps *262·1); left as printed, not flagged in the source.

## Faint or broken marks (kept at their sensible reading, with a comment in the source)
- PDF 147: the signs of equivalence on this pale page often show a single bar ("−"); read as ≡
  (*262·1, ·111 Dem., ·112, ·12, ·13 and its proof). Same on PDF 150 (*262·23) and 151 (*262·26).
- PDF 147, *262·03: the defined sign is printed as μ with a speck over it and its subscript
  broken to a comma; read as μ_r (as in the summary on PDF 145–146).
- PDF 147, *262·111: the last 0_r of the second line of the statement and of Dem. line (2) has its
  subscript broken to a comma; read 0_r.
- PDF 148, *262·19 line (2): the ν is blotted; read ν.
- PDF 148, *262·18: the full stop after "C‘P = ꓷ‘S" looks like "!".
- PDF 146: "μ. ν" in "Assuming that μ, ν are" (comma printed like a stop); a speck after μ_r in
  *262·35 of the summary.
- PDF 155, *262·63: a speck over the = in line (7) makes it look like ≐; the comma after ν in
  line (2) looks like a semicolon.
- Assorted specks noted in comments (PDF 145, 146, 147, 150, 152, 154, 156).

## Judgments for the reviewer
- *262·212, ·213 (PDF 149): the hook in "P ⌈ ꓷ‘P" is written `\restriction`, by the conventions.
- *262·34 line (2) (PDF 152): "∃̇ ! P" with a dot over the ∃, written `\dot{\exists}!`.
- *262·63 (PDF 155): "μ ≠ 0_r", "μ = 0_r", "ϖ ≠ 0_r" with 0_r for cardinals, as printed.
- *262·7 (PDF 156): μ > ν and μ ⩽ ν (cardinal, no dot) against μ_r ⋗ ν_r, μ_r ⋖ ν_r, μ_r ⩽· ν_r
  (with a dot); each sign read on a zoom.
- References to other entries in the summary's displays ("by *250·43", "by *250·44", PDF 145)
  stand inside math `\text{}`, so their `<!-- XREF -->` comments follow the display instead of
  the number.
- The summary's quoted statements of *262·12, ·18, ·19, ... are displays with the number as
  `\text{}` inside the formula, as in star-251 and star-260; not linked.
- Greek/Latin: no doubtful letters; ϖ (varpi) on PDF 145, 155, 156 is clear.

## Display count
Every proposition statement, every proof and every summary formula set on its own line is an
`md`; checked page by page against the scan (PDF 145: 4 displays; 146: 6 groups; 147: summary
2 groups and 9 items; 148–156: each item's statement and proof).
