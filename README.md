# Dragon Riding Retreat website

Plain static site (HTML + CSS, no build step), ready for Vercel.

- `index.html` → home page (`/`)
- `accommodations/index.html` → `/accommodations`
- `styles.css` → all styling
- `images/` → photos (first version cropped from screenshots of the old Squarespace site; swap in originals for sharper images, keeping the same file names)
- `vercel.json` → clean URLs

## Before launch
1. Fill in everything marked with `class="todo"` (dashed orange outline in the preview): booking links, chat link, FAQ PDF, terms, retreat year, two cut-off sentences.
2. Delete the `draft-banner` div in both pages and the "Draft markers" block in `styles.css`.

## Deploying on Vercel
Import this folder as a new project (Framework preset: "Other", no build command, output directory = root). Then add the domain under Project → Settings → Domains and update DNS where the domain is registered (Squarespace Domains if it was bought there).
