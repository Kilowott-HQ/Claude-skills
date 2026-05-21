# Performance Reference

## The Performance Killers — In Order of Damage

1. N+1 database queries (see database.md)
2. Queries with no LIMIT on large tables
3. Synchronous external HTTP requests on page load
4. Loading scripts and styles on every page
5. Images without lazy loading or size attributes
6. No-object-cache setup without transients
7. Autoloaded options bloat

---

## External HTTP Requests — Never Synchronous on Page Load

```php
// ❌ Blocks page render — if external service is slow, page is slow
add_action('wp_head', function() {
    $response = wp_remote_get('https://api.external.com/data');
    $data = json_decode(wp_remote_retrieve_body($response));
    echo '<script>var config = ' . wp_json_encode($data) . ';</script>';
});

// ✅ Cache the external request
add_action('wp_head', function() {
    $data = get_transient('prefix_external_config');

    if (false === $data) {
        $response = wp_remote_get('https://api.external.com/data', [
            'timeout' => 5,    // always set timeout
            'headers' => ['Accept' => 'application/json'],
        ]);

        if (is_wp_error($response) || 200 !== wp_remote_retrieve_response_code($response)) {
            return; // fail gracefully — don't break the page
        }

        $data = json_decode(wp_remote_retrieve_body($response), true);
        if ($data) {
            set_transient('prefix_external_config', $data, HOUR_IN_SECONDS);
        }
    }

    if ($data) {
        echo '<script>var config = ' . wp_json_encode($data) . ';</script>';
    }
});
```

---

## Autoloaded Options — Performance Time Bomb

Every autoloaded option adds to the single query that runs on every page load.
Large option values kill performance at scale.

```php
// ❌ Autoloads by default — stored in options table, loaded on every page
update_option('my_big_config', $large_array);

// ✅ Set autoload to false for options not needed on every page
update_option('my_big_config', $large_array, false);

// ❌ Storing large datasets in options
update_option('all_products_cache', $ten_thousand_products); // loaded on every page

// ✅ Use transients for large cached data (not autoloaded)
set_transient('prefix_products_cache', $products, HOUR_IN_SECONDS);

// Audit: How much is autoloaded?
global $wpdb;
$autoload_size = $wpdb->get_var(
    "SELECT SUM(LENGTH(option_value)) FROM {$wpdb->options} WHERE autoload = 'yes'"
);
// Flag if > 1MB
```

---

## Asset Loading — Be Surgical

```php
// ❌ Everything loads everywhere
function theme_enqueue_assets() {
    wp_enqueue_style('slick-slider', '/assets/slick.css');
    wp_enqueue_script('slick-slider', '/assets/slick.js', ['jquery'], null, true);
    wp_enqueue_style('datepicker', '/assets/datepicker.css');
    wp_enqueue_script('datepicker', '/assets/datepicker.js', [], null, true);
}
add_action('wp_enqueue_scripts', 'theme_enqueue_assets');

// ✅ Load only where needed
function theme_enqueue_assets() {
    // Global styles only — keep this tiny
    wp_enqueue_style('theme-main', get_template_directory_uri() . '/assets/css/main.css');

    // Conditional loading
    if (is_singular('post') || is_home()) {
        wp_enqueue_script('slider', get_template_directory_uri() . '/assets/js/slider.js', [], null, true);
    }

    if (is_page('book-appointment') || is_checkout()) {
        wp_enqueue_script('datepicker', get_template_directory_uri() . '/assets/js/datepicker.js', [], null, true);
    }
}
add_action('wp_enqueue_scripts', 'theme_enqueue_assets');
```

---

## Images — Every Image Needs These

```php
// ❌ Missing performance attributes
echo '<img src="' . esc_url($src) . '" alt="">';

// ✅ Width, height, and loading on every image
echo '<img
    src="' . esc_url($src) . '"
    alt="' . esc_attr($alt) . '"
    width="' . absint($width) . '"
    height="' . absint($height) . '"
    loading="lazy"
    decoding="async"
>';

// ✅ Above-the-fold hero images should NOT be lazy loaded
echo '<img src="' . esc_url($hero_src) . '" loading="eager" fetchpriority="high" ...>';

// ✅ Use WordPress srcset for responsive images
$image_html = wp_get_attachment_image($image_id, 'large', false, [
    'loading' => 'lazy',
    'alt'     => esc_attr($alt),
]);
echo $image_html;
```

---

## WP_Query Performance Options

```php
// ❌ Default WP_Query counts all rows — expensive on large datasets
$query = new WP_Query(['post_type' => 'product']);

// ✅ Add performance flags when you don't need them
$query = new WP_Query([
    'post_type'              => 'product',
    'no_found_rows'          => true,  // skip COUNT(*) — only if no pagination needed
    'update_post_meta_cache' => false, // skip meta cache if not using meta
    'update_post_term_cache' => false, // skip term cache if not using terms
    'fields'                 => 'ids', // return only IDs if you don't need post objects
]);
```

---

## Hook Priority — Avoid Late Hook Bloat

```php
// ❌ Hooking into very early hooks to do expensive work
add_action('init', function() {
    // Heavy database query on every request including AJAX, REST, cron
    $all_products = wc_get_products(['limit' => -1]);
    global $cached_products;
    $cached_products = $all_products;
});

// ✅ Use appropriate hooks and lazy initialization
function prefix_get_products() {
    static $products = null;
    if (null === $products) {
        $products = wc_get_products(['limit' => 20, 'status' => 'publish']);
    }
    return $products;
}
// Only queries when prefix_get_products() is actually called
```

---

## Checklist

- [ ] No external HTTP requests on page load without transient caching
- [ ] All `wp_remote_get/post` have `timeout` set (max 10s, ideally 5s)
- [ ] All HTTP request failures handled gracefully — page still renders
- [ ] Large option data stored with `autoload = false`
- [ ] No single option value > 100KB
- [ ] Scripts and styles enqueued conditionally, not globally
- [ ] All `<img>` tags have `width`, `height`, `loading="lazy"` (except above-fold hero)
- [ ] Hero/LCP images have `loading="eager"` and `fetchpriority="high"`
- [ ] `no_found_rows => true` on WP_Query where pagination isn't needed
- [ ] No N+1 queries (see database.md)
- [ ] Expensive computations use `static` local cache or transients
- [ ] No `wc_get_products(['limit' => -1])` without caching
