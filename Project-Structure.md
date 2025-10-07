# Project Structure

This page explains how the IdeaForge repository is organized and where you can find key files and features.

---

## Top-Level Directories and Files

- `/public/`  
  Main static site files (HTML, CSS, images, etc.)
    - `index.html`, `about.html`, etc.: Pages for each section.
    - `styles.css`, etc.: Main and section-specific styles.
    - `img/`: Logo and images.

- `/wiki/`  
  This documentation (if you’re reading this on GitHub, it’s in the “Wiki” tab).

- `.github/workflows/`  
  GitHub Actions for CI/CD and Firebase hosting deploys.

- `collab_next_steps.md`  
  Step-by-step build plan, open questions, and project priorities.

- `CONTRIBUTING.md`  
  How to contribute, collaborate, and get involved.

- `README.md`  
  Project overview, features, roadmap, and contributor info.

- `SECURITY.md`  
  Security policy and how to report vulnerabilities.

- `LICENSE`  
  Project license (Apache 2.0).

---

## Key Pages

- `about.html`: Project background, mission, and vision.
- `features.html`: App features and benefits.
- `resources.html`: Free tools for creators.
- `showcase.html`: Gallery of featured work.
- `forge.html`: Start or join creative projects.
- `auditions.html`: Open creative roles and auditions.
- `adaptations.html`: See and create new takes on creative works.
- `partnerships.html`: Collaborate with brands and organizations.
- `funding.html`: Find or offer project funding.
- `pricing.html`: Plans and pricing.
- `legal.html`: Terms, privacy, and legal info.

---

## Development Notes

- Add new HTML files for new site sections as needed.
- Keep CSS modular—create a new `.css` file per major section if necessary.
- All images and assets should go in `public/img/` or similar.
- JavaScript for navigation and interactivity: `public/main.js`.

---

*For more info, see [Getting Started](Getting-Started) or [CONTRIBUTING.md](../CONTRIBUTING.md).*