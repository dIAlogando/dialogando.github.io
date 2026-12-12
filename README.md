# dIAlogando · sito del seminario

Sito del seminario permanente **dIAlogando** (CINUM, Università di Catania): <https://dialogando.github.io>

Il sito è costruito con Jekyll e viene pubblicato da GitHub Actions (`.github/workflows/pages.yml`):
- a ogni push su `main`;
- ogni notte, così il riquadro «Prossimo incontro» in home passa da solo all'incontro successivo;
- a mano, da **Actions → Pubblica il sito → Run workflow**.

Non servono plugin esterni: si usa il Jekyll di GitHub Pages, con `jekyll-feed` e `jekyll-seo-tag`.

## Dove si modifica cosa

| Cosa | File |
|---|---|
| Titolo, anno accademico, e-mail, menu | `_config.yml` |
| Testo introduttivo della home | `index.md` |
| Chi siamo | `chi-siamo.md` · gruppo: `_data/gruppo.yml` · enti e loghi: `_data/enti.yml` |
| Incontri | `_incontri/<anno>/NN-titolo.md` |
| News | `_posts/AAAA-MM-GG-titolo.md` |
| Materiali | intestazione dell'incontro (`materiali:`) · materiali generali: `_data/materiali.yml` · file: `assets/materiali/` |
| Bibliografia | `_data/bibliografia/*.json` (export Zotero) · sezioni: `_data/bibliografia_temi.yml` |
| Grafica | `assets/css/dialogando.css` (i colori della palette Salvia sono le variabili in cima al file) |

## Aggiungere o aggiornare un incontro

Gli incontri non ancora annunciati non hanno un file: compaiono nel calendario come «Da annunciare», nel numero indicato da `incontri_da_annunciare` in `_config.yml`. Quando annunci un incontro, crea il suo file e abbassa quel numero di uno.

Copia un file in `_incontri/2026-2027/` e modifica l'intestazione:

```yaml
anno_accademico: "2026-2027"
numero: 2
tipo: Seminario didattico
titolo: "Le parole e le macchine"
sottotitolo: "Intelligenza artificiale, annotazione e metodi critici digitali"
data_ora: 2027-01-20 16:00:00 +01:00   # vuoto se la data non c'è ancora
ora_fine: "18:00"                      # facoltativo: ora di fine
data_testo: "gennaio 2027"             # usato solo se data_ora è vuoto
luogo: "Aula …, Monastero dei Benedettini"
modalita: presenza                     # presenza | online | mista
link_online: ""
relatori:
  - nome: Christian D’Agata
    affiliazione: Università di Catania
locandina: /assets/locandine/2027-01-20.pdf
bibliografia: incontro-2027-01-20      # file _data/bibliografia/incontro-2027-01-20.json
materiali:
  - titolo: Slide
    tipo: slide
    url: /assets/materiali/2027-01-20/slide.pdf
    licenza: CC BY 4.0
```

Sotto l'intestazione va l'abstract, in Markdown. Usa `+02:00` per le date in ora legale (da fine marzo).

## Pubblicare una news o un intervento

In home la colonna «Dal seminario» mostra le ultime 6 news: la più recente in grande, le altre in elenco. Per pubblicarne una, copia `_drafts/modello-intervento.md` in `_posts/AAAA-MM-GG-titolo-breve.md` e compila l'intestazione:

```yaml
---
title: "Titolo"
categoria: Intervento      # Annuncio | Intervento | Resoconto | Call
autore: "Nome Cognome"     # facoltativo
sommario: "Una o due righe per la home."
immagine: /assets/img/news/titolo.jpg   # facoltativa
materiali: []              # come per gli incontri: finiscono anche in Materiali e in home
---
Testo in Markdown.
```

Le news con data futura non vengono pubblicate finché quel giorno non arriva (e il sito non viene ricompilato).

## Bibliografia da Zotero

1. Crea una biblioteca di gruppo pubblica su Zotero, con una collezione per ogni tema (`ia-e-letteratura`, `filologia-digitale`, `ermeneutica`, `didattica`, `politica-ia`) e una per ogni incontro (`incontro-AAAA-MM-GG`).
2. Tasto destro sulla collezione → **Esporta collezione…** → formato **CSL JSON**.
3. Salva il file in `_data/bibliografia/` con lo stesso nome della collezione (es. `ia-e-letteratura.json`), sostituendo quello esistente.
4. Per una nuova sezione tematica, aggiungi una voce in `_data/bibliografia_temi.yml`.

Le voci sono ordinate per cognome del primo autore. Le sezioni vuote non compaiono.
**Nota:** le voci attuali (id `esempio-…`) servono solo a mostrare l'impaginazione: vanno sostituite con l'export della biblioteca di gruppo.

## Anteprima in locale (facoltativa)

Se hai Ruby: `gem install github-pages webrick` e poi `jekyll serve` nella cartella del repo; il sito è su <http://localhost:4000>.
