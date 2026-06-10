# Layered Application Architecture Presentation

This is the Quarto version of the Reveal.js presentation:

## Layered Architecture in Spring Boot: Designing code that is easier to change, read, and test

The source presentation lives in `presentation.qmd`. Styling lives in `styles.scss`. Rendered output is configured to go to `docs/`, which works well with GitHub Pages when Pages is configured to serve from the `docs` folder on the `main` branch.

## Local usage

Install Quarto, then run:

```bash
quarto preview presentation.qmd
```

To render the presentation:

```bash
quarto render presentation.qmd
```

The generated HTML should be written to:

```text
docs/presentation.html
```

## Speaker notes

Speaker notes are included in the `.qmd` source using Quarto / Reveal.js notes blocks. When presenting, press `S` to open the speaker notes window.

## GitHub Pages

This project is configured with:

```yaml
project:
  type: default
  output-dir: docs
```

After rendering, configure GitHub Pages for the repository to publish from:

```text
Branch: main
Folder: /docs
```

A GitHub Actions workflow is included at `.github/workflows/quarto-publish.yml` to render the presentation on push and commit the generated `docs/**` files back to the repository.

## Suggested repository layout

```text
layered-application-architecture/
├── _quarto.yml
├── presentation.qmd
├── styles.scss
├── README.md
├── docs/
└── .github/
    └── workflows/
        └── quarto-publish.yml
```
