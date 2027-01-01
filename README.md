# Prognose af daglige gæster i Den Gamle By

**1. semesterprojekt – PB Dataanalyse, Erhvervsakademi Dania (Gruppe 6)**

Projektet forudsiger det daglige antal gæster i Den Gamle By 14 dage frem og sammenligner maskinlæringsmodeller med museets nuværende metode: antal gæster samme ugedag sidste år.

## Resultater (test på 2025)

| Model | MAE 2025 (gæster pr. dag) | Forbedring | Dækning af 80 %-interval |
|---|---:|---:|---:|
| Samme ugedag sidste år (benchmark) | 390 | – | – |
| Lasso (anbefalet) | 329 | 16 % | 87 % |
| Gradient boosting | 278 | 29 % | 86 % |

Tallene er fra den rullende 14-dages prognose på 2025.

## Ærlig test

2025 er et lukket testår, som først åbnes, når alle valg er truffet:

- Model, hyperparametre, variable (gruppetest) og prognoseinterval vælges **kun** ud fra 2023-2024 med rolling origin-krydsvalidering (26 blokke á 14 dage).
- Valgene gemmes med tidsstempel i `resultater/laaste_valg.json`, **før** testdata oprettes.
- `X_test` findes først i afsnittet "Åbn testen", og kontroller i koden (`assert`) stopper kørslen, hvis testdata bruges for tidligt.
- 80 %-intervallet beregnes ud fra de 364 prognosefejl i krydsvalideringen på 2024 og testes derefter på 2025.
- Valget mellem lasso og gradient boosting bygger på museets datamodenhed, ikke på testresultatet.

## Projektets filer

- `Synopsis.pdf`: den færdige eksamenssynopsis inkl. kodebilag.
- `Synopsis.qmd`: Quarto-kildefil til synopsen (kodebilaget følger CRISP-DM med lasso-modellen).
- `01_gradient_boosting.qmd`: komplet analyse med gradient boosting, extra trees og lasso.
- `02_lasso.qmd`: komplet analyse og sammenligning af OLS, ridge, lasso og elastic net.
- `forside.pdf` og `referencer.bib`: forside og litteraturliste til synopsen.
- `requirements.txt`: Python-pakker.

### Datasæt

- `entranceLogs_anonymiseret_2023_2025.parquet`: anonymiserede adgangsregistreringer.
- `itemNo.csv`: billetkatalog (kun til dataforståelse).
- `ferier_og_helligdage_2023_2025_aarhus.xlsx`: skoleferier og helligdage.
- `dengamleby_arrangementer_2023_2025.xlsx`: arrangementer i Den Gamle By.
- `Wayback_anløbslister.xlsx` / `.csv`: krydstogtanløb i Aarhus.

Mapperne `figurer/`, `tabeller/` og `resultater/` laves af koden og indeholder figurer, tabeller, låste valg og prognoser.

## Sådan køres projektet

1. Installer [Quarto](https://quarto.org) (ver. 1.4+) og TinyTeX: `quarto install tinytex`
2. Installer Python-pakkerne: `pip install -r requirements.txt`
3. Registrér Jupyter-kernen: `python -m ipykernel install --user --name python3`
4. Ret stien `MAPPE` øverst i .qmd-filerne, så den peger på mappen med data.
5. Render fra projektmappen:

```bash
quarto render 02_lasso.qmd
quarto render 01_gradient_boosting.qmd
quarto render Synopsis.qmd
```

**Tip til WSL/Linux:** Giver lualatex fejlen "Unable to read locale data", så kør:

```bash
echo 'export LANG=C.UTF-8' >> ~/.bashrc
echo 'export LC_ALL=C.UTF-8' >> ~/.bashrc
source ~/.bashrc
```
