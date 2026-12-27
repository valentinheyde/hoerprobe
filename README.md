# Hörprobe

Musik-Ratespiel für eine Runde am Tisch: Es gibt eine Kategorie (z. B. „Tiere“), dazu
werden sechs Lieder angespielt. Gesucht ist jeweils das Wort, das zur Kategorie passt
und im Titel oder im Bandnamen steckt („Eye of the Tiger“ → Tiger).

Die Seite spielt nichts selbst ab. Sie steuert das Spotify des angemeldeten Kontos fern
(Spotify Connect): Das Lied läuft auf dem Gerät, das oben bei „Spielt auf“ gewählt ist,
also Handy, Box oder Fernseher. Braucht **Spotify Premium**.

Mit der Wahl „Dieses Gerät (im Browser)“ spielt die Seite selbst ab (Spotify Web Playback
SDK): Der Ton kommt dann aus dem Gerät, auf dem die Seite offen ist, ohne Spotify-App.
Dafür braucht die Anmeldung zusätzlich die Rechte `streaming`, `user-read-email` und
`user-read-private`; wer vorher schon verbunden war, verbindet einmal neu.

## Zwei Modi

- **Alle raten mit:** Niemand kennt die Lösung, sie erscheint erst nach „Auflösen“.
- **Mit Spielleitung:** Eine Person bedient das Handy und sieht die Lösungen sofort,
  die anderen raten. Die Leitung hakt mit „✓ Erraten“ ab.

Umschalten auf der Startseite bei „Modus“; die Wahl merkt sich das Gerät.

## Aufbau

| Datei | Inhalt |
|---|---|
| `index.html` | die ganze Seite: Anmeldung bei Spotify, Gerätewahl, Kategorien, Anspielen, Auflösen, Punkte |
| `lieder.js` | Kategorien und Lieder; hier wird ergänzt |

Kein Server, keine Datenbank. Punktestand, aufgedeckte Lösungen und die Spotify-Anmeldung
liegen nur im Browser des jeweiligen Geräts.

## Einrichten (einmalig)

1. Die Seite braucht eine feste Adresse mit `https://`.
2. Auf <https://developer.spotify.com/dashboard> eine App anlegen, als „Redirect URI“ die
   Adresse der Seite eintragen (die Seite zeigt sie beim ersten Öffnen an), „Web API“ ankreuzen.
3. Die „Client ID“ der App in `index.html` bei `CLIENT_ID` eintragen. Bleibt sie leer,
   fragt die Seite auf jedem Gerät einmal danach. Die Client-ID ist kein Geheimnis.
4. Sollen andere Spotify-Konten mitspielen dürfen: im Spotify-Dashboard unter
   „User Management“ eintragen (im Entwicklungsmodus nur wenige Konten).

## Ablauf einer Kategorie

Immer ein Lied im Fokus: anspielen, bei Bedarf Tipp 1 (wo das Wort steckt) und Tipp 2
(eine Umschreibung) aufdecken, auflösen, weiter zum nächsten. Über die Nummern oben
springt man zu einem bestimmten Lied.

## Lieder ergänzen

In `lieder.js` eine Kategorie mit sechs Liedern anhängen: `loesung`, `titel`, `interpret`,
`wo` („Titel“, „Band“, „Interpret“ oder „Songtext“, wird Tipp 1; ein eigener Satz geht auch,
z. B. „Gesucht ist der Film, in dem das Lied läuft“) und `tipp` (Umschreibung,
wird Tipp 2). Die Kategorien sollen um die Ecke gedacht sein: ein Thema, zu dem die
Lösungen erst über Bandnamen, Songtext oder Übersetzung passen, keine Schubladen wie
„Vornamen“. Die Seite sucht das Lied beim ersten Anspielen bei Spotify und merkt sich den
Treffer. Greift die Suche daneben, legt `uri: "spotify:track:…"` die Aufnahme fest (in
Spotify: Teilen → Songlink kopieren, die Zeichen nach `/track/`). `start: 45` lässt ein
Lied bei Sekunde 45 einsetzen. Werden Kategorien ersetzt oder umsortiert, `FASSUNG` oben
in der Datei hochzählen. Wird nur hinten angehängt, bleibt `FASSUNG` stehen.

Themen dürfen wiederkommen („Auf der Arche, zweite Fuhre“), Lieder nicht. Gemischt wird quer
durch: Hits der 80er und 90er, Neue Deutsche Welle, deutscher Rap, Schlager.

## Stand

2026-12-27: 33 Kategorien angehängt, jetzt 48 Kategorien mit 288 Liedern. Die neuen Lieder
sind noch nicht gegen das echte Spotify geprüft; findet die Suche eine falsche Aufnahme, `uri` setzen.

2026-12-26: gebaut und im unsichtbaren Browser mit nachgestelltem Spotify durchgespielt.
Noch nicht mit echtem Spotify-Konto getestet.

Online seit 2026-12-26 unter <https://valentinheyde.github.io/hoerprobe/> (GitHub Pages,
öffentliches Repo `valentinheyde/hoerprobe`). Jeder Push auf `main` veröffentlicht nach
etwa einer Minute den neuen Stand.
