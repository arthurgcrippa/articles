# English Version

This folder contains an English version of the article and the files needed to compile it independently from the original Portuguese source.

## Files

- `clei_en.tex`: translated and stylistically adapted English version
- `references.bib`: bibliography file
- `images/`: copied assets directory

## Build

Compile with:

```sh
pdflatex clei_en.tex
bibtex clei_en
pdflatex clei_en.tex
pdflatex clei_en.tex
```
