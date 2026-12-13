# tombowyer.com

Personal site for Tom Bowyer, built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, deployed to GitHub Pages via GitHub Actions.

## Requirements

- Hugo Extended `v0.158.0+` (currently built with `v0.172.0`)

## Local Development

Clone with submodules (or initialize after cloning):

```bash
git submodule update --init --recursive
```

Start the local dev server:

```bash
hugo server -D
```

Build the production site locally:

```bash
hugo build --cleanDestinationDir --gc --minify
```

## Notes

- **Favicon attribution:** See [static/favicon.txt](static/favicon.txt) for Twemoji CC-BY 4.0 licensing details.
- **Content URLs:** Pages placed under `content/<section>/<slug>.md` publish at `https://tombowyer.com/<section>/<slug>/`.
