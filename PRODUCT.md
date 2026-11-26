# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Players and teammates at a game jam or team showcase, trying a short browser demo of a space-travel route planner. They look at the available planets, read what each offers and what may go wrong on the way, then commit to one route and launch.

## Product Purpose

A route-planning screen for a space survival game. The player must plan a journey so the ship arrives with minimal losses: temperature inside the ship stays within norms, there is enough nihilium (breathing gas), fuel covers both heating and travel, and cargo stays light enough to survive extreme gravity. Success is a route the player chose deliberately, knowing it might still fail.

## Positioning

Uncertainty is the mechanic. Every planet lists several possible threats on the way to it, but only one fires during the flight, so the player can never predict a route with 100% certainty. Each planet yields exactly one resource that can offset damage taken on the way.

## Operating Context

Played in a desktop browser during a jam or team demo session. One screen: a map that opens from the "Карта" badge, a ship status panel, a cargo panel, and a launch button. All interface copy is Ukrainian.

## Capabilities and Constraints

- Open and close the map with the "Карта" badge.
- Hover a planet to see its one resource and its possible threats.
- Left-click planets to number them into a route; a line is drawn from the ship through the chosen planets, with distance and fuel per leg. Clicking again removes a planet before launch.
- "Потрібне паливо" totals the route and turns red when it exceeds the tank.
- "В останню путь" appears once at least one planet is chosen; after launch the route is locked (no returning to previous planets) and a report shows each leg's event and the final ship state. "Спланувати знову" resets.
- Route fails when temperature leaves 16–24 °C, nihilium runs out, or fuel runs out.
- Single `index.html` with embedded CSS and JS; supporting image files may sit beside it.
- Game logic, element ids, and script behavior are fixed during visual redesigns.

## Brand Commitments

- Ukrainian-language interface, with the game's own terms: нігілій, «В останню путь», «Карта».
- Visual direction pinned by the user: digital painting leaning to semi-realism and realism, with rich textures, painterly brushwork, realistic lighting, atmospheric depth, and dramatic highlights and shadows; UI elements should read as hand-crafted painted objects, with expressive fonts and tactile, organic feedback.
- In the direction round the user chose the genre standard on purpose: a dark space-game HUD with translucent glass panels and a cyan accent for live states, executed without irony. Quality bar: the Elite Dangerous galaxy map. The painterly, semi-realistic brief lives in the imagery (painted nebula, painted planets, dramatic light) inside that HUD.

## Evidence on Hand

- Game requirements: `Карта планування маршруту.pdf` (user's Downloads).
- Planet names, resources, threats, and ship numbers in `index.html` are placeholder game data authored during prototyping, not final.

## Product Principles

1. The player should always see enough to plan, never enough to be certain.
2. Ship state is the stakes: temperature, weight, nihilium, and fuel stay legible at every moment.
3. Committing to a route is a deliberate, weighty act; launching should feel like it.
4. Consequences are explained after the flight, leg by leg, so failure teaches.
