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
- **Reference data** (top nav): admins manage exception types (code, owner, turnaround, request form fields),
  products (with category and NDC), channels, therapeutic categories, teams and approvers.
  - Explicit Save per record, with a prompt before leaving unsaved edits; required-field, duplicate-name and email checks.
  - Records in use are deactivated, not deleted; delete is offered only when nothing references the record.
  - "Used in N routes" on every record; deactivated items drop out of pickers and flag routes in the canvas checks.
  - Replace an approver everywhere in one step — it creates drafts per route, so nothing goes live without publish.
  - Renames cascade to every route; bulk add by pasting lines; change log of every edit.

## Run locally
Open `index.html` in a browser. No build step.

## Host free on Cloudflare Pages
1. Push this repo to GitHub.
2. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git → pick the repo.
3. Framework preset: **None**. Build command: *(empty)*. Output directory: `/`.
4. Deploy. Every push to `main` redeploys.

Or from a terminal: `npx wrangler pages deploy . --project-name exception-studio`

## Suggested data model for the real build
- `exception_type` (id, code, name, description, owner_team_id, target_sla_days, active)
- `exception_form_field` (id, type_id, seq, label, field_type, required)
- `product` (id, name, ndc, category_id, active) · `channel` (id, name, code, active) · `category` (id, name, active)
- `team` (id, name, lead_user_id, active) · `approver` (id, name, email, team_id, delegate_id, active)
- `ref_change_log` (id, entity, record_id, change, changed_by, changed_at)
- `route_version` (id, type_id, version, status: draft|published|archived, published_by, published_at, note)
- `route_level` (id, version_id, seq, name, mode: seq|all|any)
- `route_approver` (id, level_id, seq, team, approver_user_id or role, sla_days)
- `approver_condition` (approver_id, dimension: product|channel|category|min_value, value)
- `exception_request` (id, type_id, **route_version_id** — pinned at submission, product, channel, value, status)
- `approval_task` (id, request_id, level_id, approver_id, status, acted_at, comment)
