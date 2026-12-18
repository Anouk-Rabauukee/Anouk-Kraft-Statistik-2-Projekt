# Hat die Übernahme der Credit Suisse das Risiko der UBS-Aktie verändert?

Projektarbeit im Modul STAT02 (Statistik 2), Hochschule Luzern (HSLU), Economics and Data Science in Mobility, HS26.
Autorin: Anouk Kraft · Dozent: Dr. Curdin Derungs

**Forschungsfrage:** Hat sich das Marktrisiko der UBS-Aktie, gemessen am Beta gegenüber dem Swiss Market Index (SMI), mit der Übernahme der Credit Suisse (Ankündigung 19.03.2023, Vollzug 12.06.2023) verändert?

Das **Beta** ist die Steigung einer einfachen linearen Regression der UBS-Tagesrendite auf die SMI-Tagesrendite. Ein Beta über 1 heisst, die UBS-Aktie schwankt stärker als der Markt.

## Hypothesen

Signifikanzniveau α = 5 %. Die Dummy-Variable `nach_uebernahme` ist 1 ab dem Vollzug am 12.06.2023, sonst 0.

| | Nullhypothese H0 | Alternativhypothese HA | Methode |
|---|---|---|---|
| **H1** | β₁ ≤ 1, die UBS-Aktie schwankt höchstens so stark wie der Markt | β₁ > 1 (einseitig) | OLS `r_ubs ~ r_smi`, einseitiges 95 %-Konfidenzintervall von b̂₁ |
| **H2** | Das Beta ist vor und nach dem Vollzug gleich (Interaktionskoeffizient = 0) | Das Beta hat sich verändert (zweiseitig) | OLS `r_ubs ~ r_smi * C(nach_uebernahme)`, 95 %-Konfidenzintervall der Interaktion |
| **H3** | β₂ = 0, bei gleicher SMI-Rendite ist die mittlere Tagesrendite der UBS vor und nach dem Vollzug gleich | β₂ ≠ 0 (zweiseitig) | Dummy-Koeffizient `C(nach_uebernahme)[T.1]` aus dem Modell von H2, 95 %-Konfidenzintervall. Mann-Whitney-U-Test als Robustheitsprüfung |

## Daten

- **Quelle:** Yahoo Finance über das Python-Paket `yfinance`
- **Ticker:** `UBSG.SW` (UBS-Aktie an der SIX Swiss Exchange) und `^SSMI` (SMI)
- **Zeitraum:** 04.01.2021 bis 30.11.2026, Tagesschlusskurse, bereinigt um Dividenden und Splits (`auto_adjust=True`). Nach Entfernen von 12 Tagen mit fehlendem SMI-Wert bleiben 1476 Tagesrenditen, davon 605 vor und 871 nach dem Vollzug.
- **Warum ab 2021:** Der Corona-Crash vom März 2020 würde sonst die Gruppe vor der Übernahme verzerren.
- **Tagesrendite:** Kurs t geteilt durch Kurs t−1 minus 1, in Prozent

## Methoden

- **Explorative Datenanalyse:** Kursverlauf indexiert, Histogramm und Boxplot der Renditen, Streudiagramm, Korrelation nach Pearson und Spearman
- **H1 und H2:** einfache und multiple lineare Regression mit OLS, kategorieller Variable `C(...)` und Interaktion (Vorlesung Thema 4 bis 6). Entscheid über Konfidenzintervalle wie in Thema 1 und 5
- **H3:** Dummy-Koeffizient aus dem Modell von H2, dazu Mann-Whitney-U-Test (Thema 2) als Robustheitsprüfung
- **Praktische Bedeutung:** Weil die Stichprobe sehr gross ist, wird jedes Resultat zusätzlich an einem Beispiel beurteilt: Wie stark fällt die UBS-Aktie im Mittel an einem Tag, an dem der SMI um 2 % fällt?
- **Residuenanalyse und Robustheit:** Residuenplots (Heteroskedastizität), alle Tests ohne März 2023 und ohne Phase zwischen Ankündigung und Vollzug
- **Prüfung auf Autokorrelation** (nicht aus der Vorlesung, im Notebook mit Theorie und Quellen erklärt): ACF der Residuen für die Lags 1 bis 20, Wochentag als zusätzlicher kategorieller Prädiktor, Kontrolle des Modells mit GLSAR

## Resultate

| Hypothese | Resultat | Entscheid | Praktische Bedeutung |
|---|---|---|---|
| **H1** | b̂₁ = 1.28, einseitiges 95 %-KI (1.20, ∞) | H0 verworfen: Die UBS-Aktie schwankt stärker als der Markt | Fällt der SMI um 2 %, fällt die UBS im Mittel um 2.48 %. Bei 10 000 CHF sind das 248 statt 200 CHF Verlust |
| **H2** | Beta vorher 1.48, nachher 1.10, Interaktion −0.38, 95 %-KI (−0.56, −0.20) | H0 verworfen: Das Beta ist nach dem Vollzug gesunken | Fällt der SMI um 2 %, fiel die UBS vorher um 2.89 %, nachher um 2.14 %. Das sind 0.76 Prozentpunkte weniger |
| **H3** | Dummy b̂₂ = −0.002, 95 %-KI (−0.15, 0.15). Mann-Whitney-U-Test: p = 0.82 | H0 nicht verworfen | Ein möglicher Unterschied liegt höchstens bei etwa 0.15 Prozentpunkten pro Tag |

| Prüfung | Resultat |
|---|---|
| Ohne März 2023 und ohne Phase zwischen Ankündigung und Vollzug | Alle Entscheide bleiben gleich, Beta vorher 1.38 bis 1.48 |
| ACF der Residuen | Praktisch keine Autokorrelation (Lag 1: 0.002), nur Lag 19 knapp ausserhalb des Bandes |
| Wochentag als Prädiktor | Kein Wochentag signifikant, Interaktion −0.376 statt −0.379 |
| GLSAR | rho = 0.002, Koeffizienten und Konfidenzintervalle fast gleich wie OLS, alle Entscheide bleiben gleich |

**Antwort:** Das Marktrisiko der UBS-Aktie hat sich verändert, es ist aber gesunken und nicht gestiegen. Die Analyse zeigt einen Zusammenhang mit dem Zeitpunkt des Vollzugs, aber keine Kausalität. Auch das Zinsumfeld oder das Abklingen der Bankenkrise 2023 können eine Rolle spielen. Die Heteroskedastizität (Volatilität in Wellen) bleibt eine Grenze der Arbeit.

## Aufbau des Notebooks

1. Forschungsfrage, Relevanz und Hypothesen
2. Daten beschaffen (CSV einlesen oder mit yfinance laden)
3. Plausibilität der Daten prüfen
4. Tagesrenditen und Dummy-Variable berechnen
5. Explorative Datenanalyse (5.1 Kursverlauf, 5.2 Histogramm und Boxplot, 5.3 Zusammenhang UBS und SMI)
6. H1: Schwankt die UBS-Aktie stärker als der Markt? (mit praktischer Bedeutung)
7. H2: Hat sich das Beta nach der Übernahme verändert? (mit praktischer Bedeutung)
8. H3: Unterscheiden sich die Tagesrenditen? (8.1 Dummy-Koeffizient, 8.2 Mann-Whitney-U-Test)
9. Residuenanalyse, Robustheit und Prüfung der Modellannahmen (9.1 Residuen, 9.2 Robustheit, 9.3 ACF, 9.4 Wochentag, 9.5 GLSAR)
10. Zusammenfassung und Grenzen der Arbeit
11. Begriffe und Abkürzungen

## Notebook ausführen

Getestet mit Python 3.12.10 unter Windows.

```
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Danach `stat02_projekt.ipynb` in VS Code (mit der Erweiterung «Jupyter») oder in Jupyter öffnen, den Kernel `.venv` wählen und alle Zellen der Reihe nach ausführen («Restart» und «Run All»). Das Notebook ist bereits im ausgeführten Zustand gespeichert.

Die Kursdaten liegen als `ubs_smi_tagesdaten.csv` im Repository. Das Notebook liest diese Datei ein, damit die Resultate immer gleich bleiben. `yfinance` und eine Internetverbindung braucht es nur, wenn die CSV-Datei fehlt.

## Dateien im Repository

| Datei | Inhalt |
|---|---|
| `stat02_projekt.ipynb` | Das dokumentierte und ausgeführte Notebook mit der ganzen Analyse. |
| `ubs_smi_tagesdaten.csv` | Bereinigte Tagesschlusskurse von UBS und SMI ab 2020 (Spalten `Date`, `ubs`, `smi`), das Notebook verwendet die Tage ab 2021. |
| `requirements.txt` | Die Python-Pakete mit festen Versionen, damit die Resultate reproduzierbar sind. |
| `README.md` | Diese Übersicht. |
| `CLAUDE.md` | Arbeitsanleitung und Projektstand für die Zusammenarbeit mit dem Programmierassistenten Claude Code. |
| `STAT02 Zwischenpräsentation 1.pdf` | Folie der ersten Zwischenpräsentation (Themeneingrenzung). |
| `.gitignore` | Legt fest, welche Dateien nicht ins Repository kommen, zum Beispiel die virtuelle Umgebung und die Vorlesungsunterlagen. |

## Begriffe und Abkürzungen

| Abkürzung | Bedeutung |
|---|---|
| ACF | Autokorrelationsfunktion, zeigt die Korrelation der Residuen mit den Residuen früherer Tage |
| AR | autoregressiv, der heutige Wert hängt von den Werten der Vortage ab |
| CAPM | Capital Asset Pricing Model, Modell der Finanzwirtschaft, aus dem das Beta stammt |
| GLSAR | Generalized Least Squares with AR covariance structure, Regression, die eine Autokorrelation der Residuen herausrechnet |
| iid | independent and identically distributed, unabhängig und identisch verteilt |
| KI | Konfidenzintervall |
| OLS | Ordinary Least Squares, Methode der kleinsten Quadrate |
| SE | Standardfehler |
| SMI | Swiss Market Index, Aktienindex der 20 grössten Unternehmen an der SIX Swiss Exchange |

Ein ausführliches Begriffsverzeichnis steht im Notebook in Abschnitt 11.

## Quellen

- Derungs, C.: Vorlesungsunterlagen STAT02, Hochschule Luzern, HS26 (Thema 1 bis 6 und Demo-Notebooks)
- Yahoo Finance, abgerufen über das Python-Paket `yfinance`: https://github.com/ranaroussi/yfinance
- Hyndman, R. J. und Athanasopoulos, G.: *Forecasting: Principles and Practice*, 3. Auflage, OTexts, Kapitel 2.8 Autocorrelation: https://otexts.com/fpp3/acf.html
- statsmodels-Dokumentation, `plot_acf`: https://www.statsmodels.org/stable/generated/statsmodels.graphics.tsaplots.plot_acf.html
- statsmodels-Dokumentation, `GLSAR`: https://www.statsmodels.org/stable/generated/statsmodels.regression.linear_model.GLSAR.html
- statsmodels-Dokumentation, Linear Regression: https://www.statsmodels.org/stable/regression.html
- Sharpe, W. F. (1964): Capital Asset Prices. A Theory of Market Equilibrium under Conditions of Risk. *Journal of Finance* 19(3), S. 425 bis 442
