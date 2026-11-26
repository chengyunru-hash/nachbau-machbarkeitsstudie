# Nachbau der Machbarkeitsstudie „Textuelle Analysen und Nachhaltigkeitsscores“

Yunru Cheng · November 2026

Dieses Repository baut die Machbarkeitsstudie von Amosov, Dinger, Grundke, Hüßing und Meyer (ZBB 2/2025) mit den öffentlich verfügbaren Daten nach. Dazu kommen drei Prüfungen: eine Klassifikation, die nach Unternehmen getrennt testet, andere Ähnlichkeitsmaße und eine Kontrolle für die Branche. Gerechnet wurde in Python mit Google Colab und ClimateBERT.

## Kurzfassung

- **Daten:** Mit den Filtern der Studie ergeben sich 4.039 Medienartikel zu 30 DAX-Unternehmen aus dem Jahr 2022. Alle 150 Zellen von Tabelle 2 (30 Unternehmen × 5 Textarten) stimmen exakt.
- **Regression (Tabelle 7):** β = 0,033 / 0,070 / 0,104 für Umsatz, CapEx und OpEx (Studie: 0,030 / 0,063 / 0,089), R² = 0,126 / 0,071 / 0,252 (Studie: 0,135 / 0,073 / 0,228).
- **Klassifikation:** Bei zufälliger Aufteilung trifft das Modell wie in der Studie 82–84 % der Artikel. Nach Unternehmen getrennt sind es 14–16 Prozentpunkte weniger; bei CapEx und OpEx ist das nicht mehr als „immer die häufigere Klasse raten“.
- **Robustheit:** Der positive Zusammenhang in der Regression zeigt sich nur mit dem Skalarprodukt. Mit Kosinus-Ähnlichkeit oder mit einem Dummy für Energie und Automobil verschwindet er oder dreht sich um. Bei 30 Unternehmen sind das Hinweise, keine Belege.

## Frage

Lässt sich das Ergebnis der Studie mit ihren eigenen, öffentlich verfügbaren Daten nachbauen? Und hält es, wenn man (1) nach Unternehmen getrennt prüft, (2) die Ähnlichkeit anders misst und (3) für die Branche kontrolliert?

## Daten

| Daten | Quelle | Im Repository |
|---|---|---|
| Medienartikel | [DAX ESG Media Dataset](https://www.kaggle.com/datasets/equintel/dax-esg-media-dataset) (Kaggle) | nein, Lizenz dort „unknown“ |
| Taxonomietexte | [EU Taxonomy Compass](https://ec.europa.eu/sustainable-finance-taxonomy/taxonomy-compass/taxonomy-compass-how-to), Download „MS excel (xlsx)“, Stand 20.11.2026 | `data/taxonomy.csv` |
| Taxonomie-Kennzahlen der 30 Unternehmen | Tabelle 3 der Studie | `data/kpis.csv` |
| Artikelzahlen zum Abgleich | Tabelle 2 der Studie | `data/tabelle2_studie.csv` |

Aufbereitung:

- Die Kaggle-Datei hat 11.548 Zeilen und ist mit „|“ getrennt.
- Firmennamen sind uneinheitlich und teils falsch beschriftet; zum Beispiel stehen 500 BASF-Artikel unter „AkzoNobelNV“. Die Artikel werden deshalb über die Börsenkürzel zugeordnet. Fresenius umfasst FRE und FME.
- Filter wie in der Studie: Jahr 2022, nur Texte von Dritten (`internal` = 0), die Textarten business, esg, general, science und tech, die 30 Unternehmen aus Tabelle 3.
- Ergebnis: 4.039 Artikel, alle 150 Zellen von Tabelle 2 stimmen. Die Studie nennt 4.056 Artikel; die Differenz von 17 liegt in der Spalte „Gesamt“, die in zehn Zeilen über der Summe der Textarten liegt.
- 11 Artikel stehen doppelt im Datensatz (gleiches Unternehmen, gleiche URL). Sie bleiben drin, offenbar wie in der Studie.
- Die Kennzahlen aus Tabelle 3 ergeben bis auf Rundung die Mittelwerte aus Tabelle 4.
- Taxonomie: 101 Tätigkeiten für den Klimaschutz und 106 für die Anpassung an den Klimawandel, wie in der Studie; zusammen 1.151 Texte (Beschreibungen, technische Kriterien, DNSH-Kriterien).

## Methode

- **Modell:** [`climatebert/distilroberta-base-climate-f`](https://huggingface.co/climatebert/distilroberta-base-climate-f) (Apache 2.0). Die Studie nennt eine „RoBERTa-basierte Version“; öffentlich verfügbar sind DistilRoBERTa-Varianten. Die Zahlen können deshalb leicht abweichen.
- **Teil 1 – Nachbau (`sim_A`):** Je Artikel der CLS-Vektor der ersten 512 Tokens, alle Taxonomietexte zu einem Vektor gemittelt, Skalarprodukt, Mittel je Unternehmen. Regression Kennzahl = α + β · Ähnlichkeit mit n = 30 und robusten Standardfehlern (HC1, wie `reg …, robust` in Stata).
- **Teil 2 – Klassifikation:** Logistische Regression auf den 768 Werten des CLS-Vektors. Etikett „hoch“, wenn die Kennzahl des Unternehmens mindestens 9 % (Umsatz), 30 % (CapEx) bzw. 25 % (OpEx) beträgt, wie in der Studie. Geprüft wird (a) zufällig 80/20 über alle Artikel wie in der Studie und (b) mit fünf Unternehmen nur im Test, wie in der Robustheitsprüfung der Studie. Je 100 Läufe; Vergleichswert: immer die Klasse raten, die im Lernteil häufiger ist.
- **Teil 3 – andere Maße:** `sim_A_kosinus` (wie `sim_A`, aber Kosinus), `sim_A_abschnitte` (Kosinus; Texte in Abschnitte zu 510 Tokens geteilt, CLS-Vektoren gemittelt) und `sim_B` (Kosinus; Mittel aller Token-Vektoren über alle Abschnitte). Dieselben Regressionen, zusätzlich mit dem Dummy `energie_auto` für die sieben Unternehmen aus Energie und Automobil (Continental als Zulieferer nicht).

## Ergebnisse

### Teil 1: Regression wie Tabelle 7

| | Umsatz | CapEx | OpEx |
|---|---|---|---|
| β Nachbau | 0,033 | 0,070 | 0,104 |
| β Studie | 0,030 | 0,063 | 0,089 |
| p-Wert Nachbau | 0,004 | 0,017 | 0,001 |
| R² Nachbau | 0,126 | 0,071 | 0,252 |
| R² Studie | 0,135 | 0,073 | 0,228 |
| +1 Standardabweichung in Prozentpunkten (Nachbau / Studie) | 2,9 / 3,1 | 6,2 / 6,5 | 9,3 / 9,1 |

p-Werte mit HC1-Standardfehlern und t-Verteilung, wie in Stata. `sim_A` hat im Mittel 119,2 und eine Standardabweichung von 0,89 (Studie: 1,02). Dateien: `ergebnisse/teil1_regressionen.csv`, `ergebnisse/firm_scores.csv`.

### Teil 2: Klassifikation

![Trefferquote zufällig aufgeteilt und nach Unternehmen getrennt](ergebnisse/abbildung_teil2.png)

| | Umsatz | CapEx | OpEx |
|---|---|---|---|
| zufällig: Studie | 83 % | 84 % | 79 % |
| zufällig: Nachbau | 83,4 % | 83,6 % | 81,6 % |
| nach Unternehmen: Nachbau (5–95 %) | 69,4 % (55–81) | 69,5 % (53–86) | 66,1 % (49–82) |
| immer die häufigere Klasse, nach Unternehmen | 32,9 % | 71,8 % | 65,7 % |
| AUC zufällig / nach Unternehmen | 0,91 / 0,78 | 0,89 / 0,70 | 0,89 / 0,72 |

Bei zufälliger Aufteilung stehen Artikel desselben Unternehmens im Lern- und im Testteil, und das Etikett ist eine Eigenschaft des Unternehmens. Ein großer Teil der hohen Trefferquote beruht deshalb darauf, dass das Modell die Unternehmen wiedererkennt. Beim Umsatz bleibt auch nach Unternehmen getrennt ein Signal (69 % gegenüber 50 % beim Münzwurf, AUC 0,78). Der Vergleichswert von 33 % ist dort niedrig, weil die Klassen fast 50:50 verteilt sind. Mit nur fünf Testunternehmen je Lauf schwanken die Werte stark. Datei: `ergebnisse/teil2_klassifikation.csv`.

### Teil 3: andere Maße und Branchen-Kontrolle

Effekt einer Standardabweichung in Prozentpunkten (p-Wert):

| Maß | Umsatz | CapEx | OpEx |
|---|---|---|---|
| `sim_A` (Skalarprodukt, wie Studie) | +2,9 (0,004) | +6,2 (0,017) | +9,3 (0,001) |
| `sim_A_kosinus` | −1,3 (0,20) | −1,9 (0,55) | −5,9 (0,07) |
| `sim_A_abschnitte` | −2,1 (0,03) | −4,7 (0,10) | −8,3 (0,006) |
| `sim_B` | −0,2 (0,88) | +0,9 (0,79) | −4,6 (0,19) |
| `sim_A` mit Dummy `energie_auto` | −0,1 (0,88) | −5,8 (0,09) | +0,5 (0,80) |
| `sim_B` mit Dummy `energie_auto` | +1,5 (0,08) | +6,7 (0,02) | 0,0 (0,99) |

- Der positive Zusammenhang zeigt sich nur mit dem Skalarprodukt. `sim_A` und `sim_A_kosinus` korrelieren mit −0,73: Die Unterschiede in `sim_A` kommen vor allem von der Länge der Artikel-Vektoren, nicht von ihrer Richtung. Die vier Autobauer stehen bei `sim_A` auf Platz 1, 3, 4 und 5 von 30, beim Kosinus auf Platz 22 bis 29.
- Mit dem Dummy für Energie und Automobil verschwindet der Effekt von `sim_A`. Unternehmen aus diesen Branchen liegen um 13 / 51 / 37 Prozentpunkte höher, und R² steigt auf 0,44 / 0,68 / 0,76.
- Mit Branchen-Kontrolle ist `sim_B` bei CapEx positiv (+6,7 Prozentpunkte, p = 0,02). Bei 30 Unternehmen und 24 Regressionen ist das ein Hinweis, kein Beleg.

Alle Werte: `ergebnisse/teil3_regressionen.csv`.

## Grenzen

- 30 Unternehmen, ein Jahr und viele Regressionen: Einzelne p-Werte unter 5 % können Zufall sein.
- Englischsprachige Medienartikel, keine Berichte der Unternehmen selbst.
- Öffentliches DistilRoBERTa-ClimateBERT statt der in der Studie genannten RoBERTa-Version.
- Der Dummy `energie_auto` ist eine grobe, eigene Abgrenzung der Branche.
- Wie in der Studie: binäre Etiketten mit festen Schwellen.

## Ausblick

- Text-Scores nach Unternehmen (und Zeit) getrennt validieren und für die Branche kontrollieren.
- Ein geschätzter Score misst die tatsächliche Nachhaltigkeit nur mit Fehler. In einer Regression von Renditeaufschlägen auf den Score schwächt das den Koeffizienten ab (Attenuation Bias); ein zweites, unabhängig gemessenes Maß kann als Instrument dienen.
- Selbstberichte der Unternehmen statt Medienartikel: Dann rückt die Frage nach Greenwashing in den Mittelpunkt.

## Nachrechnen

1. Den Kaggle-Datensatz herunterladen (`archive.zip`, nicht entpacken) und zusammen mit `data/kpis.csv`, `data/tabelle2_studie.csv` und `data/taxonomy.csv` in einen Ordner in Google Drive legen. In Zelle 2 jedes Notebooks den Pfad `ORDNER` anpassen.
2. `notebooks/01_daten.ipynb` (ohne GPU, wenige Minuten) erzeugt `artikel_2022.parquet`.
3. `notebooks/02_aehnlichkeit.ipynb` (mit GPU, z. B. T4, etwa 10 Minuten) erzeugt `firm_scores.csv`, `artikel_scores.parquet` und `artikel_vektoren.npz`.
4. `notebooks/03_auswertung.ipynb` (ohne GPU, einige Minuten) erzeugt die Ergebnisse von Teil 1 bis 3 und die Grafik.

Die Notebooks sind ohne Ausgaben gespeichert, weil einige Ausgaben Auszüge aus den Artikeltexten zeigen. Die Pakete stehen in `requirements.txt` und sind in Colab vorinstalliert.

## Transparenz

Fragestellung, Auswertung und Deutung stammen von mir. Den Python-Code habe ich mit Unterstützung des KI-Assistenten Claude (Anthropic) geschrieben, in Google Colab ausgeführt und die Ergebnisse geprüft.

## Quellen

- Amosov, V., Dinger, V., Grundke, P., Hüßing, J. & Meyer, J. (2025): Textuelle Analysen und Nachhaltigkeitsscores: Eine Machbarkeitsstudie. ZBB – Zeitschrift für Bankrecht und Bankwirtschaft, 2/2025, S. 136–182.
- DAX ESG Media Dataset: https://www.kaggle.com/datasets/equintel/dax-esg-media-dataset
- EU Taxonomy Compass (© Europäische Union): https://ec.europa.eu/sustainable-finance-taxonomy/taxonomy-compass/taxonomy-compass-how-to
- Webersinke, N., Kraus, M., Bingler, J. A. & Leippold, M. (2022): ClimateBERT: A Pretrained Language Model for Climate-Related Text. Modell: https://huggingface.co/climatebert/distilroberta-base-climate-f
