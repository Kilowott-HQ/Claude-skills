# Accessibility Reference

## WCAG 2.1 AA — The Standard

Enterprise WordPress/WooCommerce sites must meet WCAG 2.1 Level AA.
This is not optional — it's a legal requirement in many markets.

---

## Semantic HTML — Foundation of Accessibility

```html
<!-- ❌ Div soup — screen readers have nothing to work with -->
<div class="header">
  <div class="nav">
    <div class="nav-item">Home</div>
  </div>
</div>
<div class="main">
  <div class="hero">
    <div class="title">Welcome</div>
  </div>
</div>

<!-- ✅ Semantic structure — meaningful to all users -->
<header>
  <nav aria-label="Main navigation">
    <a href="/">Home</a>
  </nav>
</header>
<main>
  <section aria-labelledby="hero-heading">
    <h1 id="hero-heading">Welcome</h1>
  </section>
</main>
```

---

## Heading Hierarchy — Never Skip Levels

```html
<!-- ❌ Skips from h1 to h3 — confuses screen reader users -->
<h1>Page Title</h1>
<h3>Section</h3>
<h5>Subsection</h5>

<!-- ✅ Sequential hierarchy -->
<h1>Page Title</h1>
  <h2>Section</h2>
    <h3>Subsection</h3>
  <h2>Another Section</h2>

<!-- ❌ Multiple h1 on a page -->
<h1>Page Title</h1>
<h1>Hero Title</h1>

<!-- ✅ One h1 per page, always -->
<h1>Page Title</h1>
<h2>Hero Subheading</h2>
```

---

## Interactive Elements — Keyboard Accessible

Every clickable thing must be reachable and operable via keyboard.

```html
<!-- ❌ div click handler — not focusable, not keyboard accessible -->
<div class="btn" onclick="doSomething()">Click me</div>

<!-- ✅ Use <button> for actions -->
<button type="button" onclick="doSomething()">Click me</button>

<!-- ✅ If you must use a non-button element — add full keyboard support -->
<div
    role="button"
    tabindex="0"
    aria-pressed="false"
    onclick="doSomething()"
    onkeydown="if(event.key==='Enter'||event.key===' '){doSomething()}"
>
    Click me
</div>

<!-- ❌ Links without href — not keyboard focusable by default -->
<a onclick="doSomething()">Action</a>

<!-- ✅ Use button for actions, anchor only for navigation -->
<a href="/destination">Navigate</a>
<button type="button">Perform action</button>
```

---

## Images — Alt Text Rules

```html
<!-- ❌ No alt attribute -->
<img src="hero.jpg">

<!-- ❌ Filename as alt text — meaningless -->
<img src="hero-image-v2-final.jpg" alt="hero-image-v2-final.jpg">

<!-- ❌ "Image of" or "Photo of" — redundant, screen readers already announce images -->
<img src="team.jpg" alt="Image of our team">

<!-- ✅ Descriptive, contextual alt text -->
<img src="team.jpg" alt="The Acme team of 12 engineers at our 2024 company retreat">

<!-- ✅ Decorative images get empty alt — screen readers skip them -->
<img src="divider.svg" alt="" role="presentation">

<!-- ✅ Icons used as buttons need aria-label on parent, empty alt on img -->
<button type="button" aria-label="Close dialog">
    <img src="close.svg" alt="">
</button>

<!-- ✅ Icons that are SVG — use title or aria-label -->
<svg aria-hidden="true" focusable="false">
    <use href="#icon-search"></use>
</svg>
<span class="sr-only">Search</span>
```

---

## Forms — Labels and Error States

```html
<!-- ❌ No label — screen reader reads "text field, blank" with no context -->
<input type="email" placeholder="Email address">

<!-- ✅ Visible label associated via for/id -->
<label for="billing-email">Email address</label>
<input type="email" id="billing-email" name="billing_email" autocomplete="email">

<!-- ✅ For visually hidden labels (e.g. search) -->
<label for="search" class="sr-only">Search products</label>
<input type="search" id="search" name="s" placeholder="Search...">

<!-- ❌ Error message not associated with field -->
<input type="email" id="email" class="error">
<span class="error-msg">Please enter a valid email</span>

<!-- ✅ Error associated with field via aria-describedby -->
<input
    type="email"
    id="email"
    aria-invalid="true"
    aria-describedby="email-error"
>
<span id="email-error" class="error-msg" role="alert">
    Please enter a valid email address
</span>
```

---

## Color Contrast — WCAG AA Minimum

```css
/* WCAG AA requirements:
   Normal text (< 18pt): minimum 4.5:1 contrast ratio
   Large text (≥ 18pt bold or ≥ 24pt): minimum 3:1
   UI components and graphical objects: minimum 3:1 */

/* ❌ Light gray text on white — fails 4.5:1 */
.body-text {
    color: #999999; /* 2.85:1 on white — FAIL */
    background: #ffffff;
}

/* ✅ Sufficient contrast */
.body-text {
    color: #595959; /* 7:1 on white — PASS */
}

/* ❌ White text on light brand color */
.badge {
    color: #ffffff;
    background: #a0c4ff; /* 2.3:1 — FAIL */
}

/* ✅ Dark text on light background OR ensure sufficient contrast */
.badge {
    color: #003d99; /* 8.6:1 on #a0c4ff — PASS */
    background: #a0c4ff;
}
```

Tools to check: WebAIM Contrast Checker, Chrome DevTools Accessibility panel.

---

## Focus Indicators — Never Remove

```css
/* ❌ Removes focus indicator — keyboard users lose their position */
*:focus {
    outline: none;
}

button:focus {
    outline: 0;
}

/* ✅ Enhance the focus indicator instead of removing it */
:focus-visible {
    outline: 2px solid var(--wp--preset--color--primary);
    outline-offset: 2px;
}

/* ✅ Custom focus style that's visible on any background */
:focus-visible {
    outline: 3px solid #005fcc;
    outline-offset: 3px;
    border-radius: 2px;
}
```

---

## ARIA — Use Correctly or Not at All

Bad ARIA is worse than no ARIA. Only add ARIA attributes that are needed.

```html
<!-- ❌ Redundant ARIA on semantic elements -->
<button role="button">Click</button>       <!-- button already has role="button" -->
<nav role="navigation">Menu</nav>           <!-- nav already has implicit role -->
<h2 aria-level="2">Heading</h2>            <!-- h2 already has level 2 -->

<!-- ✅ ARIA where HTML semantics are insufficient -->
<div role="dialog" aria-modal="true" aria-labelledby="dialog-title">
    <h2 id="dialog-title">Confirm Action</h2>
</div>

<button aria-expanded="false" aria-controls="dropdown-menu">
    Menu
</button>
<ul id="dropdown-menu" hidden>
    <li><a href="/">Home</a></li>
</ul>

<!-- ✅ Live regions for dynamic content -->
<div aria-live="polite" aria-atomic="true" id="cart-count">
    3 items in cart
</div>
```

---

## WooCommerce Accessibility

```html
<!-- ❌ Custom add-to-cart button without proper labelling -->
<button class="add-to-cart">Add</button>

<!-- ✅ Clear, product-specific label -->
<button
    class="add-to-cart"
    aria-label="Add Wireless Headphones to cart"
    data-product-id="<?php echo absint($product->get_id()); ?>"
>
    Add to cart
</button>

<!-- ❌ Price without context -->
<span>$29.99</span>

<!-- ✅ Price with accessible context -->
<span class="price">
    <span class="sr-only">Price: </span>
    <?php echo wp_kses_post($product->get_price_html()); ?>
</span>
```

---

## Skip Navigation — Required

```html
<!-- At very start of <body> — allows keyboard users to skip repeated navigation -->
<a href="#main-content" class="skip-link">Skip to main content</a>

<!-- CSS to show only on focus -->
<style>
.skip-link {
    position: absolute;
    transform: translateY(-100%);
    transition: transform 0.3s;
}
.skip-link:focus {
    transform: translateY(0);
}
</style>

<main id="main-content" tabindex="-1">
    <!-- Page content -->
</main>
```

---

## Checklist

- [ ] One `<h1>` per page — no skipped heading levels
- [ ] Semantic HTML used (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, `<button>`, `<a>`)
- [ ] All `<img>` have `alt` attribute — descriptive for content, empty for decorative
- [ ] All form inputs have associated `<label>` elements
- [ ] Form errors use `aria-invalid` and `aria-describedby`
- [ ] No `outline: none` / `outline: 0` without custom focus replacement
- [ ] Color contrast meets 4.5:1 for body text, 3:1 for large text and UI
- [ ] All interactive elements keyboard focusable and operable
- [ ] Enter and Space trigger click actions on non-button interactive elements
- [ ] No ARIA roles that duplicate native HTML semantics
- [ ] `aria-expanded`, `aria-pressed`, `aria-selected` updated dynamically via JS
- [ ] `aria-live` regions used for dynamic content updates (cart count, alerts)
- [ ] Skip navigation link present as first focusable element
- [ ] WooCommerce add-to-cart buttons have product-specific aria-label
