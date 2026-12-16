# Interview questions

1. **Media queries:** CSS rules that apply only when a condition is true, such as `@media (max-width: 768px)`.
2. **Mobile-first vs desktop-first:** mobile-first writes the base CSS for small screens and adds `min-width` queries for larger ones. Desktop-first starts with the large layout and uses `max-width` queries to adjust down. This project is desktop-first.
3. **Testing responsiveness:** Chrome DevTools device toolbar, resizing the window, and testing on a real phone.
4. **Best units:** `%`, `rem`, `em`, `vw`, `fr`, and `clamp()` for fluid sizes.
5. **Viewport meta tag:** `<meta name="viewport" content="width=device-width, initial-scale=1.0">` tells mobile browsers to use the device width instead of a zoomed-out desktop width.
6. **Flexbox:** items can grow, shrink and wrap, and `flex-direction` can switch from row to column in a media query.
7. **Absolute vs relative units:** absolute units such as `px` are fixed. Relative units such as `%`, `rem`, `em` and `vw` scale with the parent, root font size or viewport.
8. **Images:** `max-width: 100%; height: auto;`, plus `srcset` and `<picture>` for different image sizes.
9. **Adaptive vs responsive:** adaptive uses a few fixed layouts chosen by screen size. Responsive uses fluid layouts that adjust continuously.
10. **Grid responsiveness:** `repeat(auto-fit, minmax(250px, 1fr))` makes columns wrap automatically, or change `grid-template-columns` inside a media query.
