# Subway Sprint – Endless Runner

Ein eigenständiges Browser-Endless-Runner-Spiel im Stil eines U-Bahn-Surfers,
komplett in einer einzigen Datei (`index.html`) — kein Build, keine Abhängigkeiten.

## Spielen

`index.html` im Browser öffnen (Doppelklick genügt) oder z. B. mit
`python3 -m http.server` ausliefern.

## Steuerung

| Aktion | Taste | Touch |
|---|---|---|
| Spur wechseln | ← / → oder A / D | Wischen nach links / rechts |
| Springen | ↑ / W / Leertaste | Wischen nach oben oder Tippen |
| Rollen | ↓ / S | Wischen nach unten |
| Pause | P | – |
| Ton an/aus | M | 🔊-Button |

## Features

- Pseudo-3D-Perspektiv-Rendering auf HTML5 Canvas (Züge, Hürden, Schilder, Gebäude-Parallax)
- Zunehmende Geschwindigkeit, Münzen, Schilde (Schutz für einen Treffer)
- Soundeffekte via WebAudio, Highscore via localStorage
- Deutsches UI, Game-Over- und Pausemenü
