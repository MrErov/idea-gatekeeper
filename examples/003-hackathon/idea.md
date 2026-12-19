# Idea: TruckMenu QR

> Illustrative example for the Idea Gatekeeper hackathon fast pass. All names, numbers, and quotes are fictional assumptions.

## Mode

business

## Problem

Food trucks at outdoor markets and festivals change prices or sell out during service, but printed menus cannot be updated quickly. QR menus that load from the cloud fail when mobile data is slow or unavailable in crowded venues.

## User / Context

Small food-truck owners (1–3 staff) at outdoor markets and festivals with daily menu changes, and walk-up customers scanning a QR code at the truck. This is a 10-minute hackathon fast pass for a two-person team.

## Current alternative

Printed or laminated boards, chalkboards, and photos of the menu posted to social media. Some owners link to a delivery-platform page or a hosted PDF, both of which depend on a working connection.

## Proposed solution

An offline-first QR menu: one static HTML page cached by a Service Worker, seeded from `localStorage`, with a QR code generated once for the page URL. The menu loads and stays readable when the network is unavailable.

## Evidence

- The team's own observation at one market: no interviews, counts, or owner commitments yet.
- Assumption: owners want to update prices without reprinting, and customers will scan a QR code before ordering.
- Assumption: offline-first behavior matters at crowded outdoor venues.

## Constraints / Costs

- 10-minute hackathon fast pass: decide whether to build at all, then cut to one demo.
- Two-person team; no infrastructure budget during the hackathon.
- Must work with flaky or no connectivity; no payments or order management.

## MVP hypothesis

One HTML file, one Service Worker, and `localStorage` for the demo menu and edits; no backend, accounts, or sync.

## What would make you kill this idea?

If food-truck owners do not adopt tools that require constant internet access and will not maintain even a local-only menu, a QR menu has no reason to exist.
