# Manifest: *251. Ordinal numbers (entry star-251)

Printed pages 18-26, PDF pages 32-40. Root element `chapter`, `xml:id="star-251"`.
The entry begins at the heading "*251. ORDINAL NUMBERS." at the top of PDF 32 (the upper
part of that page is blank; *250 ends on PDF 31) and ends with *251·71 near the middle of
PDF 40; *252 begins on PDF 41.

## 1. Front matter

Heading "*251. ORDINAL NUMBERS." (bold star number, title in capitals). No byline.

## 2. Divisions

None. The italic run-in heading "Summary of *251." opens a summary (PDF 32-33), set as
`paragraphs` `star-251-summary`; a short rule then separates it from the propositions.
Two unheaded prose paragraphs stand between propositions (after *251·62, PDF 39; after
*251·65, PDF 40): plain `p` in the chapter.

## 3. Numbered items

Every proposition is a `paragraphs` titled with its printed number, id
`star-251-` + the digits after the point (conventions: printed numbers kept, PreTeXt
numbers none). The statement is a display; "Dem." (italic) is followed by the proof as one
display of several lines, with the printed step labels (1), (2), ... as `\tag{n}`.

| printed | PDF | id | proof |
|---|---|---|---|
| *251·01 (Df) | 33 | star-251-01 | – |
| *251·1 | 33 | star-251-1 | bracket |
| *251·11 | 33 | star-251-11 | Dem. |
| *251·111 | 33 | star-251-111 | bracket |
| *251·12 | 33 | star-251-12 | bracket |
| *251·121 | 33 | star-251-121 | bracket |
| *251·122 | 33 | star-251-122 | bracket |
| *251·13 | 33 | star-251-13 | Dem. (1)-(6) |
| *251·131 | 34 | star-251-131 | bracket |
| *251·132 | 34 | star-251-132 | Dem. (1) |
| *251·14 | 34 | star-251-14 | Dem. (1)-(6) |
| *251·141 | 34 | star-251-141 | bracket |
| *251·142 | 34 | star-251-142 | "Proof as in" |
| *251·15 | 34 | star-251-15 | bracket |
| *251·16 | 34 | star-251-16 | bracket |
| *251·17 | 34 | star-251-17 | bracket |
| *251·171 | 34 | star-251-171 | bracket |
| *251·2 | 34 | star-251-2 | Dem. (1)-(3) |
| *251·21 | 35 | star-251-21 | bracket |
| *251·211 | 35 | star-251-211 | Dem. (1)-(2) |
| *251·22 | 35 | star-251-22 | Dem. (1)-(2) |
| *251·23 | 35 | star-251-23 | bracket |
| *251·24 | 35 | star-251-24 | Dem. (1) |
| *251·25 | 35-36 | star-251-25 | Dem. (1)-(4) |
| *251·26 | 36 | star-251-26 | bracket |
| *251·3 | 36 | star-251-3 | bracket |
| *251·31 | 36 | star-251-31 | Dem. (1)-(2) |
| *251·32 | 36 | star-251-32 | Dem. |
| *251·33 | 36 | star-251-33 | bracket |
| *251·34 | 36 | star-251-34 | Dem. (1)-(2) |
| *251·35 | 36 | star-251-35 | Dem. (1)-(2) |
| *251·351 | 37 | star-251-351 | bracket |
| *251·36 | 37 | star-251-36 | Dem. (1)-(6) |
| *251·361 | 37 | star-251-361 | bracket |
| *251·37 | 37 | star-251-37 | bracket |
| *251·371 | 37 | star-251-371 | bracket |
| *251·4 | 37 | star-251-4 | Dem. |
| *251·41 | 37 | star-251-41 | bracket |
| *251·42 | 37 | star-251-42 | bracket |
| *251·43 | 37 | star-251-43 | bracket |
| *251·44 | 37 | star-251-44 | Dem. (1) |
| *251·5 | 38 | star-251-5 | bracket |
| *251·51 | 38 | star-251-51 | bracket |
| *251·52 | 38 | star-251-52 | bracket |
| *251·53 | 38 | star-251-53 | bracket |
| *251·54 | 38 | star-251-54 | Dem. (1)-(2) |
| *251·55 | 38 | star-251-55 | bracket |
| *251·56 | 38 | star-251-56 | bracket |
| *251·6 | 38 | star-251-6 | Dem. (1)-(2) |
| *251·61 | 38 | star-251-61 | Dem. (1) |
| *251·62 | 38 | star-251-62 | Dem. (1)-(4) |
| *251·621 | 39 | star-251-621 | Dem. (1)-(3) |
| *251·63 | 39 | star-251-63 | Dem. (1)-(5) |
| *251·64 | 39 | star-251-64 | "Proof as in" |
| *251·65 | 39-40 | star-251-65 | Dem. (1)-(5) |
| *251·7 | 40 | star-251-7 | Dem. (1)-(6) |
| *251·71 | 40 | star-251-71 | bracket |

58 numbered items. One footnote (*, PDF 32). The summary repeats *251·132·142, ·15·16,
·24, ·61, ·621, ·65 as displays (not separate items).

## 4. Numbering

Printed numbers by hand (conventions.md); no PreTeXt numbers on the propositions. Proof
steps carry hand tags `\tag{n}`; they restart in each proof.

## 5. Macros and notation

Existing book macros used: `\desc` (‘), `\pdesc` (“), `\addterm` (P +→ z), `\convdom`.
Added to `docinfo/macros`:

- `\addtermleft` — z ←+ P (*251·14, ·141), mirror of `\addterm`.
- `\tdesc` — triple inverted comma S̆‘‘‘ (*251·11 proof).
- `\pmsemi` — the semicolon-shaped operator of ↓Λ_x;ι;P, P↓;Q (printed as a turned
  semicolon, comma above, point below).
- `\relsum` — sum of two relations P ⧺ Q (*251·22, ·23, ·25): an upward arrow crossed by
  a bar.
- `\pmdarrow` — downward arrow with a point and comma under it (P ↓ ;Q, *251·44, ·5-·54, ·63).
- `\pmarcarrow` — the same arrow with an arc over it (*251·211, ·621, ·65).

Other notation: ⊂ with a point inside = relational inclusion, `\mathrel{\dot{\subset}}`;
∪ with a point inside = `\mathbin{\dot{\cup}}`; dotted +, 1, ×, Λ, ∃ as dot accents;
≠ printed as = with a vertical stroke, `\neq`; →min as `\overrightarrow{\mathrm{min}}`;
P_cl, P_lc, P_df, P_fd with roman subscripts; t_00, t_0.

## 6. Bibliography

None.

## 7. Figures and tables

None.

## 8. Render risks

The six added macros (negative kerns, `\underset`/`\overset` stacks); `\text{*205·8}` with
the middle dot; `\tag{n}` inside `mrow`s of an aligned display.

## 9. Unreadable

Nothing unreadable.

## 10. What looks wrong in the original

Nothing confirmed as a misprint. See notes for specks and a broken brace.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None.
