# What I Learned Building This Page

This page started as a fill-in-the-blank skeleton for ODSA 2026. Here's everything
I picked up along the way, in the order I actually learned it.

## 1. The basic structure of an HTML page

Every page has the same skeleton: `<!DOCTYPE html>` tells the browser this is
modern HTML, `<head>` holds information *about* the page (title, fonts, favicon)
that nobody sees directly, and `<body>` holds everything that actually shows up.

I also learned to use **semantic tags** instead of generic `<div>`s everywhere —
`<header>` for the top of the page, `<section>` for each block of content,
`<footer>` for the sign-off. Browsers and screen readers understand these tags
have meaning, not just `<div class="header">`.

## 2. CSS variables (custom properties)

Instead of typing `#b3202f` every time I wanted my accent color, I defined it
once at the top:

```css
:root {
    --accent: #b3202f;
}
```

Then used it everywhere with `var(--accent)`. Change the one value at the top,
and every link, border, and icon that uses it updates at once. This is how I
built my whole rainbow palette (`--rainbow-1` through `--rainbow-6`) and reused
it across eyebrows, skill pill borders, and icons without repeating hex codes.


## 3. Typography with Google Fonts

I learned to load fonts from Google Fonts with `<link>` tags in the `<head>`,
then reference them with a **font stack**, my chosen font first, then safe
fallbacks in case it fails to load:

```css
--font-display: 'Fraunces', Georgia, serif;
```

I'm using three fonts for three jobs: Fraunces (serif) for headings, Inter
(sans-serif) for body text, and JetBrains Mono for the small uppercase
"eyebrow" labels above each section — each font doing one job well instead of
one font trying to do everything.

## 4. Inline SVG icons

Instead of emoji, I hand-built small icons directly in the HTML using `<svg>`.
Key things I learned:
- `viewBox` defines the coordinate space the icon is drawn in
- `stroke="currentColor"` lets the icon inherit whatever CSS color I give it,
  so the same icon markup can be tinted differently per instance
- `aria-hidden="true"` tells screen readers to skip purely decorative icons

## 5. CSS gradients, including gradient text

My "Batch of Legacy" caption uses a trick I hadn't seen before — a gradient
applied as a background, then clipped to the shape of the text itself:

```css
.cohort-caption {
    background: linear-gradient(90deg, var(--rainbow-1), var(--rainbow-2), ...);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
}
```

Setting `color: transparent` makes the text invisible, so what actually shows
through is the gradient behind it, clipped to exactly the letterforms.

## 6. Favicons

The small icon in the browser tab isn't automatic: it has to be linked
explicitly:

```html
<link rel="icon" type="image/webp" href="logo.webp">
```

## 13. Git

Alongside the page itself, I used Git to save my changes as I went — a habit
I'm still building, but one I now understand the point of: it's a history of
every version of my work, not just the current one.

## What I'd explore next

- Making the whole page keyboard-navigable and testing it with a screen reader
- Learning just enough JavaScript to make small interactive touches (like the
  hidden click-to-recolor easter egg I peeked at but haven't turned on yet)
- Learning how a build tool (like Vite) would change this workflow once the
  page gets bigger than one file