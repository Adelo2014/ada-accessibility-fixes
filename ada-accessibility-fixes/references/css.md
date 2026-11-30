# CSS checks

## `:hover` without `:focus`

Any CSS rule whose selector ends in `:hover` must have an equivalent `:focus` rule with identical declarations. Keyboard users rely on `:focus` for the same visual feedback mouse users get from `:hover`.

**Detection:** Search `.css` files for standalone `:hover {` blocks (i.e., not already comma-joined with `:focus`). For each match, check whether a corresponding `:focus` selector with the same base selector already exists nearby (within ~10 lines or as a comma-joined selector on the same rule). If it does not, add it.

**Fix strategies — in priority order:**

1. **Comma-join** when the existing `:hover` rule has no other selectors and the declarations are short — produces the least diff:

```css
/* Before */
a:hover {
	color: var(--color-alternate);
	text-decoration: none;
}

/* After */
a:hover,
a:focus {
	color: var(--color-alternate);
	text-decoration: none;
}
```

2. **Duplicate as a separate rule** when the `:hover` selector is already comma-joined with other selectors, to keep intent clear:

```css
/* Before */
.nav-link:hover,
.nav-link.active {
	color: white;
}

/* After */
.nav-link:hover,
.nav-link:focus,
.nav-link.active {
	color: white;
}
```

3. **`:focus-visible` variant** — if the project already uses `:focus-visible` elsewhere in the file, match that pattern instead of plain `:focus`.

**Do not add `:focus`** to `:hover` rules that are:

- Already paired with `:focus` or `:focus-visible` (comma-joined or adjacent)
- On elements that are inherently non-focusable and have no `tabindex` (e.g., `div:hover`, `li:hover` with no interactive role) — flag these for manual review instead

## Color contrast — text on white

**Flag only. Do not modify any CSS.**

Check all `color:` property values in `.css` files for sufficient contrast against a white (`#ffffff`) background. The WCAG AA standard requires a minimum ratio of **4.5:1** for normal text.

**Scope:** Only `color:` declarations (foreground text color). Skip `background-color:`, `border-color:`, `box-shadow:`, `fill:`, `stroke:`, and other non-text properties.

### Resolve CSS variables

Before evaluating any color, read the `:root` block (typically in `critical.css`) and build a variable lookup table. Any `color: var(--xxx)` value must be resolved to its hex value before calculating contrast.

### Relative luminance

For each resolved hex color `#rrggbb`:

1. Normalize each channel to 0–1: `c = channel / 255`
2. Linearize: if `c <= 0.04045` → `c / 12.92`, else `((c + 0.055) / 1.055) ^ 2.4`
3. Luminance: `L = 0.2126 × R_linear + 0.7152 × G_linear + 0.0722 × B_linear`

### Contrast against white

White has luminance `L1 = 1.0`.

```
ratio = (1.0 + 0.05) / (L_color + 0.05)
      = 1.05 / (L_color + 0.05)
```

Flag the color if `ratio < 4.5`.

**Threshold:** A color fails if its luminance `L > 0.1833` (derived from: `1.05 / (L + 0.05) < 4.5` → `L > 0.1833`).

### Skip transparent and inherited values

Skip these values entirely — they cannot be evaluated without runtime context:

- `transparent`, `inherit`, `currentColor`, `unset`, `initial`
- `rgba(...)` with alpha < 1 (partially transparent)
- `var(--xxx)` that cannot be resolved from `:root`

### Report

Do not modify files. Output a contrast report table:

```
Color Contrast Report (vs. #ffffff background)
───────────────────────────────────────────────
❌  #0093ff   ratio 2.98:1   css/critical.css:24    --color-secondary
❌  #3e8eb9   ratio 3.12:1   css/subpage-style.css  .bio-sidebar-list li::before
⚠️  Could not resolve: var(--color-dynamic)   style.css:412
```

Include the resolved hex value, the calculated ratio (to 2 decimal places), the file and approximate line number, and the CSS selector or variable name.

## Mobile menu visibility on desktop

**Flag only. Do not modify any CSS or PHP.**

A sighted keyboard user navigating via Tab on a desktop viewport must not be able to reach mobile menu elements — they are invisible but still focusable if `display: none` is not applied at the desktop breakpoint. The project's desktop breakpoint is **1025px** (`min-width: 1025px`).

### Identify mobile menu selectors

Grep CSS files for selectors that contain any of these mobile-specific keywords:

```
mobile-navigation
mobile-menu
mobile-nav
header-mobile
mobile-header
hamburger
nav-toggle
menu-toggle
mobile-buttons
```

Collect every unique selector found (e.g. `#mobile-navigation`, `.header-mobile`, `.mobile-menu-toggle`, `.header-mobile-buttons`).

### Check each selector for a 1025px hide rule

For each mobile selector collected, check whether it appears inside a `@media screen and (min-width: 1025px)` block **with `display: none`**. The rule must use at least `display: none` — `display: none !important` is also acceptable.

```css
/* Correct — selector is hidden at desktop */
@media screen and (min-width: 1025px) {
    .header-mobile {
        display: none;
    }
}
```

### Flag missing or incorrect rules

| Condition | Flag reason |
| --- | --- |
| No `@media (min-width: 1025px)` rule exists for the selector | Not hidden on desktop |
| A 1025px rule exists but does not set `display: none` | Visible or incorrectly overridden on desktop |
| A 1025px rule sets `display: none` but is overridden by a later rule at the same or wider breakpoint | Effectively visible on desktop |

**Do not flag** selectors that only appear inside a `@media (max-width: 1024px)` block — they are already scoped to mobile only and will never apply on desktop.

### PHP templates

Grep PHP template and header files for HTML elements that carry mobile menu identifiers (same keyword list). If any such element is rendered unconditionally in PHP (no `is_mobile()` check or equivalent) and is missing the corresponding CSS hide rule, include it in the flag.

```
Mobile Menu Desktop Visibility Report
──────────────────────────────────────
⚠️  .mobile-menu-toggle — no display:none found at min-width:1025px  (style.css)
⚠️  #mobile-navigation-alt — no display:none found at min-width:1025px  (css/custom.css)
✅  #mobile-navigation — correctly hidden at 1025px  (style.css:779)
✅  .header-mobile — correctly hidden at 1025px  (css/critical.css:771)
```
