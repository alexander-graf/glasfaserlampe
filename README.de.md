<div align="center">

# Glasfaserlampe

**Eine Glasfaserlampe aus den 70ern für den Browser. Streich mit der Hand durch 2.600 leuchtende Fasern.**

[🇬🇧 English](README.md) · 🇩🇪 Deutsch

### [▶ Einschalten](https://glasfaserlampe.alexandergraf.de)

![Der Zeiger streicht durch die leuchtenden Fasern, die Farben wechseln](bilder/lampe.webp)

</div>

Sie steht auf einem Teak-Sideboard, dahinter die Tapete, die man erwartet. Die Fasern weichen dem Zeiger aus, schwingen zurück und beleuchten das Zimmer.

## Bedienung

| | Computer | Handy |
|---|---|---|
| Durch die Fasern streichen | Maus bewegen | ein Finger |
| Lampe drehen | ziehen oder `←` `→` | zwei Finger |
| Hineinpusten | in die Fasern klicken oder `P` | Fasern antippen |
| Ein- und ausschalten | auf den Fuß klicken oder `Leertaste` | Fuß antippen |

Die Tasten wirken, sobald die Lampe den Fokus hat (einmal anklicken).

Auf dem Bedienfeld:

- **Farbscheibe:** Ein Klick auf ein Feld wechselt die Folie, dazu gibt es vier fertige Sätze.
- **Motor** und **Zimmerlicht:** Tempo der Scheibe und Helligkeit im Raum.
- **Fuß:** orange, schwarz oder cremeweiß.
- **Brummen:** das Motorgeräusch, anfangs aus.
- **Nur Lampe** (`H`): blendet das Bedienfeld aus. Am Handy geht sie ins Vollbild, hoch oder quer.
- **Vollbild:** Vollbild am Computer.

![Dieselbe Lampe bei Zimmerlicht mit cremeweißem Fuß](bilder/zimmerlicht.jpg)

<img src="bilder/handy.jpg" width="300" alt="Vollbild am Handy: im Hochformat wachsen die Fasern höher">

## Selbst betreiben

Repository herunterladen oder klonen und [`index.html`](index.html) öffnen. Kein Build, keine Abhängigkeiten, kein Netz nötig. Der Browser muss WebGL 2 können.

Die Einstellungen bleiben im Browser (`localStorage`). Die Seite verschickt nichts.

## So funktioniert sie

- **Die Farben entstehen wie im Original.** Dort dreht ein Motor eine Scheibe mit Farbfolien zwischen Birne und Faserbündel. Auch hier bekommt jede Faser die Farbe der Stelle, über der sie sitzt. Deshalb laufen die Farben in Wellen durch die Lampe.
- **Jede Faser ist eine quadratische Bézierkurve** mit einer gedämpften Feder an der Spitze. Die Federn rechnet JavaScript, gebogen wird im Vertex-Shader, gezeichnet per Instancing.
- **Das Zimmer ist ein einziger Fragment-Shader.** Tapete und Teak werden pro Pixel berechnet und von vier Lichtern beleuchtet, die ihre Farbe von der Scheibe nehmen.
- Reines WebGL 2 und WebAudio. Neben der Seite gibt es nur zwei Schriftdateien.

Läuft es ruckelig? In `index.html` die Faserzahl `N` senken. Touch-Geräte bekommen 1.500.

Getestet in Chrome unter Linux und auf einem Galaxy S20 (60 Bilder/s, hoch und quer). Auf dem iPhone ungetestet.

## Lizenz

[MIT](LICENSE) © 2027 Alexander Graf

Die Schriften [Jost](fonts/OFL-jost.txt) und [Righteous](fonts/OFL-righteous.txt) stehen unter der SIL Open Font License.
