# ARCHIVED — Green Bier Sport Ventures Dashboard

> **This repository is archived and no longer maintained.**
>
> All active development has moved to **Azure DevOps** under the
> [`greenbiercapital / gbsv-dashboard`](https://dev.azure.com/greenbiercapital/gbsv-dashboard) project:
>
> | Repo | Purpose |
> |---|---|
> | `Early-Stage-Sport-Ventures-dashboardv2` | Dashboard, orchestrator, weekly lineup, picks UI |
> | `nba_gbsv_AZDO` | NBA prediction model |
> | `nfl_gbsv_AZDO` | NFL prediction model |
> | `ncaam_gbsv_azdo` | NCAAM prediction model |
> | `ncaaf_gbsv_AZDO` | NCAAF prediction model |
> | `mlb-gbsv-v1` | MLB prediction model |
>
> This GitHub repo contains a point-in-time snapshot of the static front-end
> and Azure Functions backend as of November 2026. It is kept for reference
> only — do not open PRs or issues here.

---

<details>
<summary>Original README (for reference)</summary>

## Green Bier Sport Ventures — Dashboard (Static Front-End)

This repo is a **static HTML/CSS/JS dashboard** hosted on **Azure Static Web Apps**.

### Entry pages

- `dashboard.html` → Dashboard / Active Picks page (uses API) - **Main entry point**
- `index.html` → redirect-only wrapper to `dashboard.html`
- `weekly-lineup.html` → Weekly Lineup page
- `odds-market.html` → Odds Market page

### Runtime configuration

Production runtime config is injected via:

- `client/config.js` (sets `window.APP_CONFIG`)

Key setting:

- `window.APP_CONFIG.API_BASE_URL` → point to the orchestrator container app FQDN (e.g. `https://<orchestrator>.azurecontainerapps.io/api`)

### Azure Static Web Apps

`staticwebapp.config.json` controls:

- routes/rewrites
- navigation fallback
- global security headers / CSP

Deploy the repository root as the app artifact (there is **no build step** required in this repo).

### Local dev

Any static server works. Examples:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080/dashboard.html`.

### Documentation

See [docs/README.md](docs/README.md) for the full documentation index.

</details>
