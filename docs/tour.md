# The 360° tour

Maintenance notes for `public/tour/`. It replaced the earlier parallax photo tour on 2026-12-11.

## Files

```
public/tour/index.html            the whole viewer: markup, CSS and JS in one file
public/tour/vendor/three.min.js   three.js r128, self-hosted (no third-party request)
public/tour/pano/<space>_prev.webp  1024 x 512 preview, shown almost at once (25-80 KB)
public/tour/pano/<space>_mob.webp   4096 x 2048, phones, tablets, data saver, no graphics card
public/tour/pano/<space>_full.webp  6400 x 3200, computers
```

Spaces: `garden` (Pool garden), `lounge` (Main lounge), `snug` (Small lounge).

## Where the panoramas come from

They are built from the villa's photos in the second-brain repo, `tools/tour360/`. To refresh them after a fix:

```bash
python -I -X utf8 export_site.py <path to this repo>/public/tour/pano
```

Then update the `?v=` hashes in the `SPACES` list of `index.html` (first 8 characters of each file's
SHA-1), so browsers fetch the new files instead of their cached copies:

```bash
cd public/tour && for f in pano/*.webp vendor/three.min.js; do echo "$f $(sha1sum "$f" | cut -c1-8)"; done
```

## How it works

- The panorama is the three.js scene background, so three.js turns it into a cube. Looking straight up or
  down stays sharp, with no pinched poles.
- Only the space being viewed is downloaded: first the preview, then the sharp file. When the page is idle,
  the other previews are fetched too, so switching spaces shows something at once.
- Phones keep one panorama in GPU memory at a time.
- Frames are drawn only while the view moves, so an idle tour costs no battery.
- Drag turns the view, pinch or scroll zooms, a quick release glides, and the arrow keys and `+` / `-` work
  too. Reduced-motion users get no glide.
- Without WebGL, the page shows the sharp phone panorama as a still photo, so it is never blank.

## Embedding

On Vercel, `/tour` is served straight from `public/tour/index.html`, because a static directory index wins over
the SPA rewrite. In `vite dev` and `vite preview`, the React route
([src/pages/TourPage.jsx](../src/pages/TourPage.jsx)) frames it instead. **All asset URLs in the page are
absolute (`/tour/...`)** so both work. A relative `pano/...` resolves to `/pano/...` when the address is
`/tour` with no trailing slash, and the tour goes blank on the live site (this happened on 2026-12-11).

The **Villa Andaluz** (back) and **Enquire** buttons `postMessage({ source: 'villa-tour', type: 'exit' | 'enquire' })`
when framed. Opened directly, as on Vercel, they are plain links to `/` and `/#contact`. `?space=lounge&lon=120`
opens a given space and direction.

## Caching

`vercel.json` serves `/tour/pano/*` and `/tour/vendor/*` with a one-year immutable cache. This is safe only
because every URL carries a `?v=` content hash, so keep the hashes up to date.
