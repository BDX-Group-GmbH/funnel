# BDX Webinar-Template

Anmeldung: `/webinar/` · Danke: `/webinar/danke/`. Nur Branch `webinar-template`; main nicht veröffentlichen.

## Bearbeiten
- `index.html`, `danke/index.html`: Inhalte; sichtbare `[Platzhalter]` ausfüllen.
- `webinar.css`: bestehende BDX-Farbvariablen, Plus Jakarta Sans, mobile-first.
- `webinar.js`: Kalender-Konfiguration `WEBINAR`; UTC-Start/Ende zunächst null. Keine erfundenen Termine. Google und clientseitige ICS-Erzeugung werden erst mit gültigem Termin aktiv.
- `?clean=1`: nur gestrichelte Markierungen ausblenden; Platzhaltertext und Vorschauhinweis bleiben sichtbar.
- `img/`: echte Patrick-/Jarl-Porträts aus der BDX-Präsentation (image17 / image16). Weitere Bilder und Schriftdateien stammen aus dem bestehenden Funnel. Keine neuen Testimonials oder Zahlen behauptet.

## Lokal
Im Repository `python3 -m http.server 8743`, dann `/webinar/` öffnen. Keine Build-Pipeline, kein Backend erforderlich. Formular validiert und leitet zur Danke-Seite weiter; weder Speicherung noch Übertragung der Eingaben. CSP blockiert Verbindungen und echte Formular-POSTs. Bestehende Consent-/Tracking-Skripte werden bewusst nicht geladen, da diese reale Anbieter initialisieren. Cookie-Einstellungen erklären den trackingfreien Vorschauzustand.

## TODO vor echter Nutzung
1. Termin, Ergebnisversprechen, Eigenkapitalbereiche/Eignung, Host-Bios, Fallrechnung, Kennzahlen samt Quellen und Replay-Regel durch BDX bestätigen. Termintext auf beiden Seiten mit UTC-Kalender-Konfiguration synchronisieren.
2. n8n-Webhook serverseitig anbinden; Pipedrive-Kontakt/Deal und Zoom-Registrierung mit Fehlerbehandlung und Deduplizierung. Danke-Status erst nach bestätigter Anmeldung.
3. Meta Lead Event nur nach Marketing-Einwilligung und erfolgreicher Anmeldung; bestehende BDX-Consent-Struktur produktionsgerecht integrieren. Kein echter Tracking-Aufruf in diesem Template.
4. Fünf Mails einschließlich Bestätigung und Reminder 24 h / 1 h / 15 Min sowie weitere Mail von BDX festlegen; Zustellung testen. SMS nur mit separater Einwilligung. Datenschutztexte prüfen.
5. Patrick-Video, freigegebenen Calendly-Link und Gesprächsergebnis ergänzen. Kalender mit bestätigtem Termin real testen.

## Vorschau-Export
Nur HTML/CSS/JS und referenzierte Bilder/Fonts nach `seiten/bdx-webinar-template/` im privaten DB3-Testseiten-Repo; Pfade auf Projektwurzel umgeschrieben. Veröffentlichung ausschließlich per bestehendem manuellem IONOS-Workflow. Kein Tracking, noindex. Interne Research-/Build-/QA-Dateien werden nicht veröffentlicht.
