# Changelog

## Unreleased

### Added

- Element dragging: reposition any image, text block, or line by dragging its empty space (CSS transform offset, original layout untouched)
- Resize handles for images and inserted shapes/icons
- Insert shapes: rectangle, circle, line, arrow (fill/stroke color, stroke width, delete via Delete/Backspace)
- Insert animated vector icons: spin, pulse ripple, checkmark draw-in, flowing arrow - pure CSS `@keyframes`, no external dependency, adjustable speed
- Image replacement: swap a selected `<img>` for a local file (auto-inlined as base64)

## 0.1.0 - 2026-06-04

Initial open-source release.

### Added

- Local single-file HTML editor
- Text editing mode
- Background and text color editing
- Color swatches and HEX inputs
- Drag-and-drop HTML loading
- Save as `*-edited.html`
- Dirty-state indicator
- Safer iframe sandbox without script execution
- Chinese and English documentation
