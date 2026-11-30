# Skript: Grundlagen der Statistik

Quelltext des Vorlesungsskripts (deutsch): `GrundlagenDerStatistik.Rnw` (knitr/LaTeX, Dokumentklasse `tufte-book`) mit den eingebundenen Abbildungen und der Literaturdatenbank `Literatur.bib`.

Erzeugen des PDFs in R, im Ordner `skript/`:

```r
knitr::knit2pdf("GrundlagenDerStatistik.Rnw")
```

Voraussetzungen: eine LaTeX-Installation mit `tufte-book` und BibTeX sowie die R-Pakete `knitr`, `effects` (lädt `carData` mit dem Titanic-Datensatz), `mvtnorm`, `randomForest` und `EcoData` (Datensatz `birdfeeding`; Installation von GitHub: `remotes::install_github("TheoreticalEcology/EcoData")`). Beim Kompilieren entstehen Hilfsdateien (`.tex`, `.aux`, `.bbl`, `Sweavel.sty` u. a.), die nicht ins Repository gehören.

Fehler oder Verbesserungsvorschläge bitte über die [Issues](https://github.com/TheoreticalEcology/BScStatistikUndBioinformatik/issues) melden.
