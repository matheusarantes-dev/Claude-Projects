# Style Presets for Frontend Slides

Each preset defines CSS custom properties applied to `:root`. Use these tokens throughout the slide styles for consistent theming.

---

## minimal-light (Default)

Clean, modern, whitespace-heavy. Best for technical and professional presentations.

```css
:root {
  /* Colors */
  --bg-primary: #ffffff;
  --bg-secondary: #f8f9fa;
  --bg-code: #f1f3f5;
  --text-primary: #212529;
  --text-secondary: #495057;
  --text-muted: #868e96;
  --accent: #228be6;
  --accent-light: #d0ebff;
  --border: #dee2e6;

  /* Typography */
  --font-heading: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-body: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-mono: "SF Mono", "Cascadia Code", "Fira Code", Consolas, monospace;
  --size-title: clamp(2.5rem, 5vw, 4rem);
  --size-heading: clamp(1.75rem, 3.5vw, 2.75rem);
  --size-body: clamp(1.1rem, 2vw, 1.5rem);
  --size-small: clamp(0.85rem, 1.5vw, 1.1rem);
  --size-code: clamp(0.8rem, 1.4vw, 1rem);
  --weight-heading: 700;
  --weight-body: 400;
  --line-height: 1.6;

  /* Layout */
  --slide-padding: 6rem 8rem;
  --content-max-width: 900px;
  --gap: 1.5rem;
  --radius: 8px;

  /* Effects */
  --shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  --transition: 300ms ease;
}
```

**Visual traits:** No borders on slides. Accent color used sparingly for links, highlights, and progress bar. Section dividers use a centered large heading with muted subtitle.

---

## dark-modern

Dark background with vibrant accents. Good for developer talks, demos, and evening events.

```css
:root {
  /* Colors */
  --bg-primary: #1a1b26;
  --bg-secondary: #24283b;
  --bg-code: #1e2030;
  --text-primary: #c0caf5;
  --text-secondary: #a9b1d6;
  --text-muted: #565f89;
  --accent: #7aa2f7;
  --accent-light: #3d59a1;
  --border: #3b4261;

  /* Typography */
  --font-heading: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-body: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-mono: "SF Mono", "Cascadia Code", "Fira Code", Consolas, monospace;
  --size-title: clamp(2.5rem, 5vw, 4rem);
  --size-heading: clamp(1.75rem, 3.5vw, 2.75rem);
  --size-body: clamp(1.1rem, 2vw, 1.5rem);
  --size-small: clamp(0.85rem, 1.5vw, 1.1rem);
  --size-code: clamp(0.8rem, 1.4vw, 1rem);
  --weight-heading: 700;
  --weight-body: 400;
  --line-height: 1.6;

  /* Layout */
  --slide-padding: 6rem 8rem;
  --content-max-width: 900px;
  --gap: 1.5rem;
  --radius: 8px;

  /* Effects */
  --shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
  --transition: 300ms ease;
}
```

**Visual traits:** Subtle glow on accent elements (`box-shadow: 0 0 20px var(--accent-light)`). Code blocks with slightly lighter background. Title slides may use a gradient text effect with `background-clip: text`.

---

## corporate-blue

Professional and structured. Best for business presentations, quarterly reviews, and stakeholder updates.

```css
:root {
  /* Colors */
  --bg-primary: #ffffff;
  --bg-secondary: #edf2ff;
  --bg-code: #f0f4fa;
  --text-primary: #1e293b;
  --text-secondary: #475569;
  --text-muted: #94a3b8;
  --accent: #1d4ed8;
  --accent-light: #bfdbfe;
  --border: #cbd5e1;

  /* Typography */
  --font-heading: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-body: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-mono: "SF Mono", "Cascadia Code", Consolas, monospace;
  --size-title: clamp(2.25rem, 4.5vw, 3.5rem);
  --size-heading: clamp(1.5rem, 3vw, 2.5rem);
  --size-body: clamp(1rem, 1.8vw, 1.35rem);
  --size-small: clamp(0.8rem, 1.4vw, 1rem);
  --size-code: clamp(0.75rem, 1.3vw, 0.95rem);
  --weight-heading: 700;
  --weight-body: 400;
  --line-height: 1.65;

  /* Layout */
  --slide-padding: 5rem 7rem;
  --content-max-width: 880px;
  --gap: 1.25rem;
  --radius: 6px;

  /* Effects */
  --shadow: 0 1px 4px rgba(30, 41, 59, 0.1);
  --transition: 250ms ease;
}
```

**Visual traits:** A thin accent-colored bar at the top of each slide (4px). Title slides have a solid accent background with white text. Section dividers use accent background. Comparison slides get bordered cards.

---

## warm-earth

Warm, organic tones. Good for education, storytelling, non-profit, and design presentations.

```css
:root {
  /* Colors */
  --bg-primary: #fefcf9;
  --bg-secondary: #f7f0e8;
  --bg-code: #f3ece2;
  --text-primary: #3d2e1e;
  --text-secondary: #6b5744;
  --text-muted: #9c8b7a;
  --accent: #c05621;
  --accent-light: #fde0cc;
  --border: #e2d5c5;

  /* Typography */
  --font-heading: Georgia, "Times New Roman", serif;
  --font-body: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-mono: "SF Mono", "Cascadia Code", Consolas, monospace;
  --size-title: clamp(2.5rem, 5vw, 4rem);
  --size-heading: clamp(1.75rem, 3.5vw, 2.75rem);
  --size-body: clamp(1.1rem, 2vw, 1.5rem);
  --size-small: clamp(0.85rem, 1.5vw, 1.1rem);
  --size-code: clamp(0.8rem, 1.4vw, 1rem);
  --weight-heading: 700;
  --weight-body: 400;
  --line-height: 1.7;

  /* Layout */
  --slide-padding: 6rem 8rem;
  --content-max-width: 860px;
  --gap: 1.5rem;
  --radius: 12px;

  /* Effects */
  --shadow: 0 2px 6px rgba(61, 46, 30, 0.08);
  --transition: 350ms ease;
}
```

**Visual traits:** Serif headings for warmth. Rounded corners on cards and code blocks. Quote slides use a large decorative accent-colored quotation mark. Subtle paper-like texture via a faint CSS gradient on `--bg-primary`.

---

## high-contrast

Maximum readability and accessibility. Good for large venues, projectors, and accessibility-focused events.

```css
:root {
  /* Colors */
  --bg-primary: #000000;
  --bg-secondary: #1a1a1a;
  --bg-code: #111111;
  --text-primary: #ffffff;
  --text-secondary: #e0e0e0;
  --text-muted: #a0a0a0;
  --accent: #ffd60a;
  --accent-light: #3d3400;
  --border: #404040;

  /* Typography */
  --font-heading: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-body: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-mono: "SF Mono", "Cascadia Code", "Fira Code", Consolas, monospace;
  --size-title: clamp(3rem, 6vw, 5rem);
  --size-heading: clamp(2rem, 4vw, 3.25rem);
  --size-body: clamp(1.25rem, 2.2vw, 1.75rem);
  --size-small: clamp(1rem, 1.7vw, 1.25rem);
  --size-code: clamp(0.9rem, 1.5vw, 1.15rem);
  --weight-heading: 800;
  --weight-body: 400;
  --line-height: 1.5;

  /* Layout */
  --slide-padding: 6rem 8rem;
  --content-max-width: 950px;
  --gap: 2rem;
  --radius: 4px;

  /* Effects */
  --shadow: none;
  --transition: 200ms ease;
}
```

**Visual traits:** No decorative elements. Bold yellow accent on black. Larger base font sizes. No shadows or gradients. Sharp corners. Maximum contrast ratios (21:1 for primary text).

---

## gradient-vibrant

Bold gradients and vivid colors. Good for startup pitches, product launches, and creative showcases.

```css
:root {
  /* Colors */
  --bg-primary: #0f0f1a;
  --bg-secondary: #1a1a2e;
  --bg-code: #16162a;
  --text-primary: #f0f0f5;
  --text-secondary: #c8c8d8;
  --text-muted: #7878a0;
  --accent: #a855f7;
  --accent-light: #3b1d6e;
  --border: #2d2d4a;
  --gradient-primary: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  --gradient-accent: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  --gradient-warm: linear-gradient(135deg, #fa709a 0%, #fee140 100%);

  /* Typography */
  --font-heading: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-body: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-mono: "SF Mono", "Cascadia Code", "Fira Code", Consolas, monospace;
  --size-title: clamp(2.75rem, 5.5vw, 4.5rem);
  --size-heading: clamp(1.75rem, 3.5vw, 2.75rem);
  --size-body: clamp(1.1rem, 2vw, 1.5rem);
  --size-small: clamp(0.85rem, 1.5vw, 1.1rem);
  --size-code: clamp(0.8rem, 1.4vw, 1rem);
  --weight-heading: 800;
  --weight-body: 400;
  --line-height: 1.6;

  /* Layout */
  --slide-padding: 6rem 8rem;
  --content-max-width: 900px;
  --gap: 1.5rem;
  --radius: 16px;

  /* Effects */
  --shadow: 0 4px 20px rgba(168, 85, 247, 0.15);
  --transition: 400ms cubic-bezier(0.4, 0, 0.2, 1);
}
```

**Visual traits:** Title slides use `--gradient-primary` as background. Section dividers use gradient text (`background-clip: text`). Cards and code blocks have a subtle gradient border (via `border-image` or pseudo-element). Rounded corners (16px). Smooth, slightly slower transitions.

---

## Applying a Preset

In the generated HTML, set all CSS custom properties from the chosen preset on `:root`, then reference them throughout:

```css
/* Example usage in slide styles */
.slide {
  background: var(--bg-primary);
  color: var(--text-primary);
  padding: var(--slide-padding);
  font-family: var(--font-body);
  font-size: var(--size-body);
  line-height: var(--line-height);
}

.slide h1, .slide h2 {
  font-family: var(--font-heading);
  font-weight: var(--weight-heading);
  color: var(--text-primary);
}

.slide h1 { font-size: var(--size-title); }
.slide h2 { font-size: var(--size-heading); }

.slide code, .slide pre {
  font-family: var(--font-mono);
  font-size: var(--size-code);
  background: var(--bg-code);
  border-radius: var(--radius);
}

.progress-bar {
  background: var(--accent);
  transition: width var(--transition);
}
```

## Custom Presets

If the user provides specific brand colors or design requirements, create a custom preset following the same variable structure. Use the closest built-in preset as a starting point and override the relevant tokens.
