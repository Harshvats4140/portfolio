<h1 align="center">Harshvardhan</h1>

<p align="center">
  Full-stack developer · Cybersecurity student · Community builder
</p>

<p align="center">
  <a href="https://portfolio-blue-eta-msgpsuqz4o.vercel.app/"><strong>View portfolio</strong></a> ·
  <a href="https://portfolio-blue-eta-msgpsuqz4o.vercel.app/#work">Explore projects</a> ·
  <a href="./resume.pdf">Résumé</a> ·
  <a href="https://www.linkedin.com/in/mr-harshvardhan-4140cucse/">LinkedIn</a>
</p>

[![Desktop preview of Harshvardhan’s portfolio with a layered portrait, orbiting lights, and career highlights](docs/portfolio-preview.png)](https://portfolio-blue-eta-msgpsuqz4o.vercel.app/)

I build software and bring students together to learn by making things. This portfolio brings my web projects, hardware builds, community work, and cybersecurity studies into one place. You can browse it in English, ਪੰਜਾਬੀ, or हिन्दी.

## Selected work

| Project | What I built |
| --- | --- |
| [Ascent Circle](https://ascentcircle.web.app) | A student community with 10,000+ members and 65+ technical events. |
| [Yantrakart](https://yantrakartira.web.app) | A student-led venture offering hands-on IoT, CAD, and software projects for engineering students. |
| [MailPilot](https://portfolio-blue-eta-msgpsuqz4o.vercel.app/#work) | A platform for creating and tracking email campaigns. |
| [VoteChain](https://portfolio-blue-eta-msgpsuqz4o.vercel.app/#work) | An online voting project that explores how to verify votes with blockchain technology. |
| [ThreatLens](https://portfolio-blue-eta-msgpsuqz4o.vercel.app/#work) | A dashboard for detecting and organizing digital threats. |
| [Smart Dustbin](https://portfolio-blue-eta-msgpsuqz4o.vercel.app/#work) | A sensor-driven waste bin built with embedded electronics. |

## How the site works

The site uses HTML, CSS, and vanilla JavaScript. All styles, interactions, and translations live in [`index.html`](index.html). There are no runtime dependencies or build steps.

- **3D motion** uses CSS perspective and transforms. Move the pointer across the portrait or project cards to change their viewing angle.
- **Scroll effects** rotate the background wireframes and track the current section. An `IntersectionObserver` reveals individual cards as they enter the viewport.
- **Accessibility** includes keyboard navigation, an Escape shortcut for the mobile menu, and support for reduced motion. The base content stays visible when JavaScript is disabled.

## Run locally

From the repository root, start a local server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [the local portfolio](http://127.0.0.1:8000/). On Windows, you can use `py` in place of `python`.

## Update and publish

| To change | Edit |
| --- | --- |
| Projects, experience, or contact links | The corresponding section in [`index.html`](index.html) |
| Punjabi or Hindi text | The `punjabi` and `hindi` maps in the same file. Each key must match the English text. |
| Portrait or downloadable résumé | [`harshimg.jpg`](harshimg.jpg) or [`resume.pdf`](resume.pdf) |
| The preview above | [`docs/portfolio-preview.png`](docs/portfolio-preview.png) |

Before publishing, check the mobile menu, switch languages, try the résumé download, and test the page with reduced motion enabled.

The [live site](https://portfolio-blue-eta-msgpsuqz4o.vercel.app/) is hosted on Vercel. The static site only needs `index.html`, `harshimg.jpg`, and `resume.pdf` in the same directory.
