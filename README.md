![modeltex-dfd logo](logo.png)

# modeltex-dfd - Data flow diagrams with TikZ

Gane & Sarson and Yourdon notations, curved arrows by default. Part of the ModelTeX family of diagram packages (modeltex-bpmn, modeltex-uml, modeltex-base, ...); it uses [modeltex-base](https://github.com/xexeo/ModelTeX-base) for what every package does the same way: nodes, links, routing (straight, curved, orthogonal) and the label keys `label pos`, `label at`, `label align`, `label rotate`.

Status: v1.0.0. Three notations — Yourdon/DeMarco (including Ward–Mellor control processes, control flows, and continuous flows), Gane & Sarson (with `location=` footers and `duplicate` markers), and SSADM v4 — plus hierarchical auto-numbering (`parent=`, `level=`, `auto number`), multi-segment flows (`hvh`, `vhv`, `via=`), bidirectional Stealth arrows, and DeMarco/Yourdon data-dictionary helpers (`datadictionary`, `\DDEntry`). Verified on both pdfLaTeX and LuaLaTeX.

Web site: https://xexeo.github.io/ModelTeX-dfd/

Every diagram has two languages: an **easy language** (short commands) and a **TikZ language** (styles and macros on which the easy one is built).

## Examples

Yourdon notation (`ex-yourdon.tex`, curved arrows):

```latex
\begin{dfd}[notation=yourdon,store shape=rounded]
  \External[at={(0,7)}]{aluno}{Aluno}
  \Process[at={(5,4)}]{sm}{Solicitar Matrícula}
  \Store[at={(5,0)}]{mat}{Matrículas}
  \Flow[bend=25,label pos=ne]{aluno}{sm}{Solicitação de Matrícula}
  \Flow[bend=25,label pos=sw]{sm}{aluno}{Confirmação de Matrícula}
  \Flow[bend=15,label pos=w]{sm}{mat}{Matrícula}
\end{dfd}
```

![Yourdon DFD](docs/ex-yourdon.png)

Gane & Sarson notation, with right-angle flows and anchors (`ex-gane.tex`):

```latex
\begin{dfd}[notation=gane]
  \External[at={(0,6.5)},color=yellow!45]{aluno}{Aluno}
  \Process[at={(5,3.3)},color=yellow!45]{sm}{Solicitar Matrícula}
  \Store[at={(5,0)},number=D,color=yellow!45]{mat}{Matrículas}
  \Flow[route=hv,label pos=n]{aluno.east}{sm.north}{Solicitação de Matrícula}
  \Flow[route=straight,label pos=w]{sm.south}{mat.north}{Matrícula}
\end{dfd}
```

![Gane and Sarson DFD](docs/ex-gane.png)

## Languages

* **Easy language:** `dfd` (keys `notation=yourdon|gane|ssadm`, `store shape=open|rounded`, `level=`, `parent=`, `auto number`), `\External` (keys `at`, `number`, `duplicate`, `color`), `\Process` (keys `at`, `number`, `location`, `color`), `\ControlProcess` (Ward–Mellor dashed), `\Store` (keys `at`, `number`, `duplicate`, `color`), `\Flow` (keys `route=straight|curved|hv|vh|hvh|vhv`, `bend`, `turn`, `via`, `bidirectional`, `control`, `continuous`, `label pos/at/align/rotate`), and `datadictionary` (`\DDEntry`, `\DDOptional`, `\DDRepeat`, `\DDEither`, `\DDComment`).
* **TikZ language:** `dfd external`, `dfd ssadm external`, `dfd yourdon process`, `dfd yourdon control`, `dfd yourdon store`, `dfd rounded store`, `dfd gane process`, `dfd gane control`, `dfd gane store`, `dfd ssadm process`, `dfd ssadm control`, `dfd ssadm store`, and flow styles `dfd flow`, `dfd bidir flow`, `dfd control flow`, `dfd continuous flow`; every element is a TikZ node with the given id, so `id.west` anchors work in `\Flow` and in any TikZ code.

## Source

Everything comes from `modeltex-dfd.dtx` (literate program). `modeltex-dfd.ins` is written by hand; `latex modeltex-dfd.ins` generates `modeltex-dfd.sty`, and `lualatex modeltex-dfd.dtx` typesets the manual.

## Roadmap to 1.0

Version plan for this package (each step is a tagged release; the version number grows by 0.0.1 for fixes between steps):

- **0.2**: hierarchical process numbering and levels (context diagram, level 0, level 1)
- **0.3**: bidirectional flows and multi-segment flows
- **0.4**: data-dictionary helpers
- **0.5**: SSADM variant and the Yourdon open store tested in books
- **0.6**: complete manual and examples
- **0.7**: test matrix: pdfLaTeX, LuaLaTeX, MiKTeX
- **0.9**: API freeze
- **1.0**: stable release

## Declaration of AI use

This package scaffold was written by Claude Sonnet 5.5 (claude-sonnet-5-5) through Claude Code, 2026-12-19; v0.2.0 extensions, examples, and documentation were completed by Antigravity, 2026-12-19; human review pending.

License: LPPL 1.3c.
