# Notes: *371. The series of vectors (PDF 480–483, printed 466–469)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), the book's conventions, and the finished entries
  star-336 and star-359 for the house layout (each proposition a `paragraphs` titled with its printed
  number; hints kept as text; Dem. lines tagged (1), (2), ...).
- Pass 1: manifest.md. Pass 2: the whole entry, from the heading on PDF 480 to the foot of PDF 483,
  prose from the OCR checked against the image, every formula read from zooms at 400–600 dpi.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Display count per page checked: PDF 480 has 8 displays (6 in the summary, *371·01, *371·1), the file
  has 8; on PDF 481–483 every proposition's enunciation and every Dem. is one `md`, as on the page.

## Judgments a reviewer should check

- **"K_κ |; U_κ ↾ κ_∂" in *371·01 (PDF 480, twice):** the sign after the bar is the raised semicolon of
  *150; written `K_\kappa \mathbin{|}\pmsemi U_\kappa`, following star-307's `\mathbin{|}\mathrm{Cnv} \pmsemi`.
- **The plus with an arrow-head at the top** (*371·01, *371·13): `\relsum`, as in star-307, star-352.
- **Hooks:** "U_κ ↾ κ_∂", "V_κ ↾ (Cnv“κ − ι‘K_κ)", "(K|) ↾ κ" have the barb at the top right
  (`\restriction`); "κ_∂ ↿ U_κ" (summary, *371·2) has it at the top left (`\upharpoonleft`), as in star-336.
- **"P ≠ I_κ" in *371·19 (PDF 481):** = with a vertical stroke, written `\neq` as in other entries.
- **Arrows in *371·18 (PDF 481):** they stand over the W only: `\overrightarrow{W}_\kappa`, `\overleftarrow{W}_\kappa`.
- **References in summary displays** "(*371·15·151)" and "(*371·2)" (PDF 480) are text inside the
  `md` (an `xref` cannot go inside mathematics); the prose references (*371·12, *371·14) are `xref`s,
  and "*336" is an `xref` to the entry star-336.
- **Substitutions** in *371·251 and *371·26 (PDF 483) written as `\frac{...}{...}`, as in star-272.

## Faint or broken marks (kept at their sensible reading, with a comment in the file)

- *371·14 (PDF 481): "cycl .. ⊃" printed with a doubled small dot, and a dot after the subscript of
  C‘W_κ before "="; read "cycl . ⊃ . C‘W_κ =", as in the Dem.
- *371·24 (PDF 482): "Dem." printed with broken type, looking like "Deni."; read "Dem.".
- Specks not transcribed: right of line 2 of *371·1 and beside the star of *202·55 (PDF 480); between
  the second W of *371·18 and its subscript; over the P of line (4) of *371·2 and after "⊦" in its last
  line (PDF 481); over line (3) and under "(7)" of *371·23; after the enunciation of *371·241 (PDF 482).
- *371·17 (PDF 481): a speck after the F of FM; read FM.

## Kept as printed

- *371·161 (PDF 481): no full stop after the number.
- *371·251 (PDF 483): the hypothesis prints "R, R̆|Q ∈ κ_∂", the first R without a breve.
- *371·11 (PDF 481): "K" (not K_κ) throughout, as printed.
- *371·241 Dem. (PDF 482): the second hint is "*371·15" (not ·151), as printed.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- The sign of *150 after a bar ("K_κ |;", *371·01): `\mathbin{|}\pmsemi`, as star-307 writes "|Cnv ;".
- "cycl" in "FM cycl": `\mathit{FM}\,\mathrm{cycl}` (upright, like conx).
