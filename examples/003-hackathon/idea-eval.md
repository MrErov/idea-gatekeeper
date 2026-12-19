---
phase: -1-idea-eval
mode: business
status: PIVOT
viability_score: 5
overengineering_risk: LOW
mvp_ready: true
evidence_level: assumptions
---

# Idea Evaluation: TruckMenu QR

## Idea

An offline-first QR menu for food trucks: a single HTML page cached by a Service Worker and backed by `localStorage`, with a QR code pointing to it. Evaluated in a 10-minute hackathon fast pass using only the team's assumptions.

## Evidence

- Team's informal observation at one market — reported, not measured.
- No owner interviews, no customer counts, no commitment to maintain a menu. `evidence_level: assumptions`.
- Assumption: printed menus are painful enough to update that owners will try a local-only HTML menu.

## CRITIC

### Kill assumption

Food-truck owners do not adopt tools that require constant internet access; if true for the only available approach, a cloud-dependent QR menu has no reason to exist.

### Questions and evidence

| # | Question | Answer | Evidence type |
| --- | ---------- | -------- | --------------- |
| 1 | Who exactly has this problem? | Small food-truck owners at outdoor markets with daily menu changes. The team knows one owner; no others interviewed. | assumed |
| 2 | What do they do today instead — and does an existing product already solve it? | Printed boards and social posts; existing QR-menu products were not checked in the 10-minute pass. The owner says they will not rely on a tool that needs signal during service, and updating is rewritten by hand. This confirms the kill assumption for a cloud-only menu. | assumed |
| 3 | What evidence shows they would maintain an offline-first menu? | Not asked — early exit after question 2. No interviews, usage, or commitment. | assumed |

### Open risks

- Willingness to maintain even a local-only menu is untested — severity: high
- `localStorage` is per device; sharing updates across customers needs static hosting or an explicit sync step — severity: medium
- Customers may prefer a printed board or a delivery app over scanning at a crowded truck — severity: medium
- Service Worker caching can fail in private browsing or be limited on some mobile browsers — severity: medium

## MVP (minimum)

- One static `menu.html` that renders the menu from `localStorage`, seeded with inline defaults, with no server.
- One Service Worker that caches the page for offline loads (demo on localhost or a single static host).
- One QR code generated once from the page URL and shown on the demo phone or a printed card.

## Smallest experiment

In the 10-minute fast pass, show the local-only demo on one phone to one food-truck owner and three walk-up customers. Ask the owner to change one price unassisted and ask the three customers to scan the QR with the network disabled. Pass signal: the owner completes the edit unassisted and all three customers see the menu offline. Fail signal: the owner prefers the printed board or the demo needs a server.

## Stack and dependencies

- One HTML file, one Service Worker, `localStorage`, and a static QR image. No framework, build step, package, or backend.
- Deploy a single static page only if the demo passes; no new dependency is introduced for the hackathon pass.

## What will NOT be built

- No backend, database, API, or real-time sync service.
- No authentication, owner accounts, or admin dashboard.
- No payments, cart, ordering, or delivery integration.
- No multi-language support or automatic menu translation.
- No analytics, tracking pixels, or usage dashboards.
- No push notifications, loyalty features, or multi-truck management.

## Exit criteria

At the end of the 10-minute pass: build only if the local-only demo loads with the network disabled and the owner changes one item unassisted; otherwise stop or pivot to a static printed/PDF menu.

## Verdict

PIVOT: the message is clear that a cloud-dependent QR menu is dead, while a one-file offline demo is cheap enough to test. Evidence is only assumptions, so validate the owner edit and offline scan before building hosting or sync.

## Next step

Run the 10-minute demo with one food-truck owner and three customers, record what actually happens, and re-run Idea Gatekeeper with that evidence.
