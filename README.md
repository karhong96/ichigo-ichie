# Scenery of Japan

> **Moved.** The published atlas now lives at https://karhonglim.github.io/scenery-of-japan/, below the season slideshow (repository karhonglim/scenery-of-japan). This site's address forwards there, keeping any `#photo-…` link. The full atlas app is in this repository's history, before the redirect commit.

Japan, one moment at a time. A photo atlas of Japan: each photo pinned where it was taken, replayed day by day, told in chapters and sorted by colour and mood.

A single-page web app for Japan travel photos:

- **Map:** each photo is pinned from its GPS data. Nearby photos group into numbered circles that split as you zoom in.
- **Trip replay:** a day-by-day slider (or Play) draws your route.
- **Colour and mood:** photos are sorted on a colour wheel and grouped into moods (sakura pink, neon night, blue hour…).
- **Places for photos without GPS:** type a place (about 190 built-in cities and sights), paste coordinates or a Google Maps link, or click the map. Optionally place every unplaced photo from the same day at once.
- **Duplicates:** repeat copies are skipped on import, and lookalikes can be reviewed.
- **Portrait and landscape** photos keep their own shape.

Photos are read in the browser and never uploaded. They're stored in the browser's IndexedDB, at a maximum of 1600 px, on that device only. Keep your original files as the real backup.

## Publishing your favourites

1. In the atlas on claude.ai, star photos with **Favourite** (or press F), and pick one with **Use as cover** for the top of the page (otherwise the first wide favourite is used).
   Write a caption on any photo (under its name, or in the full-screen view), and a few words for each chapter under **The trip**. Chapters are built from your favourites, grouped by place in the order you travelled.
2. Click **Publish favourites**, set the site title and introduction, and click **Export zip**.
3. Unzip it into this repository so the `gallery/` folder sits next to `index.html`, then commit and push.

When `gallery/photos.json` is present, the page opens as a read-only public gallery of those photos. The export holds each photo at 1600 px, 800 px (grid on sharp screens) and 400 px, plus `gallery/cover.jpg` (1200×630) used as the link preview when the site is shared. None carry camera metadata; place, date, camera settings and colours come from `photos.json`.

## Running it

Open `index.html` in a browser, or serve the folder with any static host (for example GitHub Pages).

Two features only work when the page runs as a Claude artifact on claude.ai, because they use Claude:

- **Search the web** for a place that isn't in the built-in list.
- **Guess from the photo:** Claude suggests where a photo was taken.

Everywhere else these buttons are simply hidden.

## Credits

- Base map outline: [Natural Earth](https://www.naturalearthdata.com/) (public domain).
- EXIF reading: [exifr](https://github.com/MikeKovarik/exifr) (MIT), loaded from jsDelivr.
