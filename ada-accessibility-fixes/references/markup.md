# Markup fixes

## `<img>` — Missing `alt`

Priority order for alt text value:

1. **Adjacent `<figcaption>`** — use its text content
2. **Filename** — convert slug to title case: `attorney-portrait.jpg` → `"Attorney portrait"`. Strip generic names (`image-123`, `img_001`, `photo`, `picture`) → use `alt=""`
3. **PHP dynamic `src`** — the alt must also be dynamic; use the existing WordPress `alt` helper or add `alt=""` as a placeholder and leave a `<!-- TODO: dynamic alt -->` comment
4. **No context available** → `alt=""`

```html
<!-- Before -->
<img src="/wp-content/uploads/attorney-portrait.jpg">

<!-- After — context available -->
<img src="/wp-content/uploads/attorney-portrait.jpg" alt="Attorney portrait">

<!-- After — generic filename -->
<img src="/wp-content/uploads/image-157.jpg" alt="">

<!-- After — PHP src -->
<img src="<?php echo esc_url($img['url']); ?>" alt="<?php echo esc_attr($img['alt']); ?>">
```

## `<a>` — Empty anchor

1. **`href` is a real URL/path** — derive label from the URL slug: `/about-us` → `"About Us"`, `/wp-content/uploads/file.pdf` → `"PDF Download"`
2. **`href="#"` with no content** — add `aria-label="[TODO: Add link label]"` and leave a comment
3. **Icon-only links** — add `aria-label` from context + `aria-hidden="true"` on the inner icon

```html
<!-- Before -->
<a href="#"></a>

<!-- After -->
<a href="#" aria-label="[TODO: Add link label]"><!-- TODO: add visible or sr-only text --></a>
```

## `<hN>` — Empty heading

Do **not** auto-fill empty headings. They require editorial input. Instead:

1. Add an HTML comment flagging the issue
2. Report it to the user as requiring manual review

```html
<!-- Before -->
<h2></h2>

<!-- After -->
<h2><!-- TODO: Empty heading — add content or remove this element --></h2>
```

## `<input>` / `<textarea>` / `<select>` — Missing `<label>`

Check whether a `<label for="[id]">` already exists anywhere in the same `<form>` block before adding one.

Label text priority:

1. **`placeholder` attribute** — use its value
2. **`name` attribute** — convert to title case: `first_name` → `"First Name"`
3. **`id` attribute** — convert to title case
4. **No context** → `[TODO: Add label]`

Insert the `<label>` immediately before the `<input>`.

```html
<!-- Before -->
<input id="name" type="text" placeholder="Name">
<input id="email" type="email" placeholder="Email">

<!-- After -->
<label for="name">Name</label>
<input id="name" type="text" placeholder="Name">
<label for="email">Email</label>
<input id="email" type="email" placeholder="Email">
```

## Icon-only buttons and links

A button or link whose only content is one or more `<i>`, `<svg>`, or `<img>` elements — with no surrounding visible text — is invisible to screen readers unless it has an accessible name. This includes social media icon links, mobile close buttons, search triggers, and any other icon-driven interactive element.

**Do not apply this rule if the element already has:**

- An `aria-label` or `aria-labelledby` attribute
- A `<span class="visually-hidden">` or `<span class="sr-only">` with non-empty text inside
- An inner `<svg>` with a `<title>` child element
- An inner `<img>` with a non-empty `alt` attribute (the `alt` serves as the accessible name)

**Fix:** Add `aria-label` to the `<a>` or `<button>` element. Add `aria-hidden="true"` to all icon elements inside it.

**Deriving `aria-label` — priority order:**

1. **Social media URL in `href`** — derive from domain:

| Domain | Label |
| --- | --- |
| `facebook.com` | `Facebook` |
| `twitter.com` or `x.com` | `Twitter / X` |
| `linkedin.com` | `LinkedIn` |
| `instagram.com` | `Instagram` |
| `youtube.com` | `YouTube` |
| `tiktok.com` | `TikTok` |

2. **Font Awesome class name** — strip `fa-` / `fab-` prefix, convert to title case:
   - `fa-search` → `Search`, `fa-phone` → `Phone`, `fa-envelope` → `Email`, `fa-bars` → `Menu`, `fa-times` → `Close`

3. **`title` attribute on the element** — use as-is

4. **Adjacent visible text context** (e.g., a sibling `<span>` or nearby heading) — use that text

5. **No context available** → `aria-label="[TODO: Add accessible name]"` and leave a `<!-- TODO: icon-only, needs label -->` comment

```html
<!-- Before — social icon link -->
<a href="https://www.facebook.com/firm-name"><i class="fab fa-facebook-f"></i></a>

<!-- After -->
<a href="https://www.facebook.com/firm-name" aria-label="Facebook"><i class="fab fa-facebook-f" aria-hidden="true"></i></a>

<!-- Before — icon-only button -->
<button class="mobile-close"><i class="fas fa-times"></i></button>

<!-- After -->
<button class="mobile-close" aria-label="Close"><i class="fas fa-times" aria-hidden="true"></i></button>

<!-- Before — search trigger -->
<a href="#search"><i class="fa fa-search"></i></a>

<!-- After -->
<a href="#search" aria-label="Search"><i class="fa fa-search" aria-hidden="true"></i></a>
```
