# Adventskalender

Ein Adventskalender als einzelne Webseite (`index.html`), veröffentlicht mit GitHub Pages.

- Jedes Türchen öffnet sich erst am jeweiligen Tag im Dezember.
- Die Inhalte der Türchen sind mit einem Code verschlüsselt (AES-GCM, Schlüssel per PBKDF2 aus dem Code). Ohne Code sind sie nicht lesbar.
- Als App auf dem Startbildschirm (`manifest.webmanifest`, Symbole `icon-*.png`) öffnet sich die Seite ohne Browserleiste. Die Spiele laufen direkt im Türli-Fenster.

## Aktualisieren

1. Inhalte im Editor anpassen und «Kaländer abelade» klicken.
2. Die heruntergeladene `index.html` in diesem Ordner ersetzen.
3. Committen und auf GitHub hochladen (pushen). Nach ein paar Minuten ist die neue Version online.

## Nicht im Repository

`passwort.txt` und der Ordner `privat/` stehen in `.gitignore` und werden nie hochgeladen.
