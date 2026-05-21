# Deployment & Pre-Release Checklist

Learnings from real incidents: Security breach (Jan 2026), Norweh form failure,
Norweh pricing loss, NM Wines site review. Every item here maps to something
that broke in production.

---

## Pre-Deployment — Code Quality

Run these before any code reaches staging or production.

```
❌ Blocked — do not deploy if any of these exist:
- [ ] Missing ABSPATH check at top of any PHP file
- [ ] Any echo/print without escaping (esc_html, esc_attr, esc_url, wp_kses_post)
- [ ] Any AJAX handler missing nonce verification
- [ ] Any form missing wp_nonce_field
- [ ] Payment/API keys stored in DB as plaintext
- [ ] $GLOBALS used to pass data between functions
- [ ] PHP fatal errors in debug.log
- [ ] Direct SQL without $wpdb->prepare()
- [ ] File upload without MIME type whitelist
- [ ] WP_DEBUG set to true on production

⚠️  Must fix before release:
- [ ] Hardcoded staging or production URLs in templates or JS
- [ ] Plugin zip files left in /wp-content/plugins/
- [ ] Backup/versioned files left in theme (functions.php-28-10-25, etc.)
- [ ] Dead commented-out code in production files
- [ ] Text domain inconsistency across theme files
- [ ] Inline <script> injected via PHP — use wp_localize_script
- [ ] Sensitive data stored in localStorage
- [ ] Hardcoded data maps in JS that should come from wp_localize_script
- [ ] PHP short tags <?= used
```

---

## Pre-Deployment — Security

```
❌ Blocked — do not deploy if any of these are missing or wrong:
- [ ] Security headers configured (.htaccess: HSTS, X-Frame-Options, CSP, X-Content-Type)
- [ ] PHP execution blocked in /uploads directory
- [ ] robots.txt blocks /wp-admin/ from indexing
- [ ] WP_DEBUG = false on production
- [ ] debug.log not web-accessible
- [ ] .git directory not web-accessible

⚠️  Must confirm before release:
- [ ] All admin accounts: no shared email (no social@, admin@, info@)
- [ ] 2FA enabled on all admin and editor accounts
- [ ] Wordfence (or equivalent) active and configured
- [ ] Wordfence alerts enabled: new admin creation, plugin install/update, file change
- [ ] No File Manager plugin installed on production
- [ ] Plugin risk reviewed for any newly installed plugin
```

---

## Pre-Deployment — Plugin Audit

Learned from: Norweh Pricing RCA — conflicting image optimizer plugin caused post-restore instability.
Learned from: Security breach RCA — unaudited plugins were primary attack vector.

```
Before deploying with new or updated plugins:
- [ ] Plugin rating ≥ 4.0 on WordPress.org
- [ ] Plugin last updated within 12 months
- [ ] Plugin has active support responses
- [ ] Plugin tested with current WordPress and WooCommerce version
- [ ] Plugin not classified as "High Risk" in Plugin Risk Classification
- [ ] No zip files left on server after installation
- [ ] Test on staging FIRST — verify no conflicts before production

After any WooCommerce update:
- [ ] Check each template override against new WC template version
- [ ] Diff overridden files: theme/woocommerce/ vs plugin/woocommerce/templates/
- [ ] Run full checkout flow test
```

---

## Forms — Pre-Deployment Checklist

Learned from: Norweh form failure — duplicate field IDs caused submission failure.
Both desktop and mobile forms were separate and BOTH needed the fix.

```
For every form on the site:
- [ ] All field IDs are unique within the form
- [ ] No duplicate email recipient fields (email, email2) pointing to same address
- [ ] Nonce field present on custom forms
- [ ] Form tested end-to-end on desktop
- [ ] Form tested end-to-end on mobile (separate if using duplicate form config)
- [ ] Form confirmation/error message displays correctly after submission
- [ ] Email delivery confirmed (check spam folder too)
- [ ] SMTP configured with OAuth2/modern auth — NOT basic password authentication

SMTP checklist:
- [ ] Not using smtp.office365.com with basic password auth (deprecated by Microsoft)
- [ ] Using OAuth2 via FluentSMTP or WP Mail SMTP with OAuth method
- [ ] SMTP tested by sending a test email from the settings page
- [ ] If using Microsoft 365 / Outlook: OAuth app credentials from client, not basic auth
```

---

## WooCommerce — Pre-Deployment Checklist

Learned from: Norweh Pricing RCA — live product variations deleted via draft product workflow.

```
Before any WooCommerce product work:
- [ ] Confirm working URL is staging, not production (check wp-admin URL bar)
- [ ] Draft products created from SCRATCH — not duplicated from live products
- [ ] If duplication is unavoidable: confirm no shared variation IDs via DB check
- [ ] Take product export backup before bulk variation changes
- [ ] Verify checkout flow end-to-end after any product or payment change
- [ ] Verify pricing displays correctly for all user roles (B2C, B2B, guest)
- [ ] After any backup restore: check content fields for base64 corruption
  (look for: "image/png;base64," or similar inside text/HTML content fields)
  (clear cache and check CUTEK/collapsible/accordion sections specifically)
- [ ] Cache cleared after restore or major content change
```

---

## Post-Incident — Server Cleanup

Learned from: Security breach RCA — dummy plugins, unauthorized admin accounts persisted.

```
After any security incident or suspected compromise:
- [ ] Audit all WordPress users — remove any unrecognised admin accounts
- [ ] Audit all plugins — remove anything not in the approved plugin list
- [ ] Check /wp-content/plugins/ for directories with random names or recent timestamps
- [ ] Check /wp-content/uploads/ for .php files (should have zero)
- [ ] Reset all SFTP credentials
- [ ] Reset all WordPress admin passwords
- [ ] Re-enable Wordfence if deactivated
- [ ] Clear full site cache
- [ ] Run Wordfence file scanner
- [ ] Check database: wp_users for unexpected admins, wp_options for injected scripts
- [ ] Verify robots.txt and .htaccess have not been modified
- [ ] Check wp-config.php has not been modified (compare with Git)

Signs of compromise to look for:
- Random plugin folders with no match in wp-admin (wp-cybernetic-endocri, wp-hookup-santa)
- Dummy posts with Lorem Ipsum content dated recently
- Users with email addresses not belonging to the team
- Malicious redirects to casino/gambling/adult sites
- Wordfence deactivated or missing
```

---

## Environment Isolation Rules

Learned from: Norweh Pricing RCA — draft and live shared the same DB and product IDs.

```
Staging environment rules:
- Staging must have its OWN database — never share DB with production
- Staging must have its OWN media uploads — never share with production
- Staging domain must be clearly different (staging.example.com, not example.com)
- wp-config.php on staging must define WP_ENVIRONMENT_TYPE as 'staging'
- Never run destructive operations (delete, bulk update, variation removal) on production directly
  Always test on staging first

Local development rules:
- Local must use a copy of production data, never connected to production DB
- Sync production → local via export/import (WP-CLI or All-In-One Migration)
- Never sync local → production directly
- Use wp search-replace to update URLs after DB import
```

---

## Checklist Summary (Quick Reference)

```
Before any deployment:
CODE:     All output escaped  |  Nonces on all forms  |  No plaintext API keys
SECURITY: Security headers  |  2FA enforced  |  No risky plugins  |  Wordfence active
FORMS:    All field IDs unique  |  Desktop + mobile tested  |  SMTP OAuth2
WOOCOM:   Draft isolated from live  |  Template overrides minimized  |  Cache cleared
SERVER:   No zip files  |  No backup files  |  WP_DEBUG = false  |  debug.log hidden
```
