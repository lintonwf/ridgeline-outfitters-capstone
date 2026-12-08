# Ridgeline Outfitters — Cloud Infrastructure & Storefront (CPTR 445 Capstone)

Production-ready, multi-tier cloud web application and Infrastructure-as-Code (IaC) repository for **Ridgeline Outfitters**, built and operated on Microsoft Azure within a strict **$50/month** budget cap.

* **Live Storefront:** `https://ridgelineoutfitters.mooo.com` (Health: `/health` | Version: `/version`)
* **Primary Region:** West US 3 (`westus3` — `rg-ridgeline-prod-wus3`)
* **Validated DR Region:** West Central US (`westcentralus` — Cold-Site IaC + Azure SQL RA-GRS Geo-Restore)
* **Forecasted Spend:** `$31.61/month` (Budget cap: `$50.00/month`, `CostCenter=RO-IT-001`)

---

## Architecture Overview
* **Networking (`NET-1` – `NET-7`):** Single VNet (`10.0.0.0/16`) segmented into four `/24` subnets (`snet-proxy`, `snet-web`, `snet-app`, `snet-data`) with explicit default-deny NSGs, zero exposed SSH/RDP ports, custom front-end DNS, Private DNS (`privatelink.database.windows.net`), and HTTPS/TLS 1.2+ enforcement.
* **Compute & Filtering (`ARC-1`, `ARC-2`, `ARC-5`, `OPS-4`):**
  * **Edge Proxy:** Caddy reverse proxy on Azure Container Apps (`ca-proxy-ridgeline-prod-wus3`) with KEDA HTTP autoscaling (`1 → 5 → 1` replicas validated under load).
  * **Web Tier:** Node.js storefront on Azure App Service (`app-ridgeline-prod-wus3` and staging `app-ridgeline-stage-wus3` on `asp-ridgeline-prod-wus3`, 2x Basic `B1` Linux).
  * **API Tier:** Internal-only Node.js API on Azure Container Apps (`ca-api-ridgeline-prod-wus3`).
* **Data & Secrets (`ARC-3`, `ARC-4`, `SEC-2`, `SEC-3`, `SEC-7`):** Azure SQL Database (`sqldb-ridgeline-prod-wus3`, Basic 5 DTU) with Private Endpoint only and TDE; Azure Storage (`stridgelineprod64hvdp`, Hot/LRS, HTTPS-only); Azure Key Vault (`kv-ridgeline-prod-64hvdp`) with RBAC, User-Assigned Managed Identity (`id-ridgeline-prod-wus3`), and `CanNotDelete` locks.
* **Governance, Monitoring & DR (`SEC-8`, `SEC-9`, `OPS-1` – `OPS-10`, `BCD-1` – `BCD-7`):**
  * **Observability:** Centralized Log Analytics (`log-ridgeline-prod-wus3`, 30-day interactive + 90/180-day archive tiers), Application Insights Standard availability test (`100%` measured uptime vs. `99.5%` internal SLA), 3 baseline-calibrated alert rules (`ag-ridgeline-ops`), and a 3-zone Operations Dashboard.
  * **Governance:** Azure Policy (`CostCenter` tag enforcement), `$50` Azure Budget (`50% / 80% / 100%` alerts), Microsoft Defender for Cloud (Foundational CSPM), and ITIL change management (`CHG-001` – `CHG-003`).
  * **Disaster Recovery:** Validated in-region SQL Point-in-Time Restore (`~2m 42s`) and end-to-end Cold-Site failover + cross-region SQL Geo-Restore in `westcentralus` (`~46m 41s` vs. `4-hour` RTO target).

---

## Repository Structure
```text
├── .github/workflows/ci-cd.yml     # Secret scan, Bicep validation, unit tests, Staging → Prod promotion
├── docs/
│   ├── evidence/                   # Labeled CLI outputs, logs & screenshots (AUT, NET, SEC, OPS, BCD)
│   ├── ops/                        # Change management log (OPS-8) & Business Continuity Plan (BCD-7)
│   ├── phase4-rollout-patching.md  # Rollout strategy, patching schedule & rollback notes
│   └── sec-compliance-notes.md     # Security, RBAC, key management & PCI DSS mapping notes
├── infra/
│   ├── main.bicep                  # Root IaC orchestration template
│   ├── main.bicepparam             # Environment parameters (CostCenter, naming, tags)
│   └── modules/                    # Modular Bicep templates (network, compute, database, security, monitoring, governance)
└── src/
    ├── web/                        # Node.js storefront web app & unit tests
    └── api/                        # Node.js backend API service, Dockerfile & unit tests
```

---

## Quick Start & Deployment
1. **Run Unit Tests Locally:**
   ```bash
   cd src/web && npm test
   cd ../api && npm test
   ```
2. **Deploy Infrastructure (Bicep):**
   ```bash
   export MSYS_NO_PATHCONV=1
   export SQL_ADMIN_PASSWORD='<YourStrongPassword>'
   az deployment group create \
     --resource-group rg-ridgeline-prod-wus3 \
     --template-file infra/main.bicep \
     --parameters infra/main.bicepparam
   ```
3. **Verify Production Health & Version:**
   ```bash
   curl -sS [https://ridgelineoutfitters.mooo.com/health](https://ridgelineoutfitters.mooo.com/health)
   curl -sS [https://ridgelineoutfitters.mooo.com/version](https://ridgelineoutfitters.mooo.com/version)
   ```

---

## AI Tools & Assistance Disclosure
This project was developed with assistance from **VS Code**, **GitHub Copilot**, and **Google AI (Gemini)** for modular Bicep authoring, troubleshooting Azure CLI/policy/quota/runtime constraints, generating unit tests, drafting operational/DR documentation, and organizing verification evidence. All infrastructure deployments, live tests, security controls, and cost decisions were executed and validated directly by the author.
