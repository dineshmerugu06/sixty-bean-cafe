# FORENSIC SPEC — Delta Cafés (reference) → Sixty Bean Café (rebuild)

Reference: Delta Cafés — Awwwards Site of the Day, Nov 13, 2026. Score 7.33/10
(Design 7.4, Usability 7.11, Creativity 7.4, Content 7.53; Dev Award 7.79/10).
Awwwards page (opened + verified 2026-11-30): https://www.awwwards.com/sites/delta-cafes
Agency: Bürocratik (Büro) — site "three years in the making", launched Oct 7, 2026.
Live site (fetched by curl 2026-11-30, HTTP 200, 523,143 bytes HTML):
**https://deltacafes.com/** (canonical, og:url). `www.deltacafes.pt` and
`www.delta-cafes.pt` both unreachable from this VM (curl exit 000) — the live
site is deltacafes.com. Awwwards itself blocks curl (403 "Forbidden") but
opens in the text browser; the live-site URL was confirmed via the site's own
`og:url`, Wikipedia ("www.deltacafes.com/en") and the agency launch posts.

## 1. Stack (verified from fetched HTML + JS/CSS)

- **Nuxt 3 (Vue SSR)** — `/_nuxt/*.js|css` hashed chunks, `/_payload.json`,
  `data-component` attributes, `data-v-*` scoped ids. CMS: **Sanity**
  (`cdn.sanity.io/images/pcdkofnf/production/…`), images via `/_vercel/image`.
- **Motion: GSAP 3 + ScrollTrigger + Lenis** — confirmed in the entry chunk
  `/_nuxt/D7Tjnq8b.js` (1,030,692 bytes): 77× `gsap`, 20× `scrollTrigger`,
  16× `lenis`, `ScrollTrigger` registered. No Locomotive Scroll.
- Analytics: GTM `GTM-PMS77Z74`. `theme-color #ffe000`.
- No canvas/WebGL hero found in the SSR HTML; motion is DOM + video.

## 2. Fonts (verified from `/_nuxt/entry.DAMcazEw.css`, 189,027 bytes)

- `delta-season` — custom variable font (`/fonts/delta-season-vf.woff2`),
  used for "mix" headlines: `font-variation-settings: "SERF" 50, "wght" 300`,
  light serif with a soft/rounded axis. **Proprietary — NOT copied.**
- `trade-gothic` — Trade Gothic Condensed, weights 500/700
  (`trade-gothic-condenced.woff2`, `trade-gothic-bold-condenced.woff2`),
  used for all-caps display titles, tight tracking (-0.05 to -0.07em).
- Type scale (clamp-based, vw-driven):
  - display-1: `clamp(68px, 46.55px + 5.5vw, 140px)`, lh .8
  - display-2: `clamp(68px, 52.5px + 3.97vw, 120px)`, lh .85
  - display-3: `clamp(48px, 35.5px + 3.21vw, 90px)`, lh 1
  - display-4: `clamp(44px, 38px + 1.53vw, 64px)`
  - display-5: `clamp(36px, 33.6px + .61vw, 44px)`
  - display-6: `clamp(28px, 26.8px + .31vw, 32px)`
  - mix-title-1: `clamp(42px, 28.9px + 3.36vw, 86px)`, lh 1
  - mix-title-2: `clamp(40px, 32.9px + 1.83vw, 64px)`
  - mix-title-3/4/5: 56 / 46 / 38px max. Body 14–18px, labels 11–12px caps.
- Rebuild stand-ins (open fonts, vendored locally): **Fraunces 300/400
  (+italic)** for the delta-season mix headlines, **Oswald 500/600/700** for
  Trade Gothic Condensed display, **Inter 400/500/600** for body/labels.

## 3. Colour system (exact tokens from entry.css)

Core neutrals — brown-500 `#35221A` (primary text / dark bg), brown-400
`#56372A`, brown-600 `#2B1B14`, brown-900 `#110B08`; creme-50 `#FCF3ED`
(page bg), creme-100 `#F8EAE0`, creme-200 `#F2DECE`, creme-300 `#EDD1BD`,
creme-400 `#E3C1AD`; aged-oak greys `#ACA59E → #231B16`.
Brand accents — Delta bright red `#E70025`, dark red `#9E0212`,
yellow `#FFD300` (theme-color `#FFE000`).
Section accents — leaf green `#9DB186/#3A4E37`, moss green `#23301E/#142115`,
orange `#F17900/#E86225`.
Per-product colours (each origin/blend owns one): Angola `#CE5E16`,
Ethiopia `#F5A800` (+accent `#CD3905`), Brazil `#2B7B1E`, Colombia `#002988`,
Cuba `#0762A3`, Timor `#3C0755` (purple), Bio `#296D10`, Portugal `#004438`,
Gold `#FFB719`, Classic `#E71824`, Decaf `#0894D8`, Lote Chávena brown.
Inline-style counts in SSR HTML: `#35221A` ×81, `#F8EAE0` ×21 — the page is
overwhelmingly cream + dark brown with red/yellow sparks.

## 4. Layout / grid

- Full-bleed hero video; content max-width ~1440–1700px; generous vertical
  rhythm (sections ~100–140px padding desktop). Fixed header, thin top bar:
  logo left, nav centre, "Menu" button right; language switch PT/EN.
- Fullscreen menu overlay: huge nav list + sub-links + footer contact block.
- Rounded media (large radii ~24–32px on cards/images), pill buttons
  (dark brown bg, cream text, ~56px tall), uppercase micro-labels with
  wide tracking, numbered items ("01 / 02 / 03"), thin rules, marquee strip.
- Footer: giant wordmark, 4 link columns, contact block (email / support /
  technical lines), legal row, "Made by Büro" credit.

## 5. Homepage sections in order (verified from SSR HTML, `data-component`)

1. **Header / hero** (`header`, video zoom on scroll). Rotating 3-slide
   headline (auto + scroll-linked): 01 "Delta, café com coração." /
   02 "O primeiro café Português." / 03 "Há muito Portugal em Delta."
   Tagline: "Delta, café com coração — O café da sua vida". Sound toggle
   "SOM: OFF". Awwwards element: "Header video zooming".
2. **Origins marquee** — repeating product names, display-6 caps:
   Lote Chávena, Angola, Ethiopia, Brazil, Cuba, Colombia, Timor, Bio (×2).
3. **History** (`history`) — "Desde 1961, café que desperta histórias".
   Intro copy: "A Delta Cafés nasceu em Campo Maior, inspirada num sonho
   familiar…". Scroll-zoom video intro + timeline story cards:
   Fundação da Delta · Chávenas Delta: um património de porcelana ·
   A febre dos calendários · A criação da marca Camelo ·
   O café oficial da Expo'98 · Despertar todos os dias com António Sala.
   Awwwards element: "History Introduction" (scroll animation, zooming,
   big type).
4. **Coffee Cycle** (`coffee-cycle`) — "O ciclo do café". 4 chapters with a
   line-progress indicator: **Origens → Torra → Blend → Prova**.
   "O café nasce na origem, ganha alma na torra, equilíbrio no blend e
   expressão na chávena." Pinned/scroll-driven chapter switching.
   Awwwards element: "Coffee Cycle Chapters" (parallax, line progress).
5. **D de Delta** (`ddd`) — digital magazine. Big "D" motif. "O café inspira
   a vitalidade no mundo e a DDD é a revista digital da Delta… entrevistas,
   reportagens, e memórias reunidas à volta de uma chávena."
6. **Coffee Culture** (`coffee-culture`) — "A Cultura do Café". Two cards:
   **Centro de Ciência do Café** ("Neste espaço imersivo, o universo do
   café está à descoberta…") and **Academia Barista** ("partilhamos a arte
   e a paixão pelo café, com um foco muito especial na formação"),
   each with an "Explorar" link. Animated illustration element.
7. **Quiz** (`quiz`) — "Delta Quiz — Vem descobrir o teu perfil de café".
   "Da intensidade ao equilíbrio, vem conhecer as características do sabor
   que mais combina com o teu paladar." CTA "Iniciar Quiz". Profiles named
   in agency posts: Mindful Minimalist, Classic With Soul, Sensorial
   Traveler, Warm and Spontaneous, Subtle and Magnetic, Naturally
   Authentic, Longing and Timeless.
8. **Coffee Journal** (`coffee-journal`) — "The Coffee Journal — Reflexos
   de pessoas, cultura e lugares, à lente do café". 3 cards: "Delta House
   on Tour de norte a sul" (Histórias, 2026-01-13) · Rainforest Alliance
   Horeca range launch (Histórias, 2026-01-13) · "Café da Gala do Guia
   Michelin Portugal é Delta" (Imprensa, 2025-05-06).
9. **Sustainability** (`sustainability`) — "Impacto Positivo — Da origem
   até à chávena". Azores coffee story ("O café dos Açores — O primeiro
   café Português"). Green/moss palette.
10. **Footer** (`footer`) — nav columns (A nossa História, Sobre a Delta,
    O café dos Açores, Cultura do Café, Ciclo do Café, Academia Barista,
    Centro de Ciência do Café, Produtos, Soluções de Negócio,
    Sustentabilidade, Jornal, D de Delta, Quiz), shop/recruitment/press
    links, legal links, contact emails/phones, "2026 © Delta Cafés."

## 6. Routes (from SSR links)

`/` · `/sobre` · `/cafe-dos-acores` · `/ciclo-do-cafe` (+`/origens` `/torra`
`/blend` `/prova`) · `/centro-de-ciencia-do-cafe` · `/academia-barista` ·
`/produtos` (+`/moidos/origens/*`, `/moidos/lote/chavena`, `/moidos/geral/bio`)
· `/sustentabilidade` · `/jornal/*` · `/quiz`. Rebuild is a single-page
site; routes become in-page anchors.

## 7. Motion language (verified)

- Lenis smooth scroll + GSAP ScrollTrigger scrub: hero video scales/zooms
  and clips away on scroll; headlines swap per slide; big display type
  reveals line-by-line (translateY + clip); images parallax (yPercent);
  horizontal timeline scrub; chapter progress line fills with scroll;
  marquee loops infinitely; section background colours cross-fade
  (cream → brown → moss green); cards lift on hover; page transitions use
  a logo-mask wipe (`TransitionLogoMask`).
- Sound toggle exists (SOM OFF) — audio is decorative; rebuild omits audio.

## 8. What was NOT verifiable

- Exact easing/duration values and pin distances (minified Nuxt chunks;
  behaviour inferred from Awwwards element tags + DOM structure).
- Exact hero video content (Sanity-hosted mp4, not downloaded — rebuild
  uses still photography with Ken Burns/scale motion instead).
- Exact spacing tokens / grid gutters (CSS is hashed/minified; scale
  reproduced from the clamp type system + observed proportions).
- The Awwwards page itself blocks curl (403); its content was read via the
  text browser, and the live site was fetched directly by curl instead.

## 9. Rebuild mapping — Sixty Bean Café (imaginary, Hyderabad, India)

Same layout, type scale, spacing, motion and colour system. Only brand and
content change. Brand facts are invented and internally consistent:
founded 1966 ("sixty" = sixty years of beans, 1966→2026), Hyderabad.
Hero slides: "Sixty Bean, coffee with heart." / "The first cup of
Hyderabad." / "So much Hyderabad in Sixty Bean." Origins marquee: House
Blend, Chikmagalur, Coorg, Araku, Monsoon Malabar, Nilgiri, Wayanad, Robusta,
Decaf. Cycle chapters keep Origens/Torra/Blend/Prova structure as
Origins / Roast / Blend / Taste. "S of Sixty" replaces "D de Delta".
Culture cards: The Brew Lab (science centre) + Barista Academy. Quiz
profiles adapted from Delta's set. Journal dates kept plausible (2026).
No real prices, no real street address, no real phone, no real staff names.
Footer contact is a fictional `hello@sixtybean.cafe` + city only.
Fonts: Fraunces/Oswald/Inter (open, vendored). Photos: Unsplash coffee
photography downloaded locally (NOT the reference site's Sanity assets).
Engine: vendored Lenis 1.1.14 + GSAP 3.12.5 + ScrollTrigger, no CDN.
