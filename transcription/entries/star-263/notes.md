# Notes: star-263 (*263. Progressions)

PDF pages 157–169 (printed 143–155). Transcribed into `source/entries/star-263.ptx`. `./scan validate`
is clean and every reference has its target.

## What was done

- Pass 1: read every page image beside its OCR text; manifest in `manifest.md`.
- Pass 2: the prose comes from the OCR, checked line by line against the page images. All of the mathematics
  was read from zooms at 250–800 dpi (in `zoom/`). Followed the house style of `star-261`: the summary is a
  `paragraphs` titled "Summary of *263"; each proposition is an `md` whose first `mrow` carries the printed
  number by hand and the `xml:id` `star-263-NN`; proof lines are `mrow`s, aligned with `\amp` where the page
  aligns them, with bracketed references as `\text{[...]}` and step numbers as `\tag{n}`. References inside the
  mathematics are not linked.
- Page comments `<!-- page N (PDF M) -->` mark where each printed page begins, including three that fall inside a
  proof display (PDF 164, inside *263·41; PDF 166, inside *263·47; PDF 169, inside *263·63).
- Running heads, page numbers and signature marks ("R. & W. III." on PDF 159, "11" on PDF 167) are left out.
- Displays checked page by page against the page images; every proposition, enunciation and proof line of each
  page is present.
- Pass 3: `./scan validate`, clean. No HTML/PDF build (left to the worker and reviewer).

## Cross-references

- Links within this entry: the summary's and the text's mentions of *263·12, ·132, ·131, ·101, ·161, ·162·19,
  ·11, ·2, ·23, ·27, ·26, ·31·32, ·412, ·44·48, ·63, ·66 are `xref`s with `text="custom"`. A compound number
  such as "*263·162·19" is two adjacent `xref`s ("*263·162" and "·19"), so that the printed text is unchanged and
  both targets are linked.
- *261·45 (prose, PDF 158) is an `xref` to `star-261-45`, which exists.
- Outside this book (`XREF` comments): *122 (four times), *122·21·23, *123, *172 (Volume II).

## Faint or broken marks (read at their sensible value; each has a comment in the file)

- PDF 158, summary: the comma after "at least as great as ω" is broken (looks like a small inverted v).
- PDF 158, summary *263·44: a speck under the B of B‘P̆.
- PDF 159, *263·01: the "=" between P and R_po is faint (upper bar barely shows).
- PDF 159, *263·1: the dot after ≡ is printed like a comma.
- PDF 159, remark after *263·132: a stray apostrophe-like mark after "inductive".
- PDF 160: specks before "every" and after "class" in the remark after *263·141; a speck over "=" and a mark under
  the step number in *263·15 (3).
- PDF 161: a speck in *263·17 (2) before "Nr"; a speck before the turnstile of *263·18. In *263·17 (4) the first
  ";" (S;(P₁)po) is printed like a raised comma; read as the same sign as in the next line.
- PDF 162, *263·31: the last reference closes with a brace-like mark and has a speck over its second point; read
  "[*255·12.*262·1.*152·4]". Specks to the right of *263·34.
- PDF 165, *263·46: a speck above Ω in the first line of the proof (not a dotted Ω) and one under "305" in (2);
  *263·47 (2): the last ⊃ is broken.
- PDF 166, *263·48: the ≡ is broken (bars faint).
- PDF 168, *263·6: the "=" before "y ↓ u" in the enunciation is broken; specks after "⊢ ." before "(1).(2).(3)" and
  under the ⊃ of step (9).
- PDF 169: specks before the first turnstile of *263·641's proof, under the ⊂ of *263·642, and beside the
  subscript in *263·65 (3).

## Looks wrong in the original (kept as printed, zoomed to confirm at 800 dpi)

- PDF 163, *263·41 Dem., third line from the end: "x ≠ v" (italic v, clearly), where y is expected.
- PDF 167, *263·51 step (4): "P‘‘(ι‘B‘P ⊂ P̄fn‘B‘P) ⊂ …", an inclusion sign inside the parentheses where ∪ is
  expected.
- PDF 169, *263·65 Dem.: "⊂ ꓷ‘(P₁ × Q)₁" with a subscript 1 on P inside the brackets; the next line has (P × Q)₁.

## Judgments for the reviewer

- **"Q = P⫡α : R = P⫡β"** (PDF 163, *263·41 Dem., second line): the mark between α and R shows two dots, the
  lower one faint, so it is transcribed as a colon. A single dot would be the expected punctuation; a reviewer
  should look (it does not change the sense of the proof, but it is a dot group).
- **P_σ** (PDF 166, *263·491): the subscript is round with a stroke running right from its top, so it is σ (per the
  conventions' σ/o rule), not ν. Written `P_\sigma = (P_1)_\sigma`.
- **P_ς** (PDF 163, 164, 167, *263·4, ·41, ·411, ·53, ·55): the subscript is final sigma, the series of segments,
  written `P_\varsigma` as in `star-261`; "ς‘P" in *263·55 is `\varsigma\desc P`.
- **Restriction signs**, told apart on 600–800 dpi zooms as in `star-261`: "(NC induct) ↿ (+c 1)" (summary, PDF
  157; hook to the left after a class) is `\upharpoonleft`; "P₁ ↾ P̄fn‘B‘P" (PDF 165, 166; hook to the right) is
  `\restriction`; "P ⫡ α" (barbs at top and foot) is `\fieldlim`.
- **"P⫡ ; P*→ ; P"** (PDF 163–164, *263·41): written `P \fieldlim \pmsemi \overrightarrow{P_*} \pmsemi P`, the
  printed order of signs, with no attempt to bracket it. Likewise "C‘‘P⫡‘‘P*→‘‘C‘P" (PDF 164, *263·411) is
  `C\pdesc P \fieldlim \pdesc \overrightarrow{P_*}\pdesc C\desc P`, and "ι‘C‘P⫡P*→‘B‘P" has no inverted comma after
  ⫡, as printed.
- **"y↓‘‘C‘P"** (PDF 168–169, *263·61, ·62, ·643, ·65): written `y \downarrow\pdesc C\desc P`.
- **Ordinal and cardinal "greater"**: "α ⋗ ω" and "Nr‘P ⋗ ω" (a > with a dot inside; PDF 158, 167) are
  `\gtrdot`; "α ⋖ ω" (PDF 162–163) is `\lessdot`, as in `star-255`. "Nc‘P(…) > Nc‘P(…)" in *263·51 (PDF 167) is a
  plain >, so `\gt`.
- **Λ̇ (dotted)** in "Ω − ι‘Λ̇" (*263·431, ·44, ·45, ·46 (2), and the summary's *263·44) is `\dot{\Lambda}`;
  "Cls induct − ι‘Λ", "−ι‘Λ", "ι‘Λ ∪ ι‘C‘P" have no dot.
- **Type superscripts**: "t³³‘x" (PDF 157, 159), "t¹¹‘x", "t¹¹‘t²‘x", "t²‘x" (PDF 159), "t₀₀‘α", "t₀‘μ" — read on
  800 dpi zooms.
- **The summary paragraph "*263·44·48 give …"** opens PDF 158 with an indent, so it is a new paragraph.

## Renumbered divisions

None.

## Conventions to add

- Couple x ↓ y (plain down arrow, *55) and the "↓‘‘" form: `\downarrow`, `y \downarrow\pdesc C\desc P`.
- Series of segments subscript: `P_\varsigma`, and "ς‘P" as `\varsigma\desc P` (as `star-261`, `star-250`).
- P_ε (*211, the relation "is contained in" among segments): `P_\epsilon`; dotted cap of relations
  `\mathbin{\dot{\cap}}`.
- Types: `t^{11}\desc x`, `t^{33}\desc x`, `t_{00}\desc\alpha`, `t_0\desc\mu`.
- Temporary definition mark "Dft [*263]": `\mathrm{Dft}\ \text{[*263]}`.
