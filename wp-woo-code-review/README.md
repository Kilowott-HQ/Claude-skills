# WordPress / WooCommerce Code Review — Claude Code Bundle

Enterprise-grade code review for WordPress & WooCommerce. Bundles a skill, a slash command, six specialist agents, and ten reference checklists.

## What's Inside

| Path | Type | Purpose |
|---|---|---|
| `skills/wp-woo-code-review/SKILL.md` | Skill | Auto-triggers on review/audit/QA requests for WP/Woo code |
| `commands/wp-review.md` | Slash command | `/wp-review <path>` — runs parallel multi-agent review |
| `agents/wp-code-review.md` | Agent | Coordinator that spawns specialists in parallel |
| `agents/review-security.md` | Agent | PHP escaping, nonces, SQL injection, credentials |
| `agents/review-forms-ux.md` | Agent | Forms UX, CRO, GDPR, mobile, placeholders |
| `agents/review-woocommerce.md` | Agent | Orders, products, payments, stock, HPOS |
| `agents/review-performance.md` | Agent | N+1, caching, asset loading, scalability |
| `agents/review-accessibility.md` | Agent | WCAG 2.1 AA |
| `reviews/php-security.md` | Checklist | Escaping, sanitization, nonces, API keys, headers |
| `reviews/database.md` | Checklist | N+1, `wpdb->prepare`, caching, query perf |
| `reviews/woocommerce.md` | Checklist | Orders, products, payments, HPOS, staging isolation |
| `reviews/rest-api.md` | Checklist | Endpoints, permissions, rate limiting |
| `reviews/javascript.md` | Checklist | Blocks, view.js, AJAX, enqueue, localStorage |
| `reviews/performance.md` | Checklist | HTTP requests, autoload, assets, images |
| `reviews/architecture.md` | Checklist | Prefixing, plugin structure, admin hardening |
| `reviews/accessibility.md` | Checklist | WCAG 2.1 AA, semantic HTML, contrast, ARIA |
| `reviews/forms-ux.md` | Checklist | Placeholders, CRO, GDPR, mobile, localization |
| `reviews/deployment-checklist.md` | Checklist | Pre-release, SMTP, environment isolation |

## Install

The agents and SKILL.md reference files at absolute paths under `~/.claude/`. Mirror the folder layout into your home `.claude` directory.

### macOS / Linux

```bash
cp -r skills/wp-woo-code-review ~/.claude/skills/
cp agents/*.md ~/.claude/agents/
cp commands/wp-review.md ~/.claude/commands/
cp reviews/*.md ~/.claude/reviews/
```

### Windows (PowerShell)

```powershell
Copy-Item -Recurse skills\wp-woo-code-review $env:USERPROFILE\.claude\skills\
Copy-Item agents\*.md $env:USERPROFILE\.claude\agents\
Copy-Item commands\wp-review.md $env:USERPROFILE\.claude\commands\
Copy-Item reviews\*.md $env:USERPROFILE\.claude\reviews\
```

Create the target directories first if they don't exist.

## Usage

After install, restart Claude Code, then:

- **Skill** — auto-triggers when you ask Claude to "review", "audit", "check", or "QA" any WP/Woo code.
- **Slash command** — `/wp-review path/to/theme` runs the parallel multi-agent review with merged severity report.

## Severity Levels

| Level | Meaning |
|---|---|
| Critical | Security vulnerability, data loss, site-breaking |
| High | Performance at scale, logic error, WC data integrity |
| Medium | Missing best practice, future bug risk |
| Low | Style, minor optimisation, suggestion |

## License

Internal Kilowott use.
