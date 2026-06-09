# Cosine Graph Applet

An interactive applet that displays a cosine graph with real-time controls.

## Features

- 🎛️ **Amplitude** — Adjust the height of the wave (0.1 to 5)
- 📊 **Frequency** — Change how many cycles appear (0.1 to 3)
- 🔄 **Phase** — Shift the graph left/right (0 to 2π)
- ✨ **Animation** — Toggle phase travel for a smooth wave animation
- 🔤 **Live Equation** — See the current equation update in real time

## Usage

Just open `index.html` in any modern browser. No dependencies, no build step. That's it!

## Controls

| Control       | Range  | Description                  |
|---------------|--------|------------------------------|
| Amplitude     | 0.1–5  | Maximum value of the wave    |
| Frequency     | 0.1–3  | Number of cycles per period  |
| Phase         | 0–2π   | Horizontal shift             |

## Equation

The displayed equation follows the form:

```
y = A · cos(fθ + φ)
```

where **A** is amplitude, **f** is frequency, and **φ** is phase shift.
