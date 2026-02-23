# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **biblical studies research project** — a comprehensive lexical word study of the semantic domain of "sin" across Greek, Hebrew, and Aramaic. It is a documentation project with no build system, package manager, or test framework.

## Repository Structure

```
terms/                        Active term entries (current working structure)
  greek/
    primary/                  13 core Greek sin terms
    extended/                 5 related Greek terms
  hebrew/                     11 Hebrew root groups (HALOT structure)
    aramaic/                  2 Aramaic terms (Daniel & Ezra)
.legacy/                      Completed research phases (read-only reference)
  1-terminology-study/
  2-references/
  3-textual-criticism/
  4-diachronic-reconstruction/
  5-final-report/
paper/                        Synthesized research paper output
  sections/                   Six individual section files (01–06)
  paper.md                    Assembled document with YAML frontmatter
  paper.pdf                   Rendered PDF (~30,000 words)
terms.md                      Master term index with completion status
bibliography-bdag.md          BDAG Greek lexicon source material
bibliography-halot.md         HALOT Hebrew/Aramaic lexicon source material
Biblical-Word-Study-Sin.pdf   Earlier standalone PDF report (root level)
```

## Regenerating the PDF

The `paper/paper.md` file is the assembled source (YAML frontmatter + all six sections). To re-render:

```
pandoc paper/paper.md --pdf-engine=xelatex -o paper/paper.pdf
```

Requires: pandoc and a TeX Live installation with xelatex. Font: Times New Roman (system font). If xelatex is unavailable, fall back to `--pdf-engine=lualatex`.

The six section files in `paper/sections/` use independent `[^1]`-style footnote numbering. If footnote numbering needs to be globally consistent, the sections must be renumbered before assembly.

## Term Entry Structure

Each term lives at `terms/[language]/[category]/[term-name]/` and contains two files:

- **`entry.md`** — Verbatim source lexicon entry (BDAG for Greek, HALOT for Hebrew/Aramaic), with header metadata (script, transliteration, Strong's number, source attribution)
- **`analysis.md`** — Agent-generated scholarly analysis covering: Etymology & Classical Background → LXX/Septuagint Usage → Second Temple Literature → NT Usage by Corpus → Patristic Reception → Semantic Distinctions vs. related terms → Theological Synthesis

The `terms.md` master index tracks all 31 Greek, 11 Hebrew root groups, and 2 Aramaic terms with completion status.

## Source Fidelity

All analysis must be grounded in the BDAG (Greek) and HALOT (Hebrew/Aramaic) lexicon entries provided in `entry.md`. Secondary web sources are supplementary only — defer to BDAG/HALOT on definitions, semantic ranges, and usage categories.

## Known Data Quality Issues

Four Hebrew `entry.md` files contain incorrect or incomplete source material and need future correction with proper HALOT articles:

| Directory | Issue |
|-----------|-------|
| `terms/hebrew/avon-group/` | Contains HALOT entries for homophonous roots (I–III עון: "to help/cover/dwell") instead of עָוָה/עָוֹן (H5753/H5771, moral crookedness) |
| `terms/hebrew/pesha-group/` | Contains HALOT I פשׂע (sin, "to stride") instead of II פשׁע (shin, "to rebel/transgress") |
| `terms/hebrew/shagah/` | Contains שׂגה ("to grow/increase") instead of שׁגה ("to err/go astray", H7686) |
| `terms/hebrew/aramaic/hati/` | Stub entry — no full HALOT content for H2408 |

The analyses for these terms are substantive (supplemented from BDB, Strong's, and web sources) but `entry.md` should be replaced with the correct HALOT article when available.
