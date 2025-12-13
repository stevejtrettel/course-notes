# Course Notes

A Quarto extension for mathematical course notes and textbooks.

## Features

- **Theorem environments** with colored left borders (matching HTML ↔ PDF)
- **tikz-cd diagrams** — native in PDF, compiled to SVG for HTML
- **Quiver support** — curved arrows from [q.uiver.app](https://q.uiver.app)
- Works with both **books** and **websites**

## Installation

```bash
quarto add stevetrettel/course-notes
```

## Project Setup

### 1. Create formatting files

Create a `_formatting/` folder in your project with:

**`_formatting/dollar.tex`** (just two characters):
```
$$
```

**`_formatting/macros.tex`** (your macros):
```latex
\newcommand{\ZZ}{\mathbb{Z}}
\newcommand{\QQ}{\mathbb{Q}}
\newcommand{\RR}{\mathbb{R}}
\newcommand{\CC}{\mathbb{C}}
\newcommand{\Aut}{\mathrm{Aut}}
\newcommand{\Gal}{\mathrm{Gal}}
```

### 2. Configure `_quarto.yml`

```yaml
project:
  type: book  # or website

format:
  course-notes-html:
    include-before-body:
      - "_formatting/dollar.tex"
      - "_formatting/macros.tex"
      - "_formatting/dollar.tex"
  course-notes-pdf:
    include-in-header:
      - "_formatting/macros.tex"
    geometry:
      - paperwidth=6.25in
      - paperheight=9.25in
      - textwidth=4.5in
      - textheight=7.25in
      - left=0.75in
      - right=0.75in
      - top=0.75in
      - bottom=1in

tikzcd:
  scale: 1.4
```

## Usage

### Theorem Environments

```markdown
::: {#def-group}
## Group
A **group** is a set $G$ with a binary operation...
:::

::: {#thm-lagrange}
## Lagrange's Theorem
If $H \leq G$ then $|H|$ divides $|G|$.
:::

::: {.proof}
The cosets of $H$ partition $G$...
:::
```

**Environment types:**
| Prefix | Type | Color |
|--------|------|-------|
| `#thm-` | Theorem | blue |
| `#def-` | Definition | green |
| `#lem-` | Lemma | purple |
| `#prp-` | Proposition | blue |
| `#cor-` | Corollary | orange |
| `#exm-` | Example | teal |
| `#exr-` | Exercise | yellow |
| `#rem-` | Remark | gray |

### Commutative Diagrams

````markdown
```{.tikzcd}
A \arrow[r, "f"] \arrow[d, "g"'] & B \arrow[d, "h"] \\
C \arrow[r, "k"'] & D
```
````

Diagrams can use macros from your `macros.tex`.

### tikzcd Options

```yaml
tikzcd:
  scale: 1.4              # HTML diagram scale (default: 1.4)
  cache: true             # Cache compiled SVGs (default: true)
  cache-dir: "_tikzcd-cache"
  debug: false            # Debug logging
  macros-file: "_formatting/macros.tex"  # Custom path
```

## Requirements

- Quarto ≥ 1.3
- LaTeX with: tikz-cd, tcolorbox, amsthm, libertinus fonts
- One of: dvisvgm, pdftocairo, pdf2svg, or inkscape

