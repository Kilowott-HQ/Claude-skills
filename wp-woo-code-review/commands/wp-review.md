---
description: Deep parallel code review for WordPress/WooCommerce (spawns specialist agents)
---

# /wp-review — Parallel WordPress Code Review

Run a deep code review using parallel specialist agents. Each area runs
simultaneously in its own context for faster, more thorough results.

## Usage

```
/wp-review path/to/theme
/wp-review path/to/plugin.php
/wp-review .   (review current directory)
```

## What Happens

The `wp-code-review` coordinator agent is launched. It:

1. Identifies which files to review
2. Spawns up to 5 specialist agents **in parallel**:
   - Security (PHP escaping, nonces, SQL injection)
   - Forms UX & CRO (Kilowott Form Standard, placeholders, GDPR, mobile)
   - WooCommerce (CRUD, payments, stock, HPOS)
   - Performance (N+1, caching, assets)
   - Accessibility (WCAG 2.1 AA)
3. Merges all findings into a single prioritized report
4. Outputs a Forms CRO Score (if forms are present)

## Arguments

`$ARGUMENTS` contains the path to review. If empty, review the current
project directory.

## Execution

Use the `wp-code-review` agent to perform this review:

```
@wp-code-review Review the WordPress code at: $ARGUMENTS

Identify all files to review, determine which specialist agents to use,
launch them in parallel, and produce a merged report.
```
