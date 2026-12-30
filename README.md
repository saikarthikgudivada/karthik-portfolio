# Karthik — Graphic Design Portfolio

Ready-to-deploy static portfolio website built with pure HTML, CSS, and JavaScript. All original design assets from `Karthik.zip` are already organized inside `assets/Karthik/`.

## Quick GitHub Pages Upload (No Terminal Required)
1. Unzip `karthik-portfolio-github.zip` on your computer.
2. Create a new **Public** repository on GitHub (e.g. `karthik-portfolio`).
3. Click **uploading an existing file**, drag-and-drop everything inside the unzipped folder (`index.html`, `.nojekyll`, `css/`, `js/`, `assets/`), and click **Commit changes**.
4. Go to **Settings -> Pages -> Source: Deploy from a branch -> main / (root) -> Save**.

## Adding Your Own Separate Category / Work
1. Create a folder inside `assets/` (for example `assets/MyWork/3D Characters/` or `assets/Karthik/3D Art/`).
2. Add your image files into that folder.
3. Open `js/portfolio-data.js` and add a new block to `PORTFOLIO_CATEGORIES` (see comments inside that file).
