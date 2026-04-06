# Award-Winning UX & Design Patterns

Proven patterns from CSS Awards, Awwwards SOTD, and FWA-winning sites.

## Table of Contents
1. [Cursor Design](#cursor)
2. [Preloader Sequences](#preloader)
3. [Hero Section Patterns](#hero)
4. [Hover Effects](#hover)
5. [Scrollytelling Sections](#scrollytelling)
6. [Image Reveal Techniques](#image-reveal)
7. [Navigation Patterns](#navigation)
8. [Footer Details](#footer)

---

## 1. Cursor Design

The custom cursor is the most immediate signal of a premium, crafted experience.

### CSS-Only Starter
```css
* { cursor: none; }

.cursor {
  position: fixed;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--color-accent);
  pointer-events: none;
  z-index: 99999;
  mix-blend-mode: difference;   /* Inverts color on hover — signature look */
  transform: translate(-50%, -50%);
  transition: transform 0.1s, width 0.4s, height 0.4s;
}

.cursor-ring {
  position: fixed;
  width: 40px;
  height: 40px;
  border: 1px solid rgba(255,255,255,0.5);
  border-radius: 50%;
  pointer-events: none;
  z-index: 99998;
  transform: translate(-50%, -50%);
  /* Ring follows with lag via GSAP, not CSS transition */
}

/* Cursor states */
[data-cursor="expand"]:hover ~ .cursor { width: 80px; height: 80px; }
[data-cursor="text"]:hover ~ .cursor { width: 60px; height: 60px; content: 'VIEW'; }
a:hover ~ .cursor { transform: translate(-50%, -50%) scale(1.5); }
```

### Full GSAP Cursor with States
```javascript
class CreativeCursor {
  constructor() {
    this.dot = document.querySelector('.cursor');
    this.ring = document.querySelector('.cursor-ring');
    this.pos = { x: -100, y: -100 };
    this.ringPos = { x: -100, y: -100 };
    this.isHovering = false;
    this.init();
  }

  init() {
    document.addEventListener('mousemove', (e) => {
      this.pos.x = e.clientX;
      this.pos.y = e.clientY;
    });

    // Hover state changes
    document.querySelectorAll('[data-cursor]').forEach(el => {
      const type = el.dataset.cursor;
      el.addEventListener('mouseenter', () => this.setState(type));
      el.addEventListener('mouseleave', () => this.setState('default'));
    });

    this.render();
  }

  setState(type) {
    const states = {
      default: { scale: 1, innerScale: 1, label: '' },
      link:    { scale: 2.5, innerScale: 0.3 },
      drag:    { scale: 3, innerScale: 0, label: 'DRAG' },
      view:    { scale: 4, innerScale: 0, label: 'VIEW' },
      play:    { scale: 4, innerScale: 0, label: '▶' },
    };
    const state = states[type] || states.default;

    gsap.to(this.ring, { scale: state.scale, duration: 0.5, ease: 'expo.out' });
    gsap.to(this.dot,  { scale: state.innerScale ?? 1, duration: 0.3 });
    if (state.label) this.ring.dataset.label = state.label;
  }

  render() {
    // Ring follows with lag
    this.ringPos.x += (this.pos.x - this.ringPos.x) * 0.12;
    this.ringPos.y += (this.pos.y - this.ringPos.y) * 0.12;

    gsap.set(this.dot, { x: this.pos.x, y: this.pos.y });
    gsap.set(this.ring, { x: this.ringPos.x, y: this.ringPos.y });

    requestAnimationFrame(() => this.render());
  }
}

new CreativeCursor();
```

---

## 2. Preloader Sequences

### Numbered Preloader (Agency standard)
```html
<div class="preloader">
  <div class="preloader-counter">00</div>
  <div class="preloader-bar"><span></span></div>
</div>
```

```javascript
async function initPreloader() {
  const counter = document.querySelector('.preloader-counter');
  const bar = document.querySelector('.preloader-bar span');
  const preloader = document.querySelector('.preloader');

  const tl = gsap.timeline();

  // Count up
  tl.to({ val: 0 }, {
    val: 100,
    duration: 1.8,
    ease: 'power2.inOut',
    onUpdate() {
      const v = Math.round(this.targets()[0].val);
      counter.textContent = v.toString().padStart(2, '0');
      bar.style.width = v + '%';
    }
  })
  // Slam out
  .to(preloader, {
    yPercent: -100,
    duration: 0.8,
    ease: 'expo.inOut',
  })
  // Then trigger page entry animations
  .call(() => initPageAnimations());

  return tl;
}
```

### Reveal Curtain Preloader
```javascript
function curtainReveal() {
  const tl = gsap.timeline();
  tl
    .to('.curtain', {
      scaleX: 0,
      transformOrigin: 'right center',
      duration: 1.2,
      ease: 'expo.inOut',
    })
    .from('.hero-content', {
      yPercent: 30,
      opacity: 0,
      duration: 1,
      ease: 'expo.out',
    }, '-=0.4');
}
```

---

## 3. Hero Section Patterns

### Full-Screen Video Hero
```html
<section class="hero">
  <div class="hero-video-wrap">
    <video autoplay muted loop playsinline class="hero-video">
      <source src="/hero.mp4" type="video/mp4">
    </video>
    <div class="hero-overlay"></div>  <!-- Dark gradient -->
  </div>
  <div class="hero-content">
    <h1 class="hero-title">We craft<br><em>digital worlds</em></h1>
    <p class="hero-sub">Creative studio · Est. 2019</p>
    <a href="#work" class="hero-cta" data-magnetic>View Work</a>
  </div>
  <div class="hero-scroll-indicator">
    <span>SCROLL</span>
    <div class="scroll-line"></div>
  </div>
</section>
```

```css
.hero {
  position: relative;
  height: 100svh;
  display: grid;
  place-items: center;
  overflow: hidden;
}

.hero-title {
  font-size: clamp(3rem, 10vw, 12rem);
  font-family: var(--font-display);
  line-height: 0.95;
  letter-spacing: -0.03em;
  mix-blend-mode: difference;  /* Cuts through the video */
  color: white;
}

.hero-title em {
  font-style: italic;
  font-weight: 300;
}

.hero-scroll-indicator {
  position: absolute;
  bottom: 2rem;
  right: 2rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  writing-mode: vertical-rl;
  font-size: 0.65rem;
  letter-spacing: 0.3em;
  text-transform: uppercase;
}
```

### Typewriter Hero (with GSAP SplitText)
```javascript
const titles = ['Creative', 'Digital', 'Immersive', 'Unforgettable'];
let current = 0;

async function cycleTitle() {
  const el = document.querySelector('.hero-cycle-text');
  const split = new SplitText(el, { type: 'chars' });

  // Exit current
  await gsap.to(split.chars, {
    yPercent: -100,
    stagger: 0.02,
    duration: 0.4,
    ease: 'power2.in'
  });

  // Update and enter next
  current = (current + 1) % titles.length;
  el.textContent = titles[current];
  const newSplit = new SplitText(el, { type: 'chars' });

  await gsap.from(newSplit.chars, {
    yPercent: 100,
    stagger: 0.03,
    duration: 0.6,
    ease: 'expo.out'
  });

  setTimeout(cycleTitle, 2500);
}
```

---

## 4. Hover Effects

### Image Tilt Effect (3D perspective on hover)
```javascript
document.querySelectorAll('[data-tilt]').forEach(el => {
  el.addEventListener('mousemove', (e) => {
    const rect = el.getBoundingClientRect();
    const x = (e.clientX - rect.left) / rect.width - 0.5;
    const y = (e.clientY - rect.top) / rect.height - 0.5;

    gsap.to(el, {
      rotationY: x * 20,
      rotationX: -y * 20,
      transformPerspective: 800,
      ease: 'power2.out',
      duration: 0.5,
    });

    // Inner image moves opposite for depth illusion
    gsap.to(el.querySelector('img'), {
      x: x * 15,
      y: y * 15,
      scale: 1.05,
      ease: 'power2.out',
      duration: 0.5,
    });
  });

  el.addEventListener('mouseleave', () => {
    gsap.to(el, { rotationY: 0, rotationX: 0, duration: 0.8, ease: 'elastic.out(1, 0.5)' });
    gsap.to(el.querySelector('img'), { x: 0, y: 0, scale: 1, duration: 0.8, ease: 'elastic.out(1, 0.5)' });
  });
});
```

### Liquid Button Hover
```css
.btn-liquid {
  position: relative;
  overflow: hidden;
  padding: 1rem 2.5rem;
  border: 1px solid currentColor;
  cursor: none;
  border-radius: 0;  /* Sharp corners = premium */
}

.btn-liquid::before {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--color-accent);
  border-radius: 50%;
  transform: scale(0) translate(-50%, -50%);
  transform-origin: var(--mouse-x, 50%) var(--mouse-y, 50%);
  transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}

.btn-liquid:hover::before { transform: scale(3) translate(-50%, -50%); }
.btn-liquid:hover { color: var(--color-bg); }
```

```javascript
// Track mouse position for liquid button origin
document.querySelectorAll('.btn-liquid').forEach(btn => {
  btn.addEventListener('mousemove', (e) => {
    const rect = btn.getBoundingClientRect();
    btn.style.setProperty('--mouse-x', ((e.clientX - rect.left) / rect.width * 100) + '%');
    btn.style.setProperty('--mouse-y', ((e.clientY - rect.top) / rect.height * 100) + '%');
  });
});
```

### Work Grid Hover — Image Follow Cursor
```javascript
// Image follows cursor as you hover over project titles (common agency pattern)
const images = document.querySelectorAll('.project-img');
const titles = document.querySelectorAll('.project-title');

titles.forEach((title, i) => {
  title.addEventListener('mouseenter', () => {
    gsap.to(images[i], { opacity: 1, scale: 1, duration: 0.4, ease: 'power2.out' });
  });
  title.addEventListener('mousemove', (e) => {
    gsap.to(images[i], {
      x: e.clientX - window.innerWidth / 2,
      y: e.clientY - window.innerHeight / 2,
      duration: 0.8,
      ease: 'power3.out',
    });
  });
  title.addEventListener('mouseleave', () => {
    gsap.to(images[i], { opacity: 0, scale: 0.9, duration: 0.3 });
  });
});
```

---

## 5. Scrollytelling Sections

### Text Reveal as You Scroll (word by word)
```javascript
function initScrollText() {
  const elements = document.querySelectorAll('[data-scroll-text]');

  elements.forEach(el => {
    const split = new SplitText(el, { type: 'words' });

    gsap.from(split.words, {
      opacity: 0.1,
      stagger: 0.05,
      ease: 'none',
      scrollTrigger: {
        trigger: el,
        start: 'top 80%',
        end: 'bottom 20%',
        scrub: 1,
      }
    });
  });
}
```

### Image Scale + Color Shift Scrollytelling
```javascript
const tl = gsap.timeline({
  scrollTrigger: {
    trigger: '.story',
    start: 'top top',
    end: '+=400%',
    pin: true,
    scrub: 2,
  }
});

tl
  // Chapter 1: Image zooms in
  .to('.story-img', { scale: 2, duration: 1 })
  // Chapter 2: Background color shifts
  .to('.story', { backgroundColor: '#0a0a0a', duration: 0.5 }, '-=0.5')
  // Chapter 3: Text slides up
  .from('.story-text-2', { yPercent: 100, opacity: 0, duration: 0.8 })
  // Chapter 4: Image splits
  .to('.story-img-left', { xPercent: -50, duration: 1 })
  .to('.story-img-right', { xPercent: 50, duration: 1 }, '<');
```

---

## 6. Image Reveal Techniques

### Clip-Path Wipe
```javascript
gsap.from('.img-reveal', {
  clipPath: 'inset(0 100% 0 0)',
  ease: 'expo.inOut',
  duration: 1.4,
  scrollTrigger: { trigger: '.img-reveal', start: 'top 80%' }
});
```

### Layered Image + Color Block Reveal
```html
<div class="img-wrap">
  <div class="img-block"></div>  <!-- Colored block slides away -->
  <img src="image.jpg" />
</div>
```

```javascript
const tl = gsap.timeline({
  scrollTrigger: { trigger: '.img-wrap', start: 'top 80%' }
});
tl
  .from('.img-block', { xPercent: -100, duration: 0.6, ease: 'expo.inOut' })
  .to('.img-block', { xPercent: 100, duration: 0.6, ease: 'expo.inOut' }, '-=0.2')
  .from('img', { scale: 1.3, duration: 1.2, ease: 'expo.out' }, 0.3);
```

---

## 7. Navigation Patterns

### Full-Screen Menu (Overlay)
```javascript
function initMenu() {
  const tl = gsap.timeline({ paused: true, reversed: true });

  tl
    .to('.menu-overlay', { duration: 0.01, display: 'flex' })
    .from('.menu-overlay', {
      clipPath: 'circle(0% at calc(100% - 3rem) 3rem)',
      duration: 0.8,
      ease: 'expo.inOut',
    })
    .from('.menu-item', {
      xPercent: -30,
      opacity: 0,
      stagger: 0.07,
      duration: 0.6,
      ease: 'expo.out',
    }, '-=0.3');

  document.querySelector('.menu-toggle').addEventListener('click', () => {
    tl.reversed() ? tl.play() : tl.reverse();
  });
}
```

### Sticky Nav that Changes on Scroll
```javascript
ScrollTrigger.create({
  start: 'top -80',
  end: 99999,
  toggleClass: { targets: '.nav', className: 'nav--scrolled' }
});
```

---

## 8. Footer Details

A great footer is an afterthought for most, a signature for award-winning studios.

```css
.footer {
  padding: 15vh 5vw 5vh;
  background: var(--color-bg);
  position: relative;
  overflow: hidden;
}

/* Giant background type */
.footer-bg-text {
  position: absolute;
  bottom: -0.1em;
  left: 0;
  font-size: 20vw;
  font-family: var(--font-display);
  font-weight: 900;
  opacity: 0.04;
  user-select: none;
  white-space: nowrap;
  line-height: 1;
}

/* Animated CTA at bottom */
.footer-cta {
  font-size: clamp(2rem, 8vw, 8rem);
  line-height: 0.9;
  letter-spacing: -0.04em;
}

/* Rotating badge */
.footer-badge {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  animation: rotate 8s linear infinite;
}
@keyframes rotate { to { transform: rotate(360deg); } }
```

```javascript
// Marquee ticker in footer
function initMarquee() {
  const track = document.querySelector('.marquee-track');
  const clone = track.cloneNode(true);
  track.parentNode.appendChild(clone);

  gsap.to([track, clone], {
    xPercent: -100,
    repeat: -1,
    duration: 20,
    ease: 'none',
    modifiers: {
      xPercent: gsap.utils.wrap(-100, 0)
    }
  });
}
```
