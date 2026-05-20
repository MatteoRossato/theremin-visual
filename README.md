# 🎵 Visual Theremin

A browser-based musical instrument controlled entirely by hand gestures — no clicks, no touch. Float your hand in front of the webcam and make music with light.

**[▶ Live Demo](https://your-username.github.io/visual-theremin)**

![Visual Theremin screenshot](screenshot.png)

---

## How it works

The browser captures the webcam feed and passes it to **MediaPipe Hands**, which returns 21 3D landmarks of the hand in real time. Three continuous values are extracted:

| Gesture | Parameter | Effect |
|---|---|---|
| Hand X position | Frequency | Left = low, right = high (quantized to A minor pentatonic) |
| Hand Y position | Volume | Up = loud, down = silence |
| Thumb ↔ pinky spread | Chorus depth | Open hand = rich tremolo, closed fist = pure tone |

### Why pentatonic?
Instead of a continuous chromatic scale (which makes it easy to play "wrong" notes), the X axis snaps to the A minor pentatonic scale. Every position sounds musical — no musical experience needed.

---

## Audio chain

Built with **Tone.js** on top of the Web Audio API:

```
Sine oscillator → Chorus → Long reverb → Master volume
```

The reverb is aesthetically essential: it smooths out abrupt hand movements and gives that characteristic "sound suspended in air" feeling. A 300ms volume fade-out prevents clicks when the hand leaves the frame.

Frequency and volume changes are scheduled with `Tone.now()` to avoid audio artifacts between frames.

---

## Visuals

Three layers composited on a single Canvas 2D:

1. **Motion blur** — each frame draws a semi-transparent black rectangle instead of clearing. Previous frames slowly "evaporate". One line of code, huge effect.
2. **Particle nebula** — ~12 particles per frame burst from the hand center with random velocity and soft gravity. Each particle fades and shrinks over ~60 frames. Color maps frequency: deep blue for low notes → violet → warm orange for high notes.
3. **Pulsing ring** — a circle centered on the hand whose radius is driven by the real-time amplitude from an `AnalyserNode`. It pulses in sync with the actual sound volume.

The hand skeleton (21 landmarks, 21 bone connections) is also drawn each frame at low opacity.

---

## Stack

| What | Library | Why |
|---|---|---|
| Hand tracking | [MediaPipe Hands JS](https://google.github.io/mediapipe/solutions/hands) | Runs in-browser, no server |
| Synth | [Tone.js](https://tonejs.github.io/) | Clean Web Audio API abstraction, handles scheduling |
| Visuals | Native Canvas 2D | Sufficient, zero dependencies |
| UI | Plain HTML/CSS | No framework needed |

Everything runs client-side. Deploys as a **single HTML file** on GitHub Pages — zero backend, zero costs.

---

## Getting started

### Option 1 — GitHub Pages (recommended)

1. Fork this repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your theremin is live at `https://your-username.github.io/visual-theremin`

### Option 2 — Local

```bash
git clone https://github.com/your-username/visual-theremin.git
cd visual-theremin

# You need a local server — browsers block webcam on file://
npx serve .
# then open http://localhost:3000
```

> ⚠️ **Important:** webcam access requires either `localhost` or an `https://` origin. Opening the HTML file directly (`file://`) will not work.

---

## Browser support

| Browser | Status |
|---|---|
| Chrome 90+ | ✅ Full support |
| Edge 90+ | ✅ Full support |
| Firefox | ⚠️ MediaPipe may have issues |
| Safari | ⚠️ Web Audio constraints |
| Mobile | ⚠️ Not optimized |

Chrome is strongly recommended.

---

## Project structure

```
visual-theremin/
├── index.html        # The entire app — one file
└── README.md         # This file
```

---

## UX details worth noting

- **Cold start screen** — an animated SVG hand floats with the text "bring your hand in front of the camera". It disappears the moment MediaPipe detects the first hand.
- **Fade-out on hand exit** — when the hand leaves the frame, volume ramps to silence over 300ms instead of cutting abruptly.
- **HUD bars** — three thin vertical bars show real-time tone, volume, and chorus levels at the bottom of the screen.
- **Note name display** — the current musical note (e.g. `E4`, `A3`) is shown at the top, colored by frequency.

---

## License

MIT — do whatever you want with it.

---

*Inspired by Léon Theremin's original instrument (1920), where sound is produced by the proximity of the player's hands to two antennas — without any physical contact.*
