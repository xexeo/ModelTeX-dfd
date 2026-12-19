![dfd-magic logo](logo.png)

# dfd-magic - Data flow diagrams with TikZ

Gane & Sarson and Yourdon notations, curved arrows by default. Part of the *-magic* family of diagram packages (bpmnx, uml-magic, base-magic, ...); it uses [base-magic](https://github.com/xexeo/base-magic) for what every package does the same way: nodes, links, routing (straight, curved, orthogonal) and the label keys `label pos`, `label at`, `label align`, `label rotate`.

Status: v0.1.0. Two notations, Yourdon (DeMarco) and Gane & Sarson; arrows are curved by default.

Web site: https://xexeo.github.io/dfd-magic/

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

* **Easy language:** `dfd` (keys `notation=yourdon|gane`, `store shape=open|rounded`), `\External`, `\Process`, `\Store` (keys `at`, `number`, `color`, any TikZ key) and `\Flow` (keys `route`, `bend`, `label pos/at/align/rotate`).
* **TikZ language:** the node styles `dfd external`, `dfd yourdon process`, `dfd yourdon store`, `dfd rounded store`, `dfd gane process`, `dfd gane store`; every element is a TikZ node with the given id, so `id.west` anchors work in `\Flow` and in any TikZ code.

## Source

Everything comes from `dfd-magic.dtx` (literate program). `dfd-magic.ins` is written by hand; `latex dfd-magic.ins` generates `dfd-magic.sty`, and `lualatex dfd-magic.dtx` typesets the manual.

## Declaration of AI use

This package was written by Claude Sonnet 5.5 (claude-sonnet-5-5) through Claude Code, 2026-12-19; human review pending.

License: LPPL 1.3c.
