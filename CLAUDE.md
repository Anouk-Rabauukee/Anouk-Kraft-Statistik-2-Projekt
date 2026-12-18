# STAT02 Projektarbeit · Anleitung für Claude Code

Diese Datei erklärt dir mein Projekt, die Vorgaben der Hochschule und wie ich mit dir arbeiten möchte. Lies sie vollständig, bevor du Code schreibst oder änderst.

---

## 1. Wer ich bin und was ich will

- Ich studiere Economics and Data Science in Mobility an der Hochschule Luzern (HSLU), Modul STAT02 (Statistik 2) bei Dr. Curdin Derungs
- Das Projekt ist eine **Einzelarbeit**. Ich muss jeden Schritt selbst verstehen und im Video erklären können
- Meine Pandas-Kenntnisse sind mittel. Ich kenne die Grundlagen, bei komplizierteren Operationen (MultiIndex, groupby mit mehreren Schritten, merge) brauche ich Erklärungen
- **Mein Ziel ist nicht nur ein funktionierendes Notebook, sondern dass ich es verstehe.** Erkläre deshalb bei jedem Schritt kurz, was der Code macht und warum

---

## 2. Forschungsfrage

**Hat die Übernahme der Credit Suisse durch die UBS das Risiko der UBS-Aktie verändert?**

Relevanz. Die Übernahme war die grösste Bankenfusion seit der Finanzkrise 2008. Für Investoren ist entscheidend, ob die UBS dadurch riskanter geworden ist. Das Risiko messe ich mit dem **Beta**, also wie stark die UBS-Aktie auf Bewegungen des Gesamtmarkts reagiert.

### Wichtige Daten

| Ereignis | Datum |
|---|---|
| Ankündigung der Übernahme | 19.03.2023 |
| Vollzug der Übernahme | 12.06.2023 |

---

## 3. Hypothesen und geplante Methoden

| Hypothese | H0 | Methode | Modulthema |
|---|---|---|---|
| **H1** Die UBS-Aktie schwankt stärker als der Markt (Beta grösser als 1) | β₁ ≤ 1 (einseitig) | OLS `r_ubs ~ r_smi`, einseitiges Konfidenzintervall von b̂₁ gegen 1 | Thema 4 und 5 |
| **H2** Das Beta ist nach der Übernahme anders als vorher | Interaktionskoeffizient = 0 | OLS `r_ubs ~ r_smi * nach_uebernahme` (Dummy plus Interaktion) | Thema 6 |
| **H3** Die Tagesrenditen unterscheiden sich vor und nach der Übernahme | Dummy-Koeffizient β₂ = 0 (bei gleicher SMI-Rendite) | Dummy-Koeffizient `C(nach_uebernahme)[T.1]` aus dem H2-Modell, 95 %-KI. Mann-Whitney-U-Test als Robustheitsprüfung | Thema 5, 6 und 2 |

### Hinweise zur Umsetzung

- **H1** Achtung, im statsmodels-Output prüft der Standard-t-Test H0 β₁ = 0. Ich brauche aber H0 β₁ ≤ 1 (einseitig, HA β₁ > 1). Entscheide mit dem einseitigen Konfidenzintervall wie in Thema 1, (b̂₁ − t(0.05, df) · SE, ∞), mit b̂₁ und SE aus dem Output. H0 wird verworfen, wenn die 1 nicht im Intervall liegt. Achtung, das 95 %-KI im Output ist zweiseitig. Keine Funktionen wie `model.t_test()`, die nicht in der Vorlesung vorkamen
- **Notation wie in Thema 5** β₀, β₁ sind die wahren Parameter der Population, b̂₀, b̂₁ die Schätzwerte. Das Beta aus der Finanzwirtschaft (CAPM) ist β₁. Weil der Begriff nicht aus der Vorlesung stammt, wird er im Notebook kurz erklärt
- **H2** Der Interaktionsterm `r_smi:nach_uebernahme` ist die Veränderung des Betas. Beta vor der Übernahme = Koeffizient von `r_smi`, Beta danach = `r_smi` plus Interaktion
- **H3** Seit dem Feedback zur zweiten Zwischenpräsentation (Abschnitt 12) wird H3 mit dem Dummy-Koeffizienten aus dem H2-Modell beantwortet. Er misst den Unterschied der UBS-Tagesrendite vor und nach dem Vollzug an einem Tag, an dem sich der SMI nicht bewegt. Entscheid mit dem 95 %-KI
- **H3 Robustheitsprüfung** Der Mann-Whitney-U-Test bleibt als Robustheitsprüfung. Begründung für den Rangtest: Die Krisentage sind einflussreiche Ausreisser und verletzen damit eine Bedingung für den t-Test aus Thema 2 (numerische Daten, keine einflussreichen Ausreisser, n > 20). Belegt mit Boxplot und Histogramm
- **H3 ist der schwächste Teil.** Falls mein Dozent das weiter kritisiert, ist die geplante Alternative ein Vergleich der Volatilität (Streuung der Renditen) vor und nach der Übernahme. Schlage diese Änderung nicht von dir aus vor, ausser ich frage danach

---

## 4. Daten

- **Quelle** Yahoo Finance über das Python-Paket `yfinance`
- **Ticker** `UBSG.SW` (UBS an der SIX Swiss Exchange) und `^SSMI` (Swiss Market Index)
- **Zeitraum** 01.01.2021 bis Ende November 2026, Tageswerte. Start 2021, damit der Corona-Crash vom März 2020 die Gruppe vor der Übernahme nicht verzerrt
- **Bereinigung** `auto_adjust=True`, damit Dividenden und Splits keine künstlichen Kurssprünge erzeugen
- **Tagesrendite** Kurs t / Kurs t−1 − 1 (`pct_change()`)
- **Dummy** `nach_uebernahme` = 1 ab dem Vollzug am 12.06.2023, sonst 0
- **Speicherung** Die bereinigten Daten werden als `ubs_smi_tagesdaten.csv` ins Repository gelegt, damit die Resultate reproduzierbar bleiben, auch wenn yfinance später nicht mehr funktioniert

### Offene Entscheidung

Ob die Phase zwischen Ankündigung und Vollzug (19.03. bis 12.06.2023) drin bleibt oder ausgeschlossen wird, entscheide ich selbst. Zeig mir bei Bedarf beide Varianten, aber entscheide nicht für mich.

---

## 5. Vorgaben der Hochschule (verbindlich)

### Abgabe

- **Abgabetermin** Freitag, 17. Januar 2027
- Abgegeben werden ein **Video** (höchstens 10 Minuten) und **ein einziges dokumentiertes Python-Notebook** auf meinem GitHub-Repository
- Das Notebook muss **im ausgeführten Zustand** abgegeben werden, jede Ausgabe und jede Grafik muss sichtbar sein
- Im Notebook sollen **nur relevante Bausteine** vorkommen, keine Experimente, keine toten Zellen
- Das **README** muss alle relevanten Informationen enthalten (Frage, Daten, wie man das Notebook ausführt)
- Dateien über 100 MB gehören nicht ins Repository
- Das Repository ist **privat**, mein Dozent wird als Collaborator eingeladen

### Inhaltliche Regeln

- Der Code muss **dokumentiert** sein, mit Markdown-Zellen auf Deutsch
- Verwende **Fachbegriffe aus dem Unterricht** (siehe Abschnitt 7)
- **Tests oder Werkzeuge, die nicht in der Vorlesung vorkamen** (z.B. Durbin-Watson-Test, robuste Standardfehler, Offset), müssen im Notebook **kurz theoretisch erklärt** werden. Setze solche Methoden nur ein, wenn ich zustimme, und schreib die Erklärung immer gleich mit

### Zwischenpräsentationen

| Datum | Thema | Was gezeigt wird |
|---|---|---|
| 10.12.2026 | Themeneingrenzung | Thema, Hypothesen, Daten, geplante Analysen (Slide erledigt) |
| 17.12.2026 | Plausibilität der Daten | Visualisierungen, explorative Datenanalyse, können die Daten die Hypothesen beantworten? |

Die Slide wird jeweils bis Mittwochabend vorher als PDF abgegeben.

---

## 6. Bewertung, damit du weisst, worauf es ankommt

| Teil | Punkte | Worauf geachtet wird |
|---|---|---|
| Zwischenpräsentationen | 20 | Eingrenzung, passende Hypothesen und Analysen, ansprechende explorative Grafiken |
| Problemstellung (Video) | 15 | Warum relevant, was wird untersucht und was nicht, wie wird es untersucht |
| Systematik und Wissenschaftlichkeit (Video) | 15 | Roter Faden Frage, Hypothese, Daten, Analyse, Resultate, Schlussfolgerung. Entscheidungen nachvollziehbar und mit Quellen |
| Selbstständigkeit | 5 | Ich muss alles selbst verstehen |
| Kreativität | 5 | Originelle Idee |
| Darstellung der Resultate | 10 | Grafiken klar und passend zur Schlussfolgerung |
| Reproduzierbarkeit (Code) | 15 | Resultate aus dem Video lassen sich mit dem Notebook nachrechnen |
| Methodik (Code) | 15 | Explorative und statistische Analyse korrekt umgesetzt |

**Folgerung für dich.** Saubere Begründungen und klare Grafiken sind genauso wichtig wie korrekter Code.

---

## 7. Fachbegriffe aus dem Modul, die im Notebook vorkommen sollen

- Hypothesen H0 und HA, Signifikanzniveau α = 5 %, p-Wert, Konfidenzintervall
- Kennwert, Standardfehler (SE), t-Statistik, Freiheitsgrade
- Nicht-parametrischer Test, Rangsumme, Teststatistik U
- Ordinary Least Squares (OLS), Koeffizienten b₀ und b₁, Residuen, R² und Adj. R²
- Dummy-Variable, Referenzkategorie, Interaktion, «bei sonst gleichen X»
- Residuenanalyse, Heteroskedastizität, Ausreisser
- Korrelation nach Pearson und Spearman

Interpretationen bitte immer **mit Einheit und Kontext** formulieren, z.B. «Steigt der SMI an einem Tag um 1 %, steigt die UBS-Aktie im Mittel um b₁ %».

---

## 8. Bekannte Probleme bei Finanzdaten, die angesprochen werden sollen

- **Extreme Tage bei Renditen** (einflussreiche Ausreisser). Begründet die Wahl des Rangtests bei H3
- **Ausreisser im März 2023** (Krise der Credit Suisse). Analysen einmal mit und einmal ohne diese Tage, damit man sieht, wie stark sie die Resultate beeinflussen
- **Volatilität kommt in Wellen** (ruhige und unruhige Phasen). Zeigt sich im Residuenplot als Heteroskedastizität und soll diskutiert werden
- **Korrelation ist nicht Kausalität.** Eine Veränderung des Betas nach dem Juni 2023 kann auch andere Ursachen haben (Zinsumfeld, allgemeine Marktlage). Das gehört in die Interpretation

---

## 9. Geplanter Aufbau des Notebooks

1. Titel, Forschungsfrage, Relevanz, Hypothesen
2. Daten laden mit yfinance, CSV speichern
3. Plausibilitätsprüfung (Zeitraum, fehlende Werte, describe)
4. Renditen und Dummy berechnen
5. Explorative Datenanalyse
   - Kursverlauf UBS und SMI indexiert, Ankündigung und Vollzug markiert
   - Histogramm und Boxplot der Renditen
   - Streudiagramm Rendite UBS gegen Rendite SMI, farbig nach vor und nach der Übernahme
   - Rollierendes Beta über die Zeit (falls sinnvoll, mit kurzer Erklärung, da nicht im Unterricht)
6. H1, OLS und einseitiges KI gegen 1, mit praktischer Bedeutung
7. H2, OLS mit Dummy und Interaktion, mit praktischer Bedeutung
8. H3, 8.1 Dummy-Koeffizient aus dem H2-Modell, 8.2 Mann-Whitney-U als Robustheitsprüfung
9. Residuenanalyse, Robustheit und Prüfung der Modellannahmen (9.1 Residuen, 9.2 mit und ohne März 2023 und Zwischenphase, 9.3 ACF, 9.4 Wochentag, 9.5 GLSAR)
10. Zusammenfassung der Resultate pro Hypothese mit praktischer Bedeutung, Grenzen der Arbeit
11. Begriffe und Abkürzungen

---

## 10. Technische Vorgaben

- Python 3, Jupyter Notebook
- Bibliotheken `pandas`, `numpy`, `matplotlib`, `statsmodels` (Formel-Schnittstelle `statsmodels.formula.api`, wie im Unterricht), `scipy.stats`, `yfinance`
- Aus `statsmodels` zusätzlich `plot_acf` (`statsmodels.graphics.tsaplots`) und `sm.GLSAR.from_formula` (`statsmodels.api`), beide auf Wunsch des Dozenten und im Notebook mit Theorie und Quelle erklärt
- Keine zusätzlichen Bibliotheken ohne Rückfrage
- Variablennamen kurz und verständlich, auf Deutsch oder in einfacher Form (`r_ubs`, `r_smi`, `nach_uebernahme`)
- Grafiken immer mit Titel, Achsenbeschriftung mit Einheit und Legende
- Keine Hilfsdateien oder Module, alles gehört in **ein** Notebook

---

## 11. So arbeiten wir zusammen

- **Nur Methoden aus der Vorlesung.** Bevor du eine Methode, einen Test oder eine Funktion vorschlägst, prüfe, ob sie in STAT01 oder STAT02 vorkam. Wenn nicht, sag es ausdrücklich und frag, bevor du sie einbaust

- **Erklär, bevor du baust.** Sag in zwei bis drei Sätzen, was du vorhast, und warte bei grösseren Schritten auf mein Okay
- **Kleine Schritte.** Lieber eine Zelle nach der anderen als zehn Zellen auf einmal
- **Sag mir direkt, wenn etwas methodisch falsch ist,** auch wenn ich es so verlangt habe. Begründe kurz, warum
- **Frag nach, wenn etwas unklar ist,** statt zu raten
- **Weise mich auf Dinge hin, die ich vergessen haben könnte,** z.B. eine fehlende Begründung, eine Annahme, die geprüft werden muss, oder einen Abgabetermin
- **Kürzel immer ausschreiben** beim ersten Vorkommen (z.B. OLS = Ordinary Least Squares)
- **Quellen angeben,** wenn eine Entscheidung auf Literatur oder einer Webseite beruht
- Commit oder Push nur, wenn ich es ausdrücklich sage
- **Schreibregeln für Texte, die ich verwende:** keine Gedankenstriche, keine Semikolons, kein scharfes s. Interpretationen als ganze Sätze auf Deutsch, mit Einheit und Kontext
- **Bestehende Abschnitte nicht löschen,** ohne mich zu fragen
- **Am Schluss jeder Änderung** das Notebook mit frischem Kernel komplett neu ausführen und prüfen, ob die Zahlen in Texten und README mit den Ausgaben übereinstimmen

---

## 12. Feedback des Dozenten und Projektstand

### Feedback zur zweiten Zwischenpräsentation (17.12.2026)

1. Die Stichprobe ist sehr gross, darum werden auch kleine Unterschiede signifikant. Nicht nur die Konfidenzintervalle interpretieren, sondern auch die praktische Bedeutung der Unterschiede
2. H3 kann auch mit dem Regressionsmodell aus H1 und H2 bearbeitet werden
3. Die Residuen könnten autokorreliert sein. Mit einer ACF prüfen (visuell reicht) und falls nötig das Modell korrigieren, zum Beispiel mit GLSAR
4. Als ersten Schritt kann die Regression um zeitliche Prädiktoren wie den Wochentag ergänzt werden

### Umsetzung (18.12.2026, Branch Woche-02)

| Feedback | Umsetzung im Notebook | Resultat |
|---|---|---|
| 1 Praktische Bedeutung | Absätze «Praktische Bedeutung» in 6, 7 und 8.1, Beispiel SMI fällt um 2 % mit `predict()`, Position von 10 000 CHF | H1: UBS −2.48 %. H2: −2.89 % vorher, −2.14 % nachher, 0.76 Prozentpunkte Unterschied, wirtschaftlich relevant |
| 2 H3 mit Regression | 8.1 Dummy-Koeffizient `C(nach_uebernahme)[T.1]` mit 95 %-KI, Mann-Whitney in 8.2 als Robustheitsprüfung | b̂₂ = −0.002, KI (−0.15, 0.15), H0 nicht verworfen, Mann-Whitney p = 0.82 |
| 3 ACF und GLSAR | 9.3 `plot_acf` der H2-Residuen (Lags 1 bis 20), 9.5 `sm.GLSAR.from_formula` mit `iterative_fit`, je mit Theorie und Quellen | Kaum Autokorrelation (Lag 1: 0.002, nur Lag 19 knapp ausserhalb), rho = 0.002, alle Entscheide gleich |
| 4 Wochentag | 9.4 `C(wochentag, Treatment('Monday'))` im H2-Modell | Kein Wochentag signifikant, Interaktion −0.376 statt −0.379 |

Ausserdem: Zusammenfassung in Abschnitt 10 mit Tabelle zur praktischen Bedeutung und zu den Prüfungen, Grenzen mit Heteroskedastizität, neuer Abschnitt 11 «Begriffe und Abkürzungen», README komplett überarbeitet, Abkürzungen beim ersten Vorkommen ausgeschrieben.

### Quellen für neue Methoden (geprüft am 18.12.2026)

- Hyndman und Athanasopoulos, *Forecasting: Principles and Practice*, 3. Auflage, Kapitel 2.8: https://otexts.com/fpp3/acf.html
- statsmodels `plot_acf`: https://www.statsmodels.org/stable/generated/statsmodels.graphics.tsaplots.plot_acf.html
- statsmodels `GLSAR`: https://www.statsmodels.org/stable/generated/statsmodels.regression.linear_model.GLSAR.html
- statsmodels Linear Regression: https://www.statsmodels.org/stable/regression.html

### Offene Punkte

- Quelle für «grösste Bankenfusion seit der Finanzkrise 2008» fehlt noch (im Notebook mit *(Quelle ergänzen)* markiert)
- Video (höchstens 10 Minuten) und Abgabe am 17.01.2027
- Die Vorlesungsunterlagen liegen lokal in `Stat02-Präsentationen/` und sind per `.gitignore` vom Repository ausgeschlossen
