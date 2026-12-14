# UMBA, Rashad Umbayev version

A redesign of the [UMBA](https://en.umba-official.kr/) online store, built by Rashad Umbayev.

One static page, no build step: open `index.html` in a browser, or serve the folder with any static host.

## What's on the page

- **Hero carousel**: full-screen campaign photos that change every few seconds; swipe or use the arrows.
- **Arrival**: one line that inks in word by word as you scroll.
- **Shop**: all eight pieces with All / Outer / Top / Bottom filters. Each opens a panel with colourways, price and a restock list.
- **Material**: a loupe (×2 / ×3 / ×5) over the full lookbook photos; tap to use it on a phone.
- **Fitting**: the lookbook model changes into the chosen piece with a scan-line transition (WebGL).
- **Spaces**: a pinned horizontal walk through the brand's rooms.
- Restock forms are previews only: nothing is sent anywhere.

## Run locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Tech

Plain HTML, CSS and JavaScript in `index.html`. External: [Lenis](https://github.com/darkroomengineering/lenis) for smooth scrolling (jsDelivr) and the Archivo font (Google Fonts). Model cutouts in `img/*.webp` were made with background removal from UMBA's product photos.

## Credits

All photography, product names and the UMBA wordmark belong to UMBA. This repository is a design proposal, not the official store.
