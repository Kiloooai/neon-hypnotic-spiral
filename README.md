# Neon Hypnotic Spiral

A mesmerizing radial pattern generator with rotating spiral arms, interactive ripple distortions, and cycling neon glow. Click or drag to create expanding rings that warp the spiral — a hypnotic visual toy.

**Live:** https://kiloooai.github.io/neon-hypnotic-spiral

## Features

- **Rotating spiral arms** — Multiple arms twist inward/outward creating hypnotic patterns
- **Interactive ripples** — Click or drag to spawn expanding distortion waves
- **Neon glow** — Color-cycling HSL hues with shadow blur for glow effect
- **Real-time tweaking** — Adjust arms count, twist, tightness, line width, color speed, rotation speed
- **Infinite variation** — Every combination produces a unique hypnotic mandala

## Controls

| Parameter | Effect |
|-----------|--------|
| **Arms** | Number of spiral arms (2–32) |
| **Twist** | Angle of spiral winding (0–20π) |
| **Tightness** | Radial density of spiral coils |
| **Line Width** | Stroke thickness |
| **Color Speed** | Hue-shift rate |
| **Rotation Speed** | Spin direction/speed (-1..+1) |

- **Click/drag** — Creates expanding ripple rings that locally distort the spiral
- **Pause** — Freeze animation
- **Clear Ripples** — Remove all active distortions

## Technical

- Canvas 2D rendering with `HSLA` color space
- Each arm is a parametric spiral: `r = t * maxR, θ = armOffset + rotation + t * twist`
- Ripple distortion: waves from each click push vertices radially outward
- Frame-rate independent via `timestamp` delta

## Running

Open `index.html` directly, or serve:

```bash
npx serve .
```

MIT License.
