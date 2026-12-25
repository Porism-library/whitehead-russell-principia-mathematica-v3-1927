# Notes: star-276 (*276. On series of infinite sub-classes of a series)

Printed pages 221–230, PDF 235–244. File: `source/entries/star-276.ptx`.

## What was done

- Pass 1: I read all ten pages from the OCR text and the page images, and wrote `manifest.md`.
- Pass 2: I wrote the whole chapter, from the heading on PDF 235 to the end of PDF 244, one page at a time.
  The prose comes from the OCR, checked against zooms. Every formula comes from zooms (in `zoom/`).
  The markup follows star-258: a titled `paragraphs` for each proposition, `<em>Dem.</em>`, the proof
  lines as `mrow`s with `\tag{n}` for the steps, and the bracketed references inside formulae kept as text.
  The summary is the `paragraphs` `star-276-summary`, as in star-274 and star-258.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan (for example PDF 235: 7, PDF 236: 12, PDF 237: 7 in the
  prose plus the propositions). The counts agree.

## References

- In the prose, references to propositions of this chapter are `xref text="custom"` to `star-276-…`. Whole entries
  (*274, *258) are `xref`s to `star-274` and `star-258`.
- `*258·231<!-- XREF: star-258, *258·231 -->` (PDF 236).
- `*214·12·14` and `*170·11` are in Volume II, and their comments say so (PDF 236, 237).
- The label (A) is `\tag{A}` on `star-276-eq-A`, and "prove (A)" on PDF 236 is an `xref` to it.

## Renumbered divisions

None.

## Kept as printed (checked on zooms)

- PDF 238, *276·301 Dem.: `s‘κ − p‘κ` (kappa) in the last two lines, although the proposition is about λ.
- PDF 240, *276·342 Dem., second line: `ρ ⊂ (T_P∗A)‘κ` (kappa), although the rest of the proof has λ.
- PDF 242, *276·42 Dem. (1), (2): `Nc‘C‘P_θ`. The zoom confirms θ, not η.
- PDF 237, *276·04 has bound variables λ, μ, while the summary's T_P (PDF 236) has κ, λ. Both are as printed.

## Faint or broken marks (kept at their sensible reading, each with a comment in the file)

- PDF 238 (*276·2 Dem.): a speck at the left of a line and one over "min". PDF 238 (*276·303 (1)): a speck over the final λ.
- PDF 239: a speck after "*276·321." that makes it look like "*276·321:".
- PDF 240 (*276·353 (3)): the sign after ⊃ is two dots set askew. I read it as a colon. It does not change the meaning.
- PDF 241 (*276·354 Dem.): the P under the first arrow is damaged. PDF 241 (*276·361): a speck over the asterisk.
- PDF 242: a speck over the colon of *276·39, and specks in the *276·4 Dem. The I of "In the following proposition" is broken ("ın").
- PDF 243: C‘P^Q has a damaged P that looks like "J". There are specks under M in the M(P^P)N display and under λ in the T̆_P line.
  "analogous" is printed with a broken o.
- PDF 244: a speck under the ε of the second display.

## Judgments for the reviewer

- **ε with an arrow over it** (PDF 236, 237: `κ ∩ ε⃖‘min_P‘…`, `λ ∩ ε⃖‘P_m‘λ`): written `\overleftarrow{\in}`, following the
  convention that membership is `\in`. A reviewer may prefer `\overleftarrow{\epsilon}`.
- **Dotted cup** (PDF 243, 244: in L = M ↾ … ∪ y ↓ … and X ∪ (ι‘B‘P) ↑ …): the cup has a point inside, so I wrote
  `\mathbin{\dot{\cup}}`. The cups of `Cls induct ∪ ι‘Λ` and `0 ∪ 1` are plain `\cup`.
- **Relational inclusion** in *276·303 (PDF 238): `\mathrel{\dot{\subset}}`, as star-274 and star-258 have it.
- **Displays set on the same line as their lead-in** ("Put also …", "so that we may put …", "Hence we obtain …",
  "We have therefore …", "*i.e.* …"): I made each one an `md` after its words.
- **The arrow over "A (T_P, κ)"** in *276·355 (2) (PDF 241) spans the whole bracket: `\overrightarrow{A\,(T_P, \kappa)}`.
- `(∃z, λ)` and the like are written `(\exists z, \lambda)`. `Hp *276·32` is `\mathrm{Hp}\ \text{*276·32}`, as in star-258.
- The paragraph that begins "The propositions proved in the present number…" (PDF 242) runs on into PDF 243 and 244.
  The lines there start without an indent, so I kept them as one paragraph up to "E ! limin (P^Q)‘λ".

## Conventions to add

- `\overleftarrow{\in}` for the membership sign with an arrow over it (ε⃖).
- `\mathbin{\dot{\cup}}` for the cup with a point inside (relational sum).
- `T_P \ast A` for the transfinite ancestral (already used in star-258).
