# Architecture Reference

## The Core Rule

**Themes handle presentation. Plugins handle functionality.**

If functionality (custom post types, taxonomies, shortcodes, custom queries,
business logic) lives in a theme, it disappears when the theme changes.
If it belongs to the site and not the design, it belongs in a plugin.

---

## Naming — Prefix Everything

Without a prefix, function names collide with WordPress core, plugins, or
other themes and cause fatal errors that are hard to diagnose.

```php
// ❌ Collides with anything — will cause fatal on conflict
function get_products() { }
class Product_Handler { }
define('VERSION', '1.0.0');
$my_global = 'value';

// ✅ Always prefix with project/client identifier
function acme_get_products() { }
class Acme_Product_Handler { }
define('ACME_PLUGIN_VERSION', '1.0.0');
$acme_global = 'value';
```

---

## Plugin File Structure

```
wp-content/plugins/acme-feature/
├── acme-feature.php          ← Main file with plugin header and bootstrap only
├── includes/
│   ├── class-acme-feature.php    ← Core class
│   ├── class-acme-admin.php      ← Admin-specific code
│   ├── class-acme-api.php        ← REST API endpoints
│   └── class-acme-woocommerce.php ← WooCommerce integration
├── assets/
│   ├── js/
│   └── css/
├── templates/                ← Frontend template files
├── languages/                ← .pot and .po files
└── readme.txt
```

**Main plugin file should only:**
- Define the plugin header comment
- Define constants (version, paths)
- Include the main class file
- Call the bootstrap function on the right hook

```php
<?php
/**
 * Plugin Name: Acme Feature
 * Plugin URI: https://example.com
 * Description: Description
 * Version: 1.0.0
 * Author: Author
 * Text Domain: acme-feature
 * Domain Path: /languages
 */

if (!defined('ABSPATH')) exit;

define('ACME_PLUGIN_VERSION', '1.0.0');
define('ACME_PLUGIN_PATH', plugin_dir_path(__FILE__));
define('ACME_PLUGIN_URL', plugin_dir_url(__FILE__));

require_once ACME_PLUGIN_PATH . 'includes/class-acme-feature.php';

function acme_init() {
    return Acme_Feature::get_instance();
}
add_action('plugins_loaded', 'acme_init');
```

---

## Singleton Pattern for Plugin Main Class

```php
class Acme_Feature {

    private static $instance = null;

    public static function get_instance() {
        if (null === self::$instance) {
            self::$instance = new self();
        }
        return self::$instance;
    }

    private function __construct() {
        $this->init_hooks();
    }

    private function init_hooks() {
        add_action('init', [$this, 'register_post_types']);
        add_action('rest_api_init', [$this, 'register_endpoints']);

        if (is_admin()) {
            add_action('admin_menu', [$this, 'register_admin_menu']);
        }
    }

    // Hook callbacks are public methods — never inline closures for removable hooks
    public function register_post_types() { }
    public function register_endpoints() { }
    public function register_admin_menu() { }
}
```

---

## Hooks — Architecture Rules

```php
// ❌ Hook callback as anonymous closure — cannot be removed
add_action('init', function() {
    register_post_type('acme_product', $args);
});

// ✅ Named function or class method — can be removed, tested, overridden
add_action('init', 'acme_register_post_type');
add_action('init', [$this, 'register_post_type']); // class method

// ❌ Hooking into init for everything — including heavy work
add_action('init', 'acme_load_everything');

// ✅ Use the right hook for the right thing
add_action('init', 'acme_register_post_types');         // post types
add_action('rest_api_init', 'acme_register_endpoints'); // REST API
add_action('wp_enqueue_scripts', 'acme_enqueue_assets'); // assets
add_action('admin_init', 'acme_admin_setup');            // admin only
add_action('woocommerce_init', 'acme_wc_integration');   // WC integration
```

---

## Activation / Deactivation / Uninstall

```php
// Activation — create tables, add default options
register_activation_hook(__FILE__, 'acme_activate');
function acme_activate() {
    acme_create_tables();
    add_option('acme_version', ACME_PLUGIN_VERSION, '', false);
    flush_rewrite_rules(); // only if registering post types/taxonomies
}

// Deactivation — flush caches, don't delete data
register_deactivation_hook(__FILE__, 'acme_deactivate');
function acme_deactivate() {
    flush_rewrite_rules();
}

// Uninstall — clean up everything (separate file, not a hook)
// In uninstall.php:
if (!defined('WP_UNINSTALL_PLUGIN')) exit;
delete_option('acme_setting');
// Drop custom tables if created
```

---

## Avoid These Architecture Anti-Patterns

```php
// ❌ Business logic in template files
// In templates/product-card.php:
$price = $wpdb->get_var("SELECT..."); // db query in template
if ($user_id = get_current_user_id()) {
    update_user_meta($user_id, 'last_seen_product', $product_id); // side effect in template
}

// ✅ Templates only render — data prepared in functions/classes
// In functions.php or a class:
function acme_get_product_card_data($product_id) {
    return [
        'price' => ...,
        'title' => ...,
    ];
}
// Template only does: $data = acme_get_product_card_data($id); echo $data['title'];

// ❌ Modifying WordPress or WooCommerce core files
// In /wp-includes/functions.php — NEVER
// In /wp-content/plugins/woocommerce/includes/class-wc-cart.php — NEVER

// ✅ Use hooks and template overrides
add_filter('woocommerce_cart_item_price', 'acme_modify_cart_price', 10, 3);

// ❌ Using update_option() for runtime state that changes per-request
update_option('current_step', $step); // writes to DB on every page load

// ✅ Use session or transient for temporary state
WC()->session->set('acme_step', $step);
```

---

## Multisite Considerations

```php
// ❌ Assumes single site — breaks on multisite
$table = $wpdb->prefix . 'my_table'; // OK for single site
get_option('my_setting'); // returns option from current site only

// ✅ Multisite-aware if plugin is network-activated
if (is_multisite() && is_plugin_active_for_network(plugin_basename(__FILE__))) {
    get_site_option('my_network_setting');
}

// ❌ Hardcoded site URL
$url = 'https://example.com/wp-json/acme/v1/data';

// ✅ Use WordPress URL functions
$url = rest_url('acme/v1/data');
$url = home_url('/custom-page/');
$url = get_permalink($post_id);
```

---

## Checklist

- [ ] All functions, classes, constants, globals prefixed with project identifier
- [ ] Functionality (CPTs, taxonomies, business logic) in plugin, not theme
- [ ] Main plugin file contains bootstrap only — no business logic
- [ ] Hook callbacks are named functions or class methods — not anonymous closures for hooks that may need to be removed
- [ ] Correct hook used for each operation (rest_api_init, admin_init, etc.)
- [ ] Activation, deactivation, and uninstall hooks registered and implemented
- [ ] No database queries or side effects in template files
- [ ] No core or plugin file modifications — hooks and template overrides only
- [ ] Transient/session used for runtime state — not options table
- [ ] Hardcoded URLs replaced with `home_url()`, `rest_url()`, `get_permalink()`
- [ ] Multisite compatibility considered if plugin may be network-activated

---

## Plugin Risk Classification — Mandatory Before Installing

Learned from: Security breach RCA — File Manager plugin allowed filesystem access from wp-admin,
exploited as primary attack vector.

```
BANNED — Never install on production:
- File Manager (any) — gives filesystem access from browser, exploit history
- Any plugin that modifies core WordPress files
- Any plugin with < 3.0 rating on WordPress.org
- Nulled / pirated plugins — 100% contain malware

HIGH RISK — Require security review before installing:
- Elementor add-ons that handle user roles, registration, or filesystem
- Plugins that extend admin authentication
- Payment gateway plugins (must extend WC_Payment_Gateway)
- Any plugin that adds REST endpoints (review permission callbacks)

MEDIUM RISK — Require capability review:
- Page builders, form plugins
- Any plugin that creates custom database tables
- Import/export plugins

LOW RISK — Standard vetting:
- SEO, caching, analytics plugins
- Translation plugins
- Image optimization (check ratings and compatibility)
```

**Before installing any plugin:**
1. Check WordPress.org rating and support thread for active issues
2. Check last update date — unmaintained plugins are attack surface
3. Review capabilities it requests (does it need more than it should?)
4. Check active install count and whether author responds to issues
5. NEVER install zip files directly on server — use wp-admin or WP-CLI

---

## Server Hygiene — Files That Must Not Exist in Production

Learned from: NM Wines site review — backup files, plugin zips, and versioned files found on server.

```
Files that must NEVER exist on a production server:

❌ Versioned backup files
   functions.php-10-11-25
   header.php02-12-25
   page-region.php27-11-25
   → Use Git for version control. Backup files expose old vulnerable code.
   → If found: delete immediately via SFTP or file manager

❌ Plugin or theme zip files
   role-based-pricing-for-woocommerce.zip
   translatepress-multilingual.3.0.zip
   → Delete after extraction. Zip files waste space and expose plugin identity.

❌ Log files in web-accessible directories
   debug.log in wp-content/ (accessible at /wp-content/debug.log)
   → Move logs outside web root or add .htaccess deny rule

❌ .git directory accessible via web
   → Add to .htaccess: Options -Indexes, deny .git access

Pre-deployment server hygiene checklist:
- [ ] No .php backup/versioned files in theme or plugin directories
- [ ] No zip files in /wp-content/plugins/ or /wp-content/themes/
- [ ] /wp-content/debug.log not web-accessible
- [ ] WP_DEBUG is false on production (wp-config.php)
- [ ] WP_DEBUG_LOG is false or points to non-web-accessible path
```

---

## Admin Account Hardening

Learned from: Security breach RCA — single shared account `social@kilowott.com` compromised,
enabling full site takeover via brute force.

```
Admin account rules (non-negotiable):

❌ No shared admin emails (social@, admin@, info@, hello@)
❌ No generic usernames (admin, administrator, test, dev)
❌ No multiple people sharing one admin account
❌ No admin accounts that exist "just in case"

✅ One admin account per named person
✅ Username must not be guessable (not firstname, not company name)
✅ 2FA mandatory for all admin and editor roles
✅ Quarterly forced password rotation
✅ Admin account creation audited — Wordfence or activity log plugin alerts
✅ Role escalation alerted immediately

WordPress-level implementation:
```
```php
// Alert on new admin user creation
add_action('user_register', function($user_id) {
    $user = get_userdata($user_id);
    if (in_array('administrator', $user->roles)) {
        // Send alert to security email immediately
        wp_mail(
            get_option('admin_email'),
            '[SECURITY ALERT] New admin user created: ' . $user->user_login,
            'A new administrator account was created at ' . current_time('mysql') .
            "\nUsername: " . $user->user_login .
            "\nEmail: " . $user->user_email .
            "\nReview immediately if this was not you."
        );
    }
});

// Alert on role escalation to admin
add_action('set_user_role', function($user_id, $role, $old_roles) {
    if ($role === 'administrator') {
        $user = get_userdata($user_id);
        wp_mail(
            get_option('admin_email'),
            '[SECURITY ALERT] User escalated to admin: ' . $user->user_login,
            'User ' . $user->user_login . ' was escalated to administrator at ' . current_time('mysql')
        );
    }
}, 10, 3);
```

---

## Separation of Concerns — One File, One Purpose

Learned from: NM Wines site review — `function-custom.php` handling checkout, user roles,
registration, Stripe, B2B, and shipping in a single 1700+ line file.

```
❌ God object files — everything in one file:
inc/function-custom.php (1700+ lines covering 8+ unrelated concerns)

✅ One file per concern — named clearly:
inc/
├── checkout-functions.php      ← checkout validation, country restriction
├── registration-functions.php  ← custom registration fields, role assignment
├── stripe-functions.php        ← Stripe key switching, payment logic
├── b2b-functions.php           ← B2B pricing, minimum quantity, approval
├── cart-functions.php          ← cart fees, vendor shipping
├── filter-functions.php        ← shop page filters, AJAX handlers
├── yay-currency-functions.php  ← currency switching integration
└── translation-functions.php  ← custom translation helpers
```

**Rule: If a file exceeds 300 lines, it has too many responsibilities. Split it.**

Additional code quality rules from review:
- No `$GLOBALS` to pass data between functions — use return values or AJAX JSON responses
- No hardcoded regex redirects for URL paths — use rewrite rules or redirect plugins
- No PHP short tags `<?=` — always use `<?php echo`
- All strings wrapped in translation functions with correct text domain
- Consistent text domain across entire theme — one domain only
- No unused commented-out code in production — use Git history instead

---

## Hardcoded URLs — Never

Learned from: NM Wines site review — staging URLs hardcoded in header.php and theme-script.js,
breaking production when staging goes down.

```php
// ❌ Hardcoded staging or production URLs anywhere in code
<img src="https://developingtests.klingit.com/nmwines/wp-content/uploads/logo.png">
fetch('https://staging.example.com/wp-json/wp/v2/posts')
$url = 'https://mysite.com/custom-page/';

// ✅ Always dynamic
<img src="<?php echo esc_url(get_template_directory_uri()); ?>/assets/images/logo.svg">
fetch(<?php echo wp_json_encode(rest_url('wp/v2/posts')); ?>)
$url = home_url('/custom-page/');

// ✅ For JS: localize via PHP, never hardcode in .js files
wp_localize_script('theme-script', 'themeData', [
    'homeUrl' => home_url('/'),
    'ajaxUrl' => admin_url('admin-ajax.php'),
    'apiUrl'  => rest_url('wp/v2/'),
]);
```

---

## Updated Architecture Checklist

- [ ] All functions, classes, constants, globals prefixed with project identifier
- [ ] Functionality (CPTs, taxonomies, business logic) in plugin, not theme
- [ ] Plugin risk assessed before installation — File Manager and equivalents banned
- [ ] No zip files or backup files left on server after deployment
- [ ] Admin accounts: no shared emails, 2FA mandatory, alert on new admin creation
- [ ] One file per concern — no god object files over 300 lines
- [ ] No `$GLOBALS` to pass data between functions
- [ ] No hardcoded staging or absolute URLs — always use WP URL functions
- [ ] Consistent single text domain across entire theme
- [ ] No PHP short tags — always `<?php echo`
- [ ] No dead/commented-out code in production
- [ ] WC template overrides minimized — only structural overrides kept
- [ ] Plugin audit before any release — outdated, conflicting, low-rated flagged
