# Ali Shan — Personal Portfolio Website

A single-page personal portfolio for **Ali Shan**, Financial Analyst & AI Engineer. Built with pure HTML, CSS, and vanilla JavaScript — no frameworks or build tools required.

---

## 🚀 Live Demo

Open `index.html` directly in any modern browser, or host it on GitHub Pages / Netlify.

---

## 📁 Project Structure

```
my-portfolio/
├── index.html        # Single self-contained file (HTML + CSS + JS)
└── README.md
```

All styles and scripts are embedded inside `index.html`. External dependencies are loaded via CDN.

---

## ✨ Features

- **Animated particle canvas** — floating connected-dot background in the hero section
- **Typewriter effect** — cycles through multiple role titles dynamically
- **3D tilt cards** — expertise and project cards respond to mouse movement
- **Scroll animations** — fade-in effects triggered by IntersectionObserver
- **Animated skill bars** — progress bars animate into view on scroll
- **Sticky navbar** — shrinks on scroll with blur backdrop
- **Responsive layout** — mobile hamburger menu, fluid typography via `clamp()`
- **Dark theme** — deep navy/purple palette with violet accent colors

---

## 🧩 Sections

| Section | Description |
|---|---|
| **Hero** | Name, animated title, stats, CTA buttons, particle background |
| **About** | Bio, domain chips, stat cards |
| **Expertise** | 3D tilt cards for Finance, AI/ML, Full Stack, Data Science, Trading, Mathematics |
| **Skills** | Animated progress bars for technical and financial skills |
| **Projects** | R&D project cards (trading systems, AI apps, financial models, etc.) |
| **Experience** | Vertical timeline of education and work history |
| **CV** | CV preview with download, LinkedIn, and GitHub links |
| **Contact** | Contact cards + CTA box with call/LinkedIn buttons |
| **Footer** | Social links and copyright |

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 / CSS3 | Structure and styling |
| Vanilla JavaScript | Animations, typewriter, tilt, scroll effects |
| [Google Fonts](https://fonts.google.com) | Playfair Display, DM Sans, JetBrains Mono |
| [Font Awesome 6.5](https://fontawesome.com) | Icons throughout |

No npm, no build step, no framework.

---

## 📦 Getting Started

```bash
# Clone the repository
git clone https://github.com/alishan-0140/my-portfolio.git

# Open in browser
open index.html
```

Or simply drag `index.html` into any browser window.

---

## 🎨 Customization

All design tokens are defined as CSS variables at the top of `<style>`:

```css
:root {
  --bg:     #0b0e1a;   /* page background */
  --gold:   #8b5cf6;   /* primary accent (violet) */
  --gold2:  #a78bfa;   /* secondary accent */
  --cyan:   #6366f1;   /* tertiary accent */
  --text:   #e8e8f0;   /* body text */
  --muted:  #7a7a9a;   /* secondary text */
  --border: rgba(139,92,246,0.25);
}
```

Change `--gold` / `--gold2` to re-theme the entire site instantly.

---

## 📬 Contact

| Channel | Details |
|---|---|
| Phone / WhatsApp | 0326-1219463 |
| Email | alishan0140@gmail.com |
| LinkedIn | [linkedin.com/in/ali-shan-370b84398](https://www.linkedin.com/in/ali-shan-370b84398/) |
| GitHub | [github.com/alishan-0140](https://github.com/alishan-0140) |
| Location | Tehsil Haroonabad, Bahawalnagar, Pakistan |

---

## 📄 License

© 2026 Ali Shan. All rights reserved.
