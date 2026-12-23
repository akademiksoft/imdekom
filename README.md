# ImDeKom

**▶ [Generator](https://akademiksoft.github.io/imdekom/)** · **▶ [Manage Styles](https://akademiksoft.github.io/imdekom/manage.html)**

(linkurile merg după ce GitHub Pages este pornit: Settings → Pages → Deploy from a branch → main / root)

Generator de imagini pentru pen plotter (SVG, SVG pe straturi de culoare, PNG, JPG).

- `index.html` — Generatorul. Ia stilurile din `styles/` (lista și ordinea sunt în `styles/styles.json`), deci toți vizitatorii văd aceleași stiluri; un stil nou pus în `styles/` și în listă apare la toată lumea. În fiecare stil: numele lângă Generate, ◀ Previous / Next ▶ până la 8 generări înapoi (și tastele ← →). Fiecare vizitator își aranjează stilurile prin drag & drop; ordinea rămâne în browserul lui (Reset order revine la ordinea site-ului).
- `manage.html` — doar Manage Styles: A · Install one style file, B · Batch style files, Export styles…, ștergere, redenumire, ordine prin drag & drop — toate în biblioteca din browserul tău. Ce văd toți pe site se stabilește în `styles/` (actualizat de Claude). Butonul ▶ Open Generator deschide index.html.
- `styles/` — un fișier `.json` pe stil, `styles.json` (lista folosită de Generator) și `ImDeKom_styles_all.zip` cu toate stilurile (se încarcă în `manage.html` la B · Batch style files).

Versiune: 25.2026
