# itzvitik.github.io

Personal portfolio of ItzVitik: web apps, Discord bots, Minecraft systems and Roblox games.

**Live site:** https://itzvitik.github.io

## Stack

Plain HTML, CSS and JavaScript with no build step. Animations use [GSAP](https://gsap.com) and [Lenis](https://lenis.darkroom.engineering), the 3D skin uses [skinview3d](https://github.com/bs-community/skinview3d). All libraries and fonts are hosted in this repository.

## Structure

| Path | Contents |
| --- | --- |
| `*.html` | One file per page |
| `css/styles.css` | Styles for the whole site |
| `js/main.js` | Interactions and animations |
| `js/vendor/` | Third-party libraries |
| `assets/` | Fonts and images |

## Run locally

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Security

The site is static and holds no keys, tokens or user data. Every page ships a Content Security Policy that only allows scripts from this repository, and the only external request is to the public GitHub API.

## Rights

The code, artwork and screenshots are not licensed for reuse. Third-party libraries keep their own licenses.
