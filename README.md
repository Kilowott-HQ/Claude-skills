# Claude Code Custom Skills

Production-grade custom skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that transform Claude into a **Senior Design Lead**, a **Creative Frontend Developer**, and a **WordPress/WooCommerce Code Reviewer** — covering award-level UI/UX design, Awwwards-quality frontend code, and enterprise WP/Woo code review.

---

## Skills Overview

### 1. UI/UX Design Lead (`ui-ux-design-lead`)

A complete design intelligence system that turns Claude into a Senior Design Lead. Built from real patterns extracted from 4 professional client projects.

**Triggers on:** designing pages, choosing colors/typography, reviewing UI, working with Pencil MCP or Figma, building components, or any visual design decision.

#### What's Inside (842 lines, 9 phases)

| Phase | Coverage |
|-------|----------|
| **Phase 0: Tool Detection** | Auto-detects the design tool (Pencil MCP, Figma, code, or spec) |
| **Phase 1: Design Brief** | Intent extraction, audience analysis, 7 visual universes (Warm Editorial, Bold Dramatic, Structured Authority, Corporate Clarity, Luxury Minimal, Playful Creative, Tech Forward) |
| **Phase 2: Typography System** | 6-level type scale, 10 proven font pairings, 5 non-negotiable type rules |
| **Phase 3: Color System** | 4 palette templates, warm neutral backgrounds, 5-color max rule, WCAG contrast requirements |
| **Phase 4: Layout & Grid** | 12-column grid specs, 7 layout patterns, 16 responsive rules, scroll narrative framework |
| **Phase 5: Component Standards** | Buttons, cards, navigation, hero sections, footers with exact specs |
| **Phase 6: Effects & Polish** | Shadow scale, image treatment, border-radius tokens, animation timing, spring physics |
| **Phase 7: 99 UX Quality Rules** | Organized by priority: accessibility, touch, performance, forms, typography, animation, navigation, charts |
| **Phase 8: Anti-Patterns** | Common mistakes that make UI look unprofessional |
| **Phase 9: Design Review Checklist** | Visual quality, layout, hierarchy, accessibility, interaction verification |

#### Core Philosophy (5 Laws)

1. **Typography creates 80% of design quality** - Get the type system right and everything else follows
2. **Restraint is luxury** - Fewer colors, fewer fonts, more whitespace
3. **Every section is a scene** - A page is a story with chapters
4. **Warmth over sterility** - Warm neutrals feel human, pure white feels clinical
5. **One hero moment per screen** - One element dominates, everything else supports

#### Reference Files

| File | Purpose |
|------|---------|
| `design-tokens-quick-ref.md` | Copy-paste ready design tokens: 4 typography presets, 4 color palettes, shadow/radius/spacing scales, grid presets, animation presets |

---

### 2. Creative Frontend Developer (`creative-frontend-developer`)

A creative development skill that produces **CSS Awards / Awwwards / FWA-level** frontend code. Combines the roles of creative director, 3D artist, shader engineer, motion designer, and interaction designer.

**Triggers on:** visually stunning websites, landing pages, animations, GSAP, WebGL, 3D, scroll effects, page transitions, or any "make it look award-winning" request.

#### What's Inside (11 phases + real-world site studies)

| Phase | Coverage |
|-------|----------|
| **Phase 1: Creative Direction** | Decode intent, 12 aesthetic universes (Liquid/Organic, Brutalist, Cinematic, Cyber, Luxury, 3D Spatial, Typographic, Retro, Geometric, Maximalist, **Dark Luxury/Museum**, **Zero-Library Craft**), animation narrative (entry/idle/scroll/interaction/exit) |
| **Phase 2: Tech Selection** | React/Next.js, vanilla HTML, Svelte/Vue decision matrix, **zero-library CSS-only pattern**, **GSAP+Lenis+Framer triple-stack** |
| **Phase 3: Animation Framework** | Trigger, duration, compositing cost, stagger, exit strategy, reduced motion |
| **Phase 4: GSAP Mastery** | Timelines, ScrollTrigger + Lenis setup, batch patterns, performance tricks, plugin reference, easing table |
| **Phase 5: Design Details** | Typography rules (**modular pow() type scale**, **5-typeface system**), color rules (**OKLab gradients**, **dual-format RGB variables**), 3 grain/texture methods (**SVG, Canvas 2D, WebP masks**), **CSS-only animation engine**, **blur text reveals**, **three-state page load**, **touch-aware CSS** |
| **Phase 6: Implementation Patterns** | Magnetic cursor, SplitText hero reveals, WebGL noise, CSS animation patterns |
| **Phase 7: Animation Library** | Scroll reveals, text animations, page transitions, parallax, hover interactions, loading states |
| **Phase 8: Performance Rules** | Compositing checklist, memory management, mobile optimization |
| **Phase 9: Framework Integration** | React `gsap.context()`, Next.js SSR, Vue cleanup patterns |
| **Phase 10: Output Standards** | Preloader pattern, copy-paste-ready code requirement |
| **Phase 11: Visual References** | Workflow for analyzing and recreating visual references |

#### 7 Golden Rules

1. **No generic output** - If it looks like a template, start over
2. **Motion has meaning** - Every animation communicates something
3. **Type is architecture** - Every letter is a structural element
4. **WebGL is a tool, not a flex** - Only use 3D if it serves the story
5. **Feel before code** - Emotional response first, technology follows
6. **Grain and texture** - The difference between digital and crafted
7. **One hero moment** - Every great site has one unforgettable thing

#### Reference Files (5)

| File | Purpose |
|------|---------|
| `award-winning-patterns.md` | Cursor design, preloaders, hero patterns, hover effects, scrollytelling, image reveals, navigation, footer patterns, **splash digit counter**, **CSS 3D card flip**, **3D letter cubes**, **striped page transition**, **SVG progress cursor**, **multi-phase scroll** |
| `gsap-patterns.md` | Complete GSAP recipe library: timelines, ScrollTrigger, SplitText, morphing, Flip, cursor effects, page transitions, responsive animation, debugging, **GSAP+Lenis+Framer triple-stack**, **Barba.js integration**, **blob URL optimization** |
| `motion-patterns.md` | Framer Motion patterns for React: orchestration, layout animations, shared element transitions, scroll-driven animation, gestures, exit animations, springs, **blur-to-clear text reveals**, **granular IntersectionObserver** |
| `webgl-shaders.md` | Three.js scenes, React Three Fiber (R3F), GLSL shader library, particle systems, post-processing, scroll-synced 3D, image distortion, 3D typography |
| `performance.md` | CSS performance, GSAP optimization, Three.js optimization, lazy loading WebGL, mobile strategies, reduced motion, profiling, **CSS containment**, **Canvas 2D grain**, **blob URLs**, **single-bundle architecture**, **iOS viewport fix** |

---

### 3. WordPress / WooCommerce Code Reviewer (`wp-woo-code-review`)

An enterprise-grade code review bundle for WordPress and WooCommerce projects. Includes a skill, a slash command, six specialist agents that run in parallel, and ten reference checklists. Built from real production incidents (malware breach, WooCommerce data loss, form failures).

**Triggers on:** "review my plugin", "audit this theme", "is this query safe", "is this code secure", "check my WooCommerce checkout", "is this ready to deploy", "pre-release check", or any request to validate WP/Woo code quality, security, performance, or architecture.

#### What's Inside

| Component | Purpose |
|---|---|
| **Skill** (`wp-woo-code-review`) | Auto-activates on review/audit/QA requests; loads relevant reference files and outputs a structured severity report |
| **Slash command** (`/wp-review`) | `/wp-review path/to/code` — runs the parallel multi-agent review on a target |
| **Coordinator agent** (`wp-code-review`) | Spawns 5 specialists in parallel, deduplicates findings, merges into one prioritized report |
| **5 specialist agents** | `review-security`, `review-forms-ux`, `review-woocommerce`, `review-performance`, `review-accessibility` |
| **10 reference checklists** | PHP security, database, WooCommerce, REST API, JavaScript, performance, architecture, accessibility, forms UX, deployment |

#### Severity Levels

| Level | Meaning | Action |
|---|---|---|
| Critical | Security vulnerability, data loss, site-breaking | Block merge — fix now |
| High | Performance at scale, logic error, WC data integrity | Fix before release |
| Medium | Missing best practice, future bug risk | Fix in sprint |
| Low | Style, minor optimisation, suggestion | Fix when convenient |

#### Core Principles

1. **Never approve what you can't explain.** If intent is unclear, say so.
2. **WooCommerce data is sacred.** Orders, payments, stock are financial records.
3. **Escaping is not optional.** Every PHP output must use the correct function.
4. **Performance issues compound at scale.** A loop query in dev = 10,000 queries on live.
5. **The fix must be specific.** Never say "improve this" — always provide exact corrected code.

#### Reference Files (10)

| File | Purpose |
|---|---|
| `php-security.md` | Escaping, sanitization, nonces, capabilities, API keys, headers |
| `database.md` | N+1, `wpdb->prepare`, caching, query performance |
| `woocommerce.md` | Orders, products, payments, stock, HPOS, staging isolation |
| `rest-api.md` | Endpoints, permissions, rate limiting |
| `javascript.md` | Blocks, view.js, AJAX, enqueue, localStorage |
| `performance.md` | HTTP requests, autoload, asset loading, images |
| `architecture.md` | Prefixing, plugin structure, admin hardening, server hygiene |
| `accessibility.md` | WCAG 2.1 AA, semantic HTML, contrast, ARIA |
| `forms-ux.md` | Placeholders, CRO, GDPR, mobile, localization |
| `deployment-checklist.md` | Pre-release, SMTP, environment isolation, incident learnings |

---

## How the Three Skills Work Together

The **UI/UX Design Lead** handles the *design thinking* (what to build, why, and to what standard). The **Creative Frontend Developer** handles the *creative execution* (how to build it with award-level code, animation, and interactivity). The **WordPress/WooCommerce Code Reviewer** handles the *quality gate* (catching security, performance, and architectural issues before they ship).

| UI/UX Design Lead (Design) | Creative Frontend Developer (Code) | WP/Woo Code Reviewer (QA) |
|-----------------------------|--------------------------------------|-----------------------------|
| Design Brief & Intent | Creative Direction & Aesthetic Universe | Security review (escaping, nonces) |
| Typography & Color System | CSS Foundations & Design Details | Performance review (N+1, caching) |
| Layout Patterns | GSAP ScrollTrigger & Parallax | WooCommerce data integrity |
| Component Standards | Implementation Patterns & Animation | Forms UX & CRO scoring |
| 99 UX Quality Rules | Performance Rules & Accessibility | WCAG 2.1 AA compliance |
| Design Review Checklist | Output Standards & Quality Gate | Pre-deployment checklist |

---

## Installation

### 1. Copy skill folders to your Claude Code skills directory

```bash
# Create the skills directory if it doesn't exist
mkdir -p ~/.claude/skills ~/.claude/agents ~/.claude/commands ~/.claude/reviews

# Design + Creative skills (skill folders at repo root)
cp -r ui-ux-design-lead ~/.claude/skills/
cp -r creative-frontend-developer ~/.claude/skills/

# WordPress / WooCommerce review bundle (mirrors ~/.claude/ layout)
cp -r wp-woo-code-review/skills/wp-woo-code-review ~/.claude/skills/
cp wp-woo-code-review/agents/*.md ~/.claude/agents/
cp wp-woo-code-review/commands/wp-review.md ~/.claude/commands/
cp wp-woo-code-review/reviews/*.md ~/.claude/reviews/
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force $env:USERPROFILE\.claude\skills, $env:USERPROFILE\.claude\agents, $env:USERPROFILE\.claude\commands, $env:USERPROFILE\.claude\reviews

Copy-Item -Recurse ui-ux-design-lead $env:USERPROFILE\.claude\skills\
Copy-Item -Recurse creative-frontend-developer $env:USERPROFILE\.claude\skills\
Copy-Item -Recurse wp-woo-code-review\skills\wp-woo-code-review $env:USERPROFILE\.claude\skills\
Copy-Item wp-woo-code-review\agents\*.md $env:USERPROFILE\.claude\agents\
Copy-Item wp-woo-code-review\commands\wp-review.md $env:USERPROFILE\.claude\commands\
Copy-Item wp-woo-code-review\reviews\*.md $env:USERPROFILE\.claude\reviews\
```

### 2. Verify installation

Open Claude Code and the skills should auto-activate when you work on relevant tasks. You can also invoke them explicitly:

- Start a design task: *"Design a landing page for a bakery"*
- Start a creative frontend task: *"Build an award-winning portfolio site with GSAP animations"*
- Start a code review: *"Review this WooCommerce plugin"* or `/wp-review path/to/code`

---

## Skill Structure

```
Claude-skills/
+-- ui-ux-design-lead/
|   +-- SKILL.md                              # Main skill definition (842 lines)
|   +-- references/
|       +-- design-tokens-quick-ref.md        # Copy-paste design tokens
|
+-- creative-frontend-developer/
|   +-- SKILL.md                              # Main skill definition
|   +-- references/
|       +-- award-winning-patterns.md         # Award site UX patterns
|       +-- gsap-patterns.md                  # GSAP animation recipes
|       +-- motion-patterns.md                # Framer Motion patterns
|       +-- performance.md                    # Performance optimization
|       +-- webgl-shaders.md                  # WebGL & shader library
|
+-- wp-woo-code-review/                       # Mirrors ~/.claude/ install layout
|   +-- README.md                             # Bundle-specific install notes
|   +-- skills/
|   |   +-- wp-woo-code-review/SKILL.md       # Main skill definition
|   +-- agents/
|   |   +-- wp-code-review.md                 # Parallel review coordinator
|   |   +-- review-security.md                # PHP security specialist
|   |   +-- review-forms-ux.md                # Forms UX & CRO specialist
|   |   +-- review-woocommerce.md             # WooCommerce data integrity
|   |   +-- review-performance.md             # Performance & database
|   |   +-- review-accessibility.md           # WCAG 2.1 AA
|   +-- commands/
|   |   +-- wp-review.md                      # /wp-review slash command
|   +-- reviews/
|       +-- php-security.md                   # PHP security checklist
|       +-- database.md                       # Database query checklist
|       +-- woocommerce.md                    # WooCommerce checklist
|       +-- rest-api.md                       # REST API checklist
|       +-- javascript.md                     # JavaScript checklist
|       +-- performance.md                    # Performance checklist
|       +-- architecture.md                   # Architecture checklist
|       +-- accessibility.md                  # Accessibility checklist
|       +-- forms-ux.md                       # Forms UX checklist
|       +-- deployment-checklist.md           # Pre-deployment checklist
|
+-- README.md
```

---

## How Skills Were Built

These skills were crafted through a process of:

1. **Studying professional client projects** - Patterns were extracted from real designs (Cakemyday, Company Outing, TH Stensland, Diabos) to understand what separates professional from amateur design
2. **Codifying design principles** - Typography rules, color systems, layout patterns, and component standards were documented as actionable specs rather than vague guidelines
3. **Building reference libraries** - Deep technical references for GSAP, Framer Motion, Three.js/WebGL, CSS-only animation, and performance optimization provide Claude with implementation-ready patterns
4. **Defining quality gates** - 99 UX rules and a design review checklist ensure consistent output quality

Each skill uses **YAML frontmatter** with trigger keywords in the `description` field so Claude auto-activates the skill when relevant tasks come up. The skills are stored as `SKILL.md` files with supporting reference files in a `references/` subdirectory.

---

## What Makes These Skills Different

| Aspect | Without Skills | With Skills |
|--------|---------------|-------------|
| Typography | Generic fonts (Inter, Roboto), no letter-spacing | Curated pairings, modular pow() type scale, 5-typeface systems |
| Color | Pure black/white, random palettes | Warm neutrals, OKLab gradients, dual-format RGB variables, WCAG-compliant |
| Layout | Basic centered sections | 7 proven layout patterns, sticky scroll-through, multi-phase scroll |
| Animation | Basic CSS transitions | GSAP timelines, CSS custom property engines, blur text reveals, three-state page load |
| 3D/WebGL | Not attempted | Three.js, GLSL shaders, R3F, **pure CSS 3D** (card flips, letter cubes) |
| Performance | Afterthought | CSS containment, blob URLs, single-bundle architecture, iOS viewport fix, touch-aware CSS |
| Quality | Inconsistent | 99 UX rules, design review checklist, real-site easing curves |

---

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI, desktop app, or IDE extension
- Skills directory at `~/.claude/skills/`
- For the WP/Woo review bundle: also `~/.claude/agents/`, `~/.claude/commands/`, and `~/.claude/reviews/`

---

## License

MIT
