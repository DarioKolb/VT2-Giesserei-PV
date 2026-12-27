# Ausbau der PV-Selbstversorgung in der Giesserei (PEDvolution)

Code und Simulationsberichte zur Vertiefungsarbeit VT2 von Dario Kolb, ZHAW, Master of Science in Engineering, Profil Energie & Umwelt, Herbst 2026.
Betreuung: Pascal Kienast, Lona Tulinski.

Die Arbeit untersucht drei Optionen, wie die Giesserei in Winterthur ihre Selbstversorgung mit Solarstrom erhöhen kann: Übernahme der bestehenden Dachanlage, Fassaden-PV und eine LEG mit dem Schulhaus Neuhegi.

## Inhalt

| Ordner / Datei | Inhalt |
|---|---|
| `Notebooks/` | Jupyter-Notebooks der Datenaufbereitung, Auswertungen und Abbildungen |
| `PVsyst_reports/` | PVsyst-Simulationsberichte (PDF) aller Varianten der Dachanlage (V0, V1, V1_S8, V1_S12, V2) und der Fassade (F1, F1b, F2, F4, B1, B2, S1) |
| `Annahmen/` | Excel-Datei mit den Annahmen der Wirtschaftlichkeitsrechnung inkl. Quellen und Seitenzahlen |

## Notebooks

| Notebook | Inhalt | Kapitel |
|---|---|---|
| `Balkon_Vorstudie`, `Suedfassade_Vorstudie` | Raytracing-Vorstudie zur Einstrahlung auf Balkonbrüstungen und Südfassade | 3.6.1 |
| `Daten_Reader` | Einlesen der PVsyst-Exporte (10 min) und Umrechnung auf 15-Minuten-, Stunden- und Monatswerte | 3.1 |
| `Giesserei_2025_10min` | Bereinigung der Messdaten, Validierung der Dachsimulation, Einfluss Hochhaus, Erträge der Fassaden-Teilanlagen | 3.1, 3.5, 3.6 |
| `Dach_Auswertung` | Eigenverbrauch und Wirtschaftlichkeit der Übernahme der Dachanlage | 3.5.4 |
| `Fassade_Auswertung` | Eigenverbrauch, Kombinationen und Wirtschaftlichkeit der Fassaden-PV | 3.6.3, 3.6.5 |
| `Schule_2025` | Energiebilanz des Schulhauses Neuhegi | 3.7.1 |
| `Potenzialanalyse_LEG` | Potenzial und Ersparnis einer LEG mit dem Schulhaus | 3.7.2, 3.7.3 |

Verwendet werden Python mit pandas, NumPy und Matplotlib, für die Vorstudie zusätzlich pvlib, pycollada und trimesh mit embreex. Die Simulationen wurden mit PVsyst 8.1.8 gerechnet.

## Daten

Die Messdaten der Giesserei (GESEWO, Stadtwerk Winterthur), die Produktionsdaten der Dachanlage (ADEV) und die Daten des Schulhauses Neuhegi (Stadtwerk Winterthur), die Restwerttabelle der Dachanlage sowie die Pläne der GESEWO sind vertraulich und nicht in diesem Repository enthalten. Die Notebooks lassen sich deshalb ohne diese Daten nicht vollständig ausführen.

Öffentlich verfügbar sind die Wetterdaten der MeteoSchweiz-Station Kloten (SwissMetNet, Open Data) und die Gebäudedaten aus swissBUILDINGS3D (swisstopo).
