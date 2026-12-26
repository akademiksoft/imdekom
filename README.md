# ImDeKom

**▶ [Generator](https://akademiksoft.github.io/imdekom/)** · **▶ [Manage Styles](https://akademiksoft.github.io/imdekom/manage.html)**

(linkurile merg după ce GitHub Pages este pornit: Settings → Pages → Deploy from a branch → main / root)

Generator de imagini pentru pen plotter (SVG, SVG pe straturi de culoare, PNG, JPG).

- `index.html` — Generatorul. Ia stilurile din `styles/` (lista și ordinea sunt în `styles/styles.json`), deci toți vizitatorii văd aceleași stiluri; un stil nou pus în `styles/` și în listă apare la toată lumea. În fiecare stil: zoom pe imagine (rotița mouse-ului, + / −, Fit, 1:1, dublu-click, tragi cu mouse-ul ca să te miști), numele lângă Generate, ◀ Previous / Next ▶ până la 8 generări înapoi (și tastele ← →). Fiecare vizitator își aranjează stilurile prin drag & drop; ordinea rămâne în browserul lui (Reset order revine la ordinea site-ului). **✦ Hybrid**: un stil nou din 2–3 stiluri: obiecte întregi din fiecare, așezate împreună într-o compoziție nouă (peisaj, piesă centrală, planșă-catalog, rânduri sau „stilul 1 în fața stilului 2”), cu texturile schimbate între ele. Butonul ☕ Buy me a coffee apare dacă e setat în Manage.
- `manage.html` — Manage Styles: A · Install one style file, B · Batch style files, Export styles…, ștergere, redenumire, ordine prin drag & drop. Cu **Site (GitHub)** conectat (o singură dată, cu un token păstrat doar în browser), biblioteca — stiluri și ordine — se scrie automat în `styles/` după fiecare modificare, deci Generatorul arată exact aceste stiluri tuturor. Stilurile publicate direct din Claude (skill-ul Publish2ImDeKom) sunt preluate automat în bibliotecă. Pagina poate fi protejată cu parolă, iar Buy Me a Coffee se setează tot aici (ambele în `site.json`).
- `styles/` — scris de Manage Styles: un fișier `.json` pe stil și `styles.json` (lista și ordinea folosite de Generator).

Versiune: 33.2026

© 2026 Akademik Soft
