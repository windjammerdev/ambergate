# Markdown extraction scorer

Measures the M0 gate "Markdown extraction matches a reference rendering on >= 90% of a 100-page corpus" (ROADMAP.md).

```
wj run --interpret tools/md_score.wj                         # extract the corpus, score it, print the pass rate
wj run --interpret tools/md_score.wj --threshold 0.95        # a stricter per-page bar
wj run --interpret tools/md_score.wj --actual <dir>          # score Markdown you already extracted (<name>.md per page)
wj run --interpret tools/md_score.wj --selftest              # the scorer's own checks
```

The extraction runs once over the whole corpus (`scripts/md_corpus_extract.wj`), because the interpreter's start-up
costs most of a minute. Every page is extracted with the base URL `https://corpus.example/`, so relative links in expected files are written against that base.

## Metric

Token F1. Both texts are split on white space into tokens (so `**bold**`, `-`, `#` and `[a](b)` are tokens, and
Markdown syntax counts, not only words). The overlap is the multiset intersection of the two token lists, and

    score = 2 * overlap / (tokens in actual + tokens in expected)

Layout (blank lines, indentation) and token order are ignored; every wrong, missing or extra token lowers the score.
Identical texts score 1.0, an empty extraction of a non-empty page scores 0, two empty texts score 1.0. A page
passes at a score of at least 0.90 (`--threshold`). The corpus pass rate is passing pages over pages; the gate is a
pass rate of 0.90. Scores are computed in integer thousandths, so they are exact and the same on every machine.

## Corpus: a seed, not the 100-page target

`tests/extract/corpus/` holds pairs `<name>.html` and `<name>.expected.md`. **This is a seed corpus of 25 small
hand-written pages, not the 100-page corpus the gate names.** The network is not reachable from the build
environment, so there are no pages from real sites yet; the pages are the repository's own HTML fixtures plus
documentation-shaped pages (headings, lists, code, tables, entities, links, hidden content, escapes) written to
exercise one feature each. Grow it toward 100 real pages by adding pairs.

The tool never claims the gate on fewer than 100 pages: it prints "seed corpus: N pages, gate not measured (needs 100)" with the seed pass rate. (Numbering has no page 19: a definition-list page was dropped, since Markdown has no standard form for it, and the later pages were renumbered.)

Escape convention for every expected file: backslash-escape only where CommonMark would otherwise parse the text as
markup, and nowhere else. So `\<tag>` (raw HTML) and `\[text](url)` (a link) are escaped, while `a_b_c` (intraword
underscores never emphasize), ` * ` between spaces, and a `#` in mid-line need no escape.

Each `expected.md` is written by hand as what a correct extractor produces (CommonMark plus GFM tables, ATX headings,
`-` bullets, fenced code, links resolved against the base URL), never copied from the extractor's output. Where the
extractor is wrong the page scores low and stays in the corpus as a known gap.

Known gaps shown by the seed corpus at the time it was added:

- `15-escapes`: the extractor escapes more than CommonMark requires (`a\_b\_c`, `\*` between spaces, `\]`), by design a conservative style, so it scores 0.733 against the minimal convention.
- `12-hidden`: an element hidden only by an inline `style="display:none"` is still extracted (no CSS until M1).
- `24-form-and-button`: a label, an input and a button in one form run together (`EmailSend`) instead of separate blocks.
- `06-lists`: an empty comment (`<!-- -->`) separates two adjacent lists; it should not appear in the output.
