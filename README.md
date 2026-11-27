# CloudPulse – Cloud Infrastructure Monitoring Dashboard

A modern, responsive cloud-operations dashboard built with **React, TypeScript, Tailwind CSS and Recharts**. It monitors a **simulated** fleet of virtual machines — CPU, memory, storage, network, service health and alerts — and looks and behaves like a real cloud management console.

> ⚠️ **All data is simulated.** CloudPulse is not connected to any real cloud account. Every metric, instance and alert is generated in the browser, and the Start / Stop / Restart buttons only change simulated state.

---

## Features

| Area | What you get |
| --- | --- |
| **Dashboard** | Total / active / inactive VMs, avg CPU, memory, network, storage, active alerts, live charts, service health, top CPU consumers, recent alerts |
| **Resource monitoring** | Per-VM cards with CPU, memory, storage, network, live sparkline, quick actions, details drawer, search + status filters |
| **Analytics** | CPU line chart (avg/peak), memory area, network in/out, storage growth, storage capacity donut, fullest-volume bars; **1 h / 24 h / 7 d** ranges |
| **Alerts** | Critical / warning / info alerts generated from thresholds, severity + status filters, search, acknowledge, acknowledge-all, clear acknowledged, alert-rule reference |
| **Resource management** | Sortable, searchable, filterable instance table; details drawer; simulated Start / Stop / Restart with transitional states |
| **AI Cloud Assistant** | Chat panel with a built-in demo assistant (no key needed) that explains CPU, memory, networking, storage, alerts, cloud basics and reads live fleet context. Optional server-side proxy mode |
| **Settings** | 3 themes, 4 accent colors, refresh interval, notification preferences, profile placeholder, developer tools (simulate feed failure, reset data) |
| **About / Docs** | Purpose, cloud-monitoring primer, architecture diagram, tech stack, in-app documentation, roadmap |
| **UX quality** | Loading skeletons, empty states, error state with retry, toasts, keyboard-accessible controls, reduced-motion support, mobile drawer navigation |

## Tech stack

- **React 18** + **TypeScript** (strict)
- **Vite 5** build tooling
- **Tailwind CSS 3** with CSS-variable theming
- **Recharts 2** for charts
- **lucide-react** icons
- **Azure Static Web Apps** + **GitHub Actions** for hosting and CI/CD

## Architecture

```
┌──────────────┐   useCloud()   ┌───────────────┐    ticks     ┌────────────────────┐
│  React pages │ ─────────────▶ │ CloudContext  │ ───────────▶ │ Simulation engine  │
│ & components │ ◀───────────── │ state/actions │ ◀─────────── │ (synthetic data +  │
└──────┬───────┘   state        └───────────────┘   instances  │  alert rules)      │
       │                                                        └────────────────────┘
       │ question
       ▼
┌──────────────────┐  (optional)   ┌──────────────────┐        ┌──────────────┐
│ Assistant client │ ────────────▶ │ Server-side proxy│ ─────▶ │ LLM provider │
│ demo answers     │  VITE_ASSIST… │ (holds API key)  │        └──────────────┘
└──────────────────┘               └──────────────────┘

GitHub repo ──▶ GitHub Actions (npm ci, vite build) ──▶ Azure Static Web Apps (CDN)
```

### Project structure

```
cloudpulse/
├── .github/workflows/azure-static-web-apps.yml   CI/CD workflow
├── public/
│   ├── favicon.svg
│   └── staticwebapp.config.json                  SPA fallback + security headers
├── src/
│   ├── App.tsx                                   layout + hash router
│   ├── main.tsx · index.css · types.ts
│   ├── context/CloudContext.tsx                  global state, timers, actions
│   ├── lib/
│   │   ├── simulation.ts                         seed data, drift model, alert rules, history
│   │   ├── assistant.ts                          demo assistant + optional proxy client
│   │   └── format.ts
│   ├── components/
│   │   ├── ui/        Card, Badge, Meter, StatCard, States, Toggle, Drawer, RichText
│   │   ├── layout/    Sidebar, Topbar, ToastHost
│   │   ├── charts.tsx  chart theme + Sparkline
│   │   ├── InstanceActions.tsx · InstanceDrawer.tsx
│   └── pages/         Dashboard, Monitoring, Analytics, Alerts, Resources,
│                      Assistant, SettingsPage, About
├── index.html · package.json · vite.config.ts · tsconfig.json
├── tailwind.config.js · postcss.config.js · .env.example · .gitignore
└── README.md
```

---

## Setup & run locally

**Prerequisites:** Node.js 18+ (20 LTS recommended) and npm.

```bash
# 1. Install dependencies
npm install

# 2. Start the dev server (http://localhost:5173)
npm run dev

# 3. Type-check and build for production
npm run build

# 4. Preview the production build locally
npm run preview
```

Routes use the URL hash (`#/dashboard`, `#/alerts`, …) so refreshes and deep links work on any static host.

---

## Create a GitHub repository and upload the code

1. Sign in at <https://github.com> → **New repository** → name it `cloudpulse` → leave it empty (no README/.gitignore) → **Create repository**.
2. In your project folder:

```bash
git init
git add .
git commit -m "Initial commit: CloudPulse dashboard"
git branch -M main
git remote add origin https://github.com/<your-username>/cloudpulse.git
git push -u origin main
```

---

## Deploy to Azure Static Web Apps

1. Open the [Azure portal](https://portal.azure.com) → **Create a resource** → **Static Web App** → **Create**.
2. **Basics:** choose a subscription and resource group (create `cloudpulse-rg`), name the app `cloudpulse`, pick the **Free** plan and the nearest region.
3. **Deployment details:** source **GitHub** → **Sign in with GitHub** → pick your organization, the `cloudpulse` repository and branch `main`.
4. **Build details:** preset **Vite** (or *Custom*), then:
   - App location: `/`
   - API location: *(leave empty)*
   - Output location: `dist`
5. **Review + create** → **Create**.
6. Azure adds a workflow file to your repo (`.github/workflows/azure-static-web-apps-<name>.yml`) and stores a deployment token as a GitHub secret. **This repo already ships `azure-static-web-apps.yml`; if Azure creates its own, delete one of the two** so the site isn't built twice. If you keep the bundled file, add a repository secret named `AZURE_STATIC_WEB_APPS_API_TOKEN` (Static Web App → *Manage deployment token*; GitHub → *Settings → Secrets and variables → Actions*).
7. Watch the build under your repo's **Actions** tab. Every push to `main` redeploys automatically; pull requests get preview URLs.

### Test the deployed URL

1. Static Web App → **Overview** → click the **URL** (`https://<name>.azurestaticapps.net`).
2. Check that the dashboard loads and charts animate; the "Simulated data" badge is visible.
3. Navigate to every page and refresh on `#/alerts` — it should reload correctly.
4. Resources → Stop an instance, then Start it; Alerts → Acknowledge one; Settings → change theme.
5. Test on a phone (the sidebar becomes a slide-in menu).

---

## AI Cloud Assistant configuration

- **Default (no setup):** a built-in, rule-based demo assistant answers in the browser and reads the live simulated fleet state. It is labelled "Demo mode".
- **Real model (optional):** build a small **server-side** endpoint (for example an Azure Function) that holds your provider's API key, accepts `POST { "message": string, "context": string }` and returns `{ "reply": string }`. Set its URL as `VITE_ASSISTANT_ENDPOINT` at build time (GitHub → *Settings → Secrets and variables → Actions → Variables*, and pass it as `env` to the build step).
- **Never** place an API key in frontend code or in any `VITE_*` variable — those values are bundled into public JavaScript. If the endpoint is unreachable, the app falls back to demo answers and tells the user.

## Simulation model

Each running instance follows a mean-reverting random walk toward a baseline profile with noise and a ~4 % per-tick chance of a load spike. Memory drifts slowly, network scales with CPU, storage grows slightly. Alert thresholds (warning / critical): CPU 75 / 90 %, memory 80 / 90 %, storage 80 / 90 %. Duplicate alerts are suppressed until acknowledged plus a 45-second cool-down. Analytics history is generated from a seeded daily/weekly workload curve, with the latest point tracking live values.

---

## Screenshots checklist

Capture at 1440×900 (desktop) unless noted:

- [ ] Dashboard (full page, with charts populated)
- [ ] Dashboard — mobile view with the sidebar open (390 px)
- [ ] Resource monitoring cards, including one high-load (amber/red) card
- [ ] Instance details drawer
- [ ] Analytics — 1 hour, 24 hours and 7 days
- [ ] Analytics — storage donut + fullest volumes
- [ ] Alerts with critical / warning / info mix, and the filtered empty state
- [ ] Resources table sorted by CPU, plus a restarting instance
- [ ] AI assistant answering a question
- [ ] Settings — a different theme/accent applied
- [ ] Error state (Settings → Simulate data-feed failure)
- [ ] About → Architecture tab
- [ ] Azure portal showing the deployed Static Web App, and the live URL

## Future improvements

- Real telemetry (Azure Monitor / CloudWatch) through a read-only backend API
- Time-series persistence and custom date ranges
- User-defined alert rules and channels (email, Slack, webhooks)
- Microsoft Entra ID sign-in via Static Web Apps auth
- Real-LLM assistant through an Azure Functions proxy with rate limiting
- Cost analytics, anomaly detection and capacity forecasting
- Unit tests (Vitest + Testing Library) and end-to-end tests (Playwright)

---

## Project description (GitHub "About" / resume)

**GitHub description (short):**
> Responsive cloud infrastructure monitoring dashboard with simulated VMs, live charts, threshold alerts, instance management and an AI assistant — React, TypeScript, Tailwind, Recharts, deployed on Azure Static Web Apps.

**Resume bullets:**

- **CloudPulse – Cloud Infrastructure Monitoring Dashboard** *(React, TypeScript, Tailwind CSS, Recharts, Azure Static Web Apps, GitHub Actions)*
  - Designed and built a responsive, enterprise-style monitoring console that visualizes simulated CPU, memory, network and storage metrics across a 14-instance fleet with live updates and 1 h / 24 h / 7 d analytics.
  - Implemented a threshold-based alerting engine with severity filtering, de-duplication, acknowledgement workflow and toast notifications.
  - Built a reusable, strictly-typed component library and a context-driven simulation engine; added loading, empty and error states and accessible keyboard/ARIA behavior.
  - Created a demo-mode AI assistant with a secure server-side proxy design (no API keys in the client).
  - Set up CI/CD from GitHub to Azure Static Web Apps with SPA routing and security-header configuration.

## License

MIT — educational demo project. All infrastructure data is simulated.
