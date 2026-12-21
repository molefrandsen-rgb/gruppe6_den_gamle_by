# Prognose af daglige gæster i Den Gamle By
**1. semesterprojekt – PB Dataanalyse, Erhvervsakademi Dania (Gruppe 6)**

Dette projekt forudsiger det daglige antal gæster i Den Gamle By 14 dage frem og sammenligner maskinlæringsmodeller med museets nuværende benchmark (samme ugedag sidste år).

## Resultater (Model-sammenligning)

| Model | MAE 2025 (gæster pr. dag) |
| :--- | ---: |
| Samme ugedag sidste år (benchmark) | 390 |
| Lasso (anbefalet) | 329 |
| Gradient boosting | 278 |

## Projektets filer

* **`synopsis.pdf`**: Den færdige eksamenssynopsis inkl. kodebilag.
* **`Synopsis.qmd`**: Quarto-kildefilen til synopsen (opbygget efter CRISP-DM med Lasso-modellen).
* **`01_gradient_boosting.qmd`**: Komplet analyse og træning af Gradient Boosting-modellen.
* **`02_lasso.qmd`**: Komplet analyse og sammenligning af Lasso, Ridge og Elastic Net.
* **`forside.pdf` & `referencer.bib`**: Forside og litteraturliste til synopsen.

### Datasæt
* `entranceLogs_anonymiseret_2023_2025.parquet` (anonymiseret billetdata)
* `itemNo.csv` (billetkatalog)
* `ferier_og_helligdage_2023_2025_aarhus.xlsx` (kalenderdata)
* `dengamleby_arrangementer_2023_2025.xlsx` (events i Den Gamle By)
* `Wayback_anløbslister.xlsx` / `.csv` (krydstogtanløb i Aarhus)

*Mapperne `figurer/`, `tabeller/` og `resultater/` indeholder de genererede grafer og output fra analyserne.*

## Sådan køres projektet (Reproducerbarhed)

1. **Krav:** Installer [Quarto](https://quarto.org) (ver. 1.4+) samt TinyTeX (`quarto install tinytex`).
2. **Python-pakker:** Installer de nødvendige biblioteker via terminalen:
   ```bash
   pip install jupyter pandas numpy matplotlib scikit-learn scipy pyarrow openpyxl jinja2
