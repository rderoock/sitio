# sitio

Roberto de Roock's site. Plain HTML and CSS, no build step, no third-party scripts.

## Edit

Each tab is one file: `index.html`, `comun.html`, `everett.html`, `research.html`, `teaching.html`, `cv.html`, `contact.html`. Colors and type are at the top of `style.css`. Search the HTML for `CONFIRM` to find lines that need a fact check before you rely on them.

Commit to `main` and GitHub Pages republishes in about a minute.

## Publish

Settings > Pages > Build and deployment > Deploy from a branch > `main` and `/ (root)`. The site then lives at `https://rderoock.github.io/sitio/`.

## Move deroock.net here

1. In Pages settings, set the custom domain to `deroock.net`. GitHub writes a `CNAME` file into the repo.
2. At the registrar or wherever the DNS is managed, point the apex domain at GitHub Pages (A records `185.199.108.153`, `.109.153`, `.110.153`, `.111.153`) and add a `www` CNAME to `rderoock.github.io`. Leave any MX and TXT records alone so email keeps working.
3. When the certificate is issued, tick Enforce HTTPS.

Check GitHub's current Pages documentation for the exact addresses before changing DNS.

## The CV tab

`cv.html` links to the Google Doc and loads it in a frame only when a visitor clicks. The document must be shared as "Anyone with the link can view". To change the CV, edit the Doc.
