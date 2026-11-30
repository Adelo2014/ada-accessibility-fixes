---
name: ada-accessibility-fixes
description: Scans project template and CSS files for common ADA/WCAG accessibility violations and automatically fixes them. Use when auditing web templates for accessibility compliance, fixing ADA errors, or when the user mentions missing alt text, empty links, empty buttons, empty headings, icon-only links, icon-only buttons, missing form labels, aria attributes, hover-only focus states, keyboard accessibility, skip to content button, color contrast, main landmark, redundant links, Read More buttons, mobile menu desktop visibility, autoplay sliders, or pause buttons.
disable-model-invocation: true
---

# ADA Accessibility Fixes

Scan PHP, HTML, template, and CSS files for ADA violations and fix them in place.

Read the matching reference **before** applying that class of fix.

| Check | Read |
| --- | --- |
| Images, empty links, empty headings, form labels, icon-only controls | [references/markup.md](references/markup.md) |
| `:hover` without `:focus`, color contrast, mobile menu on desktop | [references/css.md](references/css.md) |
| Autoplay slider pause buttons | [references/sliders.md](references/sliders.md) |
| Skip to content, `<main id="main">`, redundant Read More links | [references/landmarks.md](references/landmarks.md) |

## Workflow

**1. Discover affected files**

Run these Grep searches in parallel across the project:

```
Pattern: <img(?![^>]*\balt=)[^>]*>            — img missing alt
Pattern: <a\b[^>]*href[^>]*>\s*</a>           — empty anchor
Pattern: <a\b[^>]*>\s*<i\s                    — anchor containing only an icon
Pattern: <a\b[^>]*>\s*<svg\s                  — anchor containing only an SVG
Pattern: <button\b[^>]*>\s*<i\s               — button containing only an icon
Pattern: <button\b[^>]*>\s*<svg\s             — button containing only an SVG
Pattern: <h[1-6][^>]*>\s*</h[1-6]>            — empty heading
Pattern: <input\b(?![^>]*type="hidden")[^>]*> — input missing label
Pattern: :hover\s*\{                          — hover-only focus state (css)
Pattern: (?<!\w)color\s*:\s*[^;]+;            — foreground color values (css)
```

For every `<a>` and `<button>` match from the icon patterns, read the full element in context and confirm **no visible text** is present and **no `aria-label` or `aria-labelledby`** already exists before applying a fix.

For the `<main>` landmark check, do not rely on grep alone — read each full page template and follow [references/landmarks.md](references/landmarks.md).

**2. For each affected file, read and apply fixes** with StrReplace. Contrast and mobile-menu desktop visibility are **flag only**.

## File scope

**HTML/PHP fixes:** `.php`, `.html`, `.twig`, `.htm`

**CSS fixes:** `.css` files in the project

Skip: `vendor/`, `node_modules/`, minified files (`*.min.*`)

## Reporting

After all fixes, print the summary below. If a fix could not be applied with confidence (for example a dynamic PHP `src` with no alt helper), flag it and leave a `<!-- TODO: -->` comment.

```
ADA Fix Summary
───────────────
✅ Fixed  — img alt added:                    N instances across X files
✅ Fixed  — form labels added:               N instances across X files
✅ Fixed  — icon-only buttons/links labelled: N instances across X files
✅ Fixed  — :focus paired with :hover:        N instances across X files
✅ Fixed  — skip to content:                  parts added: [list which of 4 parts were added]
✅ Fixed  — redundant links suppressed:       N instances across X files
✅ Fixed  — <main> landmark added:            N files updated
✅ Fixed  — <main> id="main" added:           N files updated
❌  Flagged — color contrast failures:   N colors below 4.5:1 (see contrast report)
⚠️  Flagged — autoplay sliders (no pause): N sliders (see autoplay report)
⚠️  Flagged — mobile menu on desktop:     N selectors not hidden at 1025px (see mobile report)
⚠️  Flagged — icon-only elements (no context): N instances (manual review needed)
⚠️  Flagged — redundant links (ambiguous): N instances (manual review needed)
⚠️  Flagged — multiple <main> elements:   N files (manual review needed)
⚠️  Flagged — empty headings:            N instances (manual review needed)
⚠️  Flagged — empty anchors:             N instances (manual review needed)
⚠️  Flagged — non-focusable :hover:      N instances (manual review needed)
```

Contrast, autoplay, and mobile-menu report formats are in the matching reference files.
