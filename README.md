# Institute of Digital Risk (IDR) - Website & Brand Package

This repository contains the complete brand identity and responsive homepage for the **Institute of Digital Risk (IDR)**.

---

## 📁 Project Structure

```
idr-website/
├── logo-icon.svg         # Icon-only logo (cube symbol, favicon)
├── logo-full.svg         # Full logo with "Institute of Digital Risk"
├── logo-design-notes.md  # Design rationale and choices
├── index.html            # Responsive homepage (modular)
├── styles.css            # Extracted CSS with animations
├── script.js             # Extracted JS with enhanced interactions
└── TODO.md               # Beautification progress tracker
```

---

## 🎯 Deliverables

### 1. Logo Design

- **Two variants:**
  - `logo-icon.svg` – Standalone cube icon for favicons, app icons, and small formats
  - `logo-full.svg` – Complete logo with icon + institute name

- **Design specifications:**
  - Cube-inspired 3D isometric icon representing structure, risk, and resilience
  - Primary palette: orange gradient (#FF6B00 → #E58A00), black, white
  - Minimalist tech/education aesthetic
  - Scalable SVG format (works at any size)

- **Design notes:** See `logo-design-notes.md` for full explanation of color, typography, and symbolism choices.

### 2. Responsive Homepage

**Single-file implementation** (`index.html`) with:

- ✅ Semantic HTML5 (`header`, `nav`, `main`, `section`, `article`, `footer`)
- ✅ Responsive layout using CSS Grid and Flexbox
- ✅ Sticky navigation with smooth scrolling to sections
- ✅ Mobile-first design with hamburger menu (breakpoint: 768px)
- ✅ Accessible color contrast (WCAG-compliant)
- ✅ Google Font (Inter) for modern, readable typography
- ✅ Vanilla JavaScript (no frameworks)
- ✅ All mandatory sections:
  1. **Hero** – Mission-focused headline, subheading, dual CTAs
  2. **About IDR** – Institute overview and academic-industry partnership
  3. **Service Pillars** – Academy, Innovation & Incubation, Advisory Services
  4. **Pipeline** – Visual "Train → Hire → Innovate → Deploy" model
  5. **Community** – Target audience and value proposition
  6. **Contact** – Registration form with name, email, message

---

## 🚀 How to Use

### Quick Start

1. Open `index.html` in any modern web browser.
2. All assets (SVG logos) are embedded locally; no internet required except for Google Fonts.

### Customization

- **Colors:** Edit CSS variables in `:root` (e.g., `--primary-orange`) to match brand updates.
- **Content:** Modify text directly in `index.html`; it's a single-page static site.
- **Form:** Currently demo-only (shows alert). To make functional, connect the `<form>` to a backend endpoint (e.g., Formspree, Netlify Forms, or custom server).

### Exporting PNGs

The logos are SVG. To generate PNGs at specific sizes:
- Use browser devtools, screenshot the SVG at desired dimensions
- Or use tools like `svgexport`, Inkscape, or Figma

---

## 📱 Responsive Breakpoints

| Device | Max Width | Adjustments |
|--------|-----------|-------------|
| Desktop | 1024px+ | Full multi-column layout |
| Tablet | 768px | Stacked grids, full-width sections |
| Mobile | 480px | Single column, simplified nav |

---

## 🎨 Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Primary Orange | `#FF6B00` | CTA buttons, highlights, icon gradient |
| Orange Dark | `#E58A00` | Hover states |
| Black | `#000000` | Primary text, footer |
| Dark Gray | `#1A1A1A` | Body text |
| Medium Gray | `#666666` | Secondary text |
| Light Gray | `#F5F5F5` | Section backgrounds |
| White | `#FFFFFF` | Backgrounds, text on dark |

---

## ✨ Features

- **Smooth scrolling** navigation with offset for sticky header
- **Hover animations** on service cards (lift effect, accent bar)
- **Mobile menu** with animated toggle
- **Form validation** using HTML5 required attributes
- **Accessibility**: Skip link, focus states, semantic structure
- **No external dependencies** except Google Fonts (optional; falls back to system fonts)

---

## 📄 License & Usage

This design is created for the Institute of Digital Risk. All rights reserved. For questions about usage, contact IDR.

---

## 🙋 Support

For issues or customizations, refer to the OpenClaw workspace where this project is stored.

---

*Built with clean, standards-compliant HTML, CSS, and JavaScript.*