# What If? — Hypothetical Questions in Science

*What If? — Hypothetical Questions in Science* is a collection of scientifically reasoned counterfactuals. Each chapter changes one feature of the world and follows the consequences using physical laws, order-of-magnitude estimates, and clearly stated assumptions.

The book is written for curious general readers who want accessible explanations without separating imagination from scientific discipline.

![Front page of *What If? — Hypothetical Questions in Science*](frontpage.png)

## Contents

The book contains 126 chapters across nine parts:

1. Universe and Physics
2. Mathematics and Logic
3. Earth and Nature
4. Biology and the Human Body
5. AI, Computers and Technology
6. Civilization and Society
7. Consciousness, Reality and Philosophy
8. Important Questions
9. Bonus Questions

## Repository structure

```text
.
├── whatif.tex              # Main LaTeX document
├── chapters/               # Individual chapter source files
├── frontpage.png           # Book cover/front page
├── .gitignore              # Ignored LaTeX build artifacts
└── README.md
```

## Building the book

A TeX distribution with the following packages is required:

- `newpxtext` and `newpxmath` for Palatino-style text and mathematics
- `amsmath`
- `booktabs`
- `enumitem`
- `fancyhdr`
- `geometry`
- `graphicx`
- `hyperref`
- `microtype`
- `titlesec`
- `tocloft`
- `xcolor`

With `latexmk` installed, build the document with:

```sh
latexmk -pdf whatif.tex
```

Alternatively, run LaTeX several times so that the table of contents is updated:

```sh
pdflatex whatif.tex
pdflatex whatif.tex
pdflatex whatif.tex
```

Generated auxiliary files and the rendered PDF are excluded from version control by `.gitignore`.

## Editorial approach

The chapters use a popular-science style: concise explanations, equations where they clarify scale, and explicit distinctions between robust physical consequences and uncertain social outcomes. The scenarios are hypothetical, but the constants and governing principles are intended to remain physically grounded.

## Status

The manuscript is an actively edited LaTeX book project. Source corrections, clarity improvements, and technical reviews are welcome.

## License

No open-source license has been assigned to this repository. Unless otherwise stated, all text, artwork, and source files remain the property of the author.
