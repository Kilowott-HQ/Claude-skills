# JavaScript & Gutenberg Blocks Reference

## Gutenberg Block — Non-Negotiable Rules

```jsx
// ❌ Missing useBlockProps — block won't work correctly in editor
export default function Edit() {
    return <div>Content</div>;
}

// ✅ useBlockProps always on root element
export default function Edit({ attributes, setAttributes }) {
    const blockProps = useBlockProps({
        className: 'my-block',
    });
    return <div {...blockProps}>Content</div>;
}

// ❌ Missing useBlockProps.save() in save.js
export default function save({ attributes }) {
    return <div>Content</div>;
}

// ✅ useBlockProps.save() always on root element
export default function save({ attributes }) {
    const blockProps = useBlockProps.save({
        className: 'my-block',
    });
    return <div {...blockProps}>Content</div>;
}
```

---

## RichText — For All Editable Text

```jsx
// ❌ Plain input for editable text — loses formatting, accessibility
<input
    value={attributes.heading}
    onChange={(e) => setAttributes({ heading: e.target.value })}
/>

// ✅ RichText for headings and body text
<RichText
    tagName="h2"
    value={attributes.heading}
    onChange={(value) => setAttributes({ heading: value })}
    placeholder={__('Enter heading...', 'text-domain')}
    allowedFormats={['core/bold', 'core/italic', 'core/link']}
/>

// In save.js — always RichText.Content
<RichText.Content
    tagName="h2"
    className="block-heading"
    value={attributes.heading}
/>
```

---

## dangerouslySetInnerHTML — Always Sanitize

```jsx
// ❌ XSS vulnerability — never set raw HTML from user input
<div dangerouslySetInnerHTML={{ __html: userContent }} />

// ✅ Sanitize before rendering
// Method 1: Use wp_kses_post equivalent — sanitize on the PHP side before
// storing in block attributes, then trust the stored value
<div dangerouslySetInnerHTML={{ __html: attributes.sanitizedContent }} />

// Method 2: Use DOMPurify for client-side sanitization
import DOMPurify from 'dompurify';
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(content) }} />
```

---

## Block Attributes — Always Typed and Defaulted

```json
// block.json — ❌ Missing types and defaults
{
    "attributes": {
        "heading": {},
        "items": {}
    }
}

// block.json — ✅ Always typed with defaults
{
    "attributes": {
        "heading": {
            "type": "string",
            "default": "Enter your heading"
        },
        "items": {
            "type": "array",
            "default": [
                { "id": 1, "title": "Item One", "description": "" }
            ],
            "items": {
                "type": "object"
            }
        },
        "imageUrl": {
            "type": "string",
            "default": ""
        },
        "imageId": {
            "type": "integer",
            "default": 0
        },
        "isEnabled": {
            "type": "boolean",
            "default": true
        }
    }
}
```

---

## view.js — Frontend Interactions

```js
// ❌ Coupling to Tailwind or CSS class names — breaks on any class change
const buttons = document.querySelectorAll('.text-white.bg-purple-600');
buttons.forEach(btn => btn.addEventListener('click', handler));

// ✅ Always use data- attributes — decoupled from styling
const buttons = document.querySelectorAll('[data-prefix-button]');

// ❌ No DOMContentLoaded guard — may run before DOM exists
const element = document.querySelector('[data-prefix-block]');
element.addEventListener('click', handler); // TypeError if not found

// ✅ Guard against missing elements
function initPrefixBlock() {
    const blocks = document.querySelectorAll('[data-prefix-block]');
    if (!blocks.length) return;

    blocks.forEach(block => {
        const buttons = block.querySelectorAll('[data-prefix-button]');
        buttons.forEach(btn => {
            btn.addEventListener('click', handleClick);
            btn.addEventListener('keydown', function(e) {
                if (e.key === 'Enter' || e.key === ' ') {
                    e.preventDefault();
                    handleClick.call(this, e);
                }
            });
        });
    });
}

// ✅ DOMContentLoaded guard
if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', initPrefixBlock);
} else {
    initPrefixBlock();
}
```

---

## AJAX — Use wp_ajax Hooks or REST API

```js
// ❌ Hardcoded AJAX URL and no nonce
fetch('https://example.com/wp-admin/admin-ajax.php', {
    method: 'POST',
    body: JSON.stringify({ action: 'my_action', data: payload })
});

// ✅ Use localized script data for URL and nonce
// PHP: wp_localize_script('handle', 'prefixData', [
//     'ajaxUrl' => admin_url('admin-ajax.php'),
//     'nonce'   => wp_create_nonce('prefix_ajax'),
// ]);

fetch(prefixData.ajaxUrl, {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({
        action: 'prefix_my_action',
        nonce:  prefixData.nonce,
        data:   JSON.stringify(payload),
    }),
})
.then(r => r.json())
.then(response => {
    if (!response.success) {
        console.error('AJAX error:', response.data);
        return;
    }
    // handle response.data
})
.catch(err => console.error('Request failed:', err));
```

---

## wp_enqueue — Never Enqueue Unconditionally

```php
// ❌ Loads on every single page — slows every page load
add_action('wp_enqueue_scripts', function() {
    wp_enqueue_script('my-heavy-script', get_template_directory_uri() . '/assets/js/heavy.js', [], '1.0', true);
});

// ✅ Load only when needed
add_action('wp_enqueue_scripts', function() {
    if (is_singular('product') || is_cart() || is_checkout()) {
        wp_enqueue_script(
            'prefix-product-script',
            get_template_directory_uri() . '/assets/js/product.js',
            ['jquery'],
            '1.0',
            true // load in footer
        );

        // Localize AFTER enqueue
        wp_localize_script('prefix-product-script', 'prefixData', [
            'ajaxUrl' => admin_url('admin-ajax.php'),
            'nonce'   => wp_create_nonce('prefix_nonce'),
        ]);
    }
});
```

---

## Checklist

- [ ] `useBlockProps()` on root element in edit.js
- [ ] `useBlockProps.save()` on root element in save.js
- [ ] `RichText` used for all editable text — not `<input>` or `<textarea>`
- [ ] `RichText.Content` used in save.js for all RichText attributes
- [ ] All `block.json` attributes have `type` and `default`
- [ ] No `dangerouslySetInnerHTML` with raw user input — sanitized or avoided
- [ ] view.js uses `data-` attribute selectors — no Tailwind class coupling
- [ ] Keyboard handlers (Enter/Space) on all interactive non-button elements
- [ ] `DOMContentLoaded` guard in view.js
- [ ] `aria-pressed` / `aria-expanded` updated on state changes
- [ ] Scripts enqueued conditionally — not on every page
- [ ] AJAX nonce localized via `wp_localize_script`, not hardcoded
- [ ] Scripts loaded in footer (`true` as last param) unless render-blocking is needed

---

## localStorage — Security Risks

Learned from: NM Wines currency checkout — `localStorage.setItem("saved_billing_country", country)`
persisted billing data without XSS protection consideration.

```js
// ❌ Storing sensitive or session-critical data in localStorage
// localStorage is accessible to ALL JavaScript on the page
// Any XSS vulnerability = attacker can read/modify localStorage
localStorage.setItem('billing_country', country);
localStorage.setItem('user_token', token);      // never — XSS theft
localStorage.setItem('cart_data', cartJson);    // never — manipulable

// ✅ Use localStorage only for non-sensitive UI state
// Acceptable: user display preferences, UI state, non-security-relevant hints
localStorage.setItem('sidebar_collapsed', 'true');
localStorage.setItem('last_viewed_tab', 'shipping');

// ✅ For billing/shipping country persistence: use WooCommerce session or PHP
// The server-side session is protected — localStorage is not
WC()->session->set('billing_country', sanitize_text_field($country));

// ✅ If localStorage use is unavoidable: never store anything that affects
// pricing, authentication, permissions, or payment flow
```

---

## Hardcoded Data Maps — Use wp_localize_script

Learned from: NM Wines currency map hardcoded in JS — required code changes for every new currency.

```js
// ❌ Hardcoded currency/country maps in JS — maintenance nightmare
const currencyMap = {
    "NO": "102",
    "SE": "94",
    "DK": "B04",
    "FI": "93",
};
// Adding Norway requires a JS deploy — should be data, not code

// ✅ Pass dynamic data from PHP via wp_localize_script
// PHP side:
wp_localize_script('checkout-script', 'checkoutData', [
    'currencyMap' => prefix_get_country_currency_map(), // from ACF or DB
    'ajaxUrl'     => admin_url('admin-ajax.php'),
    'nonce'       => wp_create_nonce('checkout_action'),
]);

// JS side — reads from localized data, no hardcoded values
const currencyMap = checkoutData.currencyMap || {};
function syncCountryAndCurrency() {
    const country = document.getElementById('billing_country')?.value;
    if (!country || !currencyMap[country]) return;
    // ... use dynamic map
}
```

---

## Updated JavaScript Checklist

- [ ] `useBlockProps()` on root element in edit.js
- [ ] `useBlockProps.save()` on root element in save.js
- [ ] `RichText` used for all editable text
- [ ] `RichText.Content` used in save.js for all RichText attributes
- [ ] All `block.json` attributes have `type` and `default`
- [ ] No `dangerouslySetInnerHTML` with raw user input
- [ ] view.js uses `data-` attribute selectors — no Tailwind class coupling
- [ ] Keyboard handlers (Enter/Space) on all interactive non-button elements
- [ ] `DOMContentLoaded` guard in view.js
- [ ] `aria-pressed` / `aria-expanded` updated on state changes
- [ ] Scripts enqueued conditionally — not on every page
- [ ] AJAX nonce localized via `wp_localize_script`, not hardcoded
- [ ] Scripts loaded in footer unless render-blocking is needed
- [ ] No sensitive/session-critical data in localStorage
- [ ] No hardcoded data maps (currency, country) — pass via wp_localize_script
- [ ] No inline `<script>` tags in PHP output — use wp_localize_script or wp_add_inline_script
