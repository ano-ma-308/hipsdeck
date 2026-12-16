# HiPSDeck

**Multi-wavelength astronomical sky & FITS/ASDF workstation in a single self-contained HTML file.**

**Live App:** [hipsdeck.netlify.app](https://netlify.app)

HiPSDeck extends [Aladin Lite](https://unistra.fr) with live multi-survey blending, client-side FITS/ASDF image and 3D spectral cube exploration, real-time transient alerts, Virtual Observatory SAMP messaging, and an interactive sky chart & planetary globe mode—with zero build steps or server dependencies.

---

## Key Features

### Multi-Wavelength Imaging & Blending
* **Live Layer Stack:** Stack any number of HiPS surveys across X-ray, UV, Optical, Infrared, and Radio with live **Normal**, **Add**, **Screen**, and **Multiply** GPU blending—plus 12 additional composite blend modes on render.
* **Custom Colour & Tone Curves:** Assign built-in false-color palettes, build custom multi-stop colour gradients, and apply per-layer or final-image tone curves.
* **Visual Comparison Tools:** Interactive **Magic Lens (`M`)** with 1×–8× magnification, **Split Wipe (`W`)**, and **Blink Comparator (`B`)**.
* **Preset Layer Stacks:** One-click multi-band showcase composites ready out of the box.
* **High-Resolution Tiled Export:** Render and export stitched views up to **16K (15,360 px)** as PNG, JPEG, WebP, 8-bit TIFF, or 3-plane RGB / greyscale FITS.

### FITS, ASDF & 3D Spectral Cubes
* **Client-Side FITS / Roman ASDF Loader:** Drag and drop `.fits` or `.asdf` files (8 to 64-bit, float, gzip, multi-extension) with automatic WCS alignment across 11 sky projections—plus a built-in **FITS Header Viewer**.
* **3D Spectral Cube Explorer:** Interactive voxel viewer, XY / PV cuts, continuum-subtracted **Moment 0 / 1 / 2** maps, emission-line rest presets (`Hα`, `[O III]`, `CO`, `H I 21 cm`), and 1D aperture spectrum scrubbing.
* **Archive Cutouts & Footprints:** Query **MAST** footprints (JWST, HST, Roman, Chandra, GALEX, TESS, Spitzer) and download real-pixel FITS cutouts via **CDS HiPS2FITS**.

### Virtual Observatory, Transients & Desktop Bridge
* **Live Transient Alerts:** Plot real-time ZTF alerts directly from **Fink** and **ALeRCE**.
* **Catalogs & Solar System:** Query **SIMBAD** objects, filter **VizieR** tables in view, track **SkyBoT** asteroids/comets, and plot **CelesTrak** satellites.
* **SAMP Bridge Support:** Send and receive FITS images, tables, and sky coordinates with desktop tools like **DS9**, **TOPCAT**, **CARTA**, and **Aladin Desktop**.
* **Astrophotography Framing & Mosaic Planner:** Overlay rotatable camera/telescope FOVs and multi-panel mosaics on the sky.

### Sky Chart, Planetary Mode & Sonification
* **Sky Chart Mode:** Real-time horizon view with time scrubbing, twilight tinting, Galilean moons, and phone compass/gyro pointing.
* **Planetary Maps Mode:** Switch from the celestial sphere to maps of the Moon, Mars, Mercury, Venus, Jupiter, and more.
* **Sky Sonification:** Sweep across the viewport to turn multi-wavelength brightness and colour into browser-synthesized audio.
* **13 Interface Themes & Command Palette:** Press `Ctrl+K` or `/` to jump anywhere, and `?` for the full keyboard shortcut cheat sheet.

---

## Running Locally

No `npm`, bundler, or local server is required for basic browsing:
1. Download `index.html` from the [latest release](https://github.com/ano-ma-308/hipsdeck/releases).
2. Open it directly in any modern browser. *(Note: Some external HTTPS/HTTP archive mirrors or mobile compass APIs work best when served over HTTPS or `localhost`.)*

---

## Credits & Licences

* **Viewer:** [Aladin Lite](https://aladin.cds.unistra.fr) by CDS Strasbourg (`LGPL-3.0-or-later`).
* **Ephemerides:** [Astronomy Engine](https://github.com/cosinekitty/astronomy)a by Don Cross (`MIT`).
* **Constellations:** [d3-celestial](https://github.com/ofrohn/d3-celestial) (`BSD-3-Clause`).
* **Planetary Textures:** Cropped surface maps via [Stellarium](https://stellarium.org) (USGS/Clementine, NASA MESSENGER, NASA JPL/David Seal, James Hastings-Trew, Björn Jónsson).
* **Data & Archive Services:** CDS (SIMBAD, VizieR, HiPS2FITS), STScI MAST, IMCCE SkyBoT, CelesTrak, Fink, and ALeRCE.

