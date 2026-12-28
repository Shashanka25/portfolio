# Shashanka Biswas: portfolio

My personal website. Scrolling moves a camera down through one continuous 3D scene: a glass S emblem, ten project cards spiralling around a column, a pearl that grows with each stage of my studies, and a wall of tiles for my skills.

**Live site:** https://shashanka25.github.io/portfolio/

## What's on it

- **About:** who I am and what I'm looking for
- **Work:** ten projects, each with its own animated artwork, details and links
- **Journey:** Kolkata, Bengaluru and Amaravati
- **Skills:** pick one and the tile wall flips to show it
- **Résumé and contact:** internships, certificates, languages, email, LinkedIn and GitHub

## Built with

HTML, CSS, JavaScript and [Three.js](https://threejs.org), with GLSL shaders for the project artwork. There is no build step. Three.js and the fonts load from the web, so you need an internet connection.

The layout adapts to phones and tablets, follows the "reduce motion" setting, and falls back to a plain version if the browser can't show 3D.

## Run it on your computer

```bash
git clone https://github.com/Shashanka25/portfolio.git
cd portfolio
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Change the content

Everything is in `index.html`:

- **Projects** are in the `WORK` list, and the filter names are in `KINDS`
- **Skills** are in the `SKILLS` list
- **Bio, journey, résumé and contact** are plain text in the page's sections
- **Email** appears twice: in the contact section and in `EMAIL`, which the copy button uses

Images are in `assets/`. Changes pushed to `main` go live by themselves in a minute or two.
