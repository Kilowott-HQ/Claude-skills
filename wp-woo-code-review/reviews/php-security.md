# PHP Security Reference

## Output Escaping — Zero Tolerance

Every single output must use the correct escaping function.
No exceptions. "I know it's safe" is not an excuse.

| Context | Function | Example |
|---|---|---|
| Plain text in HTML | `esc_html()` | `echo esc_html($title);` |
| HTML attribute value | `esc_attr()` | `<input value="<?php echo esc_attr($val); ?>">` |
| URL in href/src | `esc_url()` | `<a href="<?php echo esc_url($url); ?>">` |
| URL in redirect | `esc_url_raw()` | `wp_redirect(esc_url_raw($url));` |
| Rich HTML content | `wp_kses_post()` | `echo wp_kses_post($content);` |
| JS variable | `wp_json_encode()` | `var data = <?php echo wp_json_encode($data); ?>;` |
| SQL in wpdb | `$wpdb->prepare()` | See database.md |
| Translation strings | `esc_html__()` | `echo esc_html__('Text', 'domain');` |

### Patterns That Are Always Wrong

```php
// ❌ Raw echo of any variable
echo $variable;
echo $_GET['param'];
echo get_post_meta($id, 'key', true);
echo $wpdb->last_result;

// ❌ sprintf without escaping the result
echo sprintf('<a href="%s">%s</a>', $url, $title);

// ✅ sprintf with escaping
echo sprintf(
    '<a href="%s">%s</a>',
    esc_url($url),
    esc_html($title)
);

// ❌ print_r / var_dump in production code
print_r($data);
var_dump($result);
```

---

## Input Sanitization

Sanitize immediately on input, escape on output. Never store unsanitized data.

```php
// Text input
$name = sanitize_text_field($_POST['name']);

// Email
$email = sanitize_email($_POST['email']);

// Integer
$id = absint($_POST['post_id']);
$count = intval($_POST['count']);

// URL
$url = esc_url_raw($_POST['redirect_url']);

// Rich HTML (user-submitted content)
$content = wp_kses_post($_POST['content']);

// Textarea (strips tags)
$bio = sanitize_textarea_field($_POST['bio']);

// Array of allowed values (whitelist pattern)
$allowed_statuses = ['pending', 'processing', 'completed'];
$status = in_array($_POST['status'], $allowed_statuses, true)
    ? $_POST['status']
    : 'pending';
```

---

## Nonces — Required on ALL Forms and AJAX

```php
// GENERATING — in the form output
wp_nonce_field('prefix_action_name', 'prefix_nonce');

// For AJAX
$nonce = wp_create_nonce('prefix_ajax_action');
// Pass to JS: wp_localize_script('handle', 'prefixData', ['nonce' => $nonce]);

// VERIFYING — first thing in the handler, before any processing
// Form submission
if (!isset($_POST['prefix_nonce']) ||
    !wp_verify_nonce(sanitize_text_field(wp_unslash($_POST['prefix_nonce'])), 'prefix_action_name')) {
    wp_die(esc_html__('Security check failed', 'text-domain'));
}

// AJAX handler
check_ajax_referer('prefix_ajax_action', 'nonce');
// or
if (!wp_verify_nonce(sanitize_text_field(wp_unslash($_POST['nonce'])), 'prefix_ajax_action')) {
    wp_send_json_error(['message' => 'Invalid nonce'], 403);
}
```

### Common Nonce Mistakes to Flag

```php
// ❌ Nonce checked after data is already processed
$data = process_data($_POST['data']); // danger: processed before nonce check
if (!wp_verify_nonce($_POST['nonce'], 'action')) { wp_die(); }

// ❌ Nonce field not sanitized before verify
wp_verify_nonce($_POST['nonce'], 'action'); // should sanitize first

// ❌ Using check_admin_referer() on frontend AJAX
check_admin_referer('action'); // only works in admin context
```

---

## Capability Checks

Always verify the user can do what they're trying to do.

```php
// Check before ANY privileged operation
if (!current_user_can('manage_options')) {
    wp_die(esc_html__('You do not have permission to do this.', 'text-domain'));
}

// For AJAX endpoints
if (!current_user_can('edit_posts')) {
    wp_send_json_error(['message' => 'Insufficient permissions'], 403);
}

// For REST API — always use permission_callback, never return true
'permission_callback' => function() {
    return current_user_can('manage_options');
}

// ❌ This is a security hole — never do this
'permission_callback' => '__return_true'
// Unless the endpoint is genuinely public and returns only public data
```

---

## File Operations — High Risk

```php
// ❌ Never use user input directly in file paths
$file = $_GET['file'];
include($file); // path traversal vulnerability

// ✅ Whitelist approach
$allowed_files = ['template-a.php', 'template-b.php'];
$file = sanitize_file_name($_GET['file']);
if (in_array($file, $allowed_files, true)) {
    include(get_template_directory() . '/templates/' . $file);
}

// ✅ Use WordPress file functions
$upload_dir = wp_upload_dir();
$file_path = $upload_dir['basedir'] . '/' . sanitize_file_name($filename);
```

---

## Direct Access Protection

Every PHP file that isn't meant to be accessed directly:

```php
<?php
// At the very top of every plugin/theme PHP file
if (!defined('ABSPATH')) {
    exit;
}
```

---

## Options and Settings — Common Mistakes

```php
// ❌ Storing raw user input in options
update_option('my_setting', $_POST['value']);

// ✅ Sanitize before storing, escape on output
update_option('my_setting', sanitize_text_field($_POST['value']));
echo esc_html(get_option('my_setting'));

// ❌ Trusting option values as safe
$url = get_option('redirect_url');
wp_redirect($url); // stored options can be manipulated

// ✅ Escape even values from the database
wp_redirect(esc_url_raw(get_option('redirect_url')));
```

---

## Environment Safety

```php
// ❌ Debug output in code — must not reach production
error_log('User data: ' . print_r($user, true)); // leaks PII to logs
var_dump($sensitive_data);

// ✅ Gate debug output
if (defined('WP_DEBUG') && WP_DEBUG) {
    error_log('Debug: ' . wp_json_encode($data));
}

// ❌ Direct database credentials in code
$connection = new mysqli('localhost', 'root', 'password', 'wp_db');

// ✅ Always use WordPress database abstraction
global $wpdb;
```

---

## Checklist

- [ ] Every `echo` / `print` uses correct escaping function for context
- [ ] Every `$_POST`, `$_GET`, `$_REQUEST` sanitized immediately on read
- [ ] Nonces present on all forms and AJAX handlers
- [ ] Nonce verified as FIRST operation in handler before any data processing
- [ ] Capability check before every privileged operation
- [ ] No `__return_true` on REST permission callbacks unless endpoint is intentionally public
- [ ] `if (!defined('ABSPATH')) { exit; }` at top of every PHP file
- [ ] No `var_dump`, `print_r`, or unguarded `error_log` in production code
- [ ] File path operations use whitelisted values only
- [ ] Options/settings escaped on output even when retrieved from DB
- [ ] No hardcoded credentials, API keys, or secrets anywhere in code

---

## API Keys and Secrets — Never in the Database as Plaintext

Learned from: NM Wines Stripe multi-account breach risk.

```php
// ❌ Storing payment API keys in ACF options or post meta as plaintext
update_option('stripe_secret_key_dk', 'sk_live_abc123'); // exposed in DB
update_field('stripe_secret_key', $key, 'option');       // ACF plaintext

// ✅ Option 1 — wp-config.php constants (best, never in DB)
// In wp-config.php:
define('STRIPE_SECRET_KEY_DK', 'sk_live_abc123');
define('STRIPE_SECRET_KEY_SE', 'sk_live_xyz456');

// In code — read at runtime, never stored
$secret = defined('STRIPE_SECRET_KEY_DK') ? STRIPE_SECRET_KEY_DK : '';

// ✅ Option 2 — Environment variables (best for hosting that supports it)
$secret = getenv('STRIPE_SECRET_KEY_DK');

// ✅ Option 3 — If DB storage is unavoidable: AES-256-GCM encryption
// Encrypt before storing, decrypt at runtime
// Encryption key must be stored OUTSIDE the database (wp-config constant or env var)
// Never use base64 alone — it is encoding, not encryption
// Never use hashing (MD5, SHA) — not reversible, cannot be sent to payment gateway
```

**Non-negotiables for payment keys:**
- Never store raw in database or ACF options
- Never log or echo any part of a secret key
- Never commit wp-config.php containing keys to Git
- If using encryption: AES-256-GCM with key stored in wp-config, not DB

---

## File Upload — MIME Validation Required

Learned from: NM Wines registration file upload without MIME check.

```php
// ❌ No MIME validation — accepts any file type
$upload = wp_handle_upload($_FILES['document'], ['test_form' => false]);

// ✅ Whitelist allowed MIME types explicitly
add_filter('upload_mimes', function($mimes) {
    // Only allow what you explicitly need — never a wildcard
    return [
        'pdf' => 'application/pdf',
        'jpg|jpeg|jpe' => 'image/jpeg',
        'png' => 'image/png',
    ];
});

$upload = wp_handle_upload($_FILES['document'], [
    'test_form' => false,
    'mimes'     => [
        'pdf'           => 'application/pdf',
        'jpg|jpeg|jpe'  => 'image/jpeg',
    ],
]);

if (isset($upload['error'])) {
    wp_send_json_error(['message' => esc_html($upload['error'])]);
}

// Also validate $_FILES before passing to wp_handle_upload
if (!isset($_FILES['document']) || empty($_FILES['document']['name'])) {
    wp_send_json_error(['message' => 'No file uploaded']);
}
```

---

## Security Headers — Required on All Production Sites

Learned from: Security breach RCA and NM Wines site review.

These go in `.htaccess` or server config. Without them, injected scripts execute freely.

```apache
# .htaccess — security headers
<IfModule mod_headers.c>
    # Force HTTPS — prevents downgrade attacks
    Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"

    # Block clickjacking — prevents embedding in iframes
    Header always set X-Frame-Options "SAMEORIGIN"

    # Prevent MIME sniffing
    Header always set X-Content-Type-Options "nosniff"

    # Referrer policy
    Header always set Referrer-Policy "strict-origin-when-cross-origin"

    # Content Security Policy — adjust trusted sources to your stack
    Header always set Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' https://trusted-cdn.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' https://fonts.gstatic.com; frame-ancestors 'none';"

    # Remove server version info
    Header always unset X-Powered-By
    Header always unset Server
</IfModule>

# Block PHP execution in uploads directory — critical
<Directory "/wp-content/uploads">
    <FilesMatch "\.php$">
        Deny from all
    </FilesMatch>
</Directory>
```

**CSP note:** Start with `Content-Security-Policy-Report-Only` in staging to catch violations before enforcing. Monitor with a reporting endpoint.

---

## robots.txt — Block Admin from Indexing

```
# robots.txt — minimum required
User-agent: *
Disallow: /wp-admin/
Disallow: /wp-includes/
Disallow: /wp-content/plugins/
Allow: /wp-admin/admin-ajax.php

Sitemap: https://example.com/wp-sitemap.xml
```

---

## ACF Output — Always Escape

Learned from: NM Wines unescaped `get_field()` output found in header.php and footer.php.

```php
// ❌ Raw ACF output — never
echo get_field('hero_title');
echo get_field('redirect_url', 'option');
<img src="<?php echo get_field('site_logo', 'option'); ?>">

// ✅ Always escape ACF output for context
echo esc_html(get_field('hero_title'));
echo esc_url(get_field('redirect_url', 'option'));
<img src="<?php echo esc_url(get_field('site_logo', 'option')); ?>" alt="...">

// ✅ Rich HTML ACF fields
echo wp_kses_post(get_field('content_block'));
```

---

## Inline JavaScript in PHP — Use wp_localize_script

Learned from: NM Wines inline JS in PHP across checkout, filter, registration files.

```php
// ❌ Inline JS injected via PHP — hard to maintain, CSP-unfriendly
add_action('wp_footer', function() {
    $nonce = wp_create_nonce('my_action');
    echo '<script>var myNonce = "' . $nonce . '";</script>';
});

// ✅ Use wp_localize_script — proper WordPress pattern
add_action('wp_enqueue_scripts', function() {
    wp_enqueue_script('my-script', get_template_directory_uri() . '/assets/js/my-script.js', ['jquery'], null, true);
    wp_localize_script('my-script', 'myScriptData', [
        'ajaxUrl' => admin_url('admin-ajax.php'),
        'nonce'   => wp_create_nonce('my_action'),
        'homeUrl' => home_url('/'),
    ]);
});

// ✅ For small dynamic values: wp_add_inline_script
wp_add_inline_script('my-script', 'var config = ' . wp_json_encode(['key' => 'value']) . ';', 'before');
```

---

## Updated Checklist

- [ ] Every `echo` / `print` uses correct escaping function for context
- [ ] Every `$_POST`, `$_GET`, `$_REQUEST` sanitized immediately on read
- [ ] Nonces present on all forms and AJAX handlers
- [ ] Nonce verified as FIRST operation in handler before any data processing
- [ ] Capability check before every privileged operation
- [ ] No `__return_true` on REST permission callbacks unless endpoint is intentionally public
- [ ] `if (!defined('ABSPATH')) { exit; }` at the top of every PHP file
- [ ] No `var_dump`, `print_r`, or unguarded `error_log` in production code
- [ ] File path operations use whitelisted values only
- [ ] Options/settings escaped on output even when retrieved from DB
- [ ] No hardcoded credentials, API keys, or secrets in code or DB as plaintext
- [ ] Payment/API keys in wp-config constants or env vars — not ACF, not options table
- [ ] File uploads validate MIME type via explicit whitelist
- [ ] All `get_field()` ACF output escaped before echo
- [ ] Dynamic data passed to JS via `wp_localize_script` — no inline `<script>` injection
- [ ] Security headers configured in .htaccess (HSTS, X-Frame-Options, CSP, X-Content-Type)
- [ ] PHP execution blocked in /uploads directory
- [ ] robots.txt blocks /wp-admin/ from indexing
