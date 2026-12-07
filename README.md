# sdshone.github.io

Personal site — served at <https://cv.shonesonawane.in> (custom domain via the `CNAME` file; sdshone.github.io redirects there).

Static single page, no build step and no dependencies. `index.html` contains the
markup, styles and one small script; `Shone-Sonawane-Resume.pdf` is the downloadable
résumé linked from the page.

## Editing

Edit `index.html` and push to `main`. GitHub Pages redeploys automatically, usually
within a minute.

To update the résumé PDF, replace `Shone-Sonawane-Resume.pdf` (keep the filename so the
download link keeps working) and mirror any content changes into the page itself.

## Notes

- The email address is assembled in JavaScript at runtime rather than written into the
  HTML, so scrapers reading the raw source don't pick it up. No phone number appears
  anywhere on the site.
- Light and dark themes both ship, switched by `prefers-color-scheme`.
- A print stylesheet hides the buttons so the page prints cleanly.
