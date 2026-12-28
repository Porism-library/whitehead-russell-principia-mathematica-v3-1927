# Transcription conventions: Principia Mathematica, Volume III

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/whitehead-russell-principia-mathematica-v3-1927-glyphs.png`.

## Glyphs

- **printed numbers**: Keep the book's printed star numbers (*250, *250·101, with the raised point) as the numbering of chapters and propositions, in place of PreTeXt's own numbering.
- **dot groups**: Groups of dots (. : :. ::) are brackets as well as 'and': keep the exact number of dots and their position in every formula.
- **inverted commas**: The single and double inverted commas in R‘y and R“β are operators (descriptive function, plural descriptive function), not quotation marks; transcribe them consistently as distinct operator signs.
- **dotted signs**: Dotted signs (∩, ∪, −, Λ, V, 1, 2, +, × with a dot over; e.g. the ordinal α ×̇ β on PDF 147) differ from the undotted ones; keep the dot wherever printed (a dot accent over the sign).
- **marks on relation letters**: Small marks on relation letters (breve for converse, arrows for referential classes, limited-domain hooks ↾) and all subscripts change the meaning; reproduce each exactly.
- **ν / v (∨)**: Greek ν is italic with a curved, rounded right arm (like a small italic u-top); disjunction 'or' is a bold upright roman v, set between dots ('. v .'). Write them as in the latex field. Write: `\nu, \vee`. (see PDF 501)
- **y / γ**: Italic y has a straight descender with a serif foot; γ is rounder with a looped, centred descender. In Section B y is a point and γ the class of points. Write: `y, \gamma`. (see PDF 361)
- **a / α**: Italic a (a point in Part VI) is a narrow slanted letter with a hooked top; α is wider, rounder, with the open fish-tail on the right and no top hook. α denotes classes (Part V), a points (Part VI). Write: `a, \alpha`. (see PDF 19, 357)
- **ε (membership) / ε_Δ**: Membership is a small epsilon-shaped sign set on the line between terms (α ε C“Ω); the same ε with subscript Δ is the multiplicative-class operator ε_Δ. Write membership and the operator as in the latex field (in; epsilon with subscript Delta); the subscript Δ tells them apart. Write: `\in, \epsilon_\Delta`. (see PDF 19)
- **κ / k**: The family letter is Greek κ, printed small-capital-like and bold-looking, x-height only; no italic k occurs in the formulae seen. Always kappa (also in subscripts I_κ, U_κ, W_κ, κ_ι, κ_∂). Write: `\kappa`. (see PDF 357, 501)
- **σ / o**: σ is italic, round with a horizontal stroke running right from its top; roman o is upright and closed. In formulae only σ occurs. Write: `\sigma`. (see PDF 15, 501)
- **⩾ / ≥**: The 'greater than or equal' among cardinals/ratios is printed with a slanted lower bar (⩾); write geqslant (and leqslant for the reverse) where it is so printed. Write: `\geqslant, \leqslant`. (see PDF 501)
- **Λ̇ / Λ, ↓, ↾**: Λ with a dot over it is the null relation, distinct from Λ (null class); ↓ between two terms is the couple; the hook ↾ (printed like a small ⌈ before a class) is limitation of the converse domain. Write: `\dot{\Lambda}, \Lambda, \downarrow, \restriction`. (see PDF 501, 15)
- **∃ (rotated E)**: The existential sign is a rotated (upside-down) roman E followed by '!'; write exists!. E! (upright E) is a different sign, 'exists' for descriptions. Write: `\exists!, \mathrm{E}!`. (see PDF 19, 357)
- **reversed D (converse domain)**: The converse domain is a reversed upright roman D (the bow on the left, the straight stem on the right), e.g. 'D‘+y ⊂ (reversed D)‘+y' on PDF 361; it is distinct from D (domain). Use the book macro, already defined in main.ptx; MathJax has no \reflectbox. Write: `\convdom`. (see PDF 361, 501)
- **C (field) / ⊂ (inclusion)**: Inclusion is a heavy C-shaped sign set between two terms (P‘x ⊂ σ, D‘+y ⊂ ...); write subset. The field is the letter C followed by an inverted comma (C‘P); write C. The two stand side by side, so decide by position: C directly before ‘ is the field, a C-shape between two terms is inclusion. Write: `\subset, C`. (see PDF 15, 361)
- **∼ (negation)**: The negation sign is a swung dash set before what it denies (∼p); before membership it makes 'is not a member of' (Λ ∼ε κ, μ ∼ε 1). Write negation as `\sim`, and the negated membership as one relation, `\mathrel{\sim\in}`. (see PDF 15, 17)
- **♀, field-limiting sign (as in Volume I)**: Book macros, already defined in main.ptx and the same in all three volumes: `\fsign` is the sign ♀ of *38, `\fieldlim` the upright stroke with a barb at the top and at the foot (*36, relation with limited field). MathJax has no \female.

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
