---
name: frontend-slides
description: Generate self-contained HTML/CSS/JS presentation slides from a topic or outline. Use when the user wants to create a slide deck, presentation, or pitch deck as a single HTML file with keyboard navigation and print support.
---

# Frontend Slides Skill

Generate polished, self-contained HTML presentation slide decks. Each deck is a single `.html` file with embedded CSS and JS — no build tools, no dependencies, no frameworks.

## When to Use

- User asks for a "slide deck", "presentation", "slides", or "pitch deck"
- User provides a topic, outline, or content and wants it turned into slides
- User wants to convert notes or documentation into a visual presentation

## Output Format

A single self-contained HTML file that:
- Works offline (no CDN dependencies)
- Has keyboard navigation (arrow keys, space, escape)
- Supports fullscreen mode (F key)
- Has a slide counter / progress indicator
- Is print-friendly (`Ctrl+P` prints one slide per page)
- Is responsive (scales to viewport)

## Slide Types

Support these slide layouts within the deck:

| Type | Use For |
|---|---|
| `title` | Opening slide with title + subtitle |
| `section` | Section divider with large heading |
| `content` | Heading + bullet points or paragraphs |
| `two-column` | Side-by-side content areas |
| `image` | Full-bleed or centered image with caption |
| `code` | Syntax-highlighted code block with label |
| `quote` | Large quotation with attribution |
| `comparison` | Two items compared side by side (pros/cons, before/after) |
| `closing` | Final slide with call-to-action or contact info |

## Workflow

Make a todo list for all tasks in this workflow and work through them sequentially.

### 1. Gather Requirements

Determine the following from the user's request (ask if unclear):
- **Topic / Title** of the presentation
- **Audience** (technical, executive, general)
- **Slide count** target (default: 8–12 slides)
- **Style preset** (see STYLE_PRESETS.md — default: `minimal-light`)
- **Any specific content** (bullet points, data, code snippets, images)

### 2. Create the Outline

Before writing any HTML, draft a slide-by-slide outline:

```
Slide 1 [title]: Presentation Title — Subtitle
Slide 2 [content]: Problem Statement — 3 bullet points
Slide 3 [two-column]: Current vs Proposed approach
...
Slide N [closing]: Summary + Next Steps
```

Present the outline to the user and get confirmation before proceeding. If the user provided a detailed outline already, you may skip confirmation.

### 3. Generate the HTML File

Create a single `.html` file following this structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PRESENTATION_TITLE</title>
  <style>
    /* Reset + base styles */
    /* Slide layout engine */
    /* Style preset styles */
    /* Slide-type-specific styles */
    /* Navigation UI styles */
    /* Print styles */
  </style>
</head>
<body>

  <div class="deck">
    <div class="slide" data-type="title"> ... </div>
    <div class="slide" data-type="content"> ... </div>
    <!-- more slides -->
  </div>

  <div class="controls">
    <span class="slide-counter"></span>
    <div class="progress-bar"></div>
  </div>

  <script>
    // Slide engine: navigation, keyboard, touch, fullscreen, progress
  </script>

</body>
</html>
```

### 4. Core Slide Engine (JavaScript)

The `<script>` block must implement:

```
Navigation:
  - ArrowRight / ArrowDown / Space / Click → next slide
  - ArrowLeft / ArrowUp                   → previous slide
  - Home                                  → first slide
  - End                                   → last slide
  - F                                     → toggle fullscreen
  - Escape                                → exit fullscreen
  - Number keys (1-9)                     → jump to slide N

State:
  - Track current slide index
  - Update URL hash (#slide=N) for deep-linking
  - Read hash on load to resume position

UI:
  - Slide counter "3 / 12" in bottom-right
  - Thin progress bar at bottom of viewport
  - Smooth CSS transitions between slides (opacity + transform)

Touch:
  - Swipe left/right on touch devices

Print:
  @media print {
    - One slide per page
    - Hide navigation controls
    - Force white background for readability
    - page-break-after: always on each .slide
  }
```

### 5. Apply Style Preset

Read STYLE_PRESETS.md and apply the chosen preset's CSS variables and design tokens. Each preset defines:
- Color palette (background, text, accent, heading colors)
- Typography (font stack, sizes, weights)
- Spacing and layout proportions
- Special visual treatments (gradients, borders, shadows)

Apply the preset by setting CSS custom properties on `:root` and using them throughout the slide styles.

### 6. Polish and Refine

- Ensure text doesn't overflow slides (use `overflow: hidden` with reasonable font scaling)
- Verify all slide types render correctly
- Check that code slides have basic syntax styling (use `<pre><code>` with monospace font and a subtle background)
- Ensure images use `object-fit: contain` so they never distort
- Add subtle slide transitions (fade or slide, 300ms ease)

### 7. Deliver

- Write the file to the user's project directory (e.g., `slides.html` or a descriptive name)
- Tell the user how to view it: open in browser, or `python3 -m http.server` for local serving
- Mention keyboard shortcuts: arrow keys to navigate, F for fullscreen, Ctrl+P to print

## Design Principles

1. **Self-contained** — One file, zero dependencies. Must work by double-clicking the file.
2. **Content-first** — Typography and whitespace do the heavy lifting. Minimal decoration.
3. **Accessible** — Sufficient contrast ratios, semantic HTML, keyboard-navigable.
4. **Responsive** — Scales from 1024px presentation mode down to mobile preview.
5. **Printable** — Clean output with `Ctrl+P`, one slide per page.

## Constraints

- No external fonts (use system font stacks, or embed a small subset via base64 if critical)
- No external images unless the user provides URLs — use CSS shapes, gradients, or emoji for decoration
- No JavaScript frameworks — vanilla JS only
- Total file size should stay under 50KB for a typical 10-slide deck
- All CSS in a single `<style>` block, all JS in a single `<script>` block
