# PPTC

Landing page monostatica per la conferenza fittizia PPTC, acronimo di "Pratical Prespective on Trusted AI & Computing".

## Sito

Apri `index.html` in locale oppure pubblica il repository su GitHub Pages usando il workflow in `.github/workflows/deploy.yml`.

Per avviarlo in locale usa:

```bash
python3 -m http.server 8000
```

Poi apri `http://localhost:8000` nel browser.

## Deploy

Il workflow si attiva su push verso `main` e pubblica l'intero contenuto del repository come sito statico.
