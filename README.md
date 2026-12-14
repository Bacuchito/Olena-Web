# Olena Diakonova — Fashion Stylist Portfolio

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0f172a?style=flat-square&logo=githubpages)](https://bacuchito.github.io/Olena-Web/)
![HTML5](https://img.shields.io/badge/HTML5-Semantic-e34f26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Responsive%20Grid-1572b6?style=flat-square&logo=css3&logoColor=white)

**EN:** Production portfolio website built for **Olena Diakonova**, a commercial and editorial fashion stylist based in Germany (featuring work for Peek & Cloppenburg, Zalando, StyleBop, Faces Magazine, and Kaltblut).

<details>
<summary>🇩🇪 <strong>Deutsche Zusammenfassung</strong></summary>

Produktive Portfolio-Website für **Olena Diakonova**, eine in Deutschland tätige Mode-Stylistin (u. a. für Peek & Cloppenburg, Zalando, StyleBop, Faces Magazine und Kaltblut).

- **Fokus:** Editorial-Design mit klarer Typografie, responsivem Desktop-/Mobile-Layout und optimierten Medienassets (`.webp` & `.mp4`).
- **Struktur:** Startseite (`index.html`), kommerzielles Archiv (`commercial.html`) und Editorial-Shootings (`editorial.html`) ohne Framework-Overhead.

</details>

---

## Pages & Structure

- `index.html` — Editorial cover, featured styling gateway, and client strip.
- `commercial.html` — Commercial e-commerce & campaign archives (Peek & Cloppenburg, Zalando, StyleBop) with look/album previews.
- `editorial.html` — Magazine and editorial production showcase (Faces, Fluidity).
- `globals.css` & `style.css` — Custom design tokens, typography, and responsive layout rules.

---

## Engineering Highlights

- **Zero-framework static build:** Fast initial load with semantic HTML5 and modern CSS3.
- **Media optimization:** Converted heavy editorial assets to `.webp` and compressed `.mp4` loops, with explicit `width`/`height` attributes and `fetchpriority="high"` on the hero visual to prevent layout shift (CLS).
- **Accessible navigation:** ARIA landmarks, `aria-current="page"` state, and clean keyboard-friendly controls.

---

## Local Preview

Since this is a static site, open `index.html` directly or serve locally:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.
