# zh3ka0140.github.io

Personal site for **zheka0140**: ECE nerd, DJ and producer (SoundCloud: [Zhrrt](https://soundcloud.com/zhrrt)).

Live at **https://zh3ka0140.github.io**

The whole site is **one file**, `index.html`. It holds the HTML (content), the CSS (styling, inside `<style>`) and the JavaScript (the animated oscilloscope, inside `<script>`). There are no frameworks, build tools or image files. GitHub Pages serves `index.html` as-is.

```
zh3ka0140.github.io/
├── index.html   ← the entire website
└── README.md    ← this file
```

---

## Contents

1. [Page setup (`<head>`)](#1-page-setup-head)
2. [Color theme and fonts](#2-color-theme-and-fonts)
3. [Header, nav and hazard stripe](#3-header-nav-and-hazard-stripe)
4. [Hero: the oscilloscope](#4-hero-the-oscilloscope)
5. [The crossfader](#5-the-crossfader)
6. [Build and Play decks](#6-build-and-play-decks)
7. [Latest tracks (SoundCloud player)](#7-latest-tracks-soundcloud-player)
8. [Book me and footer](#8-book-me-and-footer)
9. [Film grain and vignette](#9-film-grain-and-vignette)
10. [Responsive design and accessibility](#10-responsive-design-and-accessibility)
11. [How to edit common things](#11-how-to-edit-common-things)

---

## 1. Page setup (`<head>`)

```html
<meta charset="utf-8">
<!-- Makes the page scale properly on phones instead of showing a zoomed-out desktop view -->
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>zheka0140 | ECE nerd, DJ, producer</title>
<!-- Text that search engines and link previews show -->
<meta name="description" content="I write scripts, make songs and mix. Electronic music meets code.">
<!-- Colors the browser's address bar on mobile to match the site background -->
<meta name="theme-color" content="#16191a">
```

**Favicon (the browser tab icon).** It's an SVG written directly inside the link as a "data URL", so no separate image file is needed. It draws a dark rounded square with a yellow wave:

```html
<link rel="icon" href="data:image/svg+xml,%3Csvg ... %3E">
<!-- %3C = "<", %3E = ">", %23 = "#": URL-encoded characters so the SVG fits inside an attribute -->
```

**Fonts** come from Google Fonts. The `preconnect` lines start the connection to Google's servers early, so the fonts load faster:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@500;600;700&family=Barlow:wght@400;500;600&display=swap" rel="stylesheet">
<!-- display=swap: show a fallback font right away, then swap in Barlow once it downloads -->
```

---

## 2. Color theme and fonts

All colors and fonts are **CSS custom properties** (variables) defined once in `:root`. Every other rule refers to them with `var(--name)`, so changing one line here re-colors the whole site.

```css
:root {
  --bezel: #16191a;   /* page background: wet-asphalt charcoal */
  --grid:  #2d3536;   /* divider lines and oscilloscope grid */
  --text:  #dedad2;   /* main text: overcast-sky off-white */
  --muted: #8e9692;   /* secondary text: concrete grey */
  --amber: #e8b923;   /* "Build" accent: safety-yellow bollard */
  --pink:  #d4433c;   /* "Play" accent: mural red */
  --panel: #1c2c2f;   /* scope/player panels: dumpster teal */
  --brick: #4a362e;   /* spare brick brown for future use */
  --deckA: 1;         /* opacity of the Build column, changed live by the fader */
  --deckB: 1;         /* opacity of the Play column, changed live by the fader */
  --display: "Barlow Condensed", "Arial Narrow", system-ui, sans-serif; /* headings */
  --body: "Barlow", "Segoe UI", system-ui, sans-serif;                  /* paragraphs */
}
```

> The palette was sampled from a photo of a city alley (dumpsters, brick, graffiti mural, yellow bollard) to give the site an industrial, street-level feel. The variable names `--amber` and `--pink` are left over from an earlier warm theme. They now hold yellow and red.

**Industrial typography.** Headings, links and labels use the narrow Barlow Condensed font in all caps with slightly wider letter spacing, so they read like stencils and street signs:

```css
h1, h2, .deck li a.title, footer .links a, header.top p, header.top nav a, .fader-row span {
  text-transform: uppercase;   /* ALL CAPS without changing the HTML text */
  letter-spacing: .04em;       /* a little extra space between letters */
}
```

**Fluid headline size.** `clamp(min, preferred, max)` makes the big headline scale with the screen width (`vw` = 1% of the viewport width) but never go below 2.4rem or above 5.4rem:

```css
h1 { font-size: clamp(2.4rem, 7.2vw, 5.4rem); }
```

---

## 3. Header, nav and hazard stripe

```html
<header class="top wrap">
  <p>zheka0140</p>
  <!-- Links jump to sections on the same page using their id (#listen, #book) -->
  <nav aria-label="Sections"><a href="#listen">Latest tracks</a><a href="#book">Book me</a></nav>
</header>
<!-- aria-hidden: purely decorative, so screen readers skip it -->
<div class="wrap" aria-hidden="true"><div class="hazard"></div></div>
```

```css
/* Flexbox puts the name on the left and the nav on the right */
header.top { display: flex; justify-content: space-between; align-items: baseline; }

/* Hazard tape with no image: a repeating diagonal gradient.
   0 to 14px is yellow, 14px to 28px is charcoal, then it repeats at a -45° angle. */
.hazard {
  height: 8px;
  background: repeating-linear-gradient(-45deg, var(--amber) 0 14px, #16191a 14px 28px);
}
```

`.wrap` is the layout container used by every section. It centers content and limits it to 1120px wide, with 24px of padding at the sides:

```css
.wrap { max-width: 1120px; margin: 0 auto; padding-inline: 24px; }
```

---

## 4. Hero: the oscilloscope

The idea behind the hero: *an oscilloscope trace and an audio waveform are the same thing.* A `<canvas>` element is drawn with JavaScript to look like an oscilloscope screen.

```html
<!-- role="img" + aria-label describe the animation to screen readers -->
<div class="scope"><canvas id="scope" role="img" aria-label="Animated oscilloscope showing two waveforms that blend as the crossfader moves"></canvas></div>
```

```css
.scope {
  background: var(--panel);                     /* dumpster-teal screen */
  box-shadow: inset 0 0 80px rgba(0, 0, 0, .45); /* dark inner shadow = curved CRT edges */
}
.scope canvas { width: 100%; height: clamp(240px, 38vh, 400px); } /* vh = % of screen height */
```

All the drawing happens in the `<script>` at the bottom of the page. Here are its main parts.

### 4a. Sharp drawing on any screen (`resize`)

A canvas has its own pixel grid, separate from its size on the page. On high-density ("retina") screens, the canvas would look blurry unless its internal resolution is multiplied by the device pixel ratio:

```js
function resize() {
  dpr = Math.min(window.devicePixelRatio || 1, 2);   // 2 on most phones, capped for performance
  w = canvas.clientWidth; h = canvas.clientHeight;   // size on the page, in CSS pixels
  canvas.width = Math.round(w * dpr);                 // real pixel resolution
  canvas.height = Math.round(h * dpr);
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);            // scale so drawing code can keep using CSS pixels
  draw(performance.now() / 1000);
}
window.addEventListener('resize', resize);            // redo it whenever the window changes size
```

### 4b. The grid (`graticule`)

A real scope screen has a 10×8 grid called a *graticule*. This one draws 12×8 divisions, makes the center lines brighter, and adds small tick marks on the center axes:

```js
for (i = 0; i <= cols; i++) {
  x = Math.round(i * w / cols) + .5;   // + .5 lands a 1px line on a pixel center = crisp, not blurry
  ctx.strokeStyle = i === cols / 2 ? '#3d4a4b' : '#26302f';  // middle line brighter
  ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, h); ctx.stroke();
}
```

### 4c. The two signals (`sigA`, `sigB`)

Each signal is a function of `u` (position across the screen, 0 to 1) and `t` (time in seconds).

**Build (yellow): a square wave built from sines.** Adding the odd harmonics of a sine wave at 1/n strength is a Fourier series, and it approaches a square wave: the classic "circuits" signal.

```js
function sigA(u, t) {
  var p = u * 6.2831853 * 3 - t * 1.4;   // 3 full cycles across the screen, scrolling over time
  return Math.sin(p) + Math.sin(3*p)/3 + Math.sin(5*p)/5 + Math.sin(7*p)/7;
}
```

**Play (red): an audio-style wave that pulses.** Three slightly detuned sine waves are multiplied by an *envelope* (`env`) that swells and fades, so it looks like music hitting on a beat:

```js
function sigB(u, t) {
  var env = .3 + .7 * Math.pow(Math.abs(Math.sin(3.14159 * (u * 2.5 - t * .9))), 2); // pulsing volume
  var p = u * 6.2831853 * 11;                                                       // higher frequency
  return env * (Math.sin(p + t*6)*.7 + Math.sin(p*2.03 - t*9)*.4 + Math.sin(p*.5 + t*3)*.5);
}
```

### 4d. Drawing a trace with a glow (`trace`)

```js
function trace(fn, color, gain, width, t) {
  var n = Math.max(240, Math.floor(w / 2));     // number of sample points (more on wide screens)
  ctx.beginPath();
  for (i = 0; i <= n; i++) {
    u = i / n;
    y = h / 2 - fn(u, t) * gain * h * .17;       // center line minus the signal (canvas y points down)
    if (i === 0) ctx.moveTo(u * w, y); else ctx.lineTo(u * w, y);
  }
  ctx.strokeStyle = color; ctx.lineWidth = width;
  ctx.shadowColor = color; ctx.shadowBlur = 14;  // glow, like a CRT phosphor
  ctx.stroke();
  ctx.shadowBlur = 0;                            // reset so the glow doesn't leak into other drawing
}
```

### 4e. One frame (`draw`) and the animation loop (`frame`)

```js
function draw(t) {
  ctx.clearRect(0, 0, w, h);
  graticule();
  var gA = 0.12 + 0.88 * (1 - shown);   // Build amplitude: big when the fader is left
  var gB = 0.12 + 0.88 * shown;         // Play amplitude: big when the fader is right
  ctx.globalAlpha = .35 + .65 * (1 - shown); trace(sigA, AMBER, gA, 2.2, t);
  ctx.globalAlpha = .35 + .65 * shown;       trace(sigB, PINK,  gB, 2.2, t);
  // The thin light line is the actual "mix": both signals added together, like a DJ crossfade
  ctx.globalAlpha = .9;
  trace(function (u, tt) { return (sigA(u, tt) * gA + sigB(u, tt) * gB) * .55; }, '#eeeae2', 1, 1.4, t);
  ctx.globalAlpha = 1;
}

function frame(ms) {
  shown += (mix - shown) * 0.12;   // easing: move 12% closer to the fader each frame = smooth glide
  draw(ms / 1000);
  requestAnimationFrame(frame);    // ask the browser to call frame again before the next repaint (~60fps)
}
```

`mix` is where the fader actually is, and `shown` is what's being drawn. Because `shown` chases `mix` a little each frame, the waves glide smoothly instead of snapping when you drag the fader.

---

## 5. The crossfader

The fader is a normal HTML range slider, restyled to look like a DJ mixer's crossfader:

```html
<input id="xf" type="range" min="0" max="100" value="50"
       aria-label="Crossfader between Build and Play"
       aria-valuetext="Even mix of Build and Play">
```

**Styling.** Browsers style sliders differently, so the CSS first removes the default look with `appearance: none`, then styles the track and thumb separately for Chrome/Safari (`-webkit-`) and Firefox (`-moz-`):

```css
input[type=range] { -webkit-appearance: none; appearance: none; height: 44px; } /* 44px = easy to tap */

/* The track: a yellow-to-red gradient (Build to Play) */
input[type=range]::-webkit-slider-runnable-track {
  height: 6px; background: linear-gradient(90deg, var(--amber), var(--pink));
}

/* The thumb: a pale fader cap with a dark center line drawn as a tiny 2px gradient */
input[type=range]::-webkit-slider-thumb {
  width: 30px; height: 44px; margin-top: -19px;   /* negative margin centers it on the thin track */
  background-image: linear-gradient(#16191a, #16191a);
  background-size: 2px 22px; background-repeat: no-repeat; background-position: center;
  background-color: #dedad2;
}
```

**Connecting it to the page.** When you drag the fader, the script updates two CSS variables. The Build and Play columns use them as their opacity, so the side you fade away from dims:

```js
xf.addEventListener('input', function () {   // fires continuously while dragging
  mix = xf.value / 100;                      // 0 to 100 becomes 0 to 1
  applyMix();
});

function applyMix() {
  var root = document.documentElement.style;
  root.setProperty('--deckA', (0.7 + 0.3 * (1 - mix)).toFixed(2)); // Build: 100% down to 70% opacity
  root.setProperty('--deckB', (0.7 + 0.3 * mix).toFixed(2));       // Play: 70% up to 100% opacity
  xf.setAttribute('aria-valuetext', label(mix * 100));            // e.g. "Leaning Play" for screen readers
}
```

```css
.deck.a { opacity: var(--deckA); }
.deck.b { opacity: var(--deckB); }
.deck   { transition: opacity .25s ease; }   /* fades smoothly instead of jumping */
```

---

## 6. Build and Play decks

Two columns, like the two decks of a DJ setup. **Build** (yellow) lists code projects and **Play** (red) lists music links.

```css
/* CSS Grid: two equal columns ("1fr 1fr") with a 64px gap */
.decks { display: grid; grid-template-columns: 1fr 1fr; gap: 64px; }

.deck ul { list-style: none; border-top: 1px solid var(--grid); }  /* no bullets, ruled lines instead */
.deck li { padding: 18px 0; border-bottom: 1px solid var(--grid); }

/* Link titles get a colored underline on hover that matches their deck */
.deck li a.title { text-decoration: none; border-bottom: 2px solid transparent; }
.deck.a li a.title:hover { border-color: var(--amber); }
.deck.b li a.title:hover { border-color: var(--pink); }
```

Each item is one `<li>` with a title link and a short description:

```html
<li>
  <a class="title" href="https://github.com/zh3ka0140/spotify-genre-sorter">spotify-genre-sorter</a>
  <p>Sorts a Spotify library into niche genre playlists...</p>
</li>
```

The SoundCloud item links to `#listen`, so it scrolls down to the player on this page instead of leaving the site.

---

## 7. Latest tracks (SoundCloud player)

```html
<section class="listen wrap" id="listen" aria-labelledby="ls">
  <h2 id="ls">Latest tracks</h2>
  <div class="player">
    <iframe title="Zhrrt on SoundCloud" width="100%" height="300" loading="lazy"
      src="https://w.soundcloud.com/player/?url=https%3A//soundcloud.com/zhrrt&color=%23d4433c&auto_play=false&hide_related=true&show_comments=false&show_user=true&show_reposts=false&show_teaser=false&show_artwork=false&visual=false"></iframe>
  </div>
  <a class="sc-btn" href="https://soundcloud.com/zhrrt">Open Zhrrt on SoundCloud &rarr;</a>
</section>
```

**Updates automatically.** The player points at the *profile* URL (`soundcloud.com/zhrrt`), not a single track, so SoundCloud always lists the newest uploads first. Nothing on the site needs to change when a new track is posted.

**What each setting in the player URL does:**

| Setting | Value | What it does |
|---|---|---|
| `url` | `https%3A//soundcloud.com/zhrrt` | Whose tracks to show (`%3A` = `:`) |
| `color` | `%23d4433c` | Waveform and play-button color, the site's red (`%23` = `#`) |
| `auto_play` | `false` | Doesn't start playing by itself |
| `hide_related` | `true` | No other artists' tracks after yours finish |
| `show_comments` | `false` | Hides timed comments on the waveform |
| `show_reposts` | `false` | Only your own uploads, not reposts |
| `show_teaser` | `false` | Hides SoundCloud's promo banner |
| `show_artwork` | `false` | Hides cover art (see the dark-mode trick below) |
| `visual` | `false` | Compact player instead of the large banner-style one |

**`loading="lazy"`** means the browser doesn't load the player until you scroll near it, so the top of the page loads faster.

**Dark-mode trick.** SoundCloud's embed is always white and has no dark setting. Because it's an iframe from another site, CSS can't restyle what's inside it, but it *can* apply a filter to the whole iframe:

```css
.player iframe {
  filter: invert(.9)          /* flips white to near-black and black text to light; .9 keeps it slightly soft */
          hue-rotate(180deg)  /* inverting turns red into cyan; rotating the hue 180° turns it back to red */
          contrast(.95);      /* takes the harsh edge off */
}
```

Cover art would look like a photo negative with this filter, which is why `show_artwork=false` is set.

The "Open Zhrrt on SoundCloud" button is a link styled as a solid red block:

```css
.sc-btn { display: inline-block; padding: 12px 20px; background: var(--pink); color: #f1ede6;
          text-transform: uppercase; letter-spacing: .08em; border-radius: 2px; text-decoration: none; }
```

---

## 8. Book me and footer

The contact list uses **Flexbox** so each label (Email, Phone...) has a fixed 96px width and the values line up in a column:

```css
.contact li   { display: flex; gap: 24px; align-items: baseline; }
.contact span { width: 96px; flex: none; }     /* flex: none = never shrink or grow */
.contact a    { overflow-wrap: anywhere; }     /* long email addresses wrap instead of overflowing on phones */
```

Special link types open the right app:

```html
<a href="mailto:zheka0140@gmail.com">...</a>   <!-- opens the email app -->
<a href="tel:+19712839814">...</a>             <!-- on phones, starts a call -->
```

The footer is a wrapping row of links (`display: flex; flex-wrap: wrap`).

---

## 9. Film grain and vignette

Two overlays cover the whole page to give it a gritty, photographic look. They're made with the `::before` and `::after` pseudo-elements on `<body>`, so there's no extra HTML:

```css
body::before {                          /* vignette: darkens the edges like a camera lens */
  content: ""; position: fixed; inset: 0;
  pointer-events: none;                 /* clicks pass straight through to the page */
  background: radial-gradient(ellipse at 50% 30%, transparent 45%, rgba(4, 6, 7, .6) 100%);
}
body::after {                           /* film grain: random noise from an inline SVG filter */
  content: ""; position: fixed; inset: 0; pointer-events: none;
  opacity: .09; mix-blend-mode: overlay;
  background-image: url("data:image/svg+xml,...feTurbulence...");
  /* feTurbulence is an SVG filter that generates random noise, the same idea as Perlin noise */
}
```

---

## 10. Responsive design and accessibility

**Phones.** Below 760px wide, the two decks stack into one column:

```css
@media (max-width: 760px) {
  .decks { grid-template-columns: 1fr; gap: 44px; }
}
```

**Reduced motion.** If a visitor has "reduce motion" turned on in their phone or computer settings, the oscilloscope draws one still frame instead of animating, and the fade transitions are turned off:

```js
var reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
if (reduce) { draw(0.6); } else { requestAnimationFrame(frame); }
```

```css
@media (prefers-reduced-motion: reduce) { .deck { transition: none; } }
```

**Other accessibility details:**
- **Keyboard focus:** a red outline shows which link or control is selected when tabbing (`:focus-visible`).
- **Section labels:** each section is tied to its heading with `aria-labelledby`, so screen readers can announce and jump between sections.
- **Slider description:** the fader's `aria-valuetext` tells screen readers a readable position such as "Mostly Build".
- **Hidden decorations:** purely decorative elements (the hazard stripe, overlays) are hidden from screen readers.
- **Private script variables:** the JavaScript is wrapped in `(function () { ... })();`, an IIFE (immediately invoked function expression), so its variables don't clash with anything else on the page.

---

## 11. How to edit common things

| I want to... | Change this |
|---|---|
| Change a color | The matching variable in `:root` at the top of the `<style>` block. Also update `AMBER` / `PINK` in the script for the oscilloscope traces. |
| Feature one specific mix in the player | In the iframe `src`, replace `https%3A//soundcloud.com/zhrrt` with the track link, e.g. `https%3A//soundcloud.com/zhrrt/my-mix` |
| Make the player taller or shorter | The iframe's `height="300"` |
| Add a project or link | Copy an `<li>...</li>` block inside the Build or Play deck and edit its link and text |
| Change contact info | The `<ul class="contact">` list in the Book me section |

**Publishing:** commit the change to the `main` branch. GitHub Pages rebuilds the site automatically, usually within a minute or two.
