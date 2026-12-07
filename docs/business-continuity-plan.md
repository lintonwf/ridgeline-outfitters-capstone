# Ridgeline Outfitters — Business Continuity Plan (`BCD-7`)

* **Primary Region:** `westus3` (`rg-ridgeline-prod-wus3`)
* **Secondary (DR) Region:** `centralus` (`rg-ridgeline-dr-cus`) *(updated from `westus` following `BCD-5` drill discovery of regional SQL provisioning restrictions)*
* **Recovery Strategy:** Cold Site (Infrastructure as Code via `infra/main.bicep` + Azure SQL RA-GRS Geo-Restore)
* **Recovery Targets (`BCD-1` / `BCD-6`):** **RTO:** 4 hours (all tiers) | **RPO:** 0h Compute, 1h Azure SQL, 24h Storage | **Internal SLA:** 99.5%

---

## 1. Roles & Contact Paths

| Role | Assigned Owner | Primary Responsibilities | Contact / Escalation Path |
| --- | --- | --- | --- |
| **Incident Commander (IC)** | Linton Feitosa | Declares disaster, authorizes regional failover/failback, coordinates timeline against 4-hour RTO. | Primary Email / Phone (Action Group: `ag-ridgeline-ops`) |
| **Cloud / Infrastructure Operator** | Linton Feitosa *(or designated on-call engineer)* | Executes Bicep deployment, SQL geo-restore, DNS cutover, and health verification. | GitHub Repo (`infra/main.bicep`), Azure Portal, Azure CLI |
| **Communications / Client Lead** | Ridgeline Outfitters Stakeholder Contact | Notifies customers and internal staff of service degradation, maintenance windows, and restoration. | Direct Stakeholder Email / Status Notice |
| **Platform Escalation** | Microsoft Azure Support | Handles regional outages, `ProvisioningDisabled` blocks, and `B1` App Service quota increases. | Azure Portal > **Help + support** / **Service Health** |

---

## 2. Decision Points & Failover Triggers

Do **not** initiate a regional failover for isolated application bugs or transient 1–2 minute blips. Follow these decision gates:

1. **Detection (T+0 min):**
* `avail-ridgeline-prod-health` (Application Insights) or `alert-app-http-5xx` fires to `ag-ridgeline-ops`.


2. **Triage & Assessment (T+0 to T+30 min):**
* Check **Azure Service Health** for active outages in `westus3`.
* Check `log-ridgeline-prod-wus3` and `rg-ridgeline-prod-wus3` to rule out a bad deployment (if caused by a recent release, roll back via CI/CD instead of failing over).


3. **Failover Declaration (T+30 min):**
* **Trigger:** Declare a regional disaster and initiate Cold-Site failover to `centralus` if **either**:
* Microsoft confirms a `westus3` regional outage with no ETA under 2 hours, **or**
* The storefront (`[https://ridgelineoutfitters.mooo.com/health](https://ridgelineoutfitters.mooo.com/health)`) remains unreachable for **30+ consecutive minutes** with no local recovery path.


* **Authorization:** Incident Commander approves failover and logs an emergency Change Request (`OPS-8`).



---

## 3. Cold-Site Failover Procedure (`westus3` → `centralus`)

1. **Prepare Environment (Git Bash / Azure CLI):**
* Run `export MSYS_NO_PATHCONV=1` and authenticate with `az login`.


2. **Provision DR Resource Group:**
* Create `rg-ridgeline-dr-cus` in `centralus` with required `SEC-8` tags (`Owner`, `Environment=Production`, `CostCenter=RO-IT-001`, `Project=CPTR445-Capstone`).


3. **Deploy Core Infrastructure (`infra/main.bicep`):**
* Deploy `infra/main.bicep` targeting `location='centralus'`, `regionCode='cus'`, `deployStageWebApp=false`, and a non-reserved SQL admin login (`ridgelineadmin`).
* *Quota Contingency:* If `centralus` lacks `B1` App Service quota (`SubscriptionIsOverQuotaForSku`), provision an `F1` (Free) App Service Plan (`asp-ridgeline-dr-cus`) and Web App (`app-ridgeline-dr-cus`) for immediate degraded-mode continuity while submitting a `B1` quota request.


4. **Restore Production Database (RA-GRS Geo-Restore):**
* Retrieve the latest geo-backup ID from `sqldb-ridgeline-prod-wus3` (`az sql db geo-backup show`) and restore it onto `sql-ridgeline-prod-cus` as `sqldb-ridgeline-georestore` (`az sql db geo-backup restore --edition Basic`).
* Update the DR Web App connection string / Key Vault secret to point to `sqldb-ridgeline-georestore`.


5. **Cut Over DNS & Verify Health:**
* Update the DNS `CNAME`/`A` record for `ridgelineoutfitters.mooo.com` (FreeDNS / registrar) to point to the `centralus` endpoint.
* Verify `HTTP 200` on `/health` and confirm core storefront pages load.
* Notify stakeholders that service is restored in `centralus`.



---

## 4. Return-to-Primary (Failback) Procedure (`centralus` → `westus3`)

Only begin failback after **Azure Service Health** confirms `westus3` is fully healthy and stable for at least **2 consecutive hours**.

1. **Validate Primary Region Infrastructure:**
* Confirm all resources in `rg-ridgeline-prod-wus3` (`app-ridgeline-prod-wus3`, `ca-proxy-ridgeline-prod-wus3`, `sql-ridgeline-prod-wus3`, `kv-ridgeline-prod-64hvdp`) are online and healthy.
* If `westus3` suffered resource corruption, re-run `infra/main.bicep` against `rg-ridgeline-prod-wus3` to reconcile state.


2. **Schedule Brief Maintenance Window & Freeze Writes:**
* Notify stakeholders of a brief failback window (15–30 minutes) to prevent split-brain data loss.
* Place the `centralus` storefront into read-only/maintenance mode.


3. **Synchronize Data Back to `westus3`:**
* Export or geo-restore the active `sqldb-ridgeline-georestore` database from `sql-ridgeline-prod-cus` back into `sql-ridgeline-prod-wus3` (`sqldb-ridgeline-prod-wus3`).
* Verify row counts and application connectivity in `westus3`.


4. **Cut Over DNS Back to `westus3` & Verify:**
* Repoint `ridgelineoutfitters.mooo.com` DNS back to the `westus3` proxy endpoint.
* Confirm `HTTP 200` on `[https://ridgelineoutfitters.mooo.com/health](https://ridgelineoutfitters.mooo.com/health)` and verify `avail-ridgeline-prod-health` reports green checks.


5. **Decommission Temporary `centralus` DR Resources:**
* Remove `SEC-7` delete locks on `rg-ridgeline-dr-cus` (`az lock list` / `az lock delete`), then delete `rg-ridgeline-dr-cus` (`az group delete --name rg-ridgeline-dr-cus --yes`) to stop DR billing.


6. **Post-Incident Review:**
* Record actual RTO, RPO, and root cause in the Operations Log (`OPS-8` / `BCD-5`) and update this plan with any lessons learned.
