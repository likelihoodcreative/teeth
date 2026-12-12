# Scan viewer

A 3D viewer for intraoral dental scans that runs entirely in your browser. Drop an exocad export zip (or loose `.ply` / `.stl` / `.png` files) onto the page and it renders the upper and lower jaw in full colour. Files are read locally and never uploaded.

**Live:** https://likelihoodcreative.github.io/teeth/

## Features

- Textured PLY scans (per-face UVs + PNG texture), plain PLY and STL
- Trackball rotation plus a rotate ball in the corner for orientation
- Front, side and single-arch views; layer toggles for upper, lower and bite scans
- Jaw hinge: swing the lower jaw open around an adjustable axis behind the back teeth
- Chatter mode: the jaw follows your microphone in real time, or a looping voice recording
- Case details (date, tray, planned restorations) read from the `.dentalProject` file
- English and Spanish interface
- Loads an example scan from `demo/` when hosted; drop your own zip to replace it

## Example files

`demo/manifest.json` lists what loads by default: `scan` (meshes, textures, project file), `bytes` (total, for the progress bar) and optionally `audio` / `audioTitle` for the example speech. Textures in `demo/` are 4096 px JPEGs converted from the exocad PNGs to keep the page light.

## Notes

- Live mic needs a secure page (this GitHub Pages site, or the file opened locally in Chrome).
- Coordinates follow exocad's export frame (front teeth towards −Y, upper jaw towards +Z).

Built with [three.js](https://threejs.org) and [JSZip](https://stuk.github.io/jszip/). By [@mxwlsn](https://instagram.com/mxwlsn).
