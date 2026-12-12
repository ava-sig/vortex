# Repository guidance

- Keep the landing page static and dependency-free. The published entry point is the root `index.html`.
- Preserve the dark visual identity and the inline SVG diagrams when editing the page.
- Keep navigation keyboard-accessible, retain visible focus styles, and honor reduced-motion preferences. Reveal content must remain visible when JavaScript is unavailable.
- Keep the Pages workflow publishing the repository root to GitHub Pages through Actions. Update the README if the preview or publishing steps change.
- Avoid introducing external assets or a build system unless the project requirements change.
