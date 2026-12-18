# Japan photo atlas

A single-page web app for Japan travel photos:

- **Map:** each photo is pinned from its GPS data. Nearby photos group into numbered circles that split as you zoom in.
- **Trip replay:** a day-by-day slider (or Play) draws your route.
- **Colour and mood:** photos are sorted on a colour wheel and grouped into moods (sakura pink, neon night, blue hour…).
- **Places for photos without GPS:** type a place (about 190 built-in cities and sights), paste coordinates or a Google Maps link, or click the map. Optionally place every unplaced photo from the same day at once.
- **Duplicates:** repeat copies are skipped on import, and lookalikes can be reviewed.
- **Portrait and landscape** photos keep their own shape.

Photos are read in the browser and never uploaded. They're stored in the browser's IndexedDB, at a maximum of 1600 px, on that device only. Keep your original files as the real backup.

## Running it

Open `index.html` in a browser, or serve the folder with any static host (for example GitHub Pages).

Two features only work when the page runs as a Claude artifact on claude.ai, because they use Claude:

- **Search the web** for a place that isn't in the built-in list.
- **Guess from the photo:** Claude suggests where a photo was taken.

Everywhere else these buttons are simply hidden.

## Credits

- Base map outline: [Natural Earth](https://www.naturalearthdata.com/) (public domain).
- EXIF reading: [exifr](https://github.com/MikeKovarik/exifr) (MIT), loaded from jsDelivr.
