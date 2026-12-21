# SiteOps AI — Construction Site Operations & Native ServiceNow AI Agent

A custom ServiceNow Scoped Application (`x_2352311_siteop_0`) built natively on a free Personal Developer Instance (PDI) that turns unstructured daily construction field logs into governed ServiceNow workflows—automatically creating **Material Requests**, **Safety Incidents** linked to Knowledge Management SOPs, **Flow Designer** manager approvals, and **8:00 AM AI Daily Manager Briefings**.

**Author:** Uppalapati Karthikeya Varma (ServiceNow CSA | CAD)  
**Links:** [GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FUKV-95) · [LinkedIn](https://www.google.com/search?q=https%3A%2F%2Flinkedin.com%2Fin%2Fukv95)

## Problem Statement

Construction site supervisors typically submit daily updates as messy, unstructured free text covering weather delays, material shortages, and safety hazards. Office managers lose hours manually reading logs, raising procurement requests, checking safety procedures, and tracking cumulative site delays.

**SiteOps AI** solves this natively inside ServiceNow—combining a dedicated `/siteops` Service Portal with an in-platform AI Agent orchestration engine (`sn_ws.RESTMessageV2` + Gemini function calling), role-based ACLs, idempotent tool execution, and full audit logging.

## Architecture

```mermaid
flowchart TD
    A["/siteops Service Portal (Record Producer + GlideAjax)"] --> B["Daily Site Log (x_2352311_siteop_0_daily_log)"]
    B -->|"Async Business Rule (ai_status = pending)"| C["SiteOpsAgentOrchestrator (Script Include)"]
    B -->|"Re-run AI Triage UI Action"| C
    C -->|"RESTMessageV2 + Retry Backoff"| D["Gemini API (Function Calling)"]
    D -->|"Structured Tool Calls"| E["SiteOpsToolRunner (Allowlisted & Idempotent)"]
    E --> F["Material Request (MREQ) -> Flow Designer Approval"]
    E --> G["Safety Incident (SFTY) + KB SOP Auto-Link"]
    E --> H["AI Summary + Site Delay Rollup"]
    C --> I["AI Execution Log (AILOG Audit Trail)"]
    J["Scheduled Job (Daily 08:00 AM)"] --> C
    C -->|"Event + Email Notification"| K["Daily Site Manager Briefing"]
```

## Data Model (5 Custom Tables)

| Table | Internal Name | Prefix | Extends | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Construction Site** | `x_2352311_siteop_0_site` | `SITE` | — | Site master data (`site_code` unique, `location`, `site_manager`, `status`, `total_delay_hours`) |
| **Daily Site Log** | `x_2352311_siteop_0_daily_log` | `DLOG` | — | Field logs (`site`, `submitted_by`, `log_date`, `raw_notes`, `delay_occurred`, `delay_hours`, `ai_status`, `ai_summary`) |
| **Material Request** | `x_2352311_siteop_0_materialreq` | `MREQ` | `task` | Procurement requests (`material_name`, `quantity`, `material_urgency`, `estimated_cost`) + inherited task/approval fields |
| **Safety Incident** | `x_2352311_siteop_0_safetyissue` | `SFTY` | `task` | Safety hazard tracking (`hazard_type`, `severity`, `kb_sop` reference to `kb_knowledge`) |
| **AI Execution Log** | `x_2352311_siteop_0_ai_log` | `AILOG` | — | Tamper-resistant audit trail (`tools_called`, `records_created`, `execution_time_ms`, `status`, `raw_response`) |

## Key ServiceNow Capabilities Demonstrated

- **Dedicated Service Portal (`/siteops`):** Custom portal theme, homepage (`siteops_home`) with live `GlideAggregate` KPI cards (`siteops_kpi_cards`), recent AI triage feed (`siteops_recent_logs`), direct Record Producer submission, and in-portal Manager Approvals.
- **Client & Server Scripting:** `SiteOpsSiteAjax` (`AbstractAjaxProcessor` + `GlideAggregate`) powering real-time site metadata & open safety counts on the portal form, paired with Catalog & Table UI Policies (`delay_occurred` → conditional mandatory `delay_hours`).
- **Native AI Agent Orchestration:** `SiteOpsAgentOrchestrator` and `SiteOpsToolRunner` Script Includes using `sn_ws.RESTMessageV2` with allowlisted Gemini function declarations, encrypted `password2` API key storage (`Private = true`), configurable `gemini_model` system property, transient `503`/`429` retry handling, and idempotent updates on re-runs.
- **Security & Governance (ACLs):** Least-privilege scoped roles (`supervisor`, `manager` inheriting `supervisor`, and `safety_officer`), admin-only write ACLs on `ai_summary`/`ai_status`, and read-only manager access to `AI Execution Log`.
- **Flow Designer & Scheduled Automation:** Automated `Material Request Approval` Flow routing high-urgency or high-cost (`> 50,000`) requests to the `Site Manager` and notifying the original log submitter; daily 8:00 AM `Scheduled Script Execution` generating prioritized AI site briefings.
- **Import Sets & Knowledge Management:** CSV bulk ingestion of construction sites with `Coalesce = true` on `site_code` (`Transform Map`), plus automated Knowledge Base SOP linking on safety incidents.

## Engineering Challenges Solved

- **Task Urgency Collision:** Because `Material Request` extends `task` (where `urgency` is restricted to `1–3`), introduced a dedicated `material_urgency` choice field that dynamically syncs to `task.urgency`.
- **Idempotent AI Re-runs:** Prevented duplicate `MREQ`/`SFTY` records and double-counted `total_delay_hours` when managers click **Re-run AI Triage** by matching existing records per `daily_log` and checking prior `ai_status`.
- **Resilient External AI Calls:** Externalized the LLM model name to `x_2352311_siteop_0.gemini_model` for zero-code model upgrades and added automatic retry backoff for transient HTTP `503`/`429` responses.
- **Scoped Record Producer Portability:** Replaced the `CheckBox` variable (`delay_occurred`) with a `Yes/No` variable to avoid recurring cross-scope `$0` price record conflicts during app reinstalls.

## Setup on a ServiceNow PDI

1. **Import via Studio:** Open **System Applications > Studio**, select **Import From Source Control**, and link this repository.
2. **Configure System Properties (`sys_properties.list`):**
   - `x_2352311_siteop_0.gemini_api_key` — paste your Gemini API key (stored encrypted as `password2`, `Private = true`).
   - `x_2352311_siteop_0.gemini_model` — set your active Gemini model (e.g., `gemini-3.5-flash-lite`).
3. **Load Sample Sites:** Upload `sites_import.csv` via **System Import Sets > Load Data** and run the `SiteOps Construction Site Import` Transform Map (coalesce on `site_code`), then assign a `Site Manager` to active sites.
4. **Publish Safety SOPs:** Publish Knowledge Articles in `kb_knowledge` covering scaffolding, electrical, heavy equipment leaks, and PPE so safety incidents auto-link matching SOPs.
5. **Launch the Portal:** Open `https://<your-instance>.service-now.com/siteops` and submit a daily site log to test the full pipeline.

## Demo Screenshots

> Add your captured PDI screenshots to `docs/screenshots/` to render them below:

- **SiteOps Portal Dashboard (`/siteops`):** `(https://drive.google.com/file/d/1Nw_T73HMqEpveNLxE8B_4b1yUAHeX39u/view?usp=sharing)`
- **Daily Site Log AI Triage & Related Lists:** `(https://drive.google.com/file/d/1C0sByVqRHmBxtpZViLsQtBbO2q3SqSuu/view?usp=sharing)`
- **Manager Approval in Flow Designer / Portal:** `(https://drive.google.com/file/d/1Ji3BldW2ti_S23kciQLhh4ygfgPZ_dlv/view?usp=sharing)`
- **8:00 AM AI Daily Manager Briefing (`sys_email`):** `(https://drive.google.com/file/d/1ihvpkzOZ3n4kwINkge5IXrqbmXmUrxYm/view?usp=sharing)`
