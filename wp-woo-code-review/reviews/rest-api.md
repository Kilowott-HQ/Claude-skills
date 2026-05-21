# REST API Reference

## Every Endpoint Needs These Four Things

1. Proper permission callback — never `__return_true` for anything non-public
2. Input sanitization on every argument
3. Output escaping in every response
4. Nonce or authentication verification

---

## Registering Endpoints

```php
add_action('rest_api_init', function() {
    register_rest_route('prefix/v1', '/items/(?P<id>\d+)', [
        'methods'             => WP_REST_Server::READABLE, // GET
        'callback'            => 'prefix_get_item',
        'permission_callback' => 'prefix_get_item_permissions',
        'args'                => [
            'id' => [
                'required'          => true,
                'type'              => 'integer',
                'sanitize_callback' => 'absint',
                'validate_callback' => function($value) {
                    return is_numeric($value) && $value > 0;
                },
            ],
            'status' => [
                'type'              => 'string',
                'enum'              => ['draft', 'publish', 'private'],
                'sanitize_callback' => 'sanitize_text_field',
                'default'           => 'publish',
            ],
        ],
    ]);
});
```

---

## Permission Callbacks — Never Return True Blindly

```php
// ❌ Security hole — anyone on the internet can call this
'permission_callback' => '__return_true',

// ✅ Public endpoint that returns only public data — document WHY it's public
'permission_callback' => '__return_true',
// NOTE: This endpoint returns only published public content. No auth required by design.

// ✅ Authenticated users only
'permission_callback' => function() {
    return is_user_logged_in();
},

// ✅ Capability check
'permission_callback' => function() {
    return current_user_can('edit_posts');
},

// ✅ Check nonce for cookie-authenticated frontend requests
'permission_callback' => function(WP_REST_Request $request) {
    $nonce = $request->get_header('X-WP-Nonce');
    if (!$nonce || !wp_verify_nonce($nonce, 'wp_rest')) {
        return new WP_Error('rest_forbidden', 'Invalid nonce', ['status' => 403]);
    }
    return current_user_can('edit_posts');
},
```

---

## Callback Functions — Structure

```php
function prefix_get_item(WP_REST_Request $request) {
    $id = $request->get_param('id'); // already sanitized via 'args'

    $item = get_post($id);

    // Always validate the result
    if (!$item || is_wp_error($item)) {
        return new WP_Error(
            'not_found',
            __('Item not found', 'text-domain'),
            ['status' => 404]
        );
    }

    // Check post status if needed
    if ('publish' !== $item->post_status && !current_user_can('read_private_posts')) {
        return new WP_Error('rest_forbidden', __('Access denied', 'text-domain'), ['status' => 403]);
    }

    // Build response — escape all values
    return rest_ensure_response([
        'id'      => absint($item->ID),
        'title'   => esc_html($item->post_title),
        'content' => wp_kses_post($item->post_content),
        'url'     => esc_url(get_permalink($item->ID)),
        'status'  => esc_attr($item->post_status),
    ]);
}
```

---

## POST/PUT Endpoints — Validate Everything

```php
function prefix_create_item(WP_REST_Request $request) {
    // Sanitize inputs even though 'args' schema ran first — defence in depth
    $title   = sanitize_text_field($request->get_param('title'));
    $content = wp_kses_post($request->get_param('content'));
    $status  = sanitize_text_field($request->get_param('status'));

    // Validate business rules beyond schema validation
    if (strlen($title) < 3) {
        return new WP_Error(
            'invalid_title',
            __('Title must be at least 3 characters', 'text-domain'),
            ['status' => 400]
        );
    }

    $post_id = wp_insert_post([
        'post_title'   => $title,
        'post_content' => $content,
        'post_status'  => $status,
        'post_author'  => get_current_user_id(),
    ], true); // second param = return WP_Error on failure

    if (is_wp_error($post_id)) {
        return new WP_Error(
            'creation_failed',
            $post_id->get_error_message(),
            ['status' => 500]
        );
    }

    return rest_ensure_response([
        'id'      => absint($post_id),
        'message' => esc_html__('Created successfully', 'text-domain'),
    ]);
}
```

---

## Rate Limiting — Protect Expensive Endpoints

```php
// Simple transient-based rate limiting
function prefix_check_rate_limit($user_id, $action, $limit = 10, $window = MINUTE_IN_SECONDS) {
    $key   = 'rate_limit_' . $action . '_' . $user_id;
    $count = (int) get_transient($key);

    if ($count >= $limit) {
        return false; // rate limited
    }

    if ($count === 0) {
        set_transient($key, 1, $window);
    } else {
        set_transient($key, $count + 1, $window); // Note: resets window on each hit
    }

    return true;
}

// Usage in permission callback or callback
function prefix_expensive_callback(WP_REST_Request $request) {
    $user_id = get_current_user_id();
    if (!prefix_check_rate_limit($user_id, 'expensive_endpoint', 5, MINUTE_IN_SECONDS)) {
        return new WP_Error(
            'rate_limited',
            __('Too many requests. Please wait before trying again.', 'text-domain'),
            ['status' => 429]
        );
    }
    // ... rest of callback
}
```

---

## Exposing Sensitive Data — Common Mistakes

```php
// ❌ Leaking user data
return [
    'user'          => get_userdata($user_id), // includes password hash, email
    'all_meta'      => get_user_meta($user_id), // includes all meta — may include tokens
];

// ✅ Return only what the consumer needs
return [
    'id'           => absint($user->ID),
    'display_name' => esc_html($user->display_name),
    'avatar_url'   => esc_url(get_avatar_url($user->ID)),
];

// ❌ Exposing internal paths or server info
return [
    'debug'       => debug_backtrace(), // DO NOT DO THIS
    'server_path' => __FILE__,
    'wp_version'  => get_bloginfo('version'), // avoid in public endpoints
];
```

---

## Checklist

- [ ] Every endpoint has a `permission_callback` — no `__return_true` without documented justification
- [ ] Every argument has `sanitize_callback` and `validate_callback` in `args`
- [ ] POST/PUT callbacks sanitize inputs again as defence in depth
- [ ] All response values escaped (esc_html, esc_url, absint, wp_kses_post)
- [ ] WP_Error returned with correct HTTP status codes (400, 403, 404, 429, 500)
- [ ] No user password hashes, emails, or all-meta in responses
- [ ] No server paths, WP version, or debug info in responses
- [ ] Rate limiting on expensive or frequently called endpoints
- [ ] Nonce sent in `X-WP-Nonce` header for cookie-authenticated requests
- [ ] `rest_ensure_response()` used on all returns
