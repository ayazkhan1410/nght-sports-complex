# Nght Sports Complex

A single-page 3D website for a floodlit cricket ground, built with [Three.js](https://threejs.org).

![Home view of the floodlit ground](screenshots/home.jpg)

## Features

- 3D ground with mown turf, pitch, stands, crowd, pavilion, scoreboard and city skyline
- Animated players, with a "Bowl a ball" button and a wicket counter
- Floodlights that switch on one by one, with shadows and glow
- Camera that moves around the ground as you scroll
- Phone layout and reduced-motion support

| Bowling | Practice nets |
| --- | --- |
| ![Stumps flying after a ball is bowled](screenshots/wicket.jpg) | ![Practice nets](screenshots/nets.jpg) |

## Run it

No build step. Serve the folder and open http://localhost:8000:

```bash
python3 -m http.server 8000
```

An internet connection is needed: Three.js and the fonts load from a CDN.

## Before going live

Phone, address and opening hours in `index.html` are placeholders, and there is no online booking yet.
