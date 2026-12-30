---
name: dot-wave-countdown
description: Build a hero section with a large live countdown (or clock, score, price, any short number) written in raised 3D dots on a slowly waving sheet of small rings, with three.js. Use when the user asks for a dot-matrix, bubble, LED-style or 3D countdown, a striking timer for a launch, exam, sale or event, or a hero whose background and number are one moving surface. Works in plain HTML, React and Next.js, on phones, without WebGL and with reduced motion.
---

# Dot Wave Countdown

A dark hero. Behind everything lies one sheet of thin rings that swells and shrinks in slow waves. On the right, some of those rings are filled in with raised white dots, and the filled ones spell the time. When a second passes, the old digit sinks away and the new one rises. The sheet lifts under the cursor.

It works because the number is not placed on a background: **the number is the background, filled in**. Protect that idea in every change you make.

## When to use it

- One short text that matters most on the page: a countdown, a clock, a score, a price. Up to 8 characters.
- Use it once per page, at the top. Keep everything below it calm.
- Do not use it for sentences, for several numbers side by side, or in a space narrower than about 280 px.

## Steps

1. **Settle three things:** what the number counts, what the visitor should do about it (one button), and the brand colour.
2. **Copy the module** `dot-wave-clock.js` below as it is. In TypeScript, add types; do not change the maths.
3. **Lay out the hero** as in the example: text on the left, clock on the right, one column on a phone with the clock below the button.
4. **Set the colours** (see Colours).
5. **Check it** against the checklist at the end. Look at a screenshot taken in the middle of a digit change, not only at a still one.

## How it is built

| Part      | What it is                                                                                                                                          |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Canvas    | Covers the whole hero, behind the content, `pointer-events: none`                                                                                   |
| Slot      | An empty box in the layout with the clock's proportions (84 / 27). It says where on the canvas the number stands, so CSS alone decides the position |
| Rings     | One `InstancedMesh`. A ring's size follows the wave. Under a dot it shrinks to nothing                                                              |
| Dots      | One `InstancedMesh` of short cylinders, 84 × 27, lit from the upper left                                                                            |
| Text      | Drawn with the page's own font on a hidden 2D canvas, then averaged into one value per dot. So every script and digit system works, not only 0 to 9 |
| Real text | The same time is always in the page as text. It is what screen readers get, and what shows before WebGL is ready or without it                      |

## `dot-wave-clock.js`

```js
import * as THREE from 'three';

const SAMPLE = 8; // pixels averaged into one dot, in each direction
const LEAVE_SECONDS = 0.12; // how long an old digit takes to go

/** How much of each dot the text covers, 0 to 1, row by row from the top. */
function coverage(text, fontFamily, columns, rows) {
  const canvas = document.createElement('canvas');
  canvas.width = columns * SAMPLE;
  canvas.height = rows * SAMPLE;
  const filled = new Float32Array(columns * rows);
  const pen = canvas.getContext('2d', { willReadFrequently: true });
  if (!pen || !text) return filled;
  const font = (size) => `700 ${size}px ${fontFamily}`;
  pen.font = font(100);
  // Every digit gets the same width, so the others stay in place when one changes.
  const isDigit = (char) => /\p{Nd}/u.test(char);
  const chars = [...text];
  const digit = Math.max(...chars.filter(isDigit).map((c) => pen.measureText(c).width), 56);
  const widths = chars.map((c) =>
    isDigit(c)
      ? digit * 1.06
      : Math.max(digit * 0.52, /[\p{L}]/u.test(c) ? pen.measureText(c).width * 1.06 : 0),
  );
  const total = widths.reduce((sum, width) => sum + width, 0);
  const scale = Math.min(canvas.width / total, (canvas.height * 1.25) / 100);
  pen.font = font(100 * scale);
  pen.textAlign = 'center';
  const box = pen.measureText(text);
  const base = (canvas.height + box.actualBoundingBoxAscent - box.actualBoundingBoxDescent) / 2;
  let x = (canvas.width - total * scale) / 2;
  chars.forEach((char, i) => {
    pen.fillText(char, x + (widths[i] * scale) / 2, base);
    x += widths[i] * scale;
  });
  const { data } = pen.getImageData(0, 0, canvas.width, canvas.height);
  for (let py = 0; py < canvas.height; py++) {
    for (let px = 0; px < canvas.width; px++) {
      const cell = Math.floor(py / SAMPLE) * columns + Math.floor(px / SAMPLE);
      filled[cell] += data[(py * canvas.width + px) * 4 + 3] / 255 / SAMPLE ** 2;
    }
  }
  return filled;
}

/**
 * canvas: covers the hero. slot: the element the number stands in, `columns / rows` in shape.
 * Returns null without WebGL. Otherwise { set(text, highlighted), dispose() }.
 */
export function createDotWaveClock(canvas, slot, options = {}) {
  const {
    columns = 84, // even
    rows = 27, // odd
    dotColor = '#ffffff',
    highlightColor = '#f5cf7a',
    ringColor = '#a9c0ff',
    ringOpacity = 0.42,
    shadeColor = '#9db4f0', // light on the sides of the dots
    tilt = { x: -0.24, y: -0.1 },
    onLost = () => {},
  } = options;

  let renderer;
  try {
    renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });
  } catch {
    return null;
  }
  const abort = new AbortController();
  const { signal } = abort;
  const still = matchMedia('(prefers-reduced-motion: reduce)');
  const scene = new THREE.Scene();
  // Without perspective, so that the side of every dot falls the same way across the whole number.
  const camera = new THREE.OrthographicCamera(-1, 1, 1, -1, 1, 2000);
  camera.position.z = 1000;
  const sheet = new THREE.Group();
  const sun = new THREE.DirectionalLight('#ffffff', 2.4);
  sun.position.set(-3, 5, 8);
  scene.add(sheet, sun, new THREE.AmbientLight(shadeColor, 1.5));

  const ringShape = new THREE.RingGeometry(0.36, 0.43, 28);
  const ringPaint = new THREE.MeshBasicMaterial({
    color: ringColor,
    transparent: true,
    opacity: ringOpacity,
    depthWrite: false,
  });
  let rings = null;
  let spots = [];

  const count = columns * rows;
  const dotShape = new THREE.CylinderGeometry(0.47, 0.47, 0.9, 24).rotateX(Math.PI / 2);
  const dotPaint = new THREE.MeshStandardMaterial({ color: dotColor, roughness: 0.55 });
  const dots = new THREE.InstancedMesh(dotShape, dotPaint, count);
  dots.frustumCulled = false;
  sheet.add(dots);

  const plain = new THREE.Color(dotColor);
  const highlight = new THREE.Color(highlightColor);
  const fontFamily = getComputedStyle(slot).fontFamily;
  const target = { fill: new Float32Array(count), color: plain };
  const fill = new Float32Array(count);
  const pointer = { x: 0, y: 0, strength: 0, wanted: 0 };
  const matrix = new THREE.Matrix4();
  let shown = '';
  let time = 0;
  let last = 0;
  let changed = 0;
  let frame = 0;
  let visible = true;
  let lost = false;
  let cellSize = 10;
  let centre = { x: 0, y: 0 };

  const height = (x, y) => {
    const wave =
      Math.sin(Math.hypot(x + 14, y - 26) * 0.2 - time * 0.85) +
      0.5 * Math.sin(x * 0.11 + time * 0.5);
    const away = (x - pointer.x) ** 2 + (y - pointer.y) ** 2;
    return { wave, lift: pointer.strength * Math.exp(-away / 26) };
  };

  function draw(seconds) {
    const ease = (speed) => (still.matches ? 1 : 1 - Math.exp(-seconds * speed));
    pointer.strength += (pointer.wanted - pointer.strength) * ease(5);
    dotPaint.color.lerp(target.color, ease(4));
    sheet.rotation.set(
      tilt.x + (pointer.strength * pointer.y) / 420,
      tilt.y + (pointer.strength * pointer.x) / 520,
      0,
    );
    spots.forEach(({ x, y, cell }, i) => {
      const { wave, lift } = height(x, y);
      const mark = cell < 0 ? 0 : fill[cell];
      const size = Math.max(0, 0.62 + 0.27 * wave + 0.4 * lift) * (1 - mark);
      matrix.makeScale(size, size, 1).setPosition(x, y, wave * 0.7 + lift * 3);
      rings.setMatrixAt(i, matrix);
    });
    if (rings) rings.instanceMatrix.needsUpdate = true;
    const [enter, leave] = [ease(14), ease(30)];
    for (let cell = 0; cell < count; cell++) {
      const column = cell % columns;
      // The first number is written from left to right.
      const wanted = still.matches || time > (1.2 * column) / columns ? target.fill[cell] : 0;
      // A new digit waits until the old one is gone, so the two are never seen together.
      if (wanted < fill[cell]) fill[cell] += (wanted - fill[cell]) * leave;
      else if (still.matches || time - changed > LEAVE_SECONDS) {
        fill[cell] += (wanted - fill[cell]) * enter;
      }
      const x = column - (columns - 1) / 2;
      const y = (rows - 1) / 2 - Math.floor(cell / columns);
      const { wave, lift } = height(x, y);
      const size = fill[cell] < 0.03 ? 0 : fill[cell];
      matrix
        .makeScale(size, size, size)
        .setPosition(x, y, wave * 0.7 + lift * 3 + 0.9 * fill[cell]);
      dots.setMatrixAt(cell, matrix);
    }
    dots.instanceMatrix.needsUpdate = true;
    renderer.render(scene, camera);
  }

  function loop(now) {
    frame = 0;
    if (!visible || document.hidden || lost || still.matches) return;
    const seconds = last ? Math.min((now - last) / 1000, 0.05) : 0.016;
    last = now;
    time += seconds;
    draw(seconds);
    frame = requestAnimationFrame(loop);
  }
  function wake() {
    if (lost) return;
    if (still.matches) draw(1);
    else if (!frame) {
      last = 0;
      frame = requestAnimationFrame(loop);
    }
  }

  function fit() {
    const view = canvas.getBoundingClientRect();
    const place = slot.getBoundingClientRect();
    if (!view.width || !view.height || !place.width || lost) return;
    cellSize = place.width / columns;
    centre = {
      x: place.left + place.width / 2 - view.left,
      y: place.top + place.height / 2 - view.top,
    };
    renderer.setPixelRatio(Math.min(devicePixelRatio || 1, 2));
    renderer.setSize(view.width, view.height, false);
    const wide = view.width / cellSize;
    const tall = view.height / cellSize;
    camera.left = -wide / 2;
    camera.right = wide / 2;
    camera.top = tall / 2;
    camera.bottom = -tall / 2;
    camera.updateProjectionMatrix();
    sheet.position.set(centre.x / cellSize - wide / 2, tall / 2 - centre.y / cellSize, 0);

    // The rings cover the whole canvas, with a margin for the tilt.
    const edge = (length) => Math.ceil(Math.max(0, length) * 1.3) + 4;
    const [left, right] = [edge(centre.x / cellSize), edge(wide - centre.x / cellSize)];
    const [above, below] = [edge(centre.y / cellSize), edge(tall - centre.y / cellSize)];
    spots = [];
    for (let row = -above; row < below; row++) {
      for (let column = -left; column < right; column++) {
        // `rows` is odd: the middle row lies on the centre, like that of the dots.
        const c = column + columns / 2;
        const r = row + (rows - 1) / 2;
        const inside = c >= 0 && c < columns && r >= 0 && r < rows;
        spots.push({ x: column + 0.5, y: -row, cell: inside ? r * columns + c : -1 });
      }
    }
    if (rings) {
      sheet.remove(rings);
      rings.dispose();
    }
    rings = new THREE.InstancedMesh(ringShape, ringPaint, spots.length);
    rings.frustumCulled = false;
    sheet.add(rings);
    draw(0);
  }

  // The positioned hero around the canvas: the sheet follows the cursor over all of it.
  const area = canvas.offsetParent ?? canvas.parentElement ?? canvas;
  area.addEventListener(
    'pointermove',
    (event) => {
      if (event.pointerType === 'touch') return;
      const view = canvas.getBoundingClientRect();
      pointer.x = (event.clientX - view.left - centre.x) / cellSize;
      pointer.y = -(event.clientY - view.top - centre.y) / cellSize;
      pointer.wanted = 1;
    },
    { signal, passive: true },
  );
  area.addEventListener('pointerleave', () => (pointer.wanted = 0), { signal });
  document.addEventListener('visibilitychange', wake, { signal });
  still.addEventListener('change', wake, { signal });
  canvas.addEventListener(
    'webglcontextlost',
    (event) => {
      event.preventDefault();
      lost = true;
      onLost();
    },
    { signal },
  );
  const sizes = new ResizeObserver(fit);
  sizes.observe(canvas);
  sizes.observe(slot);
  const views = new IntersectionObserver(([entry]) => {
    visible = entry.isIntersecting;
    if (visible) wake();
  });
  views.observe(canvas);
  fit();
  wake();

  return {
    /** Shows this text. `highlighted` is for something that runs right now. */
    set(text, highlighted = false) {
      target.color = highlighted ? highlight : plain;
      if (text !== shown) {
        shown = text;
        changed = time;
        // The radius grows with the root of the covered area; thin edges are left out.
        target.fill = coverage(text, fontFamily, columns, rows).map((part) =>
          part < 0.2 ? 0 : Math.sqrt(part),
        );
      }
      if (still.matches && !lost) draw(1);
    },
    dispose() {
      lost = true;
      abort.abort();
      cancelAnimationFrame(frame);
      sizes.disconnect();
      views.disconnect();
      rings?.dispose();
      dots.dispose();
      [ringShape, dotShape, ringPaint, dotPaint].forEach((part) => part.dispose());
      renderer.dispose();
    },
  };
}
```

## `index.html`: a complete example

Serve the folder (`python3 -m http.server 8000`); modules do not load from a double-clicked file. Replace the words, the link and the date.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Next event</title>
    <style>
      * {
        box-sizing: border-box;
        margin: 0;
      }
      body {
        background: #0b2259;
        color: #f4f7fe;
        font:
          18px/1.5 system-ui,
          sans-serif;
      }
      .hero {
        position: relative;
        isolation: isolate;
        overflow: hidden;
        background: #0b2259;
      }
      .hero::before {
        content: '';
        position: absolute;
        inset: 0;
        z-index: -2;
        background: radial-gradient(80% 120% at 78% 60%, #0e3386, transparent 75%);
      }
      .hero canvas {
        position: absolute;
        inset: 0;
        z-index: -1;
        width: 100%;
        height: 100%;
        pointer-events: none;
        opacity: 0;
        transition: opacity 0.7s;
      }
      .ready canvas {
        opacity: 1;
      }
      .grid {
        display: grid;
        gap: 2rem;
        padding: 2.5rem clamp(1rem, 5vw, 6rem) 5rem;
      }
      .grid > * {
        min-width: 0;
      }
      h1 {
        font-size: clamp(2rem, 5vw, 4.5rem);
        line-height: 1.1;
        text-wrap: balance;
      }
      .kicker {
        color: #f5cf7a;
        font-weight: 600;
        margin-bottom: 0.5rem;
      }
      .button {
        display: inline-block;
        margin-top: 1.75rem;
        padding: 0.9rem 1.75rem;
        border-radius: 10px;
        background: #fff;
        color: #0b2259;
        font-weight: 700;
        text-decoration: none;
      }
      .button:focus-visible {
        outline: 3px solid #f5cf7a;
        outline-offset: 3px;
      }
      .label {
        text-align: center;
        color: #cbd6f0;
        font-weight: 600;
      }
      .units {
        text-align: center;
        color: #aebde0;
        font-size: 1rem;
      }
      .slot {
        aspect-ratio: 84 / 27;
        width: 100%;
        display: grid;
        place-items: center;
      }
      .time {
        font-size: clamp(3rem, 15vw, 6rem);
        font-weight: 700;
        font-variant-numeric: tabular-nums;
      }
      .ready .time {
        opacity: 0;
      } /* still there for screen readers */
      @media (min-width: 64rem) {
        .grid {
          grid-template-columns: 1fr 1.1fr;
          align-items: center;
          min-height: 33rem;
        }
        /* The rings fade out behind the text. */
        .hero canvas {
          mask-image: linear-gradient(90deg, transparent 12%, #000 52%);
        }
      }
    </style>
    <script type="importmap">
      { "imports": { "three": "https://cdn.jsdelivr.net/npm/three@0.188.0/build/three.module.js" } }
    </script>
  </head>
  <body>
    <section class="hero" id="hero">
      <canvas id="sheet" aria-hidden="true"></canvas>
      <div class="grid">
        <div>
          <p class="kicker">Live event</p>
          <h1>The name of what is coming</h1>
          <a class="button" href="#details">See the details</a>
        </div>
        <div>
          <p class="label" id="label">Starts in</p>
          <div class="slot" id="slot">
            <p class="time" id="time" role="timer" aria-labelledby="label time"></p>
          </div>
          <p class="units" id="units"></p>
        </div>
      </div>
    </section>
    <script type="module">
      const target = Date.now() + 3 * 3600_000; // e.g. Date.parse('2030-01-01T09:00:00Z')

      const two = (n) => String(n).padStart(2, '0');
      function countdown(ms) {
        const s = Math.max(0, Math.ceil(ms / 1000));
        const [h, m] = [Math.floor(s / 3600), Math.floor(s / 60) % 60];
        // From a day on hours and minutes only: more digits would make the number small.
        if (h >= 24) return [`${two(h)}:${two(m)}`, 'hours : minutes'];
        if (h > 0) return [`${two(h)}:${two(m)}:${two(s % 60)}`, 'hours : minutes : seconds'];
        return [`${two(m)}:${two(s % 60)}`, 'minutes : seconds'];
      }

      const $ = (id) => document.getElementById(id);
      let clock = null;
      function tick() {
        const [text, units] = countdown(target - Date.now());
        if ($('time').textContent !== text) $('time').textContent = text;
        $('units').textContent = units;
        clock?.set(text);
      }
      tick();
      setInterval(tick, 250);

      // Loaded after the page itself, so the words and the button never wait for it.
      Promise.all([import('./dot-wave-clock.js'), document.fonts.ready])
        .then(([{ createDotWaveClock }]) => {
          clock = createDotWaveClock($('sheet'), $('slot'), {
            onLost: () => $('hero').classList.remove('ready'),
          });
          if (!clock) return;
          $('hero').classList.add('ready');
          tick();
        })
        .catch(() => {}); // the plain text stays
    </script>
  </body>
</html>
```

## `DotWaveCountdown.jsx`: for React and Next.js

`npm install three`. Put it anywhere inside a hero with `position: relative; isolation: isolate; overflow: hidden`. The canvas fills that hero, so no element between the two may be positioned, transformed or have a filter.

```jsx
'use client';

import { useEffect, useRef, useState } from 'react';

export function DotWaveCountdown({ text, label, highlighted = false }) {
  const canvas = useRef(null);
  const slot = useRef(null);
  const [clock, setClock] = useState(null);

  useEffect(() => {
    let stopped = false;
    let created = null;
    Promise.all([import('./dot-wave-clock.js'), document.fonts.ready])
      .then(([{ createDotWaveClock }]) => {
        if (stopped) return;
        created = createDotWaveClock(canvas.current, slot.current, {
          onLost: () => setClock(null),
        });
        setClock(created);
      })
      .catch(() => {});
    return () => {
      stopped = true;
      created?.dispose();
    };
  }, []);

  useEffect(() => clock?.set(text, highlighted), [clock, text, highlighted]);

  return (
    <>
      <canvas
        ref={canvas}
        aria-hidden
        style={{
          position: 'absolute',
          inset: 0,
          zIndex: -1,
          width: '100%',
          height: '100%',
          pointerEvents: 'none',
          opacity: clock ? 1 : 0,
          transition: 'opacity 0.7s',
        }}
      />
      <div ref={slot} style={{ aspectRatio: '84 / 27', display: 'grid', placeItems: 'center' }}>
        <p
          role="timer"
          aria-label={`${label} ${text}`}
          style={{ fontSize: 'clamp(3rem, 15vw, 6rem)', fontWeight: 700, opacity: clock ? 0 : 1 }}
        >
          {text}
        </p>
      </div>
    </>
  );
}
```

## Colours

- Background: one deep colour with a brighter pool of the same hue behind the number. Never grey or pure black.
- `dotColor`: white or nearly white. The number needs the strongest contrast on the page.
- `ringColor`: a light tint of the background hue at 35 to 45 % opacity. The rings must stay quieter than any text.
- `shadeColor`: a light tint of the same hue. It colours the sides of the dots; with grey they look dirty.
- `highlightColor`: the complement of the background (gold on blue). Use it only when something is happening right now.

## What to change, and what not

| Want                       | Change                                                                                   |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| Finer or coarser dots      | `columns` and `rows`, plus the slot's `aspect-ratio`. Keep `columns` even and `rows` odd |
| A calmer or livelier sheet | The two `time *` factors in `height` (0.85 and 0.5)                                      |
| Stronger 3D                | `tilt`, up to about -0.35 on x. More, and the outer digits leave the slot                |
| Another font               | The CSS font of the slot. Sturdy bold fonts read best; thin ones break up                |

## Mistakes that cost time

1. **Other digits seem to appear as shadows behind the number.** The rings and the dots are not on the same grid. With an odd number of rows, `row + rows / 2` is a half, and `r * columns + c` then points half a width further along. Use `(rows - 1) / 2` and whole rows.
2. **Digits on one side show thick sides, on the other none.** That is a perspective camera centred on the hero while the number stands to the right. Use the orthographic camera.
3. **Two digits overlap at every change.** The new one must wait until the old one is gone (`LEAVE_SECONDS`).
4. **The number jumps sideways every second.** Digits need one shared width; do not draw the text as a single string.
5. **A month away makes the number tiny.** Drop the seconds from 24 hours on, and always name the units under the number: `72:15` alone can be read as minutes.
6. **The wrong font in the dots.** Wait for `document.fonts.ready` before creating the clock.
7. **The time is off.** If the event is run by a server, count from the server's time, not from the visitor's clock.

## Checklist

- [ ] Screenshots at 1440 × 800 and 390 × 844: the number is whole and nothing scrolls sideways.
- [ ] Several screenshots within one second: never two digits on top of each other.
- [ ] Zoomed in: rings are missing only under the dots.
- [ ] With reduced motion, the time still changes, without waves.
- [ ] With WebGL off, the time shows as plain text.
- [ ] The headline and button are there before the canvas is.
- [ ] Tried on an inexpensive phone. If it is slow, lower the pixel ratio limit from 2 to 1.5 first.
