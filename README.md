# HiPSDeck

**Multi-wavelength astronomical sky, planetary & 3D spectral cube workstation in a single self-contained HTML file.**

**Live App:** [hipsdeck.netlify.app](https://hipsdeck.netlify.app)

HiPSDeck extends [Aladin Lite](https://aladin.cds.unistra.fr) into a full browser-based virtual observatory—combining a live multi-mode compositor, client-side FITS/ASDF image and volumetric 3D spectral cube analysis, ESO/MAST archive cutouts, multi-catalog X-Match, 3D planetary DEM globe/terrain export, and an interactive sky chart with zero build steps or backend servers.

---

## Key Features

### Multi-Wavelength Imaging & Live Compositor
* **Live GPU & Refresh-Rate Compositor:** Stack HiPS surveys across X-ray, UV, Optical, Infrared, and Radio with native **Normal**, **Add**, **Screen**, and **Multiply** blending—plus a configurable refresh-rate live compositor supporting **21 blend modes** (`Subtract`, `Divide`, `Average`, `Linear burn`, `Absolute difference`, `Overlay`, `Color Dodge`, `Color`, `Luminosity`, and more).
* **Custom Colour & Tone Curves:** Apply built-in false-color palettes, custom multi-stop colour gradients, per-layer or master tone curves, auto-levels, and auto-RGB channel assignment.
* **Visual Comparison Tools:** Interactive **Magic Lens (`M`)** with 1×–8× magnification, **Split Wipe (`W`)**, and **Blink Comparator (`B`)**.
* **High-Resolution Tiled Export:** Render and export stitched views up to **16K (15,360 px)** as PNG, JPEG, WebP, 8-bit TIFF, or 3-plane RGB / greyscale FITS.

### FITS, ASDF & Volumetric 3D Spectral Cube Explorer
* **Client-Side FITS / Roman ASDF Loader:** Drag and drop `.fits` or `.asdf` files (8 to 64-bit, float, gzip, multi-extension) with automatic WCS alignment across 11 sky projections and a built-in **FITS Header Viewer**.
* **Volumetric 3D Spectral Cube Explorer:** Explore 3D datacubes across multiple rendering modes (**Voxels**, **Smooth**, **Polymesh**, **Slab / XY / PV cuts**) up to 4M voxels with live **Iso-cut** thresholding, continuum-subtracted **Moment 0 / 1 / 2** maps, emission-line rest presets (`Hα`, `[O III]`, `CO`, `H I 21 cm`), and 1D aperture spectrum scrubbing.
* **Observatory Archives & Cutouts:** Fetch **ESO Science Archive** FITS images and MUSE/ALMA 3D cube cutouts, **MAST** footprints and FITS frames (JWST, HST, Roman, Chandra, GALEX, TESS), and real-pixel **CDS HiPS2FITS** cutouts.

### Catalogs, Multi-Catalog X-Match & Virtual Observatory
* **Multi-Catalog X-Match:** Cross-match plotted sources across **Gaia (DR4/DR3)**, **SIMBAD**, **NED**, and **any VizieR catalogue** within a custom arcsecond radius.
* **Live Transients & Solar System:** Plot real-time ZTF alerts via **Fink** and **ALeRCE**, track **SkyBoT** asteroids/comets, and overlay **CelesTrak** satellites.
* **VO Registry, PADC & SAMP Bridge:** Discover external surveys via the **VO Registry** and **PADC**, and exchange FITS images, tables, and coordinates with **DS9**, **TOPCAT**, **CARTA**, and **Aladin Desktop** over **SAMP**.

### 3D Planetary Globe, Terrain Extruder & Sky Chart
* **3D Planetary DEM & Model Export:** Extrude Moon, Mars, Mercury, Venus, and custom heightmaps/DEMs into a 3D globe or zoomed terrain patch with Middle-Mouse-Button (MMB) orbit controls, **USGS planetary nomenclature**, real-scale crater/distance measurement, and **3D model export (`.OBJ` / `.GLB`)**.
* **Sky Chart & Sonification:** Real-time horizon planetarium with Milky Way overlay, time scrubbing, Galilean moons, mobile gyro/compass pointing, and multi-wavelength **Sky Sonification**.
* **13 Themes & Command Palette:** Press `Ctrl+K` or `/` to jump anywhere, and `?` for the full keyboard shortcut cheat sheet.

---

## Running Locally

No `npm`, bundler, or local server is required:
1. Download `index.html` from the [latest release](https://github.com/ano-ma-308/hipsdeck/releases/tag/decent-sized).
2. Open it directly in any modern browser. *(Some external archive endpoints or mobile compass APIs work best when served over HTTPS or `localhost`.)*

---

## Credits & Licences

* **Viewer:** [Aladin Lite](https://aladin.cds.unistra.fr) by CDS Strasbourg (`LGPL-3.0-or-later`).
* **Ephemerides:** [Astronomy Engine](https://github.com/cosinekitty/astronomy) by Don Cross (`MIT`).
* **Constellations & Milky Way:** [d3-celestial](https://github.com/ofrohn/d3-celestial) (`BSD-3-Clause`).
* **Planetary Textures & Nomenclature:** Cropped surface maps via [Stellarium](https://stellarium.org) and nomenclature via the [USGS Gazetteer of Planetary Nomenclature](https://usgs.gov).
* **Archive & VO Services:** CDS (SIMBAD, VizieR, HiPS2FITS), ESO Science Archive, STScI MAST, NASA/IPAC NED, IMCCE SkyBoT, CelesTrak, Fink, and ALeRCE.
