# saarimali11.github.io

My personal site: **[saarimali11.github.io](https://saarimali11.github.io)**

It's where my security projects, my drawings and the rest of my life outside code all live in one place.
No templates or site builders. It's one hand-written HTML page.

## What's on it

- **A 3D portrait that turns to dust.** The intro is my head rebuilt as thousands of particles with three.js.
  The points come from photos of me (front, side and back), stored in `head.txt`. As you scroll, the particles
  break away and drift off, coloured by a custom shader.
- **Projects.** What I'm building, with a link to the code for each one that's public.
- **Coming next.** A preview of Honeypot Live: a live attack map and a "Malwaredex" entry for captured malware,
  both drawn in SVG by code.
- **Off the clock.** A moodboard you can drag around: photos, my cologne shelf and my own cybersigil drawings,
  which are scanned from my sketchbook and used as ornaments across the whole site.

## How it's built

- Plain HTML, CSS and JavaScript in `index.html`, with three.js from a CDN for the 3D head
- The particle head is a point cloud packed into base64 (`head.txt`) and animated on the GPU in a shader
- Images are WebP to keep the page light
- Hosted on GitHub Pages

```
index.html       the whole site
head.txt         3D head point cloud
ink/             scans of my drawings
*.webp           photos
```

## Run it locally

The page loads `head.txt` with `fetch`, so open it through a local server rather than double-clicking the file:

```bash
python3 -m http.server
# then open http://localhost:8000
```
