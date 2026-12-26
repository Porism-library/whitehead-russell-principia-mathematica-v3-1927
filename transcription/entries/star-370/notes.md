# Notes: *370. Elementary properties of cyclic families (star-370)

PDF 476–479, printed pages 462–465. The entry begins at its heading on PDF 476 (the upper third
of that page is blank) and ends with *370·44 on PDF 479; the rest of PDF 479 is blank apart from
the signature mark "R. & W. III." (left out). *371 begins on PDF 480.

## What was done

- Pass 1: read the four page images with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against zooms; every formula read from zooms (256 dpi,
  600 dpi for doubtful signs). Markup follows star-336: each definition and proposition is a
  `paragraphs` titled with its printed number, `xml:id` `star-370-NN`, proposition and hint in one
  `md`, the "Dem." as an `em` followed by an `md` with `\tag{n}` for the numbered steps.
- Pass 3: `./scan validate` clean; every reference has its target.

Display count: PDF 476: 3 summary displays (the last of four lines) + 7 items; PDF 477: 10 items,
6 Dem. displays; PDF 478: 9 items, 4 Dem. displays; PDF 479: 3 items, 1 Dem. display. All are `md`.

## References

- Within the entry: the summary's (*370·23), (*370·31·311), (*370·37), (*370·4—·44) are `xref`s
  with `text="custom"`. References inside formulae (hints, "Hp *370·2") are kept as text, as in star-336.
- "cf. figure, p. 459": the figure is in Section D (`part-6-section-d`, not yet transcribed);
  written as printed with `<!-- XREF: part-6-section-d, page 459 (PDF 473), the figure of a cyclic family -->`.

## Signs and judgments for a reviewer

- The hook in κ_∂ ↿ U_κ (PDF 476–478) has its barb at the top left (600-dpi zoom, PDF 476):
  `\upharpoonleft`, as star-336 writes domain limitation. The hook in *370·03, I ↾ s‘Ɑ“κ, has its barb
  at the top right: `\restriction`.
- *370·11 (PDF 476): the sign before J is a C with a point inside: `\mathrel{\dot{\subset}}`, as star-250/336.
- *370·02 (PDF 476): (℩K), the inverted iota of a description: `\tiota`.
- "R ‡ T", "R ‡ S" (= with a vertical stroke; PDF 476, 478): `\neq`.
- Disjunction in *370·36 (bold v): `\vee`.
- "FM conx − 2": the 2 is the cardinal, written as a plain 2.

## Faint or broken marks (sensible reading kept, comment in the file)

- *370·12 (PDF 476): the membership sign before "trans" is broken (only its upper half printed); read ∈, as in *370·1.
  A speck below the line near "R ≠ T" left out.
- *370·13 (PDF 476): exponent of K broken; read 2 (K² = I_κ, as *370·26). A speck before "⊢" left out.
- *370·21 (PDF 477): a speck over the first R of (1); left out.
- *370·25 (PDF 477): a speck below "κ ∈ FM"; left out.
- *370·42 (PDF 479): "Dem." has a speck over its stop (looks like "Dem:"); read "Dem.".

## Looks wrong in the original (kept as printed, confirmed on zooms)

- *370·36, step (5) (PDF 478): "R, S ∈ κ" without the subscript ∂, where step (2) has κ_∂.
- *370·42, first line of the Dem. (PDF 479): "R̆ | K ∼∈ κ", K without the subscript κ (the
  hypothesis has K_κ).
- *370·13 (PDF 476): "κ ∈ FM" with no "conx" or "cycl" after FM (possibly intended; kept).

## Renumbered divisions

None.

## Conventions to add

- The hook with its barb at the top left (domain limited, α ↿ R) is `\upharpoonleft`; with its barb at
  the top right (converse domain limited, R ↾ β) is `\restriction` (already the practice of star-336).
- C with a point inside (inclusion of relations) is `\mathrel{\dot{\subset}}` (practice of star-250, star-336).
- (℩x) descriptions use the book macro `\tiota`.

## Unreadable

Nothing.
