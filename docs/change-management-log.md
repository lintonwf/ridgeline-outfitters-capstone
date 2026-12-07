### Change Management Log (`OPS-8`)

| Change ID | Title | Type | Risk | Status | Implemented (UTC) | Approver |
| --- | --- | --- | --- | --- | --- | --- |
| **CHG-001** | Deploy Central Log Analytics Workspace & Diagnostic Routing | Normal | Low | Closed — Successful | 2026-12-06 18:57 | Linton Feitosa (Change Authority) |
| **CHG-002** | Configure Production Alert Rules & Proxy HTTP Autoscaling | Normal | Medium | Closed — Successful | 2026-12-06 22:43 | Linton Feitosa (Change Authority) |
| **CHG-003** | Deploy Application Insights & Standard Availability Probe | Standard | Low | Closed — Successful | 2026-12-07 00:05 | Linton Feitosa (Change Authority) |

---

#### CHG-001 — Deploy Central Log Analytics Workspace & Diagnostic Routing

* **Requester / Owner:** Linton Feitosa
* **Approval:** Approved by Linton Feitosa (Change Authority) prior to deployment
* **Affected Resources:** `rg-ridgeline-prod-wus3`, `log-ridgeline-prod-wus3`, `app-ridgeline-prod-wus3`, `app-ridgeline-stage-wus3`, `sqldb-ridgeline-prod-wus3`, `kv-ridgeline-prod-64hvdp`, `stridgelineprod64hvdp`, `cae-ridgeline-prod-wus3`, and all 4 subnet NSGs
* **Description & Justification:** Provision a centralized Log Analytics workspace (`log-ridgeline-prod-wus3`, 30-day retention) via Bicep (`infra/main.bicep`) and route Subscription Activity Logs plus resource logs/metrics into it to establish unified observability (`OPS-1`).
* **Risk Rating & Impact:** **Low.** Additive monitoring change with no downtime expected; minor cost impact from log ingestion (monitored under $50 budget cap).
* **Action Plan:**
1. Add `modules/monitoring.bicep` to `infra/main.bicep` with required `CostCenter=RO-IT-001` tags (`SEC-8`) and deploy.
2. Attach Subscription Activity Log and resource-level diagnostic settings via Azure CLI (`MSYS_NO_PATHCONV=1`).
3. Update `cae-ridgeline-prod-wus3` to send container logs to `log-ridgeline-prod-wus3`.
4. **Verification:** Run KQL `search * | where TimeGenerated > ago(24h) | summarize Records=count() by $table` and confirm multi-resource tables are ingesting.


* **Back-Out Plan:** Delete diagnostic settings (`az monitor diagnostic-settings delete`), reset `cae-ridgeline-prod-wus3` logs destination to `none`, and remove the `monitoring` module from `infra/main.bicep` if ingestion costs spike or deployment fails.
* **Post-Implementation Review:** Completed cleanly. Initial Git Bash path-conversion error was resolved by setting `MSYS_NO_PATHCONV=1`; all resource telemetry verified in `log-ridgeline-prod-wus3`.

---

#### CHG-002 — Configure Production Alert Rules & Proxy HTTP Autoscaling

* **Requester / Owner:** Linton Feitosa
* **Approval:** Approved by Linton Feitosa (Change Authority) prior to deployment
* **Affected Resources:** `ag-ridgeline-ops`, `asp-ridgeline-prod-wus3`, `log-ridgeline-prod-wus3`, `ca-proxy-ridgeline-prod-wus3`
* **Description & Justification:** Create an email Action Group (`ag-ridgeline-ops`) with three baseline-justified alerts (CPU > 70%, Memory > 90%, HTTP 5xx > 0) (`OPS-3`), and configure HTTP concurrency autoscaling (`min: 1`, `max: 5`, `concurrency: 5`) on the Caddy reverse proxy Container App (`OPS-4`).
* **Risk Rating & Impact:** **Medium.** Updating Container App scale rules creates a new revision and briefly shifts traffic; misconfigured alert thresholds could cause alert fatigue or missed incidents.
* **Action Plan:**
1. Create `ag-ridgeline-ops` and deploy `alert-asp-high-cpu`, `alert-asp-high-memory`, and `alert-app-http-5xx` with `CostCenter=RO-IT-001` tags.
2. Test end-to-end alert delivery by temporarily lowering `alert-asp-high-cpu` to `> 5%`, verifying email receipt, and restoring to `> 70%`.
3. Update `ca-proxy-ridgeline-prod-wus3` with HTTP scale-out/scale-in rules and validate with a 120-second, 25-worker `curl` load test.
4. **Verification:** Confirm email delivery, active alert rules, and replica scaling `1 -> 5 -> 1` in Azure Monitor Metrics.


* **Back-Out Plan:** Revert `ca-proxy-ridgeline-prod-wus3` to fixed `min-replicas 1 --max-replicas 1` (or shift 100% traffic back to the prior revision) if proxy latency degrades; disable or delete alert rules via `az monitor metrics alert delete` / `az monitor scheduled-query delete`.
* **Post-Implementation Review:** Completed cleanly. Corrected a placeholder email in `ag-ridgeline-ops` during testing and confirmed live Fired alert email delivery; autoscaling scaled out to 5 replicas under load and returned to 1 replica after the cooldown window.

---

#### CHG-003 — Deploy Application Insights & Standard Availability Probe

* **Requester / Owner:** Linton Feitosa
* **Approval:** Pre-approved Standard Change — Linton Feitosa (Change Authority)
* **Affected Resources:** `appi-ridgeline-prod-wus3`, `avail-ridgeline-prod-health`, `log-ridgeline-prod-wus3`
* **Description & Justification:** Provision a workspace-based Application Insights component linked to `log-ridgeline-prod-wus3` and deploy a Standard availability test polling `[https://ridgelineoutfitters.mooo.com/health](https://ridgelineoutfitters.mooo.com/health)` every 15 minutes from two US regions (with SSL validity check) to measure uptime against the 99.5% internal SLA (`OPS-7`, `BCD-6`).
* **Risk Rating & Impact:** **Low.** External read-only `GET /health` probes every 15 minutes add negligible load and cost (< $1/week).
* **Action Plan:**
1. Deploy `appi-ridgeline-prod-wus3` linked to `log-ridgeline-prod-wus3` with `CostCenter=RO-IT-001` tags.
2. Create Standard web test `avail-ridgeline-prod-health` (`HTTP 200`, SSL check enabled, 2 US locations).
3. Pin the Availability chart to the `Ridgeline Outfitters Operations` dashboard (`OPS-5`).
4. **Verification:** Confirm green 200 OK probe results appear in **Application Insights > Availability** and `AppAvailabilityResults`.


* **Back-Out Plan:** Disable or delete `avail-ridgeline-prod-health` via `az monitor app-insights web-test delete` and remove `appi-ridgeline-prod-wus3` if unexpected billing or false alerts occur.
* **Post-Implementation Review:** Completed cleanly. Availability probes are reporting `200 OK` and pinned to the Operations Dashboard.
