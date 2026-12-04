# Shubham Sharma — Front-end Developer Portfolio (Figma Design 1)

A static, pixel-accurate HTML5 and CSS3 conversion of a Figma developer portfolio design, featuring a hero showcase, project grid, recommendations carousel, contact section, and multi-column footer.

## Features & Sections

- **Header & Navigation**: Fixed-height (`152px` desktop) navigation bar with brand logo (`assets/logo.png`) and primary links (`Home`, `Skills`, `Education`, `Projects`, `Recommendations`, `Contact`).
- **Hero Section**: Two-column hero (`630px` height) with decorative geometric SVG/CSS shapes, headline (`I’m Shubham Sharma / Front-end Developer`), intro copy, `HIRE ME` CTA badge, and developer coding illustration (`assets/hero-illustration.svg`).
- **Projects Section**: Responsive card grid showcasing 6 portfolio cards (`How to make Flyer Design`) with preview thumbnails (`assets/project-1.png` – `project-4.png`, `project-6.png`) and technology stack chips (`Typescript`, `ReactJs`, `NextJs`, `CSS`, `HTML`, `MongoDB`).
- **Recommendations Section**: Horizontal card strip (`Amazing work!`, `Great Quality!`) with 5-star ratings, edge fade masks, reviewer profiles (`Tiana Philips`, `James Gouse`, `Talan Westervelt`), and navigation indicator dots (`assets/navs-dots.svg`).
- **Contact Section**: Two-column layout pairing the `Leave ME your info` form layout (`Your Full Name`, `Your Email`, `Subject`, `Your Message`, `Send message`) with three `Contact information` cards (location, email/messaging, and phone/support numbers).
- **Footer**: Partner logos row (`assets/partner-1.png` – `partner-4.png`), rating badges, `quick Links`, `Portfolio` links, social icons (LinkedIn, Instagram, Facebook), and copyright bar.

## Tech Stack & Design Tokens

- **Stack**: Pure HTML5 + CSS3 (no build tools or external CSS/JS frameworks)
- **Typography**: [`Inter`](https://fonts.google.com/specimen/Inter) (`400`, `500`, `600`, `700`) via Google Fonts
- **Key Colors**:
  - Page background: `#f0f0f6`
  - Surface / Cards: `#ffffff`
  - Accent: `#ffb400`
  - Primary text: `#2b2b2b` / `#000000`
  - Muted text: `#767676`
- **Responsive Breakpoints**: Desktop (`1440px` max container), plus `@media` rules at `1360px`, `1080px`, and `768px`.

## Project Structure

```text
Figma1/
├── index.html          # Semantic page structure
├── style.css           # Layout, design tokens, and responsive rules
├── Logo.svg            # Source brand logo
├── Home Page.png       # Design reference image
└── assets/             # Local PNG and SVG icons, illustrations, avatars, and thumbnails
```

## Getting Started

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.
# Wanderlust — Welcome to Dream Travel (Figma Design 2)

A responsive static HTML5 and CSS3 landing page converted from the **Wonderlust** Figma design, built to match the exact Figma viewport geometry for Mobile (`390px`) and Tablet (`768px`) alongside a 4-column Desktop (`1280px+`) layout.

## Features & Sections

- **Header**: Fixed `80px` frosted-glass header (`rgba(255, 255, 255, 0.9)` with `backdrop-filter: blur(6px)`) featuring the `Wanderlust` brand logo, desktop/tablet navigation (`Home`, `About`, `Destinations`, `Book Now`), and mobile hamburger icon (`assets/menu.svg`).
- **Hero Section**: Full-width sunset beach background (`assets/hero-bg.png`) with a top-to-bottom gradient overlay fading into `#f8f9fa`, centered headline (`WELCOME TO DREAM TRAVEL`), subtitle copy, and `Book Now` badge with arrow icon (`assets/arrow-right.svg`).
- **Featured Destinations**: Responsive CSS Grid (`1` column on mobile, `2` columns on tablet, `4` columns on desktop) showcasing four destination cards with `4:3` imagery and pricing pills:
  - **Maldives** — `From $1,299` (`assets/maldives.png`)
  - **Swiss Alps** — `From $899` (`assets/swiss-alps.png`)
  - **Safari Adventure** — `From $2,499` (`assets/safari.png`)
  - **Tokyo City** — `From $1,599` (`assets/tokyo.png`)
- **About Us**: Centered narrative card (`max-width: 896px`) on `#f3f4f5` surface with subtle border, soft shadow, and a blurred `#cde5ff` decorative accent blob.
- **Footer**: Three-column layout on tablet/desktop (stacked on mobile) with the `Wanderlust` brand mark, legal/support links (`Privacy Policy`, `Terms of Service`, `Contact Us`, `FAQ`), copyright notice, and `Back to Top` anchor with `assets/arrow-up.svg`.

## Tech Stack & Design Tokens

- **Stack**: Pure HTML5 + CSS3 (static layout with no JavaScript or hover animations)
- **Typography**: [`Plus Jakarta Sans`](https://fonts.google.com/specimen/Plus+Jakarta+Sans) (`400`, `600`, `700`, `800`) via Google Fonts
- **Key Colors**:
  - Page background: `#f8f9fa` / `#f3f4f5` (About section)
  - Primary / Dark: `#0077b6` / `#005d90`
  - Navy headings: `#023e8a`
  - Accent gold / text: `#e9c46a` / `#773e00`
  - Body text: `#404850`

## Viewport Dimensions

| Viewport | Breakpoint | Hero Height | Grid Columns | Horizontal Padding |
| --- | --- | --- | --- | --- |
| **Mobile** | `< 768px` (target `390px`) | `780px` | 1 column | `16px` |
| **Tablet** | `768px – 1279px` | `1536px` | 2 columns | `80px` |
| **Desktop** | `>= 1280px` (`1536px` max container) | `900px` | 4 columns | `80px` |

## Project Structure

```text
Figma2/
├── index.html          # Semantic HTML5 page structure
├── styles.css          # Design tokens, exact viewport dimensions, and responsive CSS
└── assets/             # Local PNG images and SVG icons
    ├── arrow-right.svg
    ├── arrow-up.svg
    ├── hero-bg.png
    ├── maldives.png
    ├── menu.svg
    ├── safari.png
    ├── swiss-alps.png
    └── tokyo.png
```

## Getting Started

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.
