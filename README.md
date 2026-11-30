# Portfolio

A film photography portfolio, live at https://abhinay-p.github.io/abhinay-pattipati/.

- **Landing** (`index.html`, `js/landing.js`): no text. One of the landscape photographs (a different one each visit, from the `POOL` list in `js/landing.js`) is drawn with WebGL as a pixel mosaic with film-grain dithering. Moving the mouse (or dragging on a phone) sends ripples through it. Clicking anywhere opens the photographs. Without WebGL it falls back to the blurred photo, and with reduced motion turned on, the pattern stays still. Old photo links (`/#portra400_12`) are forwarded to `photos.html`.
- **Photographs** (`photos.html`): a sideways-scrolling strip of photos, with film stocks freshly mixed on every visit. A camera-style dial under it (`js/dial.js`) turns through every frame: drag, swipe, flick or tap it, or focus it and use the arrow keys.
- **Gallery** (`gallery.html`): every photo on one contact sheet, cut into strips that sit slightly askew as if laid by hand (the order and placement change on every visit). The strips look like developed color negatives: an orange base with sprocket holes and edge printing, drawn in Illustrator (`images/film-art/`). Still shafts of sunlight fall across the sheet from the upper left and make the base glow where they cross it; the photos themselves aren't tinted. Hovering a frame shows a bigger preview, and clicking opens the photo on its own. A small toolbar at the bottom grows on hover (or tap). It lets visitors order the sheet by stock or show only one film stock; nothing is grouped unless they choose it.
- **Design** (`design.html`, `js/design.js`, `css/design.css`): the decisions behind the site, with live demos that run the site's own code, and contact details. Pressing D there draws the strip's layout rules over a piece of it.
- **Light table** (`table.html`, `js/table.js`, `js/placing.js`, `css/table.css`): mark frames in the Gallery, then drag, throw and stack them. From the keyboard you can also turn them and take them off. The arrangement is written in the link, so sharing the link shares the table.

Photos are labelled by film stock. It has no framework and no build step, so it runs on any static host.

## Background

Every page with the top bar has fine grain over cream, washed with the two main colors of the photo you're looking at: the one the strip is at, the Gallery frame under the pointer or in the middle of the screen, the photo on top of the light table, or the Design page's dial demo. `js/ambient.js` lifts those colors into light tints, so the gray text keeps at least 4.5:1 contrast whatever the photo, and the page fades between them. With reduced motion turned on, it changes without fading. On the Gallery the same wash lies over a slightly darker cream, in shade, so the sunlight stands out; gray text there keeps at least 4.6:1 in the shade and more in the light.

## How photos load

Every photo's place on the page starts as its own two colors (the average of its top and bottom halves), and the photo fades in over them. The browser picks from three sizes: WebP copies 960px and 1600px on the long edge, and the 2000px original. Off-screen photos wait until they're close. `js/image.js` makes those choices, and `el()` in `js/common.js` sets `src` last, because a photo that gets its `src` before `loading="lazy"` can start downloading at once.

## Run locally

```bash
npm run dev
```

Then open http://localhost:4321. The pages load `content/photos.json` with `fetch`, so opening the HTML files directly (`file://`) won't work.

## Add film photos

1. Drop JPGs into `images/film/`, named `<stock>_<NN>.jpg` in frame order, for example `portra400_37.jpg`. The stock part becomes the label: `portra400` → "Portra 400", `gold200` → "Kodak Gold 200", `phoenix200` → "Harman Phoenix 200". A date and location are optional: `2025-06_portra400_big-sur_01.jpg`.
2. Run `npm run photos`. It needs Python with Pillow (`pip install pillow`).

That shrinks anything larger than 2000px, strips EXIF data (scanner, camera, dates, any location), makes the gallery thumbnails in `images/film/thumbs/` and smaller WebP copies in `images/film/web/`, works out each photo's two main colors, and regenerates `content/photos.json`. Only new or replaced photos are redone; `images/film/web/manifest.json` keeps track. You can hand-edit any entry to change the `location`, `date`, `camera` or `stock`, or to add `alt` text, and those edits are kept the next time you run it.

Once the site is on GitHub, you can skip both steps and use the browser instead (see below).

## Import a new roll

For a folder of raw scans straight from the lab, `scripts/import-scans.py` does the naming, duplicate check and border cropping for you, with a review step before anything is written:

```bash
python3 scripts/import-scans.py plan ~/Desktop/photos/<roll-folder> --stock portra400
```

This writes `import-plan.json` and a contact sheet, `import-review.jpg` (both git-ignored). It flags:

- **Duplicates:** frames already on the site, or repeated within the roll. These are outlined in red on the sheet and set to `"skip": true`.
- **White scanner borders:** the proposed crop is drawn as a red line. Only a white band that starts at the edge and ends sharply counts. Bright sky or a white wall that runs further into the frame is left alone.

Look over the sheet. In `import-plan.json`, set `"apply_crop": false` for any crop that cuts into the photo, and `"skip": false` for a flagged frame you want anyway. Then:

```bash
python3 scripts/import-scans.py apply import-plan.json
npm run photos
```

`apply` writes `images/film/<stock>_<NN>.jpg`, numbered after that stock's existing photos in frame order, at 2000px with EXIF removed. It never overwrites an existing file. Check new frames for your face before pushing.

## Edit photos on the live site

Go to **https://abhinay-p.github.io/abhinay-pattipati/admin/**. That page isn't linked anywhere on the site and is hidden from search engines. It sends you to [Pages CMS](https://pagescms.org), which signs you in with GitHub. The real lock is that GitHub sign-in: only accounts with write access to this repo can change anything. Every save is a commit, and GitHub Pages redeploys within a minute or two.

**Add photos**

1. Open the admin link and go to **Media**.
2. Upload your scans. They are saved in `images/film/`. Use the `<stock>_<NN>.jpg` names from above so the label fills itself in.
3. Each upload starts the **Regenerate photos.json** Action (`.github/workflows/photos.yml`). It runs `npm run photos` and commits the shrunk photo, its thumbnail and smaller copies, and `content/photos.json`. You can watch it in the repo's **Actions** tab. It takes about a minute.

**Edit labels**

Open **Film photos** in Pages CMS. Each photo has these fields:

| Field | Notes |
| --- | --- |
| Location, Camera, Film stock | Free text. |
| Date | `YYYY-MM`, for example `2025-06`. |
| Alt text | Optional. Describes the photo for screen readers. |
| Photo, Thumbnail, Width, Height | Read-only. They come from the file itself. |

Your edits are kept the next time the Action runs, the same way hand edits are.

**Things to know**

- A new photo appears in **Film photos** only after the Action has run. Reload the page if you don't see it.
- To remove a photo, delete the file in **Media**. The Action then removes its entry and thumbnail. Deleting the entry alone doesn't work, because the next run adds it back while the file is still there.
- To replace a photo, upload a file with the same name. The labels stay, and the size and thumbnail are updated.
- The Action can't trigger itself: GitHub doesn't start new workflow runs from pushes made with the Action's own token.

## Hosting

The repo is [abhinay-p/abhinay-pattipati](https://github.com/abhinay-p/abhinay-pattipati). GitHub Pages deploys from `main` / root on every push. All paths are relative, because the site is served from the `/abhinay-pattipati/` subpath.

### One-time setup for editing on the live site

1. **Repo and Pages.** Done: the repo exists and Pages deploys from `main` / root.
2. **Authorize Pages CMS.** Open the admin link, sign in with GitHub, and install the Pages CMS GitHub App on this repo. You can grant it access to just this one repo. You have to do this step yourself in the browser.
3. **Check it works.** Upload one photo in **Media**, wait for the Action to go green, and confirm the photo shows up in **Film photos** and on the site.
