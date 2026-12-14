# Harshvardhan — Developer & Community Builder

A responsive, animated 3D portfolio for Harshvardhan, featuring projects, experience, achievements, skills, and contact links.

## Portfolio

The portfolio is a static site built with vanilla HTML, CSS, and JavaScript. It has no package installation or build step.

### Run locally

Open `resume.html` directly, or serve this folder locally:

```powershell
py -m http.server 8000
```

Then open <http://localhost:8000/resume.html>.

## Deploy with GitHub Pages

The workflow in `.github/workflows/deploy-pages.yml` publishes the portfolio when changes are pushed to `main`. It stages `resume.html` as the site's `index.html` and includes the profile image and downloadable resume.

1. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
2. Push the site files and workflow to `main`, or run the workflow manually from **Actions**.
3. After the deployment succeeds, the site will be available at <https://harshvats4140.github.io/portfolio/>.

## Files

- `resume.html` — portfolio source, styling, animations, and language translations.
- `harshimg.jpg` — profile photo used in the hero.
- `resume.pdf` — downloadable resume.
- `.github/workflows/deploy-pages.yml` — GitHub Pages deployment workflow.

## Project links

- [Yantrakart](https://yantrakartira.web.app)
- [Ascent Circle](https://ascentcircle.web.app)
