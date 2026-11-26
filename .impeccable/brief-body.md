# Route planner screen

Scope: `index.html`, the single route-planning screen of the space survival jam demo. Mode: Operate (the player plans and launches a route).

Audience and job: jam players and teammates; read planets, resources, and threats, number a route, check fuel, launch, read the leg-by-leg report.

Constraints: no JavaScript, id, or behavior changes; styling and styling-only wrappers only. Ukrainian copy as-is. Painted raster assets may sit beside `index.html`.

Chosen direction: the genre standard (canon), quality bar Elite Dangerous galaxy map; build path code-led this session. Critique reference: `.impeccable/mocks/decision/canon.png`.

## Direction contract

THESIS: A ship's navigation console laid over a painted, semi-realistic nebula: glass instrument panels around a holographic star chart, every live state lit in one cyan. It refuses the flat blue page with white boxes it replaces.

OWN-WORLD: Near-black ink space #05080f with a painted nebula plate; smoked glass panels (#0f1a2b at 70%, backdrop blur) framed by bracket corners and 1px cyan hairlines; cyan #22d3ee owns selection, route, numbers, launch; amber #f5b53d for threats, red #ff5a5f for critical; Play for display caps, Exo 2 for data with tabular figures; planets are painted spheres lit from one sun.

STORY: The player sees the ship's state first, opens the star chart, hovers to read each planet's resource and threats while the rest dims, numbers a route traced in glowing cyan with per-leg cost, sees fuel go red when it overreaches, launches, and reads the flight log.

FIRST VIEWPORT: Full-bleed painted nebula. Top-left cargo panel "Ресурси". With the chart open, the holographic chart fills the centre-right with grid and planets. Bottom row: square "Карта" key left, ship telemetry strip centre, "В останню путь" launch key bottom-right as the primary action.

FORM: canon (category standard), chosen on the decision page; seed key d1882362.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

Signature interaction: hovering a planet lifts it with a cyan targeting ring while the rest of the chart dims; the route is a glowing cyan trace with dashed energy flow. Motion grammar: 0.4 s ease-out with slight overshoot for lifts and reveals; one launch moment.
