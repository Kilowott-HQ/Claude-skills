# Claude Code Custom Skills

Two production-grade custom skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that transform Claude into a **Senior Design Lead** and a **Creative Frontend Developer** capable of producing award-level UI/UX designs and Awwwards-quality frontend code.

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

## How the Two Skills Work Together

The **UI/UX Design Lead** handles the *design thinking* (what to build, why, and to what standard), while the **Creative Frontend Developer** handles the *creative execution* (how to build it with award-level code, animation, and interactivity).

| UI/UX Design Lead (Design) | Creative Frontend Developer (Code) |
|-----------------------------|--------------------------------------|
| Design Brief & Intent | Creative Direction & Aesthetic Universe |
| Typography & Color System | CSS Foundations & Design Details |
| Layout Patterns | GSAP ScrollTrigger & Parallax |
| Component Standards | Implementation Patterns & Animation |
| 99 UX Quality Rules | Performance Rules & Accessibility |
| Design Review Checklist | Output Standards & Quality Gate |

---

## Installation

### 1. Copy skill folders to your Claude Code skills directory

```bash
# Create the skills directory if it doesn't exist
mkdir -p ~/.claude/skills

# Copy both skills
cp -r ui-ux-design-lead ~/.claude/skills/
cp -r creative-frontend-developer ~/.claude/skills/
```

### 2. Verify installation

Open Claude Code and the skills should auto-activate when you work on relevant tasks. You can also invoke them explicitly:

- Start a design task: *"Design a landing page for a bakery"*
- Start a creative frontend task: *"Build an award-winning portfolio site with GSAP animations"*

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

---

## License

MIT
