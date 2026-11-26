---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Route planner screen

Scope: `index.html`, the single route-planning screen of the space survival jam demo. Mode: Operate (the player plans and launches a route).

Audience and job: jam players and teammates; read planets, resources, and threats, number a route, check fuel, launch, read the leg-by-leg report.

Constraints: preserve game logic, state, handlers, and DOM ids/classes used by scripts; styling and styling-only wrappers only. Ukrainian copy as-is. Painted raster assets may sit beside `index.html`. Cargo/resources panel removed from visible layout per user request (element kept hidden for script compatibility).

Chosen direction: the genre standard (canon), quality bar Elite Dangerous galaxy map; build path code-led this session. Critique reference: `.impeccable/mocks/decision/canon.png`.

## Direction contract

THESIS: A ship's navigation console laid over deep space: glass instrument panels around a holographic star chart, every live state lit in ice cyan. It refuses parchment map cards and beige brass UI.

OWN-WORLD: Near-black ink space #05080f with multi-layer starfield and cyan/blue nebula; smoked glass panels rgba(8,22,38,0.78) with backdrop-filter blur(12px), chamfered clip-path corners, cyan borders rgba(56,189,248,0.45); cyan #38bdf8 owns selection, route, numbers; amber for threats, red #ff5a5f for critical; Rajdhani/Exo 2 for HUD with tabular-nums; planets are 3D-shaded spheres with terminators and atmospheric rim.

STORY: The player sees ship telemetry first, opens the star chart, hovers to read each planet's resource and threats, numbers a route traced in glowing cyan with per-leg cost, sees fuel go red when it overreaches, launches, and reads the flight log.

FIRST VIEWPORT: Full-bleed deep space. No cargo panel. With the chart open, the holographic chart fills the centre with grid and planets. Bottom row: angled "Карта" key left, ship telemetry HUD centre, "В останню путь" launch key bottom-right as the primary action.

FORM: canon (category standard), chosen on the decision page; seed key d1882362.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

Signature interaction: hovering a planet lifts it with a cyan targeting ring while the rest of the chart dims; the route is a glowing cyan trace with dashed energy flow. Motion grammar: 0.4 s ease-out with slight overshoot for lifts and reveals; one launch moment.
