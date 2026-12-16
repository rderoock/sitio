# sitio

Roberto de Roock's site. Plain HTML and CSS, no build step, no third-party scripts, black background.

## Edit

Each tab is one file: `index.html`, `comun.html`, `everett.html`, `research.html`, `teaching.html`, `work.html`, `cv.html`, `contact.html`. Colors and type are at the top of `style.css`. Commit to `main` and GitHub Pages republishes in about a minute.

## Featured publications and covers

Featured items (home and research pages) show a colored plate with the venue and year. To use a real cover, save the image in `images/` (for example `images/handbook.jpg`) and replace the plate line

    <div class="plate plate-a" aria-hidden="true">...</div>

with

    <img class="cover" src="images/handbook.jpg" alt="Cover of The Handbook of Critical Literacies">

Use the publisher's own cover image for your own book, and check the journal's terms before using journal covers.

## Publish

Settings > Pages > Build and deployment > Deploy from a branch > `main` and `/ (root)`. The site then lives at `https://rderoock.github.io/sitio/`.

## Move deroock.net here

1. In Pages settings, set the custom domain to `deroock.net`. GitHub writes a `CNAME` file into the repo.
2. Where the DNS is managed, point the apex domain at GitHub Pages (A records `185.199.108.153`, `.109.153`, `.110.153`, `.111.153`) and add a `www` CNAME to `rderoock.github.io`. Leave MX and TXT records alone so email keeps working.
3. When the certificate is issued, tick Enforce HTTPS.

Check GitHub's current Pages documentation for the exact addresses before changing DNS.

## The full CV

`cv.html` shows a short CV and links to the full Google Doc. The Doc must be shared as "Anyone with the link can view".
