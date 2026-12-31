# RouteFlow — Dispatch Queue Demo

Dispatch the queue. Never visit a stop twice.

**Live demo:** https://salehin-shahed.github.io/routeflow-dispatch-queue/

RouteFlow puts a day's delivery and service stops in one priority queue, checks every new stop against the route for duplicates, and moves each job from **queued → en route → delivered**.

## Try it

1. Open the live demo.
2. Add a stop that is already on the route — for example `Northgate Pharmacy`, `214 Harbor Ave`, `555-0142`. The duplicate check flags it by address or phone and does not queue it again.
3. Add a genuinely new stop and watch it land in the queue by priority.
4. Advance stops with **Start route** / **Mark delivered**, search, filter by status, or reset the demo.

## Features

- Duplicate-stop check on normalized address and phone
- Priority ordering (high / normal / low) with time windows
- Route status flow with live counters
- Search and status filter
- Single self-contained `index.html` — no build step, no backend

## Run locally

Open `index.html` in a browser, or serve the folder with any static server.

## Note

Portfolio demo by Salehin Shahed. All names, addresses and phone numbers are fictional; the queue lives only in the page and nothing is sent anywhere.
