# Skript: Grundlagen der Statistik

Quelltext des Vorlesungsskripts (deutsch): `GrundlagenDerStatistik.Rnw` (knitr/LaTeX, Dokumentklasse `tufte-book`) mit den eingebundenen Abbildungen, der Datei `schnaepper.txt` und dem Literaturverzeichnis `GrundlagenDerStatistik.bbl`.

Erzeugen des PDFs in R:

```r
knitr::knit2pdf("GrundlagenDerStatistik.Rnw")
```

Voraussetzungen: eine LaTeX-Installation mit `tufte-book` sowie die R-Pakete `knitr`, `effects`, `mvtnorm`, `randomForest`, `rgbif`, `vcd`, `car` und `DHARMa`.
