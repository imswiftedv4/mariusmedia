# AdCreative Studio — Prototype

Kurze statische Demo, um Ad‑Creatives zu editieren, hochzuladen und in einer Vorschau zu sehen.

Schnellstart lokal:
1. Repository klonen (oder neues leeres Repo anlegen):
   - git clone git@github.com:imswiftedv4/mariusmedia.git
   - cd mariusmedia

2. Branch adcreative-studio lokal anlegen und Dateien hinzufügen (empfohlen):
   - git checkout -b adcreative-studio
   - Kopiere die Dateien (index.html, styles.css, script.js, package.json, .gitignore, README.md) in das Repo‑Verzeichnis
   - git add .
   - git commit -m "Add AdCreative Studio prototype"
   - git push --set-upstream origin adcreative-studio

3. Lokal starten:
   - npm install
   - npm run start
   - Öffne http://localhost:5000

Alternativ: Falls du möchtest, dass das Remote‑Repo initialisiert wird und ich die Dateien direkt in einen neuen Branch schiebe, bestätige mir bitte:
- ob der initiale Branch `adcreative-studio` heißen soll (ja/nein), und
- ob ich zuerst `main` initialisieren oder direkt `adcreative-studio` als ersten Branch anlegen soll.

Was ist drin / next steps:
- Live‑Vorschau, Bild‑Upload, Headline/Text/CTA Edit
- Export als PNG via html2canvas
- Platzhalter für Integration mit externen Ad‑APIs (z. B. AdCreative.ai). Wenn du eine API integrieren willst, gib mir Namen + achte darauf: API‑Keys niemals in öffentlichen Repos.
- Optional: ich kann einen PR von adcreative-studio → main öffnen / Deployment auf GitHub Pages oder Vercel einrichten.

Datenschutz: Dieses Demo sendet ohne gesetzte API‑Keys keine Daten an Drittanbieter.
