# Notes: star-337, *337. Multiples and sub-multiples of vectors

Printed pages 403-406, PDF 417-420. The entry fills its pages: it begins at its heading
on PDF 417 and ends with *337·27 on PDF 420; part-6-section-c begins on PDF 421.

## What was done

- Pass 1: read the four page images and the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line on zooms; every formula read from
  zooms (250-300 dpi, 600-1200 dpi for accents, exponents and the hook signs). Layout
  follows star-333: the summary is a `paragraphs` titled "Summary of *337"
  (`star-337-summary`), and each proposition is a `paragraphs` titled with its printed
  number (`star-337-1`, `-11`, `-12`, `-13`, `-14`, `-2`, `-21`, `-22`, `-23`, `-24`,
  `-241`, `-25`, `-26`, `-27`), with "Dem." in `em` and the proof as one `md`. The
  proof-line labels (1), (2), ... are `\tag{n}`. Hints in the proofs ([*37·1], *336·41,
  ...) are text, as in the other entries. Page comments for pages 403-406.
- Displays counted on each page against the file: PDF 417: 3, PDF 418: 7, PDF 419: 9,
  PDF 420: 9.
- Pass 3: `./scan validate`: clean, every reference has its target.

## References

- "(cf. *214)" (PDF 417): `<!-- XREF: Volume II, *214, not in this book -->`.
- "(*351)" (PDF 417): `xref` to `star-351` (whole entry).
- "(*337·23)", "(*337·26)" (PDF 418): `xref`s inside the entry.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 417, the summary's definition of λ: a breve over R, "κ_∂ ∩ R̆{(R^ν‘a) Px}";
  *337·23 (PDF 419) prints the same class with a circumflex, R̂ (600 dpi zoom, both).
- PDF 419, *337·22, conclusion: "(∃R) . R ∈ κ . (R^ν‘a) Px" — after κ a blank where a
  subscript would stand, and no ∂ printed; proof line (1) has R ∈ κ_∂. Kept as κ.
- PDF 420, *337·26, proof line (1): "R ∈ λ . ⊃_R . (R‘a) Px" with no exponent ν on R
  (900 dpi zoom).

## Judgments for the reviewer

- PDF 419, *337·14: a small stroke like a grave accent stands over the second P
  ("Ṗ ∈ semi Ded"). It is not a breve like the one over the first P of the line, and
  *337·12, ·13, ·26 have "P ∈ semi Ded"; transcribed P, with a comment. A reviewer may
  want to look: if it were a broken breve the hypothesis would read P̆ ∈ semi Ded.
- PDF 420, *337·25·26: the sign in "κ ⫞ Ă_a‘x" is a vertical stroke with its barb at the
  top left; written `\upharpoonleft`, the reading star-330 and star-333 give that hook
  (the barb at the top right, in *337·2 "I ↾ s‘ꓷ“κ", is `\restriction`).
- PDF 419, *337·21-22: the subscript of the minus and plus in "ν −_c 1", "ν +_c 1" is a
  tiny c; written `-_{\mathrm{c}}`, `+_{\mathrm{c}}` as star-333.
- PDF 419, *337·22 line (2): the substitution "(1) R^ν‘a / a" is `\frac{R^\nu\desc a}{a}`.
- "tl (U_κ)‘λ" (PDF 420): the (U_κ) is printed on the line, not as a subscript; written
  `\mathrm{tl}\,(U_\kappa)\desc\lambda`.
- `\mathit{FM}` as in star-333 (some earlier entries use `\boldsymbol{FM}`; the book has no
  convention yet).
- Line-end hyphens: "intro-/duction" → introduction; "sub-multi-/pliable" →
  sub-multipliable (the heading prints "SUB-MULTIPLES" with a hyphen); "semi-/Dedekindian"
  and "semi-Dede-/kindian" → semi-Dedekindian (the hyphen after "semi" kept, as the
  heading's "sub-" and PM's usual spelling; the entry prints the word only at line ends).

## Faint or broken marks (kept at their sensible reading, comments in the file)

- PDF 417: "of" with a broken f ("c f"); "inductive" with its dot displaced (OCR "jnductive").
- PDF 418, *337·1: a speck after the ε of "R ∈ κ_∂"; *337·13: the colon after ⊃ at the
  end of line 1 is broken like a semicolon, read ":".
- PDF 419: a speck over "(2)" in the last line of *337·23's proof, and one under ⊃ in the
  last line of *337·22's proof; not transcribed.

## Renumbered divisions

None.

## Conventions to add

- The hook with its barb at the top left (κ ⫞ Ă_a‘x, PDF 420) as `\upharpoonleft`, and at
  the top right as `\restriction` (already the practice of star-330, star-333).
- The cardinal −_c, +_c as `-_{\mathrm{c}}`, `+_{\mathrm{c}}`; the "not equal" =|= as `\neq`.
- FM: `\mathit{FM}` or `\boldsymbol{FM}` — the book uses both; a choice is needed.
