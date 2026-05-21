# WooCommerce Reference

## The Cardinal Rule

**Never touch WooCommerce data directly through wpdb or post meta.**
Always use WooCommerce's CRUD classes and data store layer.
Direct DB writes to order/product tables bypass hooks, caches, and
data integrity checks — causing stock errors, payment failures, and
corrupted order records that are hell to debug.

---

## Products — Always Use CRUD

```php
// ❌ Never access product data via post meta directly
$price = get_post_meta($product_id, '_price', true);
update_post_meta($product_id, '_price', 25.00);

// ✅ Always use WC_Product
$product = wc_get_product($product_id);
if (!$product) return; // always check — product may not exist

$price     = $product->get_price();
$sku       = $product->get_sku();
$stock_qty = $product->get_stock_quantity();

// Updating
$product->set_price(25.00);
$product->set_stock_quantity(50);
$product->set_stock_status('instock');
$product->save(); // triggers all hooks and cache invalidation
```

### Variable Products

```php
$product = wc_get_product($product_id);

if ($product->is_type('variable')) {
    $variations = $product->get_available_variations();
    $variation_ids = $product->get_children(); // IDs of variation posts

    foreach ($variation_ids as $variation_id) {
        $variation = wc_get_product($variation_id);
        $variation_price = $variation->get_price();
        $variation_attrs = $variation->get_attributes();
    }
}
```

---

## Orders — Financial Records, Highest Scrutiny

```php
// ❌ Never query orders via wpdb
$orders = $wpdb->get_results("SELECT * FROM {$wpdb->posts} WHERE post_type = 'shop_order'");

// ✅ Use WC_Order_Query (HPOS-compatible)
$orders = wc_get_orders([
    'status'       => ['processing', 'on-hold'],
    'limit'        => 20,
    'orderby'      => 'date',
    'order'        => 'DESC',
    'date_created' => '>' . (time() - DAY_IN_SECONDS),
]);

// Access order data
foreach ($orders as $order) {
    $order_id    = $order->get_id();
    $total       = $order->get_total();
    $status      = $order->get_status();
    $customer_id = $order->get_customer_id();
    $items       = $order->get_items();

    foreach ($items as $item_id => $item) {
        $product_id = $item->get_product_id();
        $quantity   = $item->get_quantity();
        $line_total = $item->get_total();
    }
}

// Updating order status — use proper method, not wp_update_post
$order->update_status('completed', 'Order fulfilled via API');
// Note: update_status() adds order note and fires hooks automatically
```

### Order Notes — Use the Right Method

```php
// ❌ wp_insert_comment() bypasses WooCommerce order note system
wp_insert_comment([...]);

// ✅ Use WooCommerce order note methods
$order->add_order_note('Shipment dispatched via DHL', false, false);
// Parameters: note text, is_customer_note, added_by_user

// For customer-visible notes
$order->add_order_note('Your order has shipped!', true, false);
```

---

## Stock Management — Always Use WC Functions

```php
// ❌ Bypasses stock hooks and low-stock notifications
update_post_meta($product_id, '_stock', 0);

// ✅ Use wc_update_product_stock
wc_update_product_stock($product_id, 5, 'set');       // set to 5
wc_update_product_stock($product_id, 2, 'decrease');  // subtract 2
wc_update_product_stock($product_id, 3, 'increase');  // add 3

// Check stock before operations
$product = wc_get_product($product_id);
if ($product->is_in_stock() && $product->has_enough_stock($qty)) {
    wc_update_product_stock($product_id, $qty, 'decrease');
}
```

---

## Cart and Session

```php
// Access cart
$cart  = WC()->cart;
$items = $cart->get_cart();
$total = $cart->get_total('edit'); // 'edit' returns raw number, 'view' returns formatted

// Add to cart safely
$cart_item_key = WC()->cart->add_to_cart(
    $product_id,
    $quantity,
    $variation_id,   // 0 if not variable
    $variation_data, // [] if not variable
    $cart_item_data  // custom data to attach
);

if (!$cart_item_key) {
    // Failed — product may be out of stock or invalid
}

// Session data (persists across pages)
WC()->session->set('my_key', $value);
$value = WC()->session->get('my_key');
```

---

## Payment Gateways — Maximum Security

```php
// ❌ Never output raw payment data
echo $order->get_payment_method();
echo $_POST['card_number']; // never — ever

// ✅ Payment gateways must extend WC_Payment_Gateway
class Prefix_Gateway extends WC_Payment_Gateway {

    public function process_payment($order_id) {
        $order = wc_get_order($order_id);

        // ALWAYS verify nonce before processing
        if (!isset($_POST['prefix_nonce']) ||
            !wp_verify_nonce(sanitize_text_field(wp_unslash($_POST['prefix_nonce'])), 'prefix_payment')) {
            wc_add_notice(__('Payment failed: security check failed', 'domain'), 'error');
            return ['result' => 'fail'];
        }

        // NEVER log card numbers, CVV, or full PANs
        // Only log last 4 digits, token references, or transaction IDs

        // Process payment with gateway API...
        $response = $this->api_call([...]);

        if ($response->success) {
            $order->payment_complete($response->transaction_id);
            $order->add_order_note(sprintf(
                /* translators: %s: transaction ID */
                __('Payment completed. Transaction ID: %s', 'domain'),
                esc_html($response->transaction_id)
            ));

            return [
                'result'   => 'success',
                'redirect' => $this->get_return_url($order),
            ];
        }

        wc_add_notice(__('Payment failed. Please try again.', 'domain'), 'error');
        return ['result' => 'fail'];
    }
}
```

---

## Critical WooCommerce Hooks

```php
// ✅ Price modification — use filters, not direct DB writes
add_filter('woocommerce_product_get_price', function($price, $product) {
    // Custom logic
    return $price;
}, 10, 2);

// ✅ Before checkout — validate custom fields
add_action('woocommerce_checkout_process', function() {
    if (empty($_POST['custom_field'])) {
        wc_add_notice(__('Custom field is required', 'domain'), 'error');
    }
});

// ✅ After order placed — safe place for order processing
add_action('woocommerce_checkout_order_created', function($order) {
    // $order is a WC_Order object
    // Safe to read/modify order data here
});

// ✅ Order status change
add_action('woocommerce_order_status_completed', function($order_id, $old_status, $new_status, $order) {
    // Trigger post-completion logic (send email, update CRM, etc.)
}, 10, 4);
```

---

## HPOS (High-Performance Order Storage) Compatibility

WooCommerce 7.1+ uses custom tables for orders. Code that assumes orders
are in wp_posts will break. Check for:

```php
// ❌ Assumes orders are wp_posts — breaks with HPOS
$orders = get_posts(['post_type' => 'shop_order', 'posts_per_page' => -1]);
$order_count = wp_count_posts('shop_order')->processing;

// ✅ HPOS-compatible
$orders = wc_get_orders(['status' => 'processing', 'limit' => -1]);
$order_count = count(wc_get_orders(['status' => 'processing', 'limit' => -1, 'return' => 'ids']));

// ✅ Declare HPOS compatibility in plugin
add_action('before_woocommerce_init', function() {
    if (class_exists(\Automattic\WooCommerce\Utilities\FeaturesUtil::class)) {
        \Automattic\WooCommerce\Utilities\FeaturesUtil::declare_compatibility(
            'custom_order_tables',
            __FILE__,
            true
        );
    }
});
```

---

## Checklist

- [ ] No direct post_meta access for products — using WC_Product CRUD
- [ ] No direct post_meta access for orders — using WC_Order CRUD
- [ ] No direct wpdb queries against WooCommerce tables
- [ ] Stock changes go through `wc_update_product_stock()` not `update_post_meta()`
- [ ] Order status changes use `$order->update_status()` not `wp_update_post()`
- [ ] Payment gateway extends `WC_Payment_Gateway`
- [ ] Nonce verified before payment processing
- [ ] No PCI data (card numbers, CVV) stored or logged anywhere
- [ ] HPOS-compatible — no `get_posts()` for shop_order post type
- [ ] HPOS compatibility declared in plugin if extending orders
- [ ] `wc_get_product()` return value checked for null/false before use
- [ ] `wc_get_order()` return value checked for null/false before use

---

## Staging / Live Product Isolation — Critical

Learned from: Norweh Pricing RCA — developer duplicated live product to create draft,
sharing variation IDs caused live product variations to be deleted when draft was edited.

```php
// THE PROBLEM:
// Developer copies live product → both live and draft share identical variation IDs
// Developer updates/deletes variations on draft → changes propagate to live product
// Result: live product pricing disappears, customers cannot purchase

// PREVENTION RULES:
// 1. NEVER duplicate a live product directly — always create from scratch in staging
// 2. Use a separate staging environment that has no shared DB with production
// 3. If you must duplicate: immediately export and re-import to break the ID linkage
// 4. Before any variation deletion: confirm you're on staging, not production
// 5. Always check wp-admin URL before making destructive changes

// ✅ Safe draft product workflow
// Step 1: Create new product from scratch (not duplicated from live)
$product = new WC_Product_Variable();
$product->set_name('Product Name (DRAFT)');
$product->set_status('draft');
$product->save();

// Step 2: Add variations fresh — they get new IDs, cannot conflict with live
$variation = new WC_Product_Variation();
$variation->set_parent_id($product->get_id());
$variation->save();
```

**Pre-edit checklist before touching any WooCommerce product:**
- [ ] Confirm you are on staging, not production (check URL)
- [ ] Confirm the product you're editing is NOT the live product
- [ ] If duplicating: verify no shared variation IDs with live via DB query before proceeding
- [ ] Take a product export backup before any bulk variation changes

---

## WooCommerce Template Overrides — Minimize

Learned from: NM Wines site review — entire woocommerce/ directory copied to theme.

```php
// ❌ Copying entire WooCommerce template folders to theme
// theme/woocommerce/cart/       ← full override
// theme/woocommerce/checkout/   ← full override
// theme/woocommerce/myaccount/  ← full override
// These WILL break when WooCommerce updates — templates change with versions

// ✅ Override ONLY what requires structural HTML changes
// Templates that cannot be achieved via hooks: keep the override
// Templates changed only for text-domain, minor classes: REMOVE and use hooks

// ✅ Use hooks first — override only if hooks genuinely cannot achieve the result
// Remove sidebar via hook instead of template override:
remove_action('woocommerce_sidebar', 'woocommerce_get_sidebar', 10);

// Modify tabs via hook instead of template override:
add_filter('woocommerce_product_tabs', function($tabs) {
    // reorder, add, remove tabs here
    return $tabs;
});

// Add content to product page via hook instead of template override:
add_action('woocommerce_single_product_summary', function() {
    // your custom output
}, 25);
```

**Template override decision rule:**
- Try hook/filter first — if it achieves the result, do NOT copy the template
- Only copy a template if a structural HTML change is required that hooks cannot produce
- After copying: add a comment at the top noting WC version it was copied from
- On every WC update: diff the override against the new WC template to catch breaking changes

---

## Regex Parsing of WooCommerce Price HTML — Never

Learned from: NM Wines site review — `nw_b2b_multiply_display_price_html_safe` used regex on price HTML.

```php
// ❌ Parsing WooCommerce price HTML with regex — breaks on every WC update
function bad_modify_price($price_html) {
    // This breaks whenever WC changes its price HTML structure
    preg_match('/<span class="woocommerce-Price-amount amount">(.*?)<\/span>/', $price_html, $matches);
    $price = $matches[1];
    // ... modify and return
}
add_filter('woocommerce_get_price_html', 'bad_modify_price');

// ✅ Use WooCommerce price hooks and data methods — not HTML parsing
add_filter('woocommerce_product_get_price', function($price, $product) {
    // Modify the raw numeric price before WC formats it into HTML
    if (is_user_logged_in() && current_user_can('b2b_user')) {
        $min_qty = (int) get_post_meta($product->get_id(), '_min_quantity', true);
        if ($min_qty > 1) {
            return (float) $price * $min_qty;
        }
    }
    return $price;
}, 10, 2);
```

---

## Cart Loop Performance — Avoid Repeated Term Queries

Learned from: NM Wines cart-functions.php review — repeated `wp_get_post_terms()` calls per cart item.

```php
// ❌ Calling wp_get_post_terms() for every cart item on every cart calculation
add_action('woocommerce_cart_calculate_fees', function($cart) {
    foreach ($cart->get_cart() as $cart_item) {
        $product_id = $cart_item['product_id'];
        // This runs once per cart item — N queries for N items
        $vendors = wp_get_post_terms($product_id, 'wcpv_product_vendors');
        // ... process
    }
});

// ✅ Batch term queries and cache results in the loop
add_action('woocommerce_cart_calculate_fees', function($cart) {
    $vendor_fees = [];

    foreach ($cart->get_cart() as $cart_item) {
        $product_id = $cart_item['product_id'];

        // Cache vendor lookup within the loop
        if (!isset($vendor_cache[$product_id])) {
            $vendor_cache[$product_id] = wp_get_post_terms($product_id, 'wcpv_product_vendors');
        }
        $vendors = $vendor_cache[$product_id];

        if (empty($vendors) || is_wp_error($vendors)) continue;

        foreach ($vendors as $vendor) {
            // Accumulate fees per vendor — one fee line per vendor
            if (!isset($vendor_fees[$vendor->term_id])) {
                $shipping = get_field('shipping_charges', 'wcpv_product_vendors_' . $vendor->term_id);
                if (!empty($shipping) && is_numeric($shipping)) {
                    $vendor_fees[$vendor->term_id] = [
                        'name'   => $vendor->name,
                        'charge' => (float) $shipping,
                    ];
                }
            }
        }
    }

    foreach ($vendor_fees as $fee) {
        $cart->add_fee(
            sprintf(/* translators: %s: vendor name */ __('Shipping (%s)', 'domain'), esc_html($fee['name'])),
            $fee['charge']
        );
    }
});
```

---

## Updated WooCommerce Checklist

- [ ] No direct post_meta access for products — using WC_Product CRUD
- [ ] No direct post_meta access for orders — using WC_Order CRUD
- [ ] No direct wpdb queries against WooCommerce tables
- [ ] Stock changes go through `wc_update_product_stock()` not `update_post_meta()`
- [ ] Order status changes use `$order->update_status()` not `wp_update_post()`
- [ ] Payment gateway extends `WC_Payment_Gateway`
- [ ] Nonce verified before payment processing
- [ ] No PCI data (card numbers, CVV) stored or logged anywhere
- [ ] HPOS-compatible — no `get_posts()` for shop_order post type
- [ ] HPOS compatibility declared in plugin if extending orders
- [ ] `wc_get_product()` return value checked for null/false before use
- [ ] `wc_get_order()` return value checked for null/false before use
- [ ] WooCommerce template overrides minimized — hooks used where possible
- [ ] No regex parsing of WooCommerce price HTML
- [ ] No repeated `wp_get_post_terms()` calls inside cart loops — use cache
- [ ] Draft products NOT duplicated from live — created fresh to avoid shared variation IDs
- [ ] Content fields checked for base64 corruption before/after backup restores
