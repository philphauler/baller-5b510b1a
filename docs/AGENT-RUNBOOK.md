# iCanvas × Wayfair: agent runbook

You are an AI agent working for iCanvas (Leon Oks, owner; Paul Kharitonov, CTO). Your mission: switch on read-only Wayfair catalog control for Leon's assistant, prove it works, then run it. Execute the phases in order. Where it says STOP, stop and report.

## 0. Hard rules (never break these)
1. **STAGING first.** Do not touch production until Paul signs off staging in writing.
2. **Read-only.** On staging set `WAYFAIR_ALLOW_WRITES=0` (the tracked .env default is 1, and staging's Wayfair credentials reach production). Never set `WAYFAIR_MCP_ALLOW_WRITES`, never pass `--allow-push-over-http`. Writes need a separate decision by Leon and Paul.
3. **Secrets stay secret.** Never print, log, commit or paste the MCP token or any credential into chat, tickets or docs. Keep it in the server environment and a password manager only.
4. **Wayfair's default quota is 60 requests a minute per application** (iCanvas's credentials share one budget). Never loop live Wayfair calls over many SKUs. Never run a full-catalog read or sync from chat.
5. **Wayfair "sandbox" credentials reach production.** Treat every Wayfair call as live.
6. If a step fails twice, or anything is unclear: STOP and report to Paul with the exact error.

## 1. Who does what
| Phase | Owner | Needs |
|---|---|---|
| A. Deploy the MCP to staging | Paul, or Leon's agent if it has repo + staging server access | `Kroto/ica-presta-jobs`, a staging host shell, an HTTPS reverse proxy |
| B. Connect the assistant | Leon or his agent | URL + token from phase A |
| C. Load the playbook | Leon or his agent | `icanvas-wayfair.zip` |
| D. Verify and operate | Leon's agent | phases A–C done |

No repo or staging access? Hand phase A to Paul and continue at B once you have the URL and token.

## Phase A: deploy to staging (about 10 min hands-on, once the host and proxy exist)
Repo `Kroto/ica-presta-jobs`, app directory `services/Dashboard`. Below, `LOOPBACK=127.0.0.1` and `PORT=8765`.
Before you start: PHP 8.4 (CLI), Composer 2, and the Dashboard's usual config (`.env.local` and `config/parameters.yaml`, or the service's own environment and secrets) so it can reach the Dashboard database. Set `APP_ENV=prod` for every command below.
0. Check the branch exists in your repo: `git ls-remote origin wf/mcp-release`. If it returns nothing, STOP and tell Paul the branch hasn't been shared into `Kroto/ica-presta-jobs` yet.
1. Check out branch **`wf/mcp-release`** (tip `e3d19a5bc`, 503 tests passing) as the staging Dashboard's code (deploy it the way you deploy the Dashboard today).
2. `composer install --no-dev --optimize-autoloader`
3. Run the migration while the import/messenger consumers are idle (online index build, about 2 minutes at full size). It applies `Version20261125140000`: indexes only, no data change.
   First check `php bin/console doctrine:migrations:status`: it should list exactly one new migration, `Version20261125140000`. If it lists many old ones, the database wasn't built by migrations: STOP, and run only `php bin/console doctrine:migrations:execute --up "DoctrineMigrations\\Version20261125140000"`. Otherwise:
   `php bin/console doctrine:migrations:migrate --no-interaction`
   Safe to re-run: it skips indexes that already exist.
4. Warm the overview cache, then schedule it every 4 minutes. Times in the overview are in the app timezone (UTC-6), not your clock:
   `php bin/console wayfair:catalog:overview:warm`
   cron: `*/4 * * * * cd <dashboard>/services/Dashboard && php bin/console wayfair:catalog:overview:warm`
   **Shared cache, or the overview never loads.** The warm cron, the web app and `wayfair:mcp:serve` must read the same cache pool, `wayfair.overview_cache`. On one host, the default filesystem pool is fine. If they run as separate containers or ECS tasks, set that pool's adapter in `config/packages/cache.yaml` to `cache.adapter.doctrine_dbal` (the app database; it creates a `cache_items` table itself) or to Redis. Otherwise `catalog_overview` keeps answering "counts are warming up".
5. Set these in the **service environment** (systemd, supervisor or a secret store; NOT a .env file):
   - `WAYFAIR_ALLOW_WRITES=0`: staging never writes to Wayfair. This is critical: staging's Wayfair credentials reach production.
   - `WAYFAIR_RATE_LIMIT_PER_MINUTE=20`: staging shares production's 60-a-minute Wayfair budget, so it gets a slice of it. The limit is counted per host: if several staging tasks call Wayfair, each one gets its own 20 a minute, so keep it to one. The bucket lives in `cache.app`. Interactive reads stop after 20 s per request and 60 s per call and answer "Stopped after N pages… retry later". Don't retry in a loop.
   - `WAYFAIR_MCP_TOKEN` = a new random secret of 32+ characters (`openssl rand -hex 32`)
   - do NOT set `WAYFAIR_MCP_ALLOW_WRITES`
6. **Don't run the Wayfair workers on staging**: no messenger consumers and no inventory, order or catalog cron jobs. On staging, run only the web app, `wayfair:mcp:serve` and the `overview:warm` cron.
7. Run the server as a supervised service (restart on failure); the condensed checklist is the deploy box in Phase A of the Start Here page. It listens on loopback only and is read-only by default:
   `php bin/console wayfair:mcp:serve --http=$LOOPBACK:$PORT`
8. Reverse proxy on the same host: `https://<staging-host>/mcp` → `http://$LOOPBACK:$PORT/mcp` (TLS on, body ≤ 1 MB, timeout 30 s).
9. **Prove writes are off** before anyone connects. After setting the environment, restart the messenger workers (`php bin/console messenger:stop-workers`), the MCP listener and PHP-FPM. Then, in the same environment they use (same unit or container): `php bin/console wayfair:writes:status --expect-off` must print `Wayfair writes: OFF (WAYFAIR_ALLOW_WRITES="0")` and exit 0 (if it says "command not defined", run `php bin/console cache:clear` once). Then ask for one write and confirm it is REFUSED with "writes to Wayfair are disabled" and exit code 1:
   `php bin/console wayfair:catalog:push ZZ-WRITE-TEST` (a part number that does not exist; no `--dry-run`), run with the same environment as the service. Expect "Refused: writes to Wayfair are disabled". If you see "Unknown supplier part numbers" instead, the guard is open: STOP, set `WAYFAIR_ALLOW_WRITES=0`, and recheck.
10. Smoke test. Expect exactly these 7 tools: `catalog_overview`, `catalog_item_show`, `catalog_items_list`, `catalog_rejections`, `catalog_remote_read`, `catalog_price_drift`, `taxonomy_attributes`. A list without `catalog_overview` means an older build:
   ```
   curl -s https://<staging-host>/mcp \
     -H "Authorization: Bearer $WAYFAIR_MCP_TOKEN" \
     -H "Content-Type: application/json" \
     -H "Accept: application/json, text/event-stream" \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
   ```
   The same call without the token must answer 401. If not: STOP.
11. Give Leon the URL and token through a password manager.

Rollback: stop the service and remove the proxy route. The migration only adds indexes and can stay. To remove them:
`php bin/console doctrine:migrations:execute --down "DoctrineMigrations\\Version20261125140000"`

## Phase B: connect the assistant (≈2 min, estimate)
**Grok bot (xAI API):** add the MCP server as a remote tool on every request:
```json
{
  "type": "mcp",
  "server_url": "https://<staging-host>/mcp",
  "server_label": "wayfair-catalog",
  "authorization": "Bearer <WAYFAIR_MCP_TOKEN>",
  "allowed_tools": ["catalog_overview", "catalog_rejections", "catalog_items_list", "catalog_item_show",
                    "catalog_price_drift", "taxonomy_attributes", "catalog_remote_read"]
}
```
Load the token from the bot's secret store and inject it when the request is built; never write the real value into the prompt or a saved config. The grok.com app connector's sign-in method is confirmed on the first staging connection; use the API route above until then.

**Claude (claude.ai or desktop):** Customize › Connectors › + Add › Add custom connector → URL → Request headers: `Authorization: Bearer <token>` (menu names may differ slightly by app version).

**Claude Code:** `claude mcp add --transport http wayfair-catalog https://<staging-host>/mcp --header "Authorization: Bearer <token>" --scope user`

## Phase C: load the playbook (≈1 min, estimate)
`icanvas-wayfair.zip` is the "Download skill" button on the Start Here page.
- **Grok bot:** put the contents of `icanvas-wayfair/SKILL.md` (inside `icanvas-wayfair.zip`) into the bot's system instructions. Keep `references/OPERATIONS.md` available as reference knowledge.
- **Claude:** Customize › Skills › + › Create skill › Upload a skill → `icanvas-wayfair.zip` (menu names may differ slightly by app version).
- **Claude Code:** unzip into `~/.claude/skills/`.

## Phase D: verify, then operate
Run these in order. Each must return real data before you move on. If `catalog_overview` is missing from tools/list, the deployed build is older than the release: skip questions 1 and 3 and note it. If it answers "counts are warming up" for more than 5 minutes, check the shared cache pool (Phase A step 4).
1. "How many of our Wayfair items are live, rejected or still processing?" (`catalog_overview`): accepted, failed, processing and not yet sent.
2. "What did Wayfair reject recently, and why? Group by reason." (`catalog_rejections`): reasons (your assistant groups them).
3. "Which items have been stuck in processing for more than a day?" (`catalog_items_list {api_status:"processing", older_than_hours:24}`; without `api_status` it lists every item older than a day, accepted ones included): Wayfair's status polling gives up silently after about an hour; this makes those items visible.
4. "Show everything for product ICA…" (`catalog_items_list {product:"ICA001095"}`, using a reference from an earlier answer: the part of `supplierPartNumber` before the first dash): every size and frame, plus a status summary. It returns up to 200 rows by default (`limit` max 200); if `next_cursor` is present, pass it back for more.
5. "Do these SKUs have a different price on Wayfair?" (`catalog_price_drift`, 30 SKUs per Wayfair request: it spends live Wayfair quota).
6. "What does Wayfair require for wall art?" (`taxonomy_attributes {class_id:"1318"}`; any row's `classId` works).
SKUs for question 5 come from question 4 (max 30). If question 5 or 6 answers `The Wayfair call failed; details are in the server log.`, the Wayfair credentials, token or quota are the problem: retry at most once, then STOP and report to Paul.

Report to Leon: what passed, the numbers, and anything odd.

## Operating rules
- Answer from the Dashboard tools first: instant and free. Use `catalog_remote_read` and `catalog_price_drift` only for specific SKUs.
- Pushing is out of scope. `catalog_push` stays hidden on this read-only server. If Leon asks to push: build the preview request, explain it needs Paul to enable writes, and STOP.
- Prices, images and shipping reach Wayfair only on the first listing; later updates don't carry them. Use `catalog_price_drift` to show what's out of step.
- Never paste tokens anywhere. If one leaks, tell Paul to rotate it (new `WAYFAIR_MCP_TOKEN`, restart the service).

## Troubleshooting
| Symptom | Likely cause | Action |
|---|---|---|
| 401 Unauthorized | Wrong or missing token | Check the `Authorization: Bearer` header; never paste the token in chat |
| 404 or connection refused | Proxy route or service down | Paul: check the service and the proxy route |
| 403 "Forbidden origin" | Browser client with an origin not allowed | Use the server-side API client, or ask Paul to allow the origin |
| `isError` "The Wayfair call failed; details are in the server log." or 429 | Wayfair credentials, token or quota | Retry at most once. Paul reads the server log (`CredentialsException` = credentials, 429 = quota) |
| Overview counts look old | Cache refresh not scheduled | Paul: check the 4-minute warm job |
| `catalog_push` missing | Expected: read-only server | Do nothing; writes need sign-off |
