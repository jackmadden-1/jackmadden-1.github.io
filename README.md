# Jack Madden research website

A static site for GitHub Pages. No build step.

## Publish

1. On GitHub, create a public repository named `<your-username>.github.io`
   (for example `jackmadden-1.github.io`).
2. Upload everything in this folder to the repository root, including the
   `assets` folder and the `.nojekyll` file.
3. In the repository, open Settings > Pages and set the source to
   "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site appears at `https://<your-username>.github.io` within a few minutes.

From a terminal:

    git init -b main
    git add .
    git commit -m "Research website"
    git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
    git push -u origin main

## Edit

- `index.html` holds all text.
- `style.css` holds colors and layout.
- `assets/` holds the photo, the paper, the poster and the figures.

## Georgia Tech branding

Georgia Tech publishes official themes for Drupal and WordPress only, so this
site follows the published brand standards by hand: Navy `#051E39`, Gold
`#B39051`, Dark Gold `#8F713D`, Diploma `#F9F6E5`, with Roboto and Roboto Slab.
It does not use the Georgia Tech logo, because the brand guide requires prior
approval for logos on personal websites (contact gtbrand@gatech.edu).
