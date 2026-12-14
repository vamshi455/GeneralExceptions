# Exception Studio — admin route designer (mockup)

Clickable front-end mockup for configuring approval routes for pharma business exceptions
(price deviation, payment terms, free goods, rebate override, general). All data is sample data held in memory;
nothing is saved between page loads.

## What it shows
- **Canvas per exception type**: levels left to right, approver cards inside each level.
  Each level is *one after another*, *parallel – all must approve*, or *parallel – any one approves*.
- **Conditional approvers**: by product, channel, therapeutic category, and minimum exception value.
- **Any rejection stops the route** (shown as a fixed rule under the canvas).
- **Draft → validate → publish**: edits never touch the live version. Publish is blocked while
  "must fix" checks remain (inactive approver, empty level, unassigned approver). Publish needs a change note
  and shows a diff. In-flight exceptions stay on the version they started with.
- **Test a route**: pick product, channel and value; the canvas highlights who would approve, which levels are skipped,
  and an estimated SLA total.
- **Versions**: history with restore-as-draft (rollback still goes through checks + publish).
- Undo (Ctrl/Cmd+Z), drag cards between levels, Esc to close.

## Run locally
Open `index.html` in a browser. No build step.

## Host free on Cloudflare Pages
1. Push this repo to GitHub.
2. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git → pick the repo.
3. Framework preset: **None**. Build command: *(empty)*. Output directory: `/`.
4. Deploy. Every push to `main` redeploys.

Or from a terminal: `npx wrangler pages deploy . --project-name exception-studio`

## Suggested data model for the real build
- `exception_type` (id, name, description)
- `route_version` (id, type_id, version, status: draft|published|archived, published_by, published_at, note)
- `route_level` (id, version_id, seq, name, mode: seq|all|any)
- `route_approver` (id, level_id, seq, team, approver_user_id or role, sla_days)
- `approver_condition` (approver_id, dimension: product|channel|category|min_value, value)
- `exception_request` (id, type_id, **route_version_id** — pinned at submission, product, channel, value, status)
- `approval_task` (id, request_id, level_id, approver_id, status, acted_at, comment)
