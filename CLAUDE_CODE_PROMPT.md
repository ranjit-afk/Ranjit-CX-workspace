# Klarity CX Dashboard — Claude Code Prompt

## What we've built

A Zendesk support analytics dashboard for Klarity (klaritylaw.com), a SaaS company using Zendesk for customer support. The dashboard is currently a single-file Python proxy (`klarity_cx_proxy.py`) that:
- Serves an embedded HTML dashboard at `localhost:8080`
- Proxies Zendesk API calls server-side to avoid CORS issues
- Accepts Zendesk subdomain/email/API token via a config form
- Renders support metrics, charts, and tables from live Zendesk data

We need to convert this from a local Python proxy into a **live hosted web application**.

---

## Current Architecture

```
klarity_cx_proxy.py
  ├── Embedded base64-encoded HTML/JS dashboard (~82KB)
  ├── POST /set-creds → stores Zendesk credentials in memory
  ├── GET /zd-proxy?path=... → forwards requests to Zendesk API with auth
  └── GET / → serves the dashboard HTML
```

The HTML dashboard (client-side JS) does the following:
1. Collects Zendesk subdomain, email, API token from a config form
2. POSTs credentials to `/set-creds`
3. Fetches tickets from three Zendesk views via `/zd-proxy`:
   - AI Bot view: `25251640968348`
   - Live Chat view: `23607369574812`
   - Architect Emails view: `24101684048412`
   - Uses `?include=users` sideloading to get requester emails
4. Also fetches solved/closed tickets via search API for last 30 days (views only show open tickets)
5. Runs all categorization and analytics in the browser

---

## Dashboard Features

### Sections rendered:
1. **Summary stats** — Tickets Received, Open, Solved/Closed, Resolution Rate
2. **Ticket Breakdown** — Customer Raised vs Internal Teams tables (Open / Closed / Total by channel)
3. **Support Performance** — Resolution time by category (Median / Average / P90 in hours)
4. **Week-over-Week Chart** — Bar chart of ticket volume per week (Chart.js)
5. **Top Issues by Week** — Heatmap table of issue categories × week buckets

### Channel detection logic:
```javascript
// Channels: AI Bot, Live Chat, Email, Request Hub, Failed Ops
// AI Bot: subject contains "conversation with web user" OR tag includes "ai_agent"
// Live Chat: via.channel === "chat"
// Failed Ops: subject starts with "error running operation" AND requester email = architect@klarity.ai
// Request Hub (Internal): via.channel === "api" AND requester domain is @klaritylaw.com or @klarity.ai
// Email: fallback
```

### Issue categorization (regex on subject + tags):
- Architect Run Failure
- Unable to Login
- Token/Time Limits
- Concurrent Op Failure
- Timeouts & Flow Errors
- Screenshot/Image Errors
- AI Editor/Companion
- Endless Login Loop
- Backend Maintenance
- Feedback
- Others (fallback)

### Week bucketing:
```javascript
// Always uses Monday-aligned ISO weeks
function mondayOf(d) {
  const dt = new Date(d);
  dt.setHours(0,0,0,0);
  const day = dt.getDay();
  dt.setDate(dt.getDate() + (day===0 ? -6 : 1 - day));
  return dt;
}
function getLast4Weeks() {
  // Returns 4 Mon-Sun week buckets ending with current week
}
```

### Internal ticket detection:
```javascript
function isInternal(t) {
  const subj  = (t.subject || '').toLowerCase();
  const ch    = (t.via?.channel || '').toLowerCase();
  const email = t._req_email || '';
  const tags  = (t.tags || []).join(' ').toLowerCase();
  if (tags.includes('internal')) return true;
  if (/work request|has placed a work request/i.test(subj)) return true;
  if (ch === 'api' && isKlarityDomain(email)) return true;
  return false;
}
function isKlarityDomain(email) {
  return email.endsWith('@klaritylaw.com') || email.endsWith('@klarity.ai');
}
```

---

## What "hosting live" means for us

We want internal Klarity team members to access this dashboard at a real URL (e.g., `cx.klarity.ai` or similar) without running a local Python server. The dashboard should:

- Be accessible to authenticated Klarity users (internal tool)
- Still proxy Zendesk API calls server-side (can't expose the API token to the browser)
- Ideally store/manage Zendesk credentials securely (env vars or secrets manager)
- The Zendesk subdomain is `klaritylaw` — credentials are fixed (not per-user config)

---

## Hosting Options to Consider

### Option A: Simple server deployment
- Deploy `klarity_cx_proxy.py` on a small VPS/EC2 instance
- Add HTTPS via nginx + Let's Encrypt
- Run as a systemd service
- Hardcode or use env vars for Zendesk credentials (remove the config form)

### Option B: Deploy to Railway / Render / Fly.io
- Convert to a proper Python web app (Flask or FastAPI)
- Add `requirements.txt`
- Deploy with one-click to Railway/Render
- Use environment variables for `ZD_SUBDOMAIN`, `ZD_EMAIL`, `ZD_TOKEN`
- Remove the credential config form — credentials come from env vars

### Option C: Vercel / Cloudflare Workers (serverless)
- Convert the proxy to serverless functions
- Serve the HTML as a static file
- API routes handle the Zendesk proxy calls
- Use Vercel env vars for credentials

### Option D: Docker
- Wrap the Python proxy in a Dockerfile
- Deploy to any container hosting (ECS, Cloud Run, Railway, etc.)

---

## Key constraint: Zendesk API proxying

The dashboard MUST proxy Zendesk API calls server-side because:
1. Zendesk API doesn't allow browser CORS requests with token auth
2. The API token must stay server-side

The proxy pattern is simple:
```
GET /zd-proxy?path=/api/v2/views/12345/tickets.json
→ server fetches https://klaritylaw.zendesk.com/api/v2/views/12345/tickets.json
→ using Authorization: Basic base64(email/token:TOKEN)
→ returns JSON to browser
```

---

## Current proxy endpoints (to preserve):

```
GET  /                          → serve dashboard HTML
GET  /zd-proxy?path=<zd_path>  → proxy to Zendesk API
POST /set-creds                 → { subdomain, email, token } → store in memory
```

For a live hosted version, `/set-creds` can be eliminated if credentials are baked into the server via environment variables.

---

## The full HTML dashboard source

The dashboard HTML is the file `dashboard_v3.html` (82KB). Key dependencies:
- `https://fonts.googleapis.com/css2?family=DM+Sans:...` (Google Fonts)
- `https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js` (Chart.js)

Everything else is vanilla JS + inline CSS. No build step required.

---

## What I want you to build

Please convert this into a production-ready hosted application. Recommended approach:

**Flask + Railway/Render deployment** with:

1. `app.py` — Flask app replacing the Python `http.server`:
   - Reads `ZD_SUBDOMAIN`, `ZD_EMAIL`, `ZD_TOKEN` from environment variables
   - Serves `dashboard.html` at `/`
   - Proxies Zendesk at `/zd-proxy?path=...`
   - Removes the `/set-creds` endpoint (or keeps it as a no-op for compatibility)
   - Adds basic auth or IP restriction if needed for internal access

2. `dashboard.html` — the existing HTML with one change:
   - If credentials are server-managed, skip the config form and go straight to the dashboard

3. `requirements.txt`:
   ```
   flask
   requests
   gunicorn
   ```

4. `Procfile` or `railway.json` / `render.yaml` for deployment config

5. `.env.example`:
   ```
   ZD_SUBDOMAIN=klaritylaw
   ZD_EMAIL=your@email.com
   ZD_TOKEN=your_zendesk_api_token
   ```

6. Optional: Simple password protection (HTTP Basic Auth or a login token) since this is an internal tool

**The dashboard HTML file is attached. Please use it as-is — do not rewrite the front-end logic.**

---

## Additional context

- Company: Klarity (klaritylaw.com) — AI-first legal SaaS
- Zendesk subdomain: `klaritylaw`
- The dashboard is used by the CX team to review support ticket trends weekly
- It's presented to engineering/operations leadership regularly
- The three Zendesk view IDs are specific to Klarity's instance and should be treated as constants
- View IDs: AI Bot `25251640968348`, Live Chat `23607369574812`, Architect `24101684048412`

---

## Bugs already fixed in v3 (do not revert):

1. **Failed Ops detection**: `subject.startsWith('error running operation') AND requester === 'architect@klarity.ai'` (was OR before)
2. **Internal/Request Hub**: API channel + Klarity domain via `isKlarityDomain()` 
3. **Week alignment**: `mondayOf()` ensures weeks always start Monday
4. **User sideloading**: `?include=users` on view requests to get requester emails
5. **Proxy embeds correct 82KB HTML** (v2 accidentally embedded an older 39KB version)
