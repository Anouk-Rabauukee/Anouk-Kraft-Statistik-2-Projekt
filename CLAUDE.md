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
| **H1** Die UBS-Aktie schwankt stärker als der Markt (Beta grösser als 1) | β = 1 | OLS `r_ubs ~ r_smi`, t-Test des Koeffizienten gegen 1 | Thema 4 und 5 |
| **H2** Das Beta ist nach der Übernahme anders als vorher | Interaktionskoeffizient = 0 | OLS `r_ubs ~ r_smi * nach_uebernahme` (Dummy plus Interaktion) | Thema 6 |
| **H3** Die Tagesrenditen unterscheiden sich vor und nach der Übernahme | gleiche Verteilung | Mann-Whitney-U-Test | Thema 2 |

### Hinweise zur Umsetzung

- **H1** Achtung, im statsmodels-Output prüft der Standard-t-Test H0 β = 0. Ich brauche aber β = 1. Verwende `model.t_test("r_smi = 1")` oder rechne t = (b − 1) / SE von Hand und erkläre beides im Notebook
- **H2** Der Interaktionsterm `r_smi:nach_uebernahme` ist die Veränderung des Betas. Beta vor der Übernahme = Koeffizient von `r_smi`, Beta danach = `r_smi` plus Interaktion
- **H3** Ich habe einen Rangtest gewählt, weil Finanzrenditen nicht normalverteilt sind (extreme Tage kommen häufiger vor als bei einer Normalverteilung). Das soll im Notebook mit einem Histogramm oder QQ-Plot belegt werden
- **H3 ist der schwächste Teil.** Falls mein Dozent das kritisiert, ist die geplante Alternative ein Vergleich der Volatilität (Streuung der Renditen) vor und nach der Übernahme. Schlage diese Änderung nicht von dir aus vor, ausser ich frage danach

---

## 4. Daten

- **Quelle** Yahoo Finance über das Python-Paket `yfinance`
- **Ticker** `UBSG.SW` (UBS an der SIX Swiss Exchange) und `^SSMI` (Swiss Market Index)
- **Zeitraum** 01.01.2020 bis Ende November 2026, Tageswerte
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

- **Keine Normalverteilung der Renditen** (dicke Ränder). Begründet die Wahl des Rangtests bei H3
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
   - Histogramm der Renditen, QQ-Plot
   - Streudiagramm Rendite UBS gegen Rendite SMI, farbig nach vor und nach der Übernahme
   - Rollierendes Beta über die Zeit (falls sinnvoll, mit kurzer Erklärung, da nicht im Unterricht)
6. H1, OLS und t-Test gegen 1
7. H2, OLS mit Dummy und Interaktion
8. H3, Mann-Whitney-U
9. Residuenanalyse und Robustheit (mit und ohne März 2023)
10. Zusammenfassung der Resultate pro Hypothese, Grenzen der Arbeit

---

## 10. Technische Vorgaben

- Python 3, Jupyter Notebook
- Bibliotheken `pandas`, `numpy`, `matplotlib`, `statsmodels` (Formel-Schnittstelle `statsmodels.formula.api`, wie im Unterricht), `scipy.stats`, `yfinance`
- Keine zusätzlichen Bibliotheken ohne Rückfrage
- Variablennamen kurz und verständlich, auf Deutsch oder in einfacher Form (`r_ubs`, `r_smi`, `nach_uebernahme`)
- Grafiken immer mit Titel, Achsenbeschriftung mit Einheit und Legende
- Keine Hilfsdateien oder Module, alles gehört in **ein** Notebook

---

## 11. So arbeiten wir zusammen

- **Erklär, bevor du baust.** Sag in zwei bis drei Sätzen, was du vorhast, und warte bei grösseren Schritten auf mein Okay
- **Kleine Schritte.** Lieber eine Zelle nach der anderen als zehn Zellen auf einmal
- **Sag mir direkt, wenn etwas methodisch falsch ist,** auch wenn ich es so verlangt habe. Begründe kurz, warum
- **Frag nach, wenn etwas unklar ist,** statt zu raten
- **Weise mich auf Dinge hin, die ich vergessen haben könnte,** z.B. eine fehlende Begründung, eine Annahme, die geprüft werden muss, oder einen Abgabetermin
- **Kürzel immer ausschreiben** beim ersten Vorkommen (z.B. OLS = Ordinary Least Squares)
- **Quellen angeben,** wenn eine Entscheidung auf Literatur oder einer Webseite beruht
- Commit oder Push nur, wenn ich es ausdrücklich sage

---

## 12. Projektstand (zuletzt aktualisiert 03.12.2026)

Dieser Abschnitt wird nach jedem Arbeitsschritt nachgeführt, damit eine neue Sitzung weiss, wo wir stehen.

### Einrichtung (erledigt 03.12.2026)

- Python 3.12.10 installiert (Benutzerinstallation über winget) unter `C:\Users\anouk\AppData\Local\Programs\Python\Python312\python.exe`
- Pakete installiert: `pandas`, `numpy`, `matplotlib`, `statsmodels`, `scipy`, `yfinance`, `ipykernel`. Der Ordner `Scripts` ist nicht im PATH, darum Pakete immer mit `python -m pip install ...` installieren
- VS Code-Erweiterung «Jupyter» (ms-toolsai.jupyter) installiert
- **Virtuelle Umgebung `.venv` im Projektordner** (mit Python 3.12.10 erstellt) mit denselben Paketen. Wird von `.gitignore` ausgeschlossen. **Im Notebook den Kernel `.venv` wählen.** Neue Pakete nur dort installieren: `.\.venv\Scripts\python.exe -m pip install ...`
- **`requirements.txt`** mit festen Versionen der direkt genutzten Pakete angelegt und in einer frischen Umgebung getestet. Wenn ein Paket dazukommt oder aktualisiert wird, diese Datei nachführen
- Hinweis: VS Code zeigte nach Änderungen von Claude am Notebook eine veraltete Ansicht, «Revert File» half nicht. Erst ein Neustart von VS Code lud die aktuelle Datei

### Notebook `stat02_projekt.ipynb`, aktueller Inhalt

| Zelle | Inhalt | Stand |
|---|---|---|
| Titel (Markdown) | Abschnitt 1: Forschungsfrage, Relevanz, was nicht untersucht wird, Ereignisdaten, Tabelle der Hypothesen mit H0, HA, Methode, α = 5 % | fertig, Anouk formuliert noch in eigenen Worten |
| Markdown | Abschnitt 2: Datenquelle, `auto_adjust`, Begründung der CSV (Reproduzierbarkeit) | fertig |
| Code | Lade-Zelle: liest `ubs_smi_tagesdaten.csv`, falls vorhanden, sonst Download über yfinance und Speichern | fertig, getestet |
| Markdown und Code | «2. Plausibilität prüfen» (Zeitraum, fehlende Werte, describe) | alter Entwurf, wird in Schritt 3 überarbeitet |
| Markdown und Code | «3. Tagesrenditen berechnen» mit Dummy `nach_uebernahme` | alter Entwurf, wird in Schritt 4 überarbeitet |
| Markdown und Code | «5. Erster Blick», Kursverlauf indexiert mit Ankündigung und Vollzug | alter Entwurf, wird in Schritt 5 überarbeitet |

Das Notebook ist **noch nicht ausgeführt**. Die CSV existiert im Projektordner erst, wenn Anouk die Lade-Zelle einmal ausführt.

### Getroffene Entscheidungen

- **CSV speichert nur die Kurse** (Spalten `Date`, `ubs`, `smi`), keine Renditen. Renditen und Dummy werden im Notebook jedes Mal neu berechnet
- **Gespeichert wird nur in der Lade-Zelle.** Der alte Abschnitt «4. Daten speichern» wurde gelöscht, weil er `df` (mit Renditen) in dieselbe Datei schrieb. Beim nächsten Lauf wäre diese Datei als Kurse eingelesen worden und pro Durchlauf wäre ein Tag verloren gegangen
- Der Text zur Datenbeschaffung aus der alten Titelzelle wurde in die eigene Zelle «2. Daten beschaffen» verschoben

### Erkenntnisse aus dem Test der Lade-Zelle

- 1741 Handelstage vom 03.01.2020 bis 30.11.2026 (der 02.01.2020 fehlt, weil die SIX an Berchtoldstag geschlossen ist)
- **Beim SMI fehlen 12 Werte, bei der UBS keiner.** Muss in Schritt 3 untersucht werden: welche Tage, warum, wie behandeln

### Offene Fragen, die Anouk entscheidet

1. **Quelle** für «grösste Bankenfusion seit der Finanzkrise 2008» fehlt noch (eigene Quelle oder Claude sucht eine)
2. **H1 einseitig (β > 1) oder zweiseitig (β ≠ 1)?** `model.t_test("r_smi = 1")` gibt einen zweiseitigen p-Wert. Bei einseitiger HA den p-Wert halbieren, aber nur wenn b₁ > 1. Hypothese und Test müssen zusammenpassen
3. **H3, Interpretation:** Der Mann-Whitney-U-Test reagiert vor allem auf Unterschiede in der Lage, kaum auf Unterschiede in der Streuung. Beim Interpretieren beachten (die Alternative aus Abschnitt 3 nur vorschlagen, wenn Anouk fragt)
4. **Phase zwischen Ankündigung und Vollzug** drin lassen oder ausschliessen (siehe Abschnitt 4). Hinweis: Mit dem Dummy ab 12.06.2023 zählt der März-Crash zur Zeit «vor» der Übernahme und kann das Beta vorher verzerren. Beide Varianten zeigen

### Nächste Schritte

| Nr. | Schritt | Was zu tun ist |
|---|---|---|
| 3 | Plausibilitätsprüfung | Abschnittsnummer anpassen. Die 12 fehlenden SMI-Werte anzeigen und erklären, Behandlung begründen. Zeitraum, Anzahl Tage, `describe()` mit Interpretation |
| 4 | Renditen und Dummy | Abschnittsnummer anpassen. Prüfen: Der Entwurf macht `dropna()` vor `pct_change()`. Fehlt ein SMI-Tag, umfasst die Rendite danach zwei Tage. Das kurz begründen oder anders lösen. Dummy `nach_uebernahme` ab 12.06.2023 |
| 5 | Explorative Datenanalyse | Kursverlauf indexiert (Achsen mit Einheit, Legende), Histogramm und QQ-Plot der Renditen (Begründung für H3), Streudiagramm `r_ubs` gegen `r_smi` farbig nach vor und nach, rollierendes Beta (nur mit Anouks Zustimmung und mit Erklärung, da nicht im Unterricht) |
| 6 | H1 | OLS `r_ubs ~ r_smi`, t-Test gegen 1 mit `model.t_test` und von Hand, Interpretation mit Einheit |
| 7 | H2 | OLS `r_ubs ~ r_smi * nach_uebernahme`, Beta vorher und nachher ausrechnen und interpretieren |
| 8 | H3 | Mann-Whitney-U-Test, Teststatistik U, p-Wert, Interpretation |
| 9 | Residuenanalyse und Robustheit | Residuenplots, Heteroskedastizität diskutieren, alles einmal mit und einmal ohne März 2023 |
| 10 | Zusammenfassung | Resultat pro Hypothese, Grenzen der Arbeit, Korrelation ist nicht Kausalität |

### Weitere To-dos und Termine

- **Slide für die Zwischenpräsentation vom 17.12.2026** (Plausibilität der Daten) bis **Mittwoch, 16.12.2026, abends** als PDF abgeben. Dafür braucht es die Schritte 3 bis 5
- `ubs_smi_tagesdaten.csv` nach dem ersten Ausführen mitcommitten
- README ausbauen: Frage, Daten, wie man das Notebook ausführt (Python 3.12, `.venv` anlegen, `pip install -r requirements.txt`, Kernel wählen)
- `requirements.txt` mitcommitten
- Vor der Abgabe: Notebook komplett neu ausführen (alle Ausgaben sichtbar), tote Zellen entfernen
- Abgabe von Video und Notebook am **17.01.2027**
