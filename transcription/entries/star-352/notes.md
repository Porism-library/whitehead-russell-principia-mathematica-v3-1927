# Notes: star-352, *352. Rational multiples of a given vector

Printed pages 423-430, PDF 437-444. The entry takes up all of its pages. It begins with its
heading on PDF 437 and ends with *352·73 on PDF 444. star-353 begins on PDF 445.

## What was done

- Pass 1: read the eight page images with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line on zooms. Every formula read from zooms
  (260-300 dpi for whole lines; 450-800 dpi for breves, exponents, dotted signs, hooks
  and broken marks). The layout follows star-333 and star-337. The summary is a `paragraphs`
  titled "Summary of *352" (`star-352-summary`). Each definition and proposition is a
  `paragraphs` titled with its printed number (`star-352-01` ... `star-352-73`), with
  "Dem." in `em` and the proof as one `md`. Proof-step labels are `\tag{n}`. Hints such as
  [*336·1] and "[Proof as in *352·3]" are text inside the formula, as in the other
  entries. Page comments mark pages 423-430. On PDF 442 the page comment falls inside the
  `md` of *352·41's proof, between lines (2) and (3).
- Displays counted on each page against the file:
  - PDF 437: 2 (the 01/02 pair, and the ·12/·15 pair).
  - PDF 438: 11 (7 in the summary, then *352·01, ·02, ·1, ·11).
  - PDF 439: 10.
  - PDF 440: 12.
  - PDF 441: 16, counting *352·41's statement and its proof (which runs on to PDF 442).
  - PDF 442: the rest of *352·41's proof, plus *352·42 and ·43 (2 each).
  - PDF 443: 12.
  - PDF 444: 7.
  (Each statement and each proof is one `md`; a statement of two lines is one `md` with two
  `mrow`s.)
- Pass 3: `./scan validate`: clean, and every reference has its target.

## References

- Summary: (*352·41), (*352·42), *352·44, *352·41·3, (*352·56·57) are `xref`s inside the
  entry. "*352·41·3" is written as an xref to ·41, then "·", then an xref "3" to ·3; the
  same pattern is used for ·56·57.
- References inside displayed formulae (the summary's "(*352·12)" and the like, and every
  hint in square brackets) are text, as in star-333 and star-337. No references point to
  other entries in the prose.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 439, *352·12, proof lines (4) and (5): "RXT . SYT", where line (3) has "RXT . RYT".
- PDF 441, *352·41, conclusion: "= κ ∩ A_S“C‘H", with no prime on H. The other members
  of the same equation have C‘H'. Checked at 700 dpi.
- PDF 444, *352·7, the line before (3): "X −_s Y ∈ C‘H", with no prime. Line (1) has C‘H'.
  Checked at 800 dpi. (This may be intended; it is listed only because it differs from (1).)

## Judgments for the reviewer

- **Hooks and limiting signs** (each zoomed, 600-800 dpi):
  - "κ ⌉ A_T": the barb is at the top left. Written `\upharpoonleft`, as star-333/336/337
    do.
  - "A_T ↾ C‘H'": the barb is at the top right. Written `\restriction`.
  - The stroke with a barb at the top and another at the foot: `\fieldlim` (conventions,
    field-limiting sign of *36). It appears in "U_κ ⥏ C‘T_κ", in "{ṡ‘H'‘(1/1)} ⥏ (κ ∩ …)",
    and in "R = X ⥏ κ‘T" (*352·32-·35, ·341, ·351, ·73). The glyph in "X ⥏ κ‘T" (PDF 441)
    is the same sign as in *352·44 and ·72 (PDF 438, 443, 444).
- **Other signs:**
  - The raised semicolon in "A_T ⁏ H'" and "Cnv ⁏ {…}" is `\pmsemi`.
  - The plus with an arrow (sum of relations, *160) in *352·52, ·54 and in the summary is
    `\relsum`.
  - The plain arrow ↑ between two classes in *352·52, Dem. (1), is `\uparrow`.
- **Arrows over letters:**
  - "→H'‘(1/1)" is written `\overrightarrow{H'}\desc(1/1)`; on the page the arrow spans
    H and its prime.
  - "←H‘(1/1)" (unprimed, in *352·531, ·54 and the summary) is `\overleftarrow{H}`.
  - "←T_κ‘T" is `\overleftarrow{T_\kappa}\desc T`.
- **Dotted and subscripted signs:**
  - The cups in *352·3, ·31, ·51, ·52 are dotted (∪̇), `\mathbin{\dot{\cup}}`.
  - The caps after ∃̇! are dotted, `\mathbin{\dot{\cap}}`.
  - "−_s" and "×_s" have the subscript s. "×_c" is `\times_{\mathrm{c}}` (star-333).
- **Subscripts:** T with the subscript κι is written `T_{\kappa_\iota}`, and likewise
  `S_{\kappa_\iota}`.
- **Sign of equivalence:** in *352·11, ·341, ·43 (proof, line 2) and ·73 the sign is
  broken or blurred. Read ≡ each time, and a comment in the file says so.
- **PDF 440, *352·18:** the = before Λ has a faint lower stroke. Read =.
- **PDF 440, *352·3, line (2):** a dot stands over the final κ ("κ̇"). A dotted κ means
  nothing here; read as a speck, plain κ.
- **PDF 443, *352·54:** "⊃ ." has a small speck above and to the left of its point, which
  makes it look like a misplaced colon. Read "." (one dot). A reviewer may want to look.
- **PDF 443, *352·531:** a speck between κ_ι and the hook. It is not the sign of *150 (no
  comma tail), so it is not transcribed.
- **PDF 437:** "vector T" in the second summary paragraph looks like T', because the right
  end of the T's top stroke is broken off. Read T.
- **Hyphens at line ends:** "one-one" (PDF 437) is printed "one-one" on one line; kept.

## Faint or broken marks (kept at their sensible reading; comments in the file)

- PDF 437: a stray point in the left margin of the second display line.
- PDF 438:
  - a speck before "(*352·43)";
  - a blot under the star of "*352·44";
  - the point after "RT_κS" in *352·1 has a comma-like tail; read ".".
- PDF 439:
  - specks over the "v" and over "*350·5̇21" in *352·15;
  - a point in the margin above *352·132;
  - the signature mark "28" at the foot, left out.
- PDF 440: a speck before the final κ of the *150·201 line, and one in the margin by (4)
  of *352·3.
- PDF 441:
  - a speck left of *352·31 (2);
  - a point above *352·341;
  - the point after "*352·3" in *352·41's proof is printed like a comma.
- PDF 442:
  - the point of "Hp .⊃" in *352·42 (1) stands high;
  - specks in *352·42 and *352·43, and a blurred = in *352·41.
- PDF 443: specks over "[*3̇07·1" and under ⊢ in *352·51; a point over κ_ι in *352·52 (1);
  a margin point in *352·55.
- PDF 444: a speck under ⊢ in *352·7 (2); one below *352·72; one under ≡ in *352·73.

## Renumbered divisions

None.

## Conventions to add

- The ratio-limiting use of the field-limiting sign, "X ⥏ κ‘T", as `\fieldlim` (the same
  glyph as "U_κ ⥏ C‘T_κ").
- The sum of relations (*160), a plus with an arrow, as `\relsum`. The plain ↑ between
  classes as `\uparrow`.
- An arrow over a primed relation, `\overrightarrow{H'}`, with the prime under the arrow.
- `-_s`, `\times_s` with the plain subscript s (simple-ratio signs of *305 and *350).
- The hook with its barb at the top left as `\upharpoonleft` (already the practice of
  star-330/333/336/337), still not in conventions.md.

## Macros

None added.
