# Villa Andaluz · landing page

Single-page React site for the villa at Cabo Negro, Tétouan.

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # static output in dist/
npm run preview  # serve the build
```

## Where things live

| What | File |
|---|---|
| All copy, figures, rules, contact details | [src/data/villa.js](src/data/villa.js) |
| Photo list, captions and section grouping | [src/data/photos.js](src/data/photos.js) |
| Colours, type scale, spacing | the `:root` block in [src/styles.css](src/styles.css) |
| Page section order | [src/pages/Home.jsx](src/pages/Home.jsx) |
| The 360° tour — spaces, panoramas | the `SPACES` list in [public/tour/index.html](public/tour/index.html) |

Photos are imported from the top-level `assets/` folder — Vite hashes and copies
them at build time, so `assets/` stays the single source of truth. To swap a
photo, drop the new file in and change the one import in `photos.js`.

## Before going live

- **Contact details** in `villa.js` (`contact.phone`, `contact.email`) are
  placeholders.
- **The enquiry form** in [src/components/Enquire.jsx](src/components/Enquire.jsx)
  has no backend — it shows a thank-you and stops there. Point `handleSubmit`
  at Formspree, Resend, a WhatsApp deep link, or your own endpoint.
- **Bedroom breakdown**: the listing only specifies bedrooms 3, 4 and 5. Rooms 1
  and 2 are listed as one king bed each, which is what makes the total come to
  the ten beds the listing advertises — confirm and correct in `villa.js` if
  they differ.

## The interactive tour

`/tour` is a 360° tour of three spaces: the pool garden, the main lounge and
the small lounge. Drag to look around, and pinch or scroll to zoom. It lives in
[public/tour/](public/tour/) as one file, self-hosted three.js and WebP
panoramas, so Vite copies it verbatim and the build never touches it.

- `/tour` frames it via [src/pages/TourPage.jsx](src/pages/TourPage.jsx), which
  keeps the panoramas off the landing page. Only the space being viewed loads:
  a 25-80 KB preview first, then the sharp file. That file is 0.5-1.5 MB on
  phones and 1.3-3.8 MB on computers.
- The band that leads into it is
  [src/components/TourBand.jsx](src/components/TourBand.jsx); its copy is
  `villa.tour` in `villa.js`.
- The tour's **Villa Andaluz** (back) and **Enquire** buttons `postMessage` up to
  the React app rather than navigating the frame. Opened as a standalone file,
  they fall back to plain links.
- To refresh the panoramas and their cache hashes, see [docs/tour.md](docs/tour.md).

## Notes

- The hero crossfades between the day and night exterior shots every 7s, with a
  by day / by night toggle. Change the pair in `heroSlides` in `photos.js`.
- The map is Google's keyless `output=embed` iframe, centred on the coordinates
  resolved from the listing's Maps link (35.6539, −5.2990).
- Routes: `/` for the landing page, `/photos` for the filterable photo tour,
  `/tour` for the 360° tour. `/tour` renders without the site header and
  footer — it carries its own chrome.
- No analytics, no cookies, no third-party scripts beyond Google Fonts and the
  map iframe.
