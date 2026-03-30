# SKILL.md — Building with Pretext + Three.js in 2026

A practical guide for building production-grade interfaces and experimental interactive typography with **Pretext** and **Three.js**.

This guide assumes you want one of these outcomes:

1. **Fast, accurate multiline text layout** without DOM reflow.
2. **3D or pseudo-3D presentation** of that text in a browser.
3. **Interactive typography**: swarm, physics, destruction, billboards, panels, tunnels, games, or head-coupled scenes.
4. A build that can still ship as a real landing page, docs surface, dashboard, or branded interactive site.

---

## 1. What each tool is for

### Pretext
Pretext is a **JS/TS multiline text measurement and layout engine**. It avoids DOM reads like `getBoundingClientRect()` and `offsetHeight`, and instead measures text once and then computes layout from cached widths. It supports mixed bidi text, emoji, and common browser text behavior. Use it when you need exact line wrapping and height **without** paying DOM layout costs.

Best at:
- measuring paragraph height for dynamic UI
- computing line breaks for canvas / SVG / WebGL text rendering
- routing text around variable widths or obstacles
- interactive text systems where you need stable “home positions” for letters/lines

Not a full renderer:
- it does **not** draw the final text for you
- it does **not** replace box layout or scene graph logic
- it does **not** eliminate the need for accessibility fallbacks

### Three.js
Three.js is the **rendering and scene orchestration layer**. Use it when text must behave like a visual object: planes, sprites, particles, panels, cards, instanced glyphs, or camera-facing labels.

Best at:
- scene graph and cameras
- billboards and text panels
- instancing / batching for many glyph objects
- postprocessing, perspective tricks, shaders, and hybrid 2D/3D compositions
- WebGL today, optional WebGPU path when you actually need TSL / compute

### The right mental model
Use **Pretext for text intelligence** and **Three.js for visual embodiment**.

Pretext decides:
- where lines break
- how tall the block is
- what each line/glyph’s logical home position should be

Three.js decides:
- how that text appears in space
- how it reacts to camera, physics, cursor, hover, lighting, and motion

---

## 2. Current ecosystem snapshot (March 2026)

### Pretext
- Install: `npm install @chenglou/pretext`
- Primary APIs:
  - `prepare()` + `layout()` for height / line count
  - `prepareWithSegments()` + `layoutWithLines()` for explicit line layout
  - `layoutNextLine()` for routing text one line at a time
- Rendering targets supported by the workflow: DOM, Canvas, SVG, WebGL, and eventually server-side.

### Three.js
- Current homepage release shown by official site: **r183**.
- Use **WebGLRenderer** for maximum compatibility and maturity.
- Use **WebGPURenderer** only when you specifically need:
  - TSL / node materials
  - compute shaders
  - advanced WebGPU-only pipelines
- `WebGPURenderer` can fall back to a WebGL 2 backend when WebGPU is unavailable.

### React stack
If you are using React:
- `@react-three/fiber` is still the cleanest React integration for Three.js.
- The current README says **r3f v9 pairs with React 19**.
- The releases page also shows active **v10** work and experimental features.

Recommendation:
- **Vanilla Three.js** for standalone landing pages, microsites, demos, and one-file prototypes.
- **R3F** for app-scale scenes, reusable scene components, and complex stateful UI.

---

## 3. Official docs and high-value references

### Pretext
- Repo / README: https://github.com/chenglou/pretext
- Live demos hub: https://chenglou.me/pretext/
- Variable typographic ASCII demo: https://chenglou.me/pretext/variable-typographic-ascii/

### Three.js
- Docs: https://threejs.org/docs/
- Manual: https://threejs.org/manual/
- Examples: https://threejs.org/examples/
- WebGPURenderer docs: https://threejs.org/docs/pages/WebGPURenderer.html
- InstancedMesh docs: https://threejs.org/docs/pages/InstancedMesh.html
- BatchedMesh docs: https://threejs.org/docs/pages/BatchedMesh.html
- CanvasTexture docs: https://threejs.org/docs/pages/CanvasTexture.html
- Billboards / Sprite manual: https://threejs.org/manual/en/billboards.html

### React helpers
- React Three Fiber: https://github.com/pmndrs/react-three-fiber
- Drei helpers: https://drei.docs.pmnd.rs/

### Relevant pattern repo
- Off-axis / head-coupled perspective demo: https://github.com/icurtis1/off-axis-sneaker

---

## 4. What modern use cases actually make sense

The 2026 trap is building something flashy that ships badly. Use the right pattern for the job.

### A. DOM-first, Pretext-assisted UI
**Best for:** dashboards, cards, editorial layout, docs, product UI, responsive text systems.

Pattern:
- Pretext computes height / lines.
- DOM renders the text.
- Three.js is optional and only used for hero moments, badges, or spatial layers.

Why choose it:
- best accessibility
- easiest SEO
- least fragile
- easiest to ship in production

Examples of what this unlocks:
- exact accordion heights
- obstacle-aware headlines
- rich text blocks with stable line breaks
- no reflow guessing for virtualization or anchored scroll preservation

### B. Canvas / SVG-first typography system
**Best for:** custom text treatments, diagrams, games, particle systems, high-frequency animation.

Pattern:
- Pretext computes line breaks and positions.
- Canvas or SVG draws the text.
- Physics or particles move letters relative to their home positions.

Why choose it:
- much cheaper than live DOM reads in hot loops
- easiest path to “text as simulation”
- clean for ASCII / typographic experiments

### C. Three.js text panels and camera-facing labels
**Best for:** scene labels, spatial UI, branded 3D landing pages, head-coupled typography.

Pattern:
- Pretext computes lines.
- You draw lines onto a canvas.
- Turn the canvas into a `CanvasTexture`.
- Present it as a plane or `Sprite` in Three.js.

Why choose it:
- easiest production-safe bridge between accurate text layout and 3D space
- works well for hero overlays, cards, section labels, HUD, labels, info panels

### D. Glyph-level 3D / swarm / destruction
**Best for:** hero art, typography games, swarm titles, “breaker” sections, reactive logos.

Pattern:
- Pretext computes line/glyph home positions.
- Each glyph becomes an object or particle body.
- Three.js handles motion, camera, lighting, and composition.

Why choose it:
- strongest visual payoff
- excellent for memorable hero interactions
- hardest to keep readable and performant

### E. Head-coupled / off-axis spatial text
**Best for:** experimental immersive product pages, installations, XR-adjacent experiences.

Pattern:
- Pretext lays out text panels.
- Three.js places them in space.
- Face tracking updates the camera.

Why choose it:
- creates a “window into 3D space” effect
- feels premium and novel
- should remain optional, never mandatory, for a production landing page

---

## 5. What the official Pretext demos are really telling you

The official demos are not random toys. They point to concrete design patterns:

- **Accordion** → Pretext is good for DOM UI where you need exact text height.
- **Bubbles** → multiline “shrink wrap” and tighter text containers.
- **Dynamic Layout / Editorial Engine** → route text through changing widths, obstacles, and columns.
- **Variable Typographic ASCII** → use measured glyph widths, not fake monospace assumptions, for typographic image fields.
- **Justification Comparison** → text layout quality is a product feature, not just a rendering detail.
- **Rich Text** → inline chips, links, code spans, and wrapped rich content can remain layout-coherent.

Design takeaway:
**Pretext is not just for “measuring paragraphs.” It is a layout primitive for custom UI systems.**

---

## 6. Choosing a rendering architecture

## Option 1 — Best default: DOM + Three.js overlay
Use when the page must still be a page.

Architecture:
- DOM for body copy, links, buttons, SEO, accessibility
- Pretext for measurement and line control where needed
- Three.js only for hero, labels, reactive overlays, particles

Pros:
- easiest production path
- best UX resilience
- easiest mobile fallback

Cons:
- strongest effects limited to overlay zones

Recommended for:
- branded landing pages
- startup / token / product sites
- docs homepages with one “wow” moment

## Option 2 — CanvasTexture panels in Three.js
Use when text needs spatial presence but still behaves like blocks.

Architecture:
- Pretext computes line layout
- offscreen canvas draws the text block
- `CanvasTexture` feeds planes or sprites

Pros:
- simple and robust
- easy to animate in 3D
- fast enough for many panels if textures are reused carefully

Cons:
- per-frame texture updates can get expensive
- text selection / copy is gone unless you duplicate DOM text elsewhere

Recommended for:
- HUDs
- scene labels
- hero taglines
- project cards in 3D

## Option 3 — Glyph objects with InstancedMesh
Use when many glyphs share the same geometry/material.

Architecture:
- build a glyph atlas or small set of shared quad geometry
- map glyph UVs into a single texture atlas
- store per-glyph transforms/colors via instancing

Pros:
- best for thousands of moving glyph objects
- fewer draw calls
- strong fit for swarms and destruction

Cons:
- more setup
- texture atlas management required
- per-glyph interaction logic gets more complex

Recommended for:
- swarm logos
- letter particles
- “text breaks apart” hero effects

## Option 4 — Mixed geometries with BatchedMesh
Use when objects do not share the same geometry but do share material.

Pros:
- fewer draw calls than many separate meshes
- good when your scene mixes many simple shapes

Cons:
- less direct than instancing for pure glyph systems

Recommended for:
- decorative mixed scenes around typography
- UI modules that are not purely glyph quads

## Option 5 — WebGPU / compute-heavy systems
Use only when you truly need it.

Pros:
- compute shaders
- advanced node materials / TSL
- very large particle fields and GPU simulation potential

Cons:
- extra complexity
- not always worth it for a landing page
- still requires fallback thinking

Recommended for:
- very large GPU typography simulations
- fluid / particle systems that exceed comfortable CPU budgets
- research-grade or showcase work

---

## 7. Recommended production flows

## Flow A — Production landing page with one hero interaction
Use this unless you know you need something else.

Stack:
- HTML/CSS/JS or Next.js
- Pretext for line measurement and selective layout control
- Three.js for the hero and maybe one mini-game section

Implementation:
1. Keep main content in DOM.
2. Use Pretext for hero title layout and any fancy side rails / labels.
3. Render hero text to canvas textures or glyph instances.
4. Add one signature interaction: swarm, fracture, stitch-back, hover shear.
5. Keep CTA and token/project information readable and clickable in DOM.
6. Add reduced-motion and no-WebGL fallback.

Why it works:
- gives you spectacle without sacrificing the rest of the site

## Flow B — Typographic playground / game
Stack:
- Vite + TypeScript
- Pretext + Canvas 2D or Three.js

Implementation:
1. Measure text once with `prepareWithSegments()`.
2. Build home positions for glyphs or lines.
3. Simulate velocity, rotation, spring-to-home, and optional fire/destruction state.
4. Use a main loop with no DOM reads in the hot path.
5. Re-run measurement only on resize, content change, or font change.

Why it works:
- cleanest path to dragon / breaker / swarm / ASCII experiments

## Flow C — Spatial text panels / head-coupled scene
Stack:
- Three.js or R3F
- Pretext
- optional MediaPipe face tracking

Implementation:
1. Layout text blocks with Pretext.
2. Draw to canvas textures.
3. Map textures to planes or sprites in 3D.
4. If head-coupled, update camera from tracked landmarks.
5. Keep a normal non-tracked fallback camera.

Why it works:
- strong immersive effect without needing per-glyph 3D everywhere

---

## 8. Core Pretext APIs you will actually use

## `prepare(text, font, options?)`
Use when you need:
- one-time text analysis and measurement
- later repeated `layout()` calls at different widths

```ts
import { prepare, layout } from '@chenglou/pretext'

const prepared = prepare('Hello world', '16px Inter')
const { height, lineCount } = layout(prepared, 320, 22)
```

## `prepareWithSegments(text, font, options?)`
Use when you need explicit lines, ranges, or routing.

```ts
import { prepareWithSegments, layoutWithLines } from '@chenglou/pretext'

const prepared = prepareWithSegments('Hello world', '18px Inter')
const { lines } = layoutWithLines(prepared, 320, 26)
```

## `layoutNextLine(...)`
Use when width changes from line to line.

Ideal for:
- text around images
- obstacle-aware titles
- custom editorial flow

## `walkLineRanges(...)`
Use when you want widths and cursors without reconstructing strings.

Useful for:
- shrink-wrap cards
- glyph position extraction
- custom drawing passes

## Options and caveats
- use `{ whiteSpace: 'pre-wrap' }` when textarea-like behavior matters
- avoid `system-ui` for layout accuracy on macOS; use a named font
- sync the `font` string with your real CSS font shorthand
- sync `lineHeight` with your actual visual line-height

---

## 9. Practical Three.js patterns for text

## Pattern A — CanvasTexture paragraph panel
Use for:
- section labels
- info cards
- camera-facing annotations

Pseudo-flow:
1. Use Pretext to compute lines.
2. Draw each line onto an offscreen canvas.
3. Create a `CanvasTexture`.
4. Place texture on a `PlaneGeometry` or `Sprite`.

```ts
const texture = new THREE.CanvasTexture(canvas)
const material = new THREE.SpriteMaterial({ map: texture, transparent: true })
const sprite = new THREE.Sprite(material)
scene.add(sprite)
```

When to prefer `Sprite`:
- label should always face camera

When to prefer plane mesh:
- label should exist in stable world orientation
- you want perspective distortion or custom shaders

## Pattern B — Glyph quads + InstancedMesh
Use for:
- swarms
- fracture effects
- reactive titles
- destruction and stitch-back

Data model per glyph:
- char / atlas index
- home position
- current position
- velocity
- rotation
- scale
- burn / highlight / health state

Simulation loop:
- attractor forces
- spring-to-home
- damping
- collision or neighborhood separation
- optional click shockwave or flame cone

## Pattern C — Text tunnel / cards / facades
Use for:
- branded background depth
- “3D text cards” without per-glyph cost

Build panels as canvas textures, then place them in z-depth layers.
You get 80% of the visual payoff of 3D typography with much less complexity.

---

## 10. Modern interaction recipes

## Recipe 1 — Swarm title
Goal:
A wordmark that starts readable, drifts toward cursor, tears open under force, and reforms.

Implementation:
- Pretext computes line/glyph home positions
- each glyph has current position + velocity
- apply:
  - cursor attract / repel
  - spring-to-home
  - light noise / curl
  - click shockwave
- render as instanced quads or canvas glyphs

Key production rule:
Always give the system a readable resting state.

## Recipe 2 — Breaker section
Goal:
A mini-game where text bricks break into letter shards.

Implementation:
- Pretext lays out each brick’s text exactly
- each brick can either:
  - be a single panel until hit, then explode into glyph bodies
  - or always be per-glyph bodies grouped under a brick bound

Recommended hybrid:
- render stable bricks as panels for speed
- spawn glyph shards only on impact

## Recipe 3 — Side rails / matrix rails
Goal:
Ambient side columns of living ASCII / token / brand language.

Implementation:
- use Pretext to wrap measured lines into a narrow column width
- animate vertical offset, glow, and occasional character swaps
- keep as canvas panels or DOM with shader overlay

This is usually a **panel problem**, not a glyph-instancing problem.

## Recipe 4 — Head-coupled panels
Goal:
Text panels feel physically behind the screen.

Implementation:
- Pretext → canvas textures → planes in scene
- camera updated from head pose
- add calibration + smoothing
- keep optional toggle and fallback

---

## 11. Performance rules that matter

1. **Measure once, animate many times.**
   Pretext should run on content/font/width changes, not every frame.

2. **Keep DOM out of hot loops.**
   Do not combine per-frame physics with live DOM measurement.

3. **Choose the right granularity.**
   - paragraph panel → cheapest
   - line objects → moderate
   - glyph objects → expensive

4. **Do not update textures every frame unless necessary.**
   Static text can live on static textures.

5. **Use instancing when many glyphs share the same geometry/material.**

6. **Use batching when materials are shared but geometries differ.**

7. **Pause expensive loops when hidden or offscreen.**

8. **Build a reduced-motion mode from day one.**

9. **Duplicate critical content in real DOM if it must remain selectable, searchable, or accessible.**

10. **For landing pages, isolate the expensive system to the hero and one game/interlude.**

---

## 12. Accessibility and resilience

Never let the cool layer become the only layer.

For production pages:
- keep core CTA text in DOM
- keep a no-WebGL fallback
- keep keyboard navigation intact
- respect `prefers-reduced-motion`
- allow the hero effect to quiet down automatically on slow devices
- avoid webcam permissions unless the effect is central and optional

Practical rule:
If the page must convert, **the spectacle is a layer, not the foundation**.

---

## 13. Common mistakes

### Mistake 1
Using Pretext as if it were a font renderer.

Fix:
Use it to compute layout; use canvas / SVG / Three.js to render.

### Mistake 2
Making every paragraph a live 3D glyph field.

Fix:
Reserve glyph-level simulation for hero moments and games.

### Mistake 3
Recomputing layout every frame.

Fix:
Cache prepared text and only re-layout on width/content/font changes.

### Mistake 4
Choosing WebGPU too early.

Fix:
Start with WebGLRenderer unless you clearly need compute / TSL.

### Mistake 5
Forgetting that readability is part of the design.

Fix:
Every effect should settle into a clean readable state.

### Mistake 6
Using `system-ui` and expecting perfect metric parity on macOS.

Fix:
Use a named font.

---

## 14. Build blueprints

## Blueprint A — Standalone HTML hero prototype
Good for:
- one-file experiments
- token landing hero
- fast iteration

Stack:
- `index.html`
- inline CSS/JS
- `three.min.js` or ESM import
- Pretext via npm build step or bundler

Structure:
- DOM shell for content
- fixed hero canvas
- JS creates Three.js scene
- Pretext computes title lines / positions
- scene animates title glyphs

## Blueprint B — Vite + TypeScript experimental app
Good for:
- playgrounds
- typographic games
- internal R&D

Recommended folders:

```text
src/
  pretext/
    layout.ts
    glyphs.ts
  scene/
    renderer.ts
    camera.ts
    hero.ts
    breaker.ts
  systems/
    physics.ts
    interactions.ts
    particles.ts
  ui/
    controls.ts
  main.ts
```

## Blueprint C — React / R3F production site
Good for:
- componentized product site
- CMS-fed content with one or two 3D zones

Recommended split:
- `HeroScene.tsx`
- `TextPanel.tsx`
- `GlyphField.tsx`
- `usePretextLayout.ts`
- DOM sections for everything critical

---

## 15. Implementation checklist

### Before coding
- choose renderer strategy: DOM hybrid, panel textures, or glyph field
- choose fallback strategy
- lock fonts early
- define whether text must be selectable / SEO-visible

### During layout
- cache `prepare()` / `prepareWithSegments()` results
- keep font strings exact
- keep line-height exact
- re-layout only on meaningful changes

### During rendering
- separate layout data from render data
- keep simulation state minimal
- use instancing or batching for large counts
- reuse textures and materials

### Before ship
- test reduced motion
- test mobile layout
- test resize reflow
- test hidden-tab pause
- test readability at rest
- test no-WebGL fallback

---

## 16. What I would recommend by project type

### Marketing / landing page
Use:
- DOM-first page
- Pretext-powered hero typography
- Three.js only in hero + one interlude
- CanvasTexture panels or limited glyph field

### Experimental art / viral demo
Use:
- Vite + TS
- Pretext + canvas or Three.js glyph system
- full simulation loop
- less concern for SEO, more concern for pacing and spectacle

### Product UI / dashboard
Use:
- Pretext for measurement only
- minimal or no Three.js
- maybe one lightweight overlay effect

### XR-adjacent / installation / head-coupled demo
Use:
- Pretext panels in Three.js
- optional MediaPipe
- calibration system
- strong fallback path

---

## 17. Minimal examples

### Example: measuring text height

```ts
import { prepare, layout } from '@chenglou/pretext'

const prepared = prepare('SYSTEM // $TACHI', '16px "Share Tech Mono"')
const { height, lineCount } = layout(prepared, 220, 20)
console.log({ height, lineCount })
```

### Example: drawing laid-out lines into a canvas

```ts
import { prepareWithSegments, layoutWithLines } from '@chenglou/pretext'

const font = '18px Inter'
const prepared = prepareWithSegments('CRAB-SWARM\nALWAYS ON.', font, { whiteSpace: 'pre-wrap' })
const { lines, height } = layoutWithLines(prepared, 320, 24)

canvas.width = 320
canvas.height = Math.ceil(height)
ctx.font = font
ctx.fillStyle = '#ffffff'
ctx.textBaseline = 'top'

for (let i = 0; i < lines.length; i++) {
  ctx.fillText(lines[i].text, 0, i * 24)
}
```

### Example: using the canvas as a Three.js texture

```ts
const texture = new THREE.CanvasTexture(canvas)
texture.minFilter = THREE.LinearFilter
texture.wrapS = THREE.ClampToEdgeWrapping
texture.wrapT = THREE.ClampToEdgeWrapping

const material = new THREE.SpriteMaterial({ map: texture, transparent: true })
const sprite = new THREE.Sprite(material)
sprite.scale.set(canvas.width * 0.01, canvas.height * 0.01, 1)
scene.add(sprite)
```

---

## 18. Final recommendation

If your goal is a **real shipped site**, do this:

- Keep the page DOM-first.
- Use Pretext where CSS or DOM measurement is not enough.
- Use Three.js for the hero, labels, and one memorable interaction.
- Use canvas textures for most spatial text.
- Escalate to glyph instancing only for the moments that truly benefit from it.
- Escalate to WebGPU only when you have already proven you need compute / TSL.

If your goal is a **typographic toy or showcase**, do this:

- Let Pretext define the home geometry.
- Let a simulation disturb it.
- Let Three.js or Canvas embody it.
- Make the resting state readable.

That is the modern Pretext + Three.js workflow that balances novelty, performance, and shippability.
