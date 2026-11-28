# Investointien vaikutukset – sivusto

Julkaistu osoitteessa <https://investoinnit.pages.dev> (Cloudflare Pages).

## Rakenne

- `etusivu/` – staattinen etusivu (`index.html`), kopioidaan sivuston juureen
- `sovellukset/<nimi>/` – Shiny-sovellus (`app.R` + tarvittavat tiedostot),
  julkaistaan osoitteeseen `/<nimi>/`
  - `datakeskus/` – datakeskusinvestoinnin vaikutukset
    (lähde: repo `mzrantal/Datakeskusten-vaikutukset`)

Uusi sovellus lisätään tekemällä kansio `sovellukset/`-hakemistoon ja linkki etusivulle.

## Julkaisu

`.github/workflows/cloudflare-pages.yml` kokoaa sovellukset shinylive-muotoon
(R ajetaan käyttäjän selaimessa, palvelinta ei tarvita) ja julkaisee sivuston
jokaisen pushin yhteydessä. Repon salaisuuksiksi tarvitaan
`CLOUDFLARE_API_TOKEN` (oikeus *Cloudflare Pages: Edit*) ja `CLOUDFLARE_ACCOUNT_ID`.

Paikallinen ajo: `shiny::runApp("sovellukset/datakeskus")` (paketit `shiny`, `bslib`).
