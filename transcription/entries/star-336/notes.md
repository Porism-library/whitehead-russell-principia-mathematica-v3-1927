# Notes: *336. The series of vectors (star-336)

Printed pp. 393-402, PDF 407-416. The heading opens PDF 407 (below a blank upper third).
The entry ends with *336·64 on PDF 416, and *337 begins on a fresh page (PDF 417).

## What was done

- Pass 1: I read all ten page images next to the OCR (`./scan pagetext 407 416`) and wrote
  `manifest.md`.
- Pass 2: I wrote `source/entries/star-336.ptx` in the house style of star-330 to star-333.
  The summary is a `paragraphs` titled "Summary of *336". Each definition and proposition
  is a `paragraphs` titled with its printed star number, with `xml:id` `star-336-NNN`.
  Proof lines carry hand `\tag{n}`, and the hints in brackets are text. Prose comes from
  the OCR, checked against zooms. All mathematics was read from zooms at about 260-300
  dpi, and at up to 600 dpi for doubtful glyphs. Every printed page starts with a page
  comment.
- Pass 3: `./scan validate` reports "validation: clean" and "every one has its target".
- No macros were added to `main.ptx`. There are no figures.

## Display count, by page

- PDF 407: 5 (*336·01, *336·011, R‘a = A_a‘R, A_a = ... Df, *336·101).
- PDF 408: 7 (M‘a = ...; the two-line MV_κN; "Similarly" PU_κQ; (P‘a)...; "hence";
  "and hence"; *336·41).
- PDF 409: 4 in the summary (*336·54, a display of two lines; ·411; ·511; ·53). After the
  rule, one `md` for each enunciation (·01 to ·14) and one for each Dem.
- PDF 410 to 416: one `md` for each enunciation and one for each Dem., as printed.

## Judgments for the reviewer

1. **The domain-limiting hook** in κ ↿ Ă_a (throughout, from PDF 408) has its barb at the
   top left. I wrote it `\upharpoonleft`, as star-333 does. The converse-domain hook in
   A_a ↾ κ has its barb at the top right and is `\restriction`. The sign in V_κ ⥏ κ
   (*336·011, ·45, ·46), (ṡ‘κ_∂) ⥏ A_a“κ (*336·351, ·461) and P ⥏ P_*‘a (*336·462) is
   the field-limiting sign `\fieldlim`. It has a bar at the top and a hook at the foot,
   both pointing right.
2. **The sign between Ă_a and ṡ‘κ_∂** (or P) is the sign of *150, a heavy raised semicolon.
   I wrote it as the book macro `\pmsemi`.
3. **s‘κ |‘‘ “κ** (*336·411, PDF 409, 413): the stroke has two commas under it. I wrote it
   `\dblop{|}`, as star-330 and star-331 do.
4. **⊂ with a point inside** in *336·6 (PDF 415) is `\mathrel{\dot{\subset}}`, as star-333 has it.
   The "not equal" sign, printed as = with a vertical stroke, is `\neq`.
5. **Worn letters at the head of PDF 412 and 413.** In *336·32 (PDF 412, top line) the two
   letters in "a ∈ conx‘κ" and "R̂(a ∈ D‘R)" look like an italic u. In *336·371 (PDF 413,
   top line) the a in "a ∈ ꓷ‘L" is broken, and the comma in "L, M" looks like a point.
   I read them as a and as a comma: a is the point of the hypothesis, and *336·37 and
   *336·45 print the same hypothesis clearly. Please check *336·32 in particular, since
   the reading changes a letter. Both places have a comment.
6. **The first sign of the Dem. of *336·34** (PDF 412) is printed as a cross (+). I read it
   as a damaged ⊢, with a comment.
7. **The subscript in (A_n ↾ κ‘Q)** in the Dem. of *336·43 (PDF 413) is worn and looks like
   n. I read it as a.
8. **D and ꓷ** were read glyph by glyph. Upright D appears in "a ∈ p‘D“κ" (*336·42), in
   D‘U_κ (*336·47, ·472), in "D“κ = ꓷ“κ" (*336·54) and in D‘(κ ↿ Ă_a ⁏ ṡ‘κ_∂)
   (*336·31, ·313). In *336·13 the enunciation has a plain s‘D“κ and the Dem. has D‘ṡ‘κ.
9. **Specks and broken marks** that change nothing are kept at their sensible reading,
   each with a comment:
   - a speck over κ in "Thus κ ↿ Ă_a ⁏ ṡ‘κ_∂" (PDF 408);
   - the closing brace of the summary's *336·41, printed faint (PDF 408);
   - a stray mark in the margin by *336·21 (PDF 410);
   - specks over tag (1) and in the last line of *336·23 (PDF 410), and over (1) in *336·45 (PDF 414);
   - a speck over the D in line (1) of *336·31 (PDF 411);
   - a speck between κ and the hook in *336·311 (PDF 411);
   - specks in *336·52 and *336·53 (PDF 415).
10. **Line breaks and indentation** of the long formulae follow the page as closely as
    `\qquad` allows; this is typography only.
11. **ν** in *336·511 and *336·51 has the curved right arm, so it is Greek ν.

## What looks wrong in the original (kept as printed)

- **"(336·61)" without the star** (summary, PDF 409). I zoomed in at 500 dpi to confirm it. It is kept
  inside an `xref` to `star-336-61` with the printed text.
- **"⊢ . (1 . (2)"** in the last line of the Dem. of *336·61 (PDF 416): the bracket after 1
  is missing on the page.
- **Dem. of *336·44, line (1)** (PDF 414) cites *336·41, but its formula is that of *336·43.
- **"[*336·51·4]"** after *336·511 (PDF 415), as printed.
- **No *336·33** is printed: the numbers go from *336·32 to *336·34.

## Unreadable

Nothing.

## References

- References in the summary to this entry's own propositions are `xref`s with
  `text="custom"`. "*336·63·64" is two `xref`s.
- "Section C" (PDF 407) is an `xref` to `part-6-section-c`.
- Outside this book: "by *150·41" (PDF 408) is Volume II, with a comment; "*213" (PDF 408)
  is Volume II, with `<!-- XREF: Volume II, *213, not in this book -->`; "*14" (PDF 415) is
  Volume I, with `<!-- XREF: Volume I, *14, not in this book -->`.
- Star numbers inside formulae (proof hints, "Hp *336·23", "(*336·38)") are text, as in
  star-330 to star-333.

## Renumbered divisions

None.

## Conventions to add

- Domain limitation ↿ (barb at the top left): `\upharpoonleft`, as star-330 and star-333 use.
- The sign of *150 (κ ↿ Ă_a ⁏ ṡ‘κ_∂): `\pmsemi`.
- sm, smor and barred sm: `\mathrel{\mathrm{sm}}`, `\mathrel{\mathrm{smor}}`,
  `\mathrel{\overline{\mathrm{sm}}}`.
- The referential arrow over a compound (ṡ‘κ, I ↾ s‘ꓷ“κ): `\overrightarrow{...}`, and the
  left arrow over P_*: `\overleftarrow{P_*}`.
