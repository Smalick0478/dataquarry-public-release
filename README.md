# DataQuarry

**Pipelines you own.** DataQuarry is a desktop studio for building, running and shipping data pipelines — on your laptop, and on your own server when you are ready.

Drag sources, transforms, filters, joins, quality checks and destinations onto a canvas, wire them together, and press **Run**. You see the real rows as they move: live previews on every step, row counts on every wire, per-stage timings, and the exact query each step produces. Nothing is hidden and nothing is metered.

## What you can do

- **Build visually.** Hundreds of ready components for files, spreadsheets, databases, warehouses, object storage, APIs, queues and SaaS apps. No waiting for a connector to be "coming soon".
- **See everything.** Preview rows on any node before and after a run, follow reject and branch outputs, set a breakpoint on a connection, and inspect the generated query behind each stage.
- **Start from what you have.** Import an existing query and it becomes a pipeline of named steps, or describe the pipeline you want in plain English and let the built-in assistant draft it onto the canvas.
- **Trust the result.** Quality gates — uniqueness, non-nulls, row reconciliation and more — live in the pipeline, so they run every time it runs. Row counts and timings show where a run got slow.
- **Schedule and deploy.** Group pipelines into plans, run them on a schedule, or export a pipeline as one self-contained executable and drop it on your own server, in Docker, or in CI. The same file runs everywhere; nothing is rewritten in between.
- **Keep it portable.** Workspaces are plain files in a folder you choose — diff them, branch them, keep them in git.

## Visualization

The canvas is the pipeline. Every step shows its schema, its live sample and its cost; every run lights the graph up in order with the rows produced at each stage. Failures are visible where they happen, not buried in a log.

## Download

Grab the Windows installer from the [Releases](../../releases) page, install it, and launch DataQuarry. The first run walks you through the one engine download it needs.

Once installed, DataQuarry checks this repository for updates on its own and can install a newer build in place.

---

<sub>DataQuarry is an independent project by **SAMEER MALICK**. This repository distributes release builds only. Reverse engineering, decompiling or redistributing the application's source code is not permitted.</sub>
