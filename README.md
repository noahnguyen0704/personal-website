# Personal website (Quarto)

## Structure

| File | Page |
|---|---|
| `_quarto.yml` | Site config: title, navbar, social links, theme |
| `index.qmd` | Home / About me |
| `projects.qmd` + `projects/*.qmd` | Projects (auto-generated card grid; one file per project) |
| `education.qmd` | Education timeline, certifications, awards |
| `experience.qmd` | Work experience timeline |
| `styles.scss` | Custom colors and timeline styling |
| `images/profile.svg` | Replace with your photo (e.g. `profile.jpg`) and update `index.qmd` |

## Run locally

Install Quarto from https://quarto.org/docs/get-started/, then:

```bash
quarto preview
```

## Add a project

Copy a file in `projects/`, edit its front matter (title, description, date,
categories, image) and body. It appears on the Projects page automatically.

## Publish to GitHub Pages

```bash
quarto publish gh-pages
```

## Full manual

See [`_GUIDE.md`](_GUIDE.md) for the complete workflow: editing every page, Git,
merge conflicts, undoing mistakes, publishing and troubleshooting.
