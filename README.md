<div align="center">

# Glasfaserlampe

**A 1970s fiber optic lamp for your browser. Run your hand through 2,600 glowing fibers.**

🇬🇧 English · [🇩🇪 Deutsch](README.de.md)

### [▶ Switch it on](https://glasfaserlampe.alexandergraf.de)

![A pointer brushes through the glowing fibers while the colors change](bilder/lampe.webp)

</div>

It stands on a teak sideboard in front of the wallpaper you would expect. The fibers bend away from your pointer, swing back and light up the room around them. The labels are in German; you'll manage.

## What you can do

| | Computer | Phone |
|---|---|---|
| Stroke the fibers | move the mouse | one finger |
| Turn the lamp | drag, or `←` `→` | two fingers |
| Blow into it | click the fibers, or `P` | tap the fibers |
| Switch it on and off | click the base, or `Space` | tap the base |

The keys work once the lamp has focus (click it first).

On the panel:

- **Color wheel:** click a segment to swap its filter, or pick one of four sets.
- **Motor** and **Zimmerlicht:** wheel speed and room light.
- **Fuß:** base in orange, black or cream.
- **Brummen:** the hum of the motor, off by default.
- **Nur Lampe** (`H`): hides the panel. On a phone it goes full screen, upright or sideways.
- **Vollbild:** full screen on a computer.

![The same lamp with the room light on and a cream base](bilder/zimmerlicht.jpg)

<img src="bilder/handy.jpg" width="300" alt="Full screen on a phone: in portrait the fibers grow taller">

## Run it yourself

Download or clone the repository and open [`index.html`](index.html). No build step, no dependencies, no network needed. You need a browser with WebGL 2.

Your settings stay in your browser (`localStorage`). The page sends nothing anywhere.

## How it works

- **The colors work like the real thing.** In the original, a motor turns a wheel of colored filters between the bulb and the fiber bundle. Here, too, each fiber gets its color from the spot on the wheel it sits above, which is why the colors sweep through the lamp in waves.
- **Each fiber is a quadratic Bézier curve** with a damped spring at its tip. The springs run in JavaScript, the curves are bent in the vertex shader and drawn as instances.
- **The room is a single fragment shader.** Wallpaper and teak are computed per pixel and lit by four lights that take their colors from the wheel.
- Plain WebGL 2 and WebAudio. The only files besides the page are two fonts.

Too slow on your machine? Lower `N`, the number of fibers, in `index.html`. Touch devices get 1,500.

Tested in Chrome on Linux and on a Galaxy S20 (60 fps, portrait and landscape). Not tested on iPhone.

## License

[MIT](LICENSE) © 2027 Alexander Graf

The fonts [Jost](fonts/OFL-jost.txt) and [Righteous](fonts/OFL-righteous.txt) are under the SIL Open Font License.
