_Zuletzt aktualisiert: 2026-12-28_

# Neuen Artikel ablegen

- Ein Ordner je Thema (camelCase, z. B. `apiBlocker`) mit `README.md` (Artikel), `bilder/` (Infografik, LinkedIn-Titelbild); Eintrag in der Tabelle der Haupt-`README.md`.
- Jeder Artikel erscheint zusätzlich auf rochlitz.consulting (früher andrerochlitz.wordpress.com) (darf direkt veröffentlicht werden, ohne Abonnenten-Mail) und als LinkedIn-Entwurf. LinkedIn postet André selbst.
- Die Website-Beiträge verlinken am Ende auf den GitHub-Ordner und das LinkedIn-Profil; der LinkedIn-Text verlinkt auf Website und GitHub.
- Entwürfe der LinkedIn-Texte: `~/projects/freelance/_bot_outputs/YYYY-MM/`.

## Verlinkung hin und zurück (André, 2026-12-28)
- LinkedIn-Post → Website-Beitrag und GitHub-Ordner; Website-Beitrag → LinkedIn-Post (Permalink `linkedin.com/feed/update/urn:li:activity:<id>/`), GitHub und Seite Publikationen; GitHub-README → LinkedIn-Post und Publikationen.
- Seite Publikationen (WordPress-Seite 398) ist statisches HTML: pro Artikel eine Karte im Abschnitt „Aktuelle Artikel" ergänzen (`wpcom-page-sections-insert`).
- Jeder Website-Beitrag braucht ein Titelbild, denn LinkedIn zeigt es als Linkvorschau.

## Titel eines Artikels ändern
Stellen: WordPress-Beitrag (Titel ändern, Slug behalten, damit Links gültig bleiben), Karte auf „Publikationen" (Seite 398), `<artikel>/README.md` (H1), Tabelle in der Haupt-README, LinkedIn-Post. Beispiel: capTheorem, 2026-12-28.
