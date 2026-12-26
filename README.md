<div align="center">

<img src="docs/readme-3d.gif" width="100%" alt="Looping 3D cube animation with Harshvardhan's developer and community focus" />

<p><strong>Full-stack developer · Cybersecurity student · Community builder</strong></p>

<a href="https://www.harshvats.cv/"><img src="https://img.shields.io/badge/Portfolio-Visit-46D9C5?style=for-the-badge&logo=googlechrome&logoColor=0A0E17" alt="Visit portfolio" /></a>
<a href="https://github.com/Harshvats4140"><img src="https://img.shields.io/badge/GitHub-Profile-1B2838?style=for-the-badge&logo=github&logoColor=white" alt="GitHub profile" /></a>
<a href="https://www.linkedin.com/in/mr-harshvardhan-4140cucse/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn profile" /></a>
<a href="mailto:harshvats4140@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-C9834D?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Harshvardhan" /></a>

</div>

## About

I’m Harshvardhan, a Computer Science Engineering undergraduate focused on cybersecurity. I build web projects, security tools, IoT projects, and student learning communities. This repository contains the code for my [portfolio website](https://www.harshvats.cv/).

[![Desktop preview of Harshvardhan’s portfolio](docs/portfolio-preview.png)](https://www.harshvats.cv/)

## Featured projects

| Project | Problem, role, and tech stack | Result and link |
| --- | --- | --- |
| **Ascent Circle** | Problem: student learning and community access<br>My role: Founder, November 2024–Present<br>Stack: HTML, CSS, JavaScript, Node.js | Result: 10,000+ members and 65+ technical events<br>[Visit](https://ascentcircle.web.app) |
| **Yantrakart** | Problem: access to IoT project commerce<br>My role: Founder<br>Stack: HTML, CSS, JavaScript, Node.js | Result: e-commerce platform for IoT projects<br>[Visit](https://yantrakartira.web.app) |
| **MailPilot** | Problem: HTML email and bulk-mail workflows<br>My role: Solo developer<br>Stack: HTML, CSS, JavaScript, Firebase | Result: HTML email automation and bulk sending<br>[Live demo](https://mailpilot.cv) |
| **VoteChain** | Problem: online voting with blockchain<br>My role: Solo developer<br>Stack: HTML, CSS, JavaScript, Blockchain | Result: blockchain-based voting platform<br>No public link supplied |
| **ThreatLens** | Problem: phishing URL detection<br>My role: Solo developer<br>Stack: HTML, CSS, JavaScript, Firebase | Result: browser extension for detecting phishing URLs<br>[GitHub](https://github.com/Harshvats4140/threatlens) |

## Skills

| Area | Technologies |
| --- | --- |
| Security and backend | Cybersecurity, Python, Flask, REST APIs, Firebase, Supabase |
| Web and systems | C, C++, Java, JavaScript, HTML5, CSS3, React.js, Node.js, MySQL, PostgreSQL |
| IoT and hardware | Arduino, ESP32, AutoCAD |
| Tools and deployment | Render, Vercel, Git, GitHub, VS Code |

## Campus roles

- 2× Campus Ambassador, Google
- 2× Campus Mantri, GeeksforGeeks
- 2× Campus Champion, Unstop

## How the portfolio works

The site uses HTML, CSS, and vanilla JavaScript. Styles, interactions, and English, Punjabi, and Hindi translations live in [`index.html`](index.html). There are no runtime dependencies or build steps.

- **3D motion** uses CSS perspective and transforms. Move the pointer across the portrait or project cards to change their viewing angle.
- **Scroll effects** rotate the background wireframes and track the current section. An `IntersectionObserver` reveals cards as they enter the viewport.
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
| The animated README header | [`docs/readme-3d.gif`](docs/readme-3d.gif) |

Before publishing, check the mobile menu, switch languages, try the résumé download, and test the page with reduced motion enabled.

The [live portfolio](https://www.harshvats.cv/) is a static site. It needs `index.html`, `harshimg.jpg`, and `resume.pdf` in the same directory.
