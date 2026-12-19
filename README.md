![dfd-magic logo](logo.png)

# dfd-magic - Data flow diagrams with TikZ

Gane & Sarson and Yourdon notations, curved arrows by default. Part of the *-magic* family of diagram packages (bpmnx, uml-magic, base-magic, ...); it uses [base-magic](https://github.com/xexeo/base-magic) for what every package does the same way: nodes, links, routing (straight, curved, orthogonal) and the label keys `label pos`, `label at`, `label align`, `label rotate`.

Status: Work in progress.

Web site: https://xexeo.github.io/dfd-magic/

Every diagram has two languages: an **easy language** (short commands) and a **TikZ language** (styles and macros on which the easy one is built).

## Source

Everything comes from `dfd-magic.dtx` (literate program). `dfd-magic.ins` is written by hand; `latex dfd-magic.ins` generates `dfd-magic.sty`, and `lualatex dfd-magic.dtx` typesets the manual.

## Declaration of AI use

This package was written by Claude Sonnet 5.5 (claude-sonnet-5-5) through Claude Code, 2026-12-19; human review pending.

License: LPPL 1.3c.
