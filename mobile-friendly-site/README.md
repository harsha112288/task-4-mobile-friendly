# Task 4: Make a Website Mobile-Friendly with CSS Media Queries

I made a desktop-only page for a fictional outdoor shop, then converted it to a mobile-friendly layout.

## Files
| File | Purpose |
|------|---------|
| `index-before.html` + `desktop.css` | The **before** version: fixed widths, no viewport tag, no media queries |
| `index.html` + `style.css` | The **after** version: responsive |
| `images/hero.svg` | Hero image |

## Problems found in the desktop version
- `.container` fixed at `width: 1100px`, which forced horizontal scrolling on phones
- Fixed pixel widths on the hero text, hero image and cards
- Row-only nav, hero and footer layouts
- Huge `64px` heading
- No viewport meta tag, so phones zoomed out

## What I changed
- Added `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- Replaced fixed widths with `max-width`, `%`, `flex: 1` and `rem`
- `img { max-width: 100%; height: auto; }` so images scale inside their containers
- `@media (max-width: 768px)`: nav collapses into a Menu button (CSS only), hero, cards and footer stack vertically, font sizes drop
- `@media (max-width: 480px)`: smaller logo and padding, full-width button
- `clamp()` for the heading so it scales smoothly

## How to test
1. Open `index-before.html` with Live Server and resize the window: a horizontal scrollbar appears.
2. Open `index.html`: no horizontal scroll at any width.
3. In Chrome DevTools (F12, then Ctrl+Shift+M), try 375px and 768px.

## Screenshots
![Before on mobile](screenshots/before-mobile.png)
![After on mobile](screenshots/after-mobile.png)
![After on desktop](screenshots/after-desktop.png)
