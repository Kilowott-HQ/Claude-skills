# Database Reference

## wpdb — The Only Safe Way to Query

Never build raw SQL with string concatenation. Ever.

```php
global $wpdb;

// ❌ SQL injection vulnerability
$results = $wpdb->get_results(
    "SELECT * FROM {$wpdb->posts} WHERE post_author = " . $_GET['user_id']
);

// ✅ Always use prepare() with placeholders
$results = $wpdb->get_results(
    $wpdb->prepare(
        "SELECT * FROM {$wpdb->posts} WHERE post_author = %d AND post_status = %s",
        absint($_GET['user_id']),
        'publish'
    )
);
```

### Placeholder Types

```php
%d  // integer
%s  // string (automatically quoted)
%f  // float
%i  // identifier (table/column name — use carefully)

// Multiple values in IN() clause
$ids = [1, 2, 3];
$placeholders = implode(',', array_fill(0, count($ids), '%d'));
$results = $wpdb->get_results(
    $wpdb->prepare(
        "SELECT * FROM {$wpdb->posts} WHERE ID IN ($placeholders)",
        ...$ids
    )
);
```

---

## WP_Query — Use Instead of Raw SQL for Posts

```php
// ❌ Raw SQL for post queries
$results = $wpdb->get_results("SELECT * FROM wp_posts WHERE post_type = 'product'");

// ✅ WP_Query handles joins, meta, permissions, caching
$query = new WP_Query([
    'post_type'      => 'product',
    'post_status'    => 'publish',
    'posts_per_page' => 12,
    'paged'          => get_query_var('paged', 1),
    'no_found_rows'  => true, // skip count query if pagination not needed
]);

// Always reset after custom queries in templates
wp_reset_postdata();
```

---

## N+1 Query Problem — Most Common Performance Bug

The single most destructive pattern in WordPress sites at scale.

```php
// ❌ N+1 — 1 query for posts + 1 query per post for meta
$posts = get_posts(['post_type' => 'product', 'posts_per_page' => 100]);
foreach ($posts as $post) {
    $price = get_post_meta($post->ID, '_price', true); // 100 extra queries
}

// ✅ Batch meta fetch with update_meta_cache
$posts = get_posts(['post_type' => 'product', 'posts_per_page' => 100]);
$post_ids = wp_list_pluck($posts, 'ID');
update_post_meta_cache($post_ids); // primes cache with 1 query
foreach ($posts as $post) {
    $price = get_post_meta($post->ID, '_price', true); // cache hit — 0 queries
}

// ✅ WP_Query with meta_query is also efficient (uses JOINs)
$query = new WP_Query([
    'post_type'  => 'product',
    'meta_query' => [
        ['key' => '_stock_status', 'value' => 'instock']
    ],
]);
```

### Detecting N+1 in Code Review

Look for any loop that contains:
- `get_post_meta()` without prior `update_post_meta_cache()`
- `get_term_meta()` without prior `update_term_meta_cache()`
- `get_user_meta()` without prior `update_user_meta_cache()`
- `WP_Query` or `get_posts()` inside a `foreach`
- `$wpdb->get_*` inside a loop

---

## Transient Caching — Required for Expensive Queries

```php
// Pattern: check cache → compute if miss → store with expiry
function prefix_get_expensive_data($param) {
    $cache_key = 'prefix_expensive_' . md5(serialize($param));
    $cached = get_transient($cache_key);

    if (false !== $cached) {
        return $cached;
    }

    // Expensive operation
    $data = prefix_compute_expensive_data($param);

    // Store for 1 hour — choose expiry based on how often data changes
    set_transient($cache_key, $data, HOUR_IN_SECONDS);

    return $data;
}

// ✅ Always clear relevant transients when data changes
add_action('save_post_product', function($post_id) {
    delete_transient('prefix_expensive_' . md5(serialize($post_id)));
    // Also clear any list/collection caches that included this item
    delete_transient('prefix_product_list');
});
```

### When to Use Each Cache

| Method | Use for | Persistence |
|---|---|---|
| `wp_cache_*` | Object cache — request-level caching | Single request (or Redis/Memcached) |
| `get_transient()` | Cross-request caching | DB-backed, survives across requests |
| `get_site_transient()` | Multisite / network-level caching | Network-wide |

---

## Object Caching — Request-Level

```php
// ✅ Cache within a single request to avoid repeated queries
function prefix_get_user_data($user_id) {
    $cache_key = 'prefix_user_' . $user_id;
    $data = wp_cache_get($cache_key, 'prefix_group');

    if (false === $data) {
        $data = get_userdata($user_id);
        wp_cache_set($cache_key, $data, 'prefix_group', 300);
    }

    return $data;
}
```

---

## Query Performance Patterns

```php
// ❌ count(*) on large tables without index
$count = $wpdb->get_var("SELECT COUNT(*) FROM {$wpdb->postmeta}");

// ✅ Use WordPress functions which are optimised
$count = wp_count_posts('product')->publish;

// ❌ SELECT * fetches all columns including large content
$posts = $wpdb->get_results("SELECT * FROM {$wpdb->posts}");

// ✅ Select only what you need
$ids = $wpdb->get_col("SELECT ID FROM {$wpdb->posts} WHERE post_type = 'product'");

// In WP_Query — use fields parameter
$query = new WP_Query([
    'post_type' => 'product',
    'fields'    => 'ids', // returns only IDs — much faster
]);

// ❌ No LIMIT on queries that could return thousands of rows
$all = $wpdb->get_results("SELECT * FROM {$wpdb->posts} WHERE post_type = 'log'");

// ✅ Always paginate or limit
$recent = $wpdb->get_results(
    $wpdb->prepare(
        "SELECT * FROM {$wpdb->posts} WHERE post_type = %s ORDER BY post_date DESC LIMIT %d",
        'log',
        100
    )
);
```

---

## Checklist

- [ ] No raw SQL string concatenation — all dynamic values through `$wpdb->prepare()`
- [ ] No `WP_Query` or `get_posts()` inside a loop
- [ ] No `get_post_meta()` in a loop without prior `update_post_meta_cache()`
- [ ] No unbounded queries (missing LIMIT or pagination)
- [ ] No `SELECT *` in custom queries — select only required columns
- [ ] Expensive queries wrapped in transient caching
- [ ] Transient cache cleared on relevant data changes (save_post, update_option etc.)
- [ ] `wp_reset_postdata()` called after every custom `WP_Query` loop
- [ ] `no_found_rows => true` on WP_Query when pagination is not needed
