# WarumWeihnachten.de

Statische Jekyll-Seite. Keine Cookies, kein Tracking, Schriften lokal eingebunden.

## Lokal starten

```bash
bundle install
bundle exec jekyll serve
```

Dann im Browser `http://localhost:4000` öffnen.

## Inhalte ändern

| Was | Wo |
| --- | --- |
| Kontakt-E-Mail, Links, Träger | `_config.yml` (Zeilen am Ende) |
| Fragen und Antworten | `_data/faq.yml` (Markdown erlaubt) |
| Die vier Weihnachtsszenen | `_data/szenen.yml` |
| Texte der Startseite, Gebet | `index.html` |
| Farben und Schriftgrößen | `assets/css/main.css` (Variablen oben in `:root`) |
| Impressum, Datenschutz | `impressum.md`, `datenschutz.md` (Platzhalter ersetzen) |

## Vor dem Livegang

1. In `_config.yml` `kontakt_email`, `bibel_link`, `gottesdienst_link` und `traeger` ausfüllen. Leere Felder blenden den jeweiligen Link aus.
2. Impressum und Datenschutz vollständig ausfüllen und prüfen lassen.
3. Alle Antworten in `_data/faq.yml` von jemandem aus der eigenen Gemeinde oder Tradition gegenlesen lassen.

## Veröffentlichen

**GitHub Pages:** Repository anlegen, unter *Settings → Pages* die Quelle wählen. Die Datei `CNAME` enthält die Domain. Beim Domainanbieter einen CNAME- oder A-Record auf GitHub Pages setzen.

**Eigener Webspace:** `bundle exec jekyll build` ausführen und den Ordner `_site/` hochladen. Dann `CNAME` nicht nötig.

## Schriften

Young Serif und Hanken Grotesk liegen unter `assets/fonts/` (SIL Open Font License, über das Paket `@fontsource`). Es werden keine Google-Server kontaktiert.
