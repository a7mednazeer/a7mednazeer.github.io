<div align="center">

# Ahmed Nazeer — Portfolio

**Software Engineer · Flutter · Back-End · AI-Powered Systems**

A dark, tech-themed personal portfolio showcasing my projects, experience, research, and skills.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)

</div>

<!-- Add a screenshot of the site here once you have one:
![Portfolio preview](assets/preview.png)
-->

---

## Table of Contents

- [About](#about)
- [Features](#features)
- [Sections](#sections)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Customization](#customization)
- [Deployment](#deployment)
- [Browser Support](#browser-support)
- [Contact](#contact)
- [License](#license)

---

## About

This repository contains the source code of my personal portfolio website. It presents my background as a Computer Science graduate (CGPA 3.89) with hands-on experience in Flutter mobile development, back-end engineering, and AI-powered systems, along with a published research paper at the Springer-affiliated AMLTA'25 conference.

The site is built as a lightweight, dependency-free, single-page application using plain HTML, CSS, and JavaScript. There is no build step and no framework, so it loads fast and is easy to host anywhere.

---

## Features

- **Dark and light themes** with a toggle in the navigation bar; the choice is saved in `localStorage`.
- **Typing animation** in the hero section that cycles through key phrases.
- **Animated counters** for headline stats (CGPA, projects, publications, years of experience), triggered when they scroll into view.
- **Animated skill progress bars** that fill when the Skills section becomes visible.
- **Sticky navigation** with active-section highlighting while scrolling.
- **Fixed side rails** with social icons (left) and a vertical email link (right).
- **Project cards** with color-coded category badges, tech-stack pills, and GitHub links.
- **Vertical experience timeline** and a categorized courses and certificates grid.
- **Responsive layout** that adapts to desktop, tablet, and mobile screens.
- **Direct CV link** in the navbar.
- **Custom typography** using Space Mono and Syne from Google Fonts.

---

## Sections

| # | Section | Description |
|---|---------|-------------|
| — | **Hero** | Introduction, typing tagline, call-to-action buttons, and animated stats |
| 01 | **About Me** | Background, academic journey, graduation project, research, and a technology snapshot |
| 02 | **What I Do** | Embedded Systems, AI & Machine Learning, Mobile Development, Back-End Engineering, Teaching & Mentoring |
| 03 | **Experience** | STEAM Instructor, Flutter Instructor, Back-End Developer, Software Engineering Intern |
| 04 | **Projects** | Flutter, Django, PHP, and machine learning projects, including the AI recycling graduation project |
| 05 | **Skills & Expertise** | Programming, AI/ML, databases and cloud, and tools, with proficiency bars |
| 06 | **Education & Achievements** | Degree, published research paper, ECPC ranking, and courses and certificates |
| 07 | **Contact** | Email, phone, LinkedIn, GitHub, and location |

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, Grid, Flexbox, animations) |
| Behavior | Vanilla JavaScript (`IntersectionObserver`, `localStorage`, DOM events) |
| Fonts | [Space Mono](https://fonts.google.com/specimen/Space+Mono) and [Syne](https://fonts.google.com/specimen/Syne) via Google Fonts |
| Hosting | GitHub Pages (or any static host) |

---

## Project Structure

```text
.
├── index.html        # The entire site: markup, styles, and scripts
├── IMG_0315.png      # Profile photo used in the About section
└── README.md
```

> The site is intentionally a single file to keep deployment simple. If it grows, consider splitting it into `styles.css` and `script.js`.

---

## Getting Started

No installation or build tools are required.

**1. Clone the repository**

```bash
git clone https://github.com/a7mednazeer/a7mednazeer.github.io.git
cd a7mednazeer.github.io
```

**2. Open the site**

Open `index.html` directly in your browser, or serve it locally:

```bash
# Python
python -m http.server 8000

# Node.js
npx serve .
```

Then visit `http://localhost:8000`.

---

## Customization

### Theme colors

All colors are defined as CSS variables at the top of the stylesheet. Light mode overrides them under `[data-theme="light"]`.

```css
:root {
  --bg: #0a0e14;
  --accent: #00c896;   /* primary accent */
  --accent2: #00a3ff;  /* secondary accent */
  --text: #e8f4f0;
}
```

### Typing animation phrases

Edit the `phrases` array in the script section:

```js
const phrases = ['intelligent mobile apps', 'scalable systems', 'AI-powered solutions', 'clean code'];
```

### Adding a project

Copy an existing `.project-card` block inside `.projects-grid` and update its content. Available badge classes: `grad`, `django`, `flutter`, `ml`, and `php`.

```html
<div class="project-card">
  <div class="project-top">
    <div class="project-icon">🚀</div>
    <div class="project-badge flutter">FLUTTER</div>
    <div class="project-links">
      <a class="project-link" href="https://github.com/your-username/your-repo" target="_blank">
        <div class="project-links">
              <a class="project-link" href="https://github.com/a7mednazeer/devflow" target="_blank"><svg
                  viewBox="0 0 24 24">
                  <path
                    d="M12 0C5.37 0 0 5.37 0 12c0 5.3 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 21.795 24 17.295 24 12c0-6.63-5.37-12-12-12" />
                </svg></a>
              </div>
            </div>
      </a>
    </div>
  </div>
  <div class="project-name">Project Name</div>
  <div class="project-overview-label">Project Overview</div>
  <div class="project-desc">Short description of the project.</div>
  <div class="project-tech"><span class="tech-pill">Flutter</span></div>
  <div class="project-assoc">Associated with <span>Personal</span></div>
</div>
```

### Skills and stats

- Skill bars: change the `data-width` value (0–100) on `.skill-progress` and the matching percentage label.
- Hero counters: change the `data-target` value on each `.stat-num`.

### Profile photo and CV

- Replace `IMG_0315.png` with your own image (keep the filename or update the `<img src>` in the About section).
- Update the CV link on the `.btn-cv` button in the navigation bar.

---

## Deployment

### GitHub Pages

1. Push the repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set the source to **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then save.
5. After a minute or two, the site will be live at `https://github.com/a7mednazeer/a7mednazeer.github.io/`.

> Name the repository `a7mednazeer.github.io` to publish it at the root domain `https://a7mednazeer.github.io/`.

### Other hosts

Because the site is fully static, it also works on Netlify, Vercel, Cloudflare Pages, or any static web server. Deploy the repository root with no build command.

---

## Browser Support

The site works in the latest versions of Chrome, Edge, Firefox, and Safari. It relies on modern CSS (custom properties, Grid, `backdrop-filter`) and `IntersectionObserver`.

---

## Contact

**Ahmed Nazeer** — Software Engineer, based in Giza, Egypt

| Channel | Link |
|---------|------|
| Email | [ahmed.m.nazeer.18@gmail.com](mailto:ahmed.m.nazeer.18@gmail.com) |
| LinkedIn | [linkedin.com/in/a7mednazeer](https://linkedin.com/in/a7mednazeer) |
| GitHub | [github.com/a7mednazeer](https://github.com/a7mednazeer) |
| X | [x.com/a7mednazeer](https://x.com/a7mednazeer) |
| Instagram | [instagram.com/a7mednazeer](https://www.instagram.com/a7mednazeer) |
| Codeforces | [a7med_nazeer](https://codeforces.com/profile/a7med_nazeer) |
| VJudge | [a7med_nazeer](https://vjudge.net/user/a7med_nazeer) |

I'm open to new opportunities, collaborations, and interesting projects.

---

## License

© 2026 Ahmed Nazeer. All rights reserved.

The source code is shared for reference. Please do not copy the personal content (text, photos, and project descriptions) for your own portfolio without permission.
