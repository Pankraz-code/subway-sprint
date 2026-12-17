# Subway Sprint – Endless Runner

Ein eigenständiges Browser-Endless-Runner-Spiel im Stil eines U-Bahn-Surfers,
komplett in einer einzigen Datei (`index.html`) — kein Build, keine Abhängigkeiten.

# Japan Powder Ski – Tiefschnee-Abfahrt

Ein eigenständiges Browser-Skispiel: Abfahrt durch tiefen Pulverschnee in Japan,
komplett in einer einzigen Datei (`japan-powder-ski.html`) — kein Build, keine Abhängigkeiten.

## Spielen

`japan-powder-ski.html` im Browser öffnen (Doppelklick genügt).

## Steuerung (Japan Powder Ski)

| Aktion | Taste | Touch |
|---|---|---|
| Carven (lenken) | ← / → oder A / D | Wischen nach links / rechts |
| Anhockern (schneller) | ↑ / W | Wischen nach oben |
| Pflugbremse | ↓ / S | Wischen nach unten |
| Hocken (wendiger, weniger Tiefschnee-Bremsung) | C / Leertaste | Kurzer Tipp |
| Pause | P | – |
| Ton an/aus | M | 🔊-Button |

## Features (Japan Powder Ski)

- Pseudo-3D-Piste auf HTML5 Canvas mit Kurven und Gefälle, Pulverschnee-Bänken und Skispuren
- Parallax-Szenerie: Mount Fuji, Bergketten, Kirschblütenblätter, fallender Schnee
- Hindernisse (Sugi-Bäume, Felsen), Torii-Tore und Onigiri als Sammelobjekte
- Schneespritz-Partikel, WebAudio-Windgeräusch, Highscore via localStorage
- Deutsches UI, Game-Over- und Pausemenü

## Spielen (Subway Sprint)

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
