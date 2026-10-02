# Research: ITU-T E.123, how telephone numbers are printed

Source read in full: ITU-T Recommendation E.123, "Notation for national and international telephone numbers, e-mail addresses and Web addresses", 02/2001, 10 pages.

- **PDF:** https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-E.123-200102-I!!PDF-E&type=items (the file the findings below were read from, 215 KB; no login was needed on 2026-10-02)
- Recommendation page: https://www.itu.int/rec/T-REC-E.123-200102-I

It is ITU copyright and is not copied into the repository. This page quotes short passages only and refers to clauses.

Read 2026-10-02. Not read: E.122 (clause 2.8 refers to it for the trunk prefix), E.164, E.161.

Why this page: RFC 3966 section 5.1.4 says a global `tel:` number MUST be composed as specified in E.123 and E.164, and section 5.1.1 notes that E.123 recommends spaces while `tel:` URIs MUST NOT contain them. E.123 is the standard for how a person writes a number, which is what the notation flag `E123` of the planned feature is about.

## What E.123 is about

Clause 1: "the printing of national and international telephone numbers, electronic mail addresses and Web addresses on letterheads, business cards, bills, etc." It is a notation for **printing**, not a grammar for parsing. It says what a number should look like, and says nothing about how to find one in running text.

## The international number

- **Prefix** (7.1): "The international prefix symbol should be + (plus) and should precede the country code in the international number."
- **Example forms** (2.5, 2.6, 7.4): `+22 607 123 4567`; `+39 211 5432`; `+41 71 78 901`; `+49 6 65 43 21` (footnote 5).
- **Separators** (9.1): "Grouping of digits in a telephone number should be accomplished by means of spaces unless an agreed upon explicit symbol (e.g. hyphen) is necessary for procedural purposes. **Only spaces should be used in an international number.**" Footnote 6: administrations using dots or hyphens nationally may need time to stop.
- **Where the spaces go** (9.2): "In the international number, spacing shall occur between the country code and the trunk code and between the trunk code and the subscriber number." Grouping is "advisable" (2.9), without fixed group sizes.
- **Parentheses** (7.2): they enclose the trunk prefix and trunk code in a **national** number, "to remind the user not to dial the enclosed digits for calls within the same numbering area". Then: "**The ( ) should not be used in an international number.**"
- **The `(0)` convention** (2.8): the clause only says that subscribers must be told to omit a foreign trunk prefix when dialling internationally (the destination country writes it in parentheses), and refers to E.122 clause 3.2 (not read). So `+49 (0) 30 123456` is a mixture the standard itself does not recommend: the parenthesised digits belong to national notation.
- **Extension** (2.7): written after the number, "ext. 876", with the nationally used word.

## Other symbols that look like separators but are not

- `/` (7.4) separates **alternative numbers** (`+ 22 607 123 4567 / 393 9844`), with a space on each side; abbreviated (`(0607) 123 4567 / 8 / 9`) without spaces. It is not a digit-group separator.
- Dots after a number (7.5) show the length of a PBX extension (`(0607) 123 ...`), not part of a dialled number.
- A sine-wave symbol (7.6) marks an additional dial tone.
- Information symbols (clause 8) must not be a prefix or suffix of the number.

## What follows (for the planned notation flag)

| Question | E.123 answer |
|---|---|
| separator in an international number | space only |
| hyphen, dot, slash inside the number | not for international numbers (hyphen/dot: national only, being phased out) |
| parentheses, `(0)` | not allowed in an international number |
| group sizes | not fixed |
| double space, no-break space | not mentioned (a typography question the standard does not answer) |
| maximum length | not stated here (E.164, not read) |
| link target | not E.123's concern; RFC 3966 forbids spaces in the URI, so a target is built without them |
