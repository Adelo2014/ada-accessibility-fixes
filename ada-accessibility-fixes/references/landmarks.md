# Landmarks, skip link, and redundant links

## Skip to content

Adds a keyboard-accessible "Skip to Content" link that slides into view when focused via Tab, allowing keyboard users to bypass navigation.

**This feature has four required parts. Before adding anything, check whether each part already exists:**

| Part | Check for |
| --- | --- |
| PHP function | `ps_add_skip_content` in `functions.php` |
| Action hook call | `do_action('ps_body_open')` in `header.php` |
| CSS reveal rule | `#skiptocontent` block in any `.css` file |
| Anchor target | `id="main"` on a `<main>` element in the templates |

Run these checks in parallel, then add only what is missing.

**Part 1 — PHP function + hook** (`functions.php`)

Add near the bottom of `functions.php` if `ps_add_skip_content` does not already exist:

```php
// Adds "Skip to Content" link to the top of the page
function ps_add_skip_content() {
  echo '<a href="#main" id="skiptocontent" style="display: none;">SKIP TO CONTENT<i class="fas fa-caret-down small-margin-left"></i></a>';
}
add_action('ps_body_open', 'ps_add_skip_content', 5);
```

**Part 2 — Action hook call** (`header.php`)

The `do_action('ps_body_open')` call must appear immediately after the opening `<body>` tag. Add it if missing:

```php
<body <?php body_class(); ?> style="display: none;" ...>
  <?php
  // Page body open - ADA functions fire here
  do_action('ps_body_open');
  ?>
```

**Part 3 — CSS** (`style.css` or the project's main non-critical stylesheet)

The inline `style="display: none;"` on the link is intentional — it is overridden by `display: block !important` in CSS. The element is visually hidden via `transform` and `opacity`, then revealed on `:focus`. Add if `#skiptocontent` CSS does not already exist:

```css
/* GENERAL > Skip To Content */
#skiptocontent {
	z-index: 10;
	position: fixed;
	padding: 8px;
	display: block !important;
	transform: translateY(-40px);
	opacity: 0;
	background-color: var(--color-secondary);
	color: white;
	transition: all 200ms ease-out;
}

#skiptocontent:focus {
	transform: translateY(0);
	opacity: 1;
}

@media only screen and (max-width: 640px) {
	#skiptocontent {
		display: none !important;
	}
}
```

**Part 4 — Anchor target**

The skip link points to `href="#main"`. Every page template's main content wrapper must use `id="main"`:

```html
<main id="main">
```

Grep for `<main` across all template files. If any `<main>` tag is missing the `id="main"` attribute, add it.

## `<main>` landmark

Every full page template must contain exactly one `<main id="main">` element. The `id="main"` is also the anchor target for the skip-to-content link.

### Which files to check

Only check **full page templates** — files that output a complete HTML page. Read each file before assessing it.

**Include:**

- `page.php`, `index.php`, `search.php`, `404.php`, `single.php`
- `single-*.php` (e.g. `single-attorneys.php`, `single-practices.php`)
- `template-*.php` (all page template files in the project root)

**Exclude — these are partials, not full pages:**

- Anything inside `includes/`, `modules/`, `functions/`
- Files whose name begins with `include-` or `module-`

### `<main>` is completely absent

Add `<main id="main">` wrapping the page body content.

**Placement rules (in priority order):**

1. If the file calls `get_header()` and `get_footer()` — place `<main id="main">` immediately after the closing `?>` of `get_header()`, and `</main>` immediately before `get_footer()`:

```php
<?php get_header(); ?>
<main id="main">
  <div class="row main-inner">
    <!-- existing page content -->
  </div>
</main>
<?php get_footer(); ?>
```

2. If the file does **not** call `get_header()`/`get_footer()` — wrap the outermost content block that represents the page body:

```php
<main id="main">
  <div class="row main-inner">
    <!-- existing page content -->
  </div>
</main>
```

3. If the file already contains `<div id="main">` — convert it to `<main id="main">` and update the closing tag to `</main>`.

### `<main>` exists but is missing `id="main"`

Add the attribute. Preserve any existing classes:

```php
<!-- Before -->
<main class="no-padding">

<!-- After -->
<main id="main" class="no-padding">
```

### Multiple `<main>` elements

Flag for manual review. Do not auto-fix. A page must have exactly one `<main>` landmark.

### Already correct

No action needed. Note it as passing in the summary.

## Redundant links

A link is redundant when it repeats a destination already reachable by a more descriptive link in the same block — most commonly a "Read More" or "View Bio" button that appears alongside a titled heading link inside a loop. Screen readers announce both; keyboard users Tab through both, landing on the same page twice.

**Fix:** Add `tabindex="-1"` and `aria-hidden="true"` to suppress the redundant link from both keyboard navigation and screen readers. Do **not** remove the link — it stays for mouse users.

```php
<!-- Before -->
<a href="<?php echo get_the_permalink(); ?>" class="button outline">Read More</a>

<!-- After -->
<a href="<?php echo get_the_permalink(); ?>" class="button outline" tabindex="-1" aria-hidden="true">Read More</a>
```

### What qualifies as redundant

Read each file to find `<a>` elements whose visible text matches the generic list below. Then check the surrounding context (within the same loop iteration block) for a more descriptive link to the **same `href`**. If both conditions are true, the link is redundant.

**Generic link text that is likely redundant:**
`Read More`, `Learn More`, `View More`, `View Bio`, `View Full Bio`, `View Profile`, `Click Here`, `More`, `Details`

**Generic link text that is NOT redundant** — these are usually the only path to their destination and should not be suppressed:
`View All`, `View All Attorneys`, `View All News`, `View All Videos`, `View Map`, `Get Directions`, `Contact Us`, `Download`, `View All [Anything]`

### All three signals must be present

1. **The link text is generic** — matches the redundant list above
2. **It is inside a PHP loop** — appears within `foreach (...)`, `while (have_posts())`, or a repeated HTML block (look for surrounding `<?php foreach` or `<?php while`)
3. **The same `href` is used by a descriptive link in the same block** — typically a title, heading, or attorney name link earlier in the same loop iteration

If only one or two signals are present, **flag for review instead of auto-fixing.**

If the link already has both `tabindex="-1"` **and** `aria-hidden="true"`, no change is needed. This is how the project handles it in `include-blog.php` and `include-blog-grid.php`.
