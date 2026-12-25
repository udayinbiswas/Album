# Albums

## Run locally

This is a static HTML site. From the project folder, start a local server with `python3 -m http.server 8000`, then open <http://localhost:8000/>. Stop the server with Control+C.

## Prepare photos

I use Adobe Target to export images: reduce image quality from **Moderate** to **Low Quality** and resize to **20%**. This typically reduces each image from **2–4 MB** to **100–200 KB**. Keep the full-size album image and a smaller thumbnail in `photos/` and `photos/thumbs/` respectively. Use matching filenames and check the image paths in `album.json`.

## Add an album

1. Create `collections/<album-id>/album.json` and its `photos/` and `photos/thumbs/` folders. Use a lowercase, URL-friendly ID such as `sri-lanka-2026`.
2. Add your exported images and thumbnails. In `album.json`, add the album title and stops; each photo entry should point to both files, for example:

   ```json
   {
     "file": "photos/colombo-01.jpg",
     "thumb": "photos/thumbs/colombo-01.jpg",
     "caption": "Colombo",
     "w": 1600,
     "h": 1200,
     "orig": "original-filename.jpg"
   }
   ```

   `file` and `thumb` paths are relative to the album folder. `orig` is just a source-file label; it does not load the image.
3. Add the album to `collections/index.json` so it appears in the site’s album list. Set its ID to the folder name, and set its cover path to a thumbnail in that album, for example `photos/thumbs/colombo-01.jpg`.
4. Run the local server and check the home page, album, and images. Fix any filename/path mismatches.
5. Commit and push the changes to the `main` branch. Once GitHub Pages finishes deploying, open <https://udayinbiswas.github.io/Album/> to view the site.
