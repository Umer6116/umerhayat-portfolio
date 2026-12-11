# Umer Hayat — portfolio site

Two files make the whole site:

- `index.html` — design and layout. You never need to touch it.
- `data.js` — all your content (profile, papers, experience, education, awards, skills, links).

## Add a new paper (about 1 minute)

1. Open your live site and add `#edit` to the address, e.g. `https://umerhayat.netlify.app/#edit`
   (or click **Edit site** at the bottom of the page).
2. On the **Papers** tab, paste the DOI and click **Fill from DOI**. Title, authors, journal,
   year, volume and pages fill in automatically. Add topics (e.g. `Pest risk, SDM`) for the filters,
   and tick **Pin as featured paper** if you want it on top.
3. Click **Download data.js**.
4. Publish: in Netlify, open your site → **Deploys** → drag the folder containing `index.html`
   and the new `data.js` onto the drop area.
5. Back on the site, click **Discard my edits** so your browser shows the live version.

Edits are saved in your browser as you type, so you can close the tab and come back.
Visitors only see changes after step 4.

## Profile photo and paper first-page images

- **Photo:** Edit site → Profile → upload a photo. It is resized and stored inside data.js,
  so there is no extra file to manage. (Or put `photo.jpg` in the folder and type `photo.jpg`.)
- **First-page images (optional):** each paper shows a journal-style title page built from its
  details. To show a real screenshot of the first page instead, upload it in that paper's
  "First-page image" field, or save it as e.g. `papers/insects2024.png` and type that name.

## Photos

Photos live in the `img/` folder. In the editor's **Photos** tab you can add, caption and reorder them.
Set "Also show in" to `education`, `talks` or `awards` to place a photo beside that section; anything
else appears in the Moments gallery. Uploaded photos are stored inside data.js; photos referenced by
file name (like `img/new.webp`) must be copied into the `img/` folder before you deploy.

## Everything else updates itself

The paper count, first-author count, journal count, year range, publication list, topic filters and
the tree-ring picture (one ring per year, one dot per paper) are all calculated from `data.js`.

## Editing by hand

`data.js` is plain text. Open it in any editor (Notepad, VS Code), copy an existing entry, change the
values, and keep the quotes and commas in place.

## First-time deploy to replace the old site

Netlify → your existing site (umerhayat) → **Deploys** → drag this folder onto the drop area.
The address stays the same.
