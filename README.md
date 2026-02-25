# Codian - E-Commerce Mobile App UI

A modern, premium e-commerce mobile app interface built with pure HTML, CSS, and JavaScript. Features a clean design system with dark mode support and smooth animations.

---

## Preview

### Light Mode
| Home Feed | Product Detail | Color Selector |
|-----------|---------------|----------------|
| ![Light Home](https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=300&q=60) | ![Light Detail](https://images.unsplash.com/photo-1602143407151-7111542de6e8?w=300&q=60) | ![Light Colors](https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=300&q=60) |

### Dark Mode
Seamless dark theme with adapted colors, shadows, and contrast across every component.

---

## Features

### Core UI
- **Sticky frosted-glass header** with blur backdrop effect
- **Scrollable filter chips** - All, Color, Price, Brand, Rating, Delivery
- **Product feed** with rich card layout
- **Bottom navigation** - Home, Explore, Cart, Wishlist, Profile
- **Search overlay** with trending tags

### Dark Mode
- One-tap toggle (sun/moon icon) in the header
- Smooth color transitions across all components
- Theme persists via `localStorage`

### Product Detail Page
- **Slide-up sheet animation** triggered by tapping product image or description
- Semi-transparent backdrop with tap-to-close
- Draggable handle + close button
- Sections include:
  - Large product photo
  - Title and price
  - Star rating with review count
  - Color variety swatches (tap to select)
  - Full product description
  - Feature highlights with icons
  - Wishlist + Buy Now buttons

### Interactions
- **Like button** - heart fills red on tap
- **Wishlist toggle** - button fills dark on add
- **Buy Now** - toast notification feedback
- **Thumbnail gallery** - synced with dot navigation
- **Filter chips** - single active selection
- **Toast notifications** - slide-up feedback for all actions

---

## Products Included

| # | Product | Price | Rating |
|---|---------|-------|--------|
| 1 | **Headphones XI** | Rs 3,999 | 4.8 (1,254 reviews) |
| 2 | **UV-E Water Bottle** | Rs 3,999 | 4.9 (1,254 reviews) |
| 3 | **AirPods Pro Max** | Rs 6,499 | 4.2 (876 reviews) |
| 4 | **Smart Watch Ultra** | Rs 12,999 | 4.9 (2,341 reviews) |

Each product includes:
- Multiple thumbnail views
- 4-5 color variants
- Detailed description
- 4 feature highlights
- Badge label (New / Hot / Sale)

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **HTML5** | Semantic structure |
| **CSS3** | Custom properties, flexbox, animations, backdrop-filter |
| **Vanilla JS** | Interactivity, theme switching, DOM rendering |
| **Google Fonts** | Inter (body) + Playfair Display (brand) |
| **Unsplash** | Product imagery |

---

## Getting Started

### 1. Clone or download the project

```
PROJECT IDEA 1/
  index.html      # Main app file (single page)
  server.js       # Simple Node.js server
  IDEA 1.jpg      # Original Figma design reference
  README.md       # This file
```

### 2. Run locally

**Option A - Node.js server:**
```bash
node server.js
# Open http://localhost:3000
```

**Option B - Direct file:**
```
Open index.html directly in any modern browser
```

**Option C - Any static server:**
```bash
npx serve -s .
# or
python -m http.server 3000
```

---

## Design System

### Colors (Light)
| Token | Value | Usage |
|-------|-------|-------|
| `--bg` | `#F5F5F0` | Page background |
| `--card-bg` | `#FFFFFF` | Card surfaces |
| `--text-primary` | `#1A1A1A` | Headings, buttons |
| `--text-secondary` | `#6B6B6B` | Body text |
| `--accent-gold` | `#E8B931` | Star ratings |

### Colors (Dark)
| Token | Value | Usage |
|-------|-------|-------|
| `--bg` | `#0D0D0D` | Page background |
| `--card-bg` | `#1A1A1A` | Card surfaces |
| `--text-primary` | `#F0F0F0` | Headings, buttons |
| `--text-secondary` | `#A0A0A0` | Body text |

### Typography
- **Brand:** Playfair Display 700 (26px)
- **Titles:** Inter 700 (20px)
- **Body:** Inter 400 (14px)
- **Captions:** Inter 600 (12px)

### Spacing & Radius
- Card radius: `24px`
- Button radius: `9999px` (pill)
- Content padding: `20px`
- Card gap: `20px`

---

## Product Images

| Product | Image |
|---------|-------|
| Headphones XI | `https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=600&q=80` |
| UV-E Water Bottle | `https://images.unsplash.com/photo-1602143407151-7111542de6e8?w=600&q=80` |
| AirPods Pro Max | `https://images.unsplash.com/photo-1606220588913-b3aacb4d2f46?w=600&q=80` |
| Smart Watch Ultra | `https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600&q=80` |

---

## Browser Support

- Chrome 80+
- Safari 14+
- Firefox 80+
- Edge 80+

---

## License

This is a UI concept project for educational and portfolio purposes. Product images sourced from [Unsplash](https://unsplash.com).
