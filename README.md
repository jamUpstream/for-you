# For You

An interactive, single-file ASCII-art tulip bouquet made as a small digital gift. Open it, watch the bouquet grow and bloom, then swipe or drag to turn it.

## Features

- Animated bouquet assembled from text characters on a Canvas 2D surface
- 15 colorful tulip heads, leaves, wrapping paper, and a bow
- Generated melody with mute control
- Touch, pointer, and keyboard interaction
- Replay button, reduced-motion support, and automatic performance scaling
- Built-in browser tests
- No dependencies, build step, or network connection required

## Run it

Open [`bouquet.html`](bouquet.html) directly in a modern browser, then tap the cover to begin.

For a local web server, run one of these from the project folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000/bouquet.html>.

## Test it

Open:

```text
bouquet.html?test
```

The page runs its built-in renderer, geometry, animation, and music checks and reports the results in the browser.

## Customize the message

Edit the configuration near the top of `bouquet.html`:

```js
const TITLE = 'For you,', NAME = 'Cherry Lyn';
const MESSAGE = "No special reason. I just wanted you to have flowers that won't wilt.";
```

You can also change the tap text, swipe hint, seed, animation tilt, duration, and rendering density there.

## Project files

- `bouquet.html` - the complete application
- `CHANGELOG.md` - dated development history
- `HANDOFF.md` - current status, known issues, and follow-up notes

## Compatibility notes

The project uses standard HTML, CSS, Canvas 2D, Pointer Events, and Web Audio APIs. It is designed for modern desktop and mobile browsers. Real-phone performance, iOS Safari, Android Chrome, and in-app file previews still need device-specific verification.

## License

No license has been specified yet.
