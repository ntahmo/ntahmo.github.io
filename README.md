# Nancy Tahmo - research portfolio

A Quarto website with five focused pages: Home, Research, Projects, Publications, and About.

## Preview and update

Open this folder in RStudio or another editor. With Quarto installed, run:

```bash
quarto preview
```

The content is in the five `.qmd` files, layout and colors are in `styles.css`, navigation and site settings are in `_quarto.yml`, and images are in `assets/`. No R or Python computations run when rendering the site.

After editing, run:

```bash
quarto render
```

The rendered website is written to `docs/`. Commit both source edits and the updated `docs/` folder.

## Publish with GitHub Pages

1. Create a public repository named `ntahmo.github.io` under the `ntahmo` account, or use that repository if it already exists.
2. Add the supplied project files directly to its root. The included `docs/` is already rendered.
3. In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, then branch **main**, folder **/docs**, and save.
4. Once GitHub Pages finishes deploying, check `https://ntahmo.github.io/` on desktop and mobile. Update the website field on your GitHub and LinkedIn profiles if desired.

Official guidance: https://quarto.org/docs/publishing/github-pages.html

## Content notes

All technical portfolio figures use reviewed public examples from the project repositories. The Bayesian example is synthetic, and the chatbot example is a recorded source retrieval, not a live model or current operational assessment. This site does not contain confidential datasets, fitted research models, credentials or private contact information. The portrait is the GitHub profile photo selected for the website.

Review all biographical wording and publication selection before publication.
