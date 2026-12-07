# CSS Layout and Animation: Flexbox, Grid, Media Queries and Keyframes

## Table of Contents

1. [Flexbox](#1-flexbox)
2. [Grid](#2-grid)
3. [Flexbox vs Grid](#3-flexbox-vs-grid)
4. [Media Queries](#4-media-queries)
5. [Animation: transitions and keyframes](#5-animation-transitions-and-keyframes)
6. [Cheat sheet](#6-cheat-sheet)

---

## 1. Flexbox

**Concept:** a one-dimensional layout model. A *flex container* arranges its direct children (*flex items*) along a **main axis**, and you control alignment on the **cross axis**.

```
flex-direction: row (default)
main axis  →→→→→→→→→→→
cross axis ↓ (perpendicular)
```

### 1.1 Turning it on: `display: flex`

```html
<ul class="tags">
  <li>HTML</li><li>CSS</li><li>JavaScript</li>
</ul>
```

```css
.tags {
  display: flex;      /* children become flex items in a row */
  gap: 8px;           /* spacing between items without margins on the first or last child */
  list-style: none;   /* only removes bullets so the example looks clean */
  padding: 0;
}
.tags li { padding: 4px 12px; background: #e0e7ff; border-radius: 999px; }
```

### 1.2 Container properties

| Property | Controls | Common values |
|---|---|---|
| `flex-direction` | Main axis direction | `row`, `row-reverse`, `column`, `column-reverse` |
| `justify-content` | Distribution along the **main** axis | `flex-start`, `center`, `space-between`, `space-around`, `space-evenly` |
| `align-items` | Alignment on the **cross** axis | `stretch` (default), `center`, `flex-start`, `flex-end`|

| `gap` | Space between items | `16px` |
| `flex-wrap` | Whether items stay on one line or move to new lines | `nowrap` (default), `wrap`, `wrap-reverse` |


### 1.3 Wrapping items: `flex-wrap`

By default, `flex-wrap: nowrap` keeps all flex items on one line, even if they become too crowded.

- `nowrap`: keeps all items on one line (default).
- `wrap`: moves items that do not fit onto the next line.
- `wrap-reverse`: wraps items onto new lines in the opposite cross-axis direction.

```css
.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
```

**Example:** If there is not enough horizontal space for all tags, `flex-wrap: wrap` moves the remaining tags to another line instead of forcing everything to stay in one row.

### 1.4 Example: a navigation bar (logo left, links right)

```html
<nav class="nav">
  <a class="logo" href="/">Brewly</a>
  <ul class="links">
    <li><a href="/menu">Menu</a></li>
    <li><a href="/about">About</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>
```

```css
.nav {
  display: flex;
  justify-content: space-between; /* pushes logo and links to opposite ends */
  align-items: center;            /* vertically centers items of different heights */
  padding: 12px 24px;
}
.links {
  display: flex;                  /* a flex container can itself be a flex item (nesting is normal) */
  gap: 20px;
  list-style: none;
  margin: 0;
  padding: 0;
}
```

### 1.5 Example: perfect centering

```css
.hero {
  min-height: 60vh;            /* gives the container height so there is room to center in */
  display: flex;
  justify-content: center;     /* horizontal centering (main axis is a row) */
  align-items: center;         /* vertical centering */
}
```


## 2. Grid

**Concept:** a two-dimensional layout model. You define **rows and columns** on the container, then place items in the cells.

### 2.1 Turning it on and defining columns

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* three equal columns; "fr" shares the free space */
  gap: 16px;                             /* row and column spacing in one property */
}
```

- `fr` is a *fraction of the available space*. `1fr 2fr` gives the second column twice the width.
- `repeat(3, 1fr)` is shorthand for `1fr 1fr 1fr`.

### 2.2 Mixing fixed and flexible tracks

```css
.dashboard {
  display: grid;
  grid-template-columns: 240px 1fr;  /* fixed sidebar, content takes everything else */
  grid-auto-rows: minmax(80px, auto);/* every row is at least 80px, and grows if content is taller */
  gap: 12px;
}
```

### 2.3 Placing and spanning items

```css
.featured {
  grid-column: 1 / -1;  /* from the first line to the last line: spans the full width */
}
.tall {
  grid-row: span 2;     /* occupy two rows without caring which line numbers they are */
}
```


## 2.4 Responsive columns with no media query: `auto-fit` and `minmax`

```css
.products {
  display: grid;
  gap: 16px;
  /* Create as many columns as fit, each at least 200px wide and sharing leftover space.
     The browser recalculates on resize, so the column count adapts by itself. */
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
}
```

### 2.5 Alignment inside Grid

| Property | Applies to | Effect |
|---|---|---|
| `justify-items` / `align-items` | Container | Aligns each item inside its own cell (horizontal / vertical) |
| `justify-content` / `align-content` | Container | Positions the whole grid when it is smaller than the container |
| `place-items: center` | Container | Shorthand for both item alignments |
| `justify-self` / `align-self` | One item | Overrides alignment for that item |

```css
.badge-grid { 
 display: grid; 
 place-items: center; 
 } /* centers every item in its cell with one line */
```

---

## 3. Flexbox vs Grid

| Question | Flexbox | Grid |
|---|---|---|
| Dimensions | One (row **or** column) | Two (rows **and** columns) |
| Driven by | The **content** (items decide how much space they take) | The **layout** (you define tracks first, then place items) |
| Great for | Navbars, toolbars, button groups, centering, small components | Page layout, galleries, dashboards, forms in aligned columns |
| Wrapping | Rows wrap independently, so columns may not line up | Items always snap to shared column lines |
| Can they combine? | Yes: Grid for the page frame, Flexbox inside each component | |

**Rule of thumb:** if you are lining things up in a line, use Flexbox. If you need rows and columns to align with each other, use Grid.

---

## 4. Media Queries

**Concept:** a conditional block of CSS that applies only when the device or viewport matches a condition.

### 4.1 The required viewport tag

```html
<!-- Without this, phones pretend to be ~980px wide and your media queries never match. -->
<meta name="viewport" content="width=device-width, initial-scale=1">
```

### 4.2 Syntax

```css
@media (max-width: 768px) {
  /* Rules here apply only when the viewport is 768px wide or narrower */
  .cards { grid-template-columns: 1fr; }
}
```

### 4.3 Mobile-first vs desktop-first

```css
/* MOBILE-FIRST (recommended): the base styles target phones,
   then you add complexity as the screen grows with min-width. */
.layout { display: grid; gap: 16px; grid-template-columns: 1fr; }

@media (min-width: 700px)  { .layout { grid-template-columns: 1fr 1fr; } }
@media (min-width: 1100px) { .layout { grid-template-columns: repeat(4, 1fr); } }
```

Why mobile-first? Phones load only the simple base styles, and larger screens layer extra rules on top. It also forces you to prioritize the essential content.

### 4.4 Common breakpoints (adapt them to your design, not to devices)

| Name | Approx. width | Typical change |
|---|---|---|
| Small | `< 600px` | Single column, hamburger menu |
| Medium | `600px to 900px` | Two columns |
| Large | `900px to 1200px` | Full navigation, three or four columns |
| Extra large | `> 1200px` | Wider max-width container |

### 4.5 Beyond width: other useful conditions

```css
/* Respect the user's system theme */
@media (prefers-color-scheme: dark) {
  body { background: #0e111c; color: #e6e8f5; }
}

/* Landscape phones have little height, so tighten the hero */
@media (orientation: landscape) and (max-height: 500px) {
  .hero { min-height: auto; padding: 16px; }
}

/* Only add hover effects on devices that actually hover (not touch screens) */
@media (hover: hover) {
  .card:hover { transform: translateY(-4px); }
}

/* Print stylesheet: hide navigation, save ink */
@media print {
  nav, footer { display: none; }
}
```

### 4.6 Combining conditions

```css
/* "and" requires both; a comma means "or" */
@media (min-width: 600px) and (max-width: 900px) { .sidebar { display: none; } }
@media (max-width: 400px), (orientation: portrait) { .banner { font-size: 1rem; } }
```

---

## 5. Animation: transitions and keyframes

**Concept:** CSS can animate property changes. Use a **transition** for a simple A-to-B change triggered by a state (hover, focus, class change). Use **keyframes** for multi-step sequences that play on their own.

### 5.1 Transitions

```css
.button {
  background: #6366f1;
  transition: transform .25s ease, background .25s ease;
  /* Name the exact properties instead of "all": it is cheaper for the browser
     and prevents accidental animation of properties you did not mean to animate. */
}
.button:hover,
.button:focus-visible {          /* keyboard users deserve the same feedback as mouse users */
  background: #ec4899;
  transform: translateY(-3px);
}
```

`transition: <property> <duration> <timing-function> <delay>`

| Timing function | Feel |
|---|---|
| `ease` | Starts and ends gently (default) |
| `linear` | Constant speed, good for spinners |
| `ease-in-out` | Smooth start and end, good for movement across the screen |

### 5.2 Transforms (the building blocks of smooth motion)

```css
.icon:hover {
  transform: rotate(15deg) scale(1.1) translateX(4px);
  /* transform does not trigger layout, so the browser can animate it on the GPU */
}
```

### 5.3 Keyframes

```css
@keyframes bounce {
  0%, 100% { transform: translateY(0); }     /* start and end in the same place so the loop is seamless */
  50%      { transform: translateY(-30px); } /* the highest point halfway through */
}

.ball {
  animation: bounce 1s ease-in-out infinite; /* name, duration, timing, repeat forever */
}
```

### 5.4 The animation properties

| Property | Purpose | Example |
|---|---|---|
| `animation-name` | Which `@keyframes` to run | `bounce` |
| `animation-duration` | Length of one cycle | `1s` |
| `animation-timing-function` | Speed curve | `ease-in-out` |
| `animation-delay` | Wait before starting | `.2s` |
| `animation-iteration-count` | How many times | `3`, `infinite` |
| `animation-direction` | Play order | `alternate` (forward then back) |
| `animation-fill-mode` | Styles before/after playing | `both` |

### 5.5 Example: a staggered entrance

```css
@keyframes fade-up {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: none; }
}

.item {
  animation: fade-up .6s ease both;  /* "both" keeps the "from" state during the delay,
                                        so items stay hidden until their turn */
}
.item:nth-child(2) { animation-delay: .15s; }
.item:nth-child(3) { animation-delay: .30s; }
```

### 5.6 Example: a loading spinner

```css
@keyframes spin { to { transform: rotate(360deg); } } /* "from" is implied as the current state */

.spinner {
  width: 32px; height: 32px;
  border: 4px solid #e0e7ff;
  border-top-color: #6366f1;       /* one colored side makes the rotation visible */
  border-radius: 50%;
  animation: spin .8s linear infinite;  /* linear: a spinner must not slow down at the end */
}
```

### 5.7 Performance and accessibility

- **Animate `transform` and `opacity`.** Animating `width`, `height`, `top`, `left` or `margin` forces the browser to recalculate layout every frame.
- **Keep it short.** UI feedback usually feels best between 150ms and 400ms.
- **Respect reduced motion.** Some people get dizzy or distracted by movement.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;   /* effectively off, but animationend events still fire */
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```
---

## 7. Cheat sheet

| Goal | Use | Snippet |
|---|---|---|
| Center something both ways | Flexbox or Grid | `display:flex; justify-content:center; align-items:center;` or `display:grid; place-items:center;` |
| Logo left, links right | Flexbox | `display:flex; justify-content:space-between;` |
| Stick footer to the bottom | Flexbox column | `body{min-height:100vh;display:flex;flex-direction:column} main{flex:1}` |
| Equal columns | Grid | `grid-template-columns: repeat(3, 1fr);` |
| Auto-responsive card grid | Grid | `repeat(auto-fit, minmax(220px, 1fr))` |
| Page template (header, sidebar...) | Grid areas | `grid-template-areas: "head head" "side main";` |
| Change layout by screen size | Media Query | `@media (min-width: 700px) { ... }` |
| Smooth hover | Transition | `transition: transform .25s ease;` |
| Looping or multi-step motion | Keyframes | `animation: name 1s ease-in-out infinite;` |
| Safe for sensitive users | Reduced motion | `@media (prefers-reduced-motion: reduce) { ... }` |

### Common mistakes

- Forgetting the **viewport meta tag**, so media queries seem not to work on phones.
- Using `justify-content` when you meant `align-items` (remember: *justify = main axis, align = cross axis*; flipping `flex-direction` swaps them).
- Using `transition: all`, which animates properties you did not intend.
- Animating `width`/`top` instead of `transform`, which causes jank.
- Writing desktop-first `max-width` queries everywhere and then fighting overrides, so prefer mobile-first `min-width`.
