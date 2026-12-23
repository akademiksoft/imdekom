# ImDeKom

**▶ [Generator](https://akademiksoft.github.io/imdekom/)** · **▶ [Manage Styles](https://akademiksoft.github.io/imdekom/manage.html)**

(linkurile merg după ce GitHub Pages este pornit: Settings → Pages → Deploy from a branch → main / root)

Generator de imagini pentru pen plotter (SVG, SVG pe straturi de culoare, PNG, JPG).

- `index.html` — generatorul public (Generators), fără cod AI și fără Config.
- `manage.html` — aplicația completă, cu Manage Styles: A · Install one style file, B · Batch style files, Export styles… (alegi stilurile, apoi .zip cu un .json pe stil sau un singur fișier library). Nu mai conține partea de AI: stilurile se construiesc în conversații și se importă aici.
- `styles/` — fișierele de stil din proiect, unul câte unul și împreună în `ImDeKom_styles_project.zip` (se încarcă în `manage.html` la Manage Styles → B · Batch style files).

Versiune: 22.2026
