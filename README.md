# Portfolio

The personal website of Abdul Salam: DevSecOps, infrastructure and security.

Plain static HTML and CSS, with no build step.

- `index.html`: home page (about, projects, tools, education, contact)
- `weft.html`: project page for [weft](https://github.com/rocketonthemoon/weft)
- `assets/`: screenshots used on the weft page

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Publish with GitHub Pages

In the repository's **Settings → Pages**, set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
