# Hat die Übernahme der Credit Suisse das Risiko der UBS-Aktie verändert?

Projektarbeit im Modul STAT02 (Statistik 2), Hochschule Luzern (HSLU), Economics and Data Science in Mobility.
Autorin: Anouk Kraft · Dozent: Dr. Curdin Derungs

## Forschungsfrage

Am 19.03.2023 wurde die Übernahme der Credit Suisse durch die UBS angekündigt, am 12.06.2023 wurde sie vollzogen. Untersucht wird, ob sich dadurch das Risiko der UBS-Aktie verändert hat. Als Mass dient das **Beta**: die Steigung einer Regression der UBS-Tagesrendite auf die Tagesrendite des Swiss Market Index (SMI).

| | Hypothese | Methode |
|---|---|---|
| H1 | Die UBS-Aktie schwankt stärker als der Markt (β₁ > 1) | OLS `r_ubs ~ r_smi`, einseitiges Konfidenzintervall |
| H2 | Das Beta ist nach der Übernahme anders als vorher | OLS mit kategorieller Variable und Interaktion `r_ubs ~ r_smi * C(nach_uebernahme)` |
| H3 | Der Median der Tagesrenditen ist vor und nach der Übernahme verschieden | Mann-Whitney-U-Test |

## Resultate in Kürze

- **H1:** b̂₁ = 1.28, einseitiges 95 %-Konfidenzintervall (1.20, ∞). H0 wird verworfen, die UBS-Aktie schwankt stärker als der Markt.
- **H2:** Das Beta sank von 1.48 vor auf 1.10 nach dem Vollzug (Interaktion −0.38, p < 0.001). H0 wird verworfen.
- **H3:** p = 0.82. H0 wird nicht verworfen, die typische Tagesrendite hat sich nicht verändert.
- Die Resultate bleiben gleich, wenn man die Tage im März 2023 oder die Phase zwischen Ankündigung und Vollzug weglässt.

## Daten

- **Quelle:** Yahoo Finance über das Python-Paket `yfinance`
- **Ticker:** `UBSG.SW` (UBS, SIX Swiss Exchange) und `^SSMI` (SMI)
- **Zeitraum der Analyse:** 04.01.2021 bis 30.11.2026, Tagesschlusskurse, bereinigt um Dividenden und Splits (`auto_adjust=True`)
- **Datei:** `ubs_smi_tagesdaten.csv` mit den Spalten `Date`, `ubs`, `smi` (Kurse ab 2020, das Notebook verwendet die Tage ab 2021). Die Datei liegt im Repository, damit die Resultate reproduzierbar bleiben. Das Notebook liest sie ein und lädt nur dann neu von Yahoo Finance, wenn sie fehlt.

## Dateien

| Datei | Inhalt |
|---|---|
| `stat02_projekt.ipynb` | Das dokumentierte Notebook mit der ganzen Analyse |
| `ubs_smi_tagesdaten.csv` | Kursdaten UBS und SMI |
| `requirements.txt` | Python-Pakete mit festen Versionen |

## Notebook ausführen

Getestet mit Python 3.12.10 unter Windows.

```
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Danach `stat02_projekt.ipynb` in VS Code (mit der Erweiterung «Jupyter») oder in Jupyter öffnen, den Kernel `.venv` wählen und alle Zellen der Reihe nach ausführen («Run All»).
