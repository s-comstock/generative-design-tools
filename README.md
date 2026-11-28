# Generative Design Tools

Small browser-based tools for generating patterns, textures and effects that stay consistent and on brand. Adjust the controls to get endless variations, then export the result.

**Live site:** https://s-comstock.github.io/Generative-design-tools/

![Pattern Field sample output](pattern-field/preview.jpg)

## Tools

| Tool | What it does | Path |
| --- | --- | --- |
| **Pattern Field** | Glyph, halftone and dither pattern generator with a seeded noise field or an uploaded image as the source | [`/pattern-field/`](pattern-field/) |

## Pattern Field

A live pattern generator rendered in WebGL, so every slider updates instantly.

**Source**
- **Generated:** seeded noise with warp, stretch, angle, slices (offset bands), contrast, brightness, terrace and invert. The same seed always gives the same pattern.
- **Image:** upload, drag onto the page, or paste an image. The pattern loosely follows it. *Likeness* blends between pure noise and a faithful trace, *Softness* blurs the image, *Distort* bends it with the noise field, and *Cover/Contain*, *Zoom*, *Pan* and *Auto levels* control framing and tone.

**Effect**
- **Glyph:** cell grids built from character sets (Signal, Hatch, Grid, Type, Blocks, or your own custom characters).
- **Halftone:** square, circle or diamond marks that grow with tone.
- **Dither:** Bayer 8, Bayer 4 or noise dithering with 2 to 6 tones.

**Color:** mono (background plus ink) or a gradient map with draggable, editable color stops. Palette presets included.

**Also:** film grain, animation playback, canvas ratios (16:9, 1:1, 4:5, 4:3, 9:16), eight built-in looks, and saved presets.

**Export:** PNG at 1080, 2160 or 4096 on the long side, and a 6 second video (MP4 or WebM depending on the browser). Presets can be exported and imported as JSON.

**Shortcuts:** `R` remix settings, `S` new seed, `Space` play or pause.

**Notes**
- Needs a browser with WebGL2 (current Chrome, Safari, Firefox or Edge).
- Everything runs locally. Uploaded images are never sent anywhere.
- Saved presets and the last-used settings live in your browser's local storage for the site, so they don't carry between browsers or devices. Use Export JSON to move them.
- Uploaded images are downscaled to 2048 px on the long side for sampling.

## Run locally

Open `pattern-field/index.html` directly in a browser. To serve everything on `localhost` instead:

```bash
python3 -m http.server
# then open http://localhost:8000
```

## Publish with GitHub Pages

1. Make sure the repository is public (required for Pages on a free GitHub account).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose your branch (usually `main`) and the `/ (root)` folder, then save.

The site appears at `https://<username>.github.io/<repository>/` after a minute or two. No build step or config file is needed.

## Add a tool

1. Create a folder with a self-contained `index.html`, for example `my-tool/index.html`.
2. Optionally add a 1200×630 `preview.jpg` in the same folder.
3. In the root `index.html`, copy the existing card and update its `href`, image, title, description and tags.
4. Commit and push. Pages redeploys automatically.

If a tool saves anything to `localStorage`, prefix its keys (Pattern Field uses `pf-`) so tools sharing the same site don't overwrite each other.

## Structure

```
.
├── index.html            landing page listing the tools
├── README.md
└── pattern-field/
    ├── index.html        the tool (single self-contained file)
    └── preview.jpg       preview image used by the landing page
```
