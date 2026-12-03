# Web Dev I - Lab 3: Responsive Personal Portfolio (CSS Advanced)

A one-page responsive portfolio built on top of Lab 2 using Flexbox, CSS Grid, media queries and animations.

## Files
- `index.html` - Header, Hero, About, Skills, Projects, Contact, Footer
- `style.css` - mobile-first styles, grid/flex layouts, animations
- `images/profile.svg` - placeholder image (replace with your own photo)

## Features
- **Flexbox:** header (logo + nav), hero (text left, image right), footer, form
- **CSS Grid:** skills cards and project cards
- **Media queries (mobile-first):** base = mobile, then `min-width: 768px` (tablet) and `min-width: 1024px` (desktop)
- **Relative units:** rem, %, vw, vh, clamp()
- **Hover + transitions:** nav links, buttons, cards
- **Animations:** color-changing "Full Stack Developer" text, fade-in sections, slide-in hero text, floating profile image

## Viewing responsive behaviour
1. Open `index.html` in Chrome or Edge.
2. Press `F12`, then click the device toolbar icon (Ctrl + Shift + M).
3. Resize the width and check these breakpoints:

| Width | Layout |
|-------|--------|
| below 768px (mobile) | hero text above image, skills 2 columns, projects 1 column |
| 768px - 1023px (tablet) | row header, skills 3 columns, projects 2 columns |
| 1024px and above (desktop) | hero text left / image right, skills 4 columns, projects 3 columns |

Breakpoints tested: 375px, 768px, 1024px, 1440px.
