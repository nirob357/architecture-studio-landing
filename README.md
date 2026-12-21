# Rinterio — Architecture Studio Landing Page

A responsive static landing page for Rinterio, an architecture and interior design studio, built with HTML, Tailwind CSS, and daisyUI.

## Overview

This single-page layout presents an architecture studio's identity, services, metrics, workflow, portfolio, and articles across mobile, tablet, and desktop breakpoints. Styling and iconography are loaded via CDN, requiring no build step or package installation.

## Live Demo

- [https://nirob357.github.io/architecture-studio-landing/](https://nirob357.github.io/architecture-studio-landing/)

## Features

- Responsive navigation bar and hero banner showcasing the studio's featured barn-house design.
- About Us section highlighting commercial and residential capabilities.
- Metrics summary strip (`235+`, `50+`, `30k+`, `307+`).
- Four-stage Work Process grid: Concept, Design Process, Supervision, and Budget Planning.
- Latest Portfolio multi-column gallery layout.
- Articles and News card section.
- Project inquiry contact form section (static frontend UI) and dark footer.

## Tech Stack

- HTML5
- Tailwind CSS v4 (Browser CDN)
- daisyUI v5 (CDN)
- Google Fonts (`Manrope`)
- Font Awesome (Kit CDN)

## Project Structure

```text
assets/                     Banner, portfolio, article, icon, and background images
index.html                  Complete landing page markup and CDN references
```

## Getting Started

No build step or dependency installation is required.

```bash
git clone https://github.com/nirob357/architecture-studio-landing.git
cd architecture-studio-landing
```

Open `index.html` directly in a browser (with an active internet connection to load CDN stylesheets, fonts, and icons).
