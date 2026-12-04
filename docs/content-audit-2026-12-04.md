# SanshiBio.net — Full Content Audit

Date: 2026-12-04  
Site: https://sanshibio.net  
Repo: `/root/.openclaw/workspace/repos/sanshibio.net`  
Mode: read-only content audit; no page content changed.

This audit supersedes the 2026-11-24 deep audit as a current-state snapshot. The earlier audit remains in `docs/`.

## 1. Build and inventory

Build exit code: 0.

```text
149 HTML pages
148 sitemap URLs
148 hreflang pages
148 Markdown mirrors
149 pages built including 404
```

Content inventory:

```text
Chinese blog articles: 53
English blog articles: 53
Static/service pages: 39 page files
Slug parity: 53 / 53, no Chinese-only or English-only blog slugs
```

## 2. Content quality matrix

| Dimension | Result | Severity | Key number |
|---|---|---|---|
| Duplication | PARTIAL | P1 | Chinese max Jaccard 0.594; 3 pairs ≥0.50 |
| AI / mechanical texture | PASS | — | English comprehensive 8, However 2 |
| Thin content | PASS | — | No rendered page under 300 words |
| Low-value copy | PASS | — | No empty manufacturer/quality phrase cluster found |
| Editorial viewpoint | PARTIAL | P2 | No consistent author/viewpoint layer |
| Originality | PARTIAL | — | No source corpus; citation parity is uneven |
| SEO / metadata | PASS | — | 0 title/desc/canonical/H1 issues |
| AIO | PASS | — | 148 mirrors; llms.txt has 150 URLs |

## 3. Blog depth and parity

### Chinese blog

```text
Files: 53
CJK characters: 803–1,951
Mean: 1,465.2
Median: 1,530
External links: average 3.1/page
FAQ blocks: 43/53
Authors present: 27/53
Dates present: 53/53
```

### English blog

```text
Files: 53
English words: 453–1,736
Mean: 1,213.9
Median: 1,342
External links: average 5.6/page
FAQ blocks: 42/53
Authors present: 11/53
Dates present: 53/53
```

The old "Chinese is 4× shorter" finding is no longer true. Chinese articles are now substantial by CJK character count. The remaining parity issue is not raw length; it is:

- English has nearly twice the external citations per article.
- Chinese has 26 articles without a named author; English has 42 without a named author.
- FAQ coverage is 43/53 Chinese and 42/53 English.
- No slug is missing on either side.

Word/character counts are not directly interchangeable; this audit does not claim one language is longer based on a raw number.

## 4. Duplication

Within Chinese blog:

```text
Max Jaccard: 0.594
Pairs ≥0.50: 3
```

Top pairs:

```text
0.594  pigeon-biosecurity-quarantine ↔ pigeon-vaccination-schedule
0.558  pigeon-pox-herpes-rotavirus ↔ trichomonas-candida-control
0.500  green-droppings ↔ pigeon-weight-loss
```

Within English blog:

```text
Max Jaccard: 0.073
Pairs ≥0.50: 0
```

The Chinese clusters are close enough to require editorial differentiation. They are not exact duplicates, but they overlap heavily in disease-control structure and boilerplate. The English set is substantially cleaner.

## 5. Thin content

No rendered page is below 300 words in the site scan.

Key Chinese commercial/legal pages:

```text
/about             748 CJK chars
/services          809
/products          779
/paternity        1,019
/contact            624
/privacy-policy   1,322
/disclaimer       1,110
/terms-of-service 1,458
/cookies            604
```

English equivalents:

```text
/en/about             411 words
/en/services          446
/en/contact           351
/en/privacy-policy    733
/en/terms-of-service  807
```

The legal/commercial pages are no longer the thin pages described in the November audit. They are now substantive enough to pass the word-count check, though legal sufficiency is a separate question and was not assessed here.

## 6. Authors, dates and editorial trust

```text
Chinese blog: 27/53 with author; 26 missing author
English blog: 11/53 with author; 42 missing author
Dates: 53/53 in both languages
```

This is a content-trust gap, not a schema bug. The pages are dated but many are unsigned. A named author or a consistent editorial-team byline would improve E-E-A-T and make the “who reviewed this?” question answerable.

## 7. AI / mechanical texture

English blog scan:

```text
comprehensive: 8
However: 2
Moreover: 0
Furthermore: 0
In conclusion: 0
In summary: 0
It is important to: 0
high quality / premium quality / best quality: 0
professional manufacturer / leading manufacturer / trusted supplier: 0
```

No systemic AI-phrase problem was found. The eight `comprehensive` uses are below the level of a template signature and can be handled editorially.

Chinese mechanical-phrase density was not quantified with an English phrase list; that would produce false positives. The Chinese duplication finding is the stronger signal.

## 8. SEO and structured data

```text
Title >60: 0
Description >160: 0
Missing title/description/canonical: 0
H1 != 1: 0
Broken links: 0
Orphan pages: 0
Canonical mismatches: 0
Duplicate titles: 0
```

Schema inventory:

```text
WebPage: 150
Organization: 148
WebSite: 148
BreadcrumbList: 136
Article: 106
FAQPage: 91
Product: 4
HowTo: 3
ItemList: 2
Service: 2
```

### FAQ schema caveat

FAQPage appears on 91 pages, while visible FAQ blocks exist on 43 Chinese and 42 English blog pages. That does not prove a schema/content mismatch because static pages can also carry FAQ schema, but it is large enough to require a page-level audit before calling it clean. Do not remove FAQ schema globally; verify each page has visible Q&A that matches the markup.

## 9. AIO and machine-readable layer

```text
Markdown mirrors: 148
llms.txt URLs: 150
```

The previous audit found only 25 links in `llms.txt`; that is no longer the case. The site now exposes a broad machine-readable layer and a Markdown mirror for each page.

## 10. Priority findings

### P1

1. Differentiate the three Chinese blog pairs at ≥0.50 Jaccard.
2. Add a consistent author/editorial byline to Chinese and English blog pages.
3. Raise Chinese external citation density to match the English layer.
4. Page-level audit of FAQPage schema vs visible FAQ.

### P2

1. Review the eight English `comprehensive` uses.
2. Align FAQ coverage across the two languages.
3. Continue treating legal-page sufficiency as a separate legal review, not a word-count issue.

## 11. Verdict

SanshiBio.net now has:

```text
clean technical SEO
a real bilingual content library
substantial article depth
AIO/Markdown coverage
expanded legal/commercial pages
```

The main remaining content-quality issue is **Chinese blog overlap**, followed by **author/source parity**. There is no P0 outage, no mass thin-content problem, and no English duplication problem.

Final assessment: **technically strong; content quality good; Chinese differentiation and author trust are the next work.**
