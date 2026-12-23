# Portfolio website of Dr. Rahul Ravindran Pillai

The website is one page, `index.html`, plus the portrait photo `rahul-pillai.jpg`. It needs no installation or build step. Open it in a browser to see the site.

## Common updates

- **Add a publication:** in `index.html`, find `const P=[` and add a line in the same format:
  `[2026,'s','Paper title','Journal name','DOI'],`
  The letter is the topic: `s` for sensors, `w` for water and photocatalysis, `c` for coatings and composites.
- **Add a gallery photo:** upload the photo to this repository, then replace a `<div>Photo coming soon</div>` with
  `<img src="photo.jpg" alt="What the photo shows">`
- **Add news:** find `Latest news` and copy one of the lines below it.

## Put the site online with GitHub Pages

1. On a free GitHub account, make the repository public: Settings, General, Danger Zone, Change visibility.
2. Open Settings, then Pages.
3. Under "Branch", choose `main` and `/ (root)`, then Save.
