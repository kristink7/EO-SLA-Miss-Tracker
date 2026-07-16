# EO SLA Miss Tracker — Technical Requirements & Architecture

**Owner:** Enrollment Success, Vertex Education / Legacy Traditional Schools **Component:** EO SLA miss logging, root-cause analysis, and countermeasure tracking **Document version:** 1.0 **Last updated:** July 2026

---

## 1\. Purpose

The EO SLA Miss Tracker is an internal operations tool for the Enrollment Success team. It logs Enrollment Opportunity (EO) SLA misses — cases where first outreach to a prospective family exceeded the one-business-day service level — and drives a structured PDCA improvement loop: log the miss, cluster misses on a Pareto view, investigate the cluster's root cause using 5W2H and 5 Whys, assign a countermeasure, and verify the countermeasure holds for two consecutive weeks before closing it.

The tool deliberately separates **volume capture** (fast, high-throughput import of misses) from **analysis** (deliberate, low-volume investigation of clusters). It is not a performance-management system; root cause is treated as a system condition, never an individual.

---

## 2\. System overview

The application is a **single-file front end** backed by a **Google Sheet** through a **Google Apps Script Web App**. There is no traditional server, database, or build step.

┌──────────────────────┐     HTTPS (fetch)      ┌───────────────────────┐     ┌──────────────────┐

│  eo-sla-tracker.html │  ───────────────────►  │  Apps Script Web App  │ ──► │   Google Sheet    │

│  (browser, static)   │  ◄───────────────────  │      (Code.gs)        │ ◄── │  (4 tab "tables") │

└──────────────────────┘      JSON responses     └───────────────────────┘     └──────────────────┘

         │

         ├─ loads Geist font from Google Fonts (CDN)

         └─ loads SheetJS from cdnjs (CDN) for Excel import

Three moving parts:

| Layer | Technology | Responsibility |
| :---- | :---- | :---- |
| Front end | One static HTML file (HTML \+ CSS \+ vanilla JS) | All UI, all logic, Excel parsing, rendering |
| API | Google Apps Script (`Code.gs`) | Token auth, read/write the Sheet, tombstone deletes |
| Storage | Google Sheet, four tabs | Append-only system of record |

**Design consequence:** the front end holds all business logic. The backend is a thin, generic key-value-ish persistence layer that knows only its four table schemas. This keeps the deployable surface tiny (two files) and lets the tool run from any static host.

---

## 3\. Hosting & runtime requirements

### Front end

- **Any static host.** Production target is **Netlify** (manual folder deploy). No build pipeline, environment variables, or serverless functions are required.  
- The file must be served as `index.html` at the site root.  
- **Browser requirements:** any modern evergreen browser (Chrome, Edge, Firefox, Safari). Requires JavaScript enabled and outbound network access to Google Apps Script, Google Fonts, and cdnjs.  
- **No browser storage is used** for application data. A single non-sensitive cookie (`eo_theme`) stores the light/dark preference. All EO data lives in the Sheet.

### Backend

- A **Google account** with access to Google Sheets and Apps Script.  
- The Web App must be deployed with **Execute as: Me** and **Who has access: Anyone** (see §9).

### External dependencies (CDN)

| Dependency | Source | Purpose | Failure behavior |
| :---- | :---- | :---- | :---- |
| Geist font | `fonts.googleapis.com` | Typeface | Falls back to system sans-serif |
| SheetJS (xlsx 0.18.5) | `cdnjs.cloudflare.com` | Parse uploaded `.xlsx`/`.csv` | Bulk import disabled; a message directs the user to Quick Count; all other features work |

Both are optional to core function. The tool degrades gracefully if either CDN is unreachable.

---

## 4\. Data model

The Google Sheet holds four tabs, each acting as a table. Every tab shares four bookkeeping columns — `id`, `created`, `updated`, `deleted` — followed by table-specific columns. All cells are stored as **plain text** (the backend forces text format) so Sheets never reformats dates, long numeric IDs, or values like `<1 day`.

### 4.1 `misses`

The core record: one row per SLA miss.

| Column | Meaning |
| :---- | :---- |
| `id` | Unique record id (generated client-side) |
| `created`, `updated`, `deleted` | Bookkeeping (see §5) |
| `eo_id` | HubSpot contact reference. A full HubSpot URL, a bare Contact ID, or a tag marker for quick-count rows |
| `specialist` | Assigned Enrollment Success specialist, or `Unassigned` |
| `campus` | **Stores the STATE value** (AZ/NV/SC/TX, or verbatim for out-of-region/Unknown). The column is named `campus` for historical reasons; the UI labels it "State" everywhere |
| `source` | EO source channel |
| `arrival` | EO arrival timestamp (`YYYY-MM-DDTHH:MM`) or date-only (`YYYY-MM-DD`) |
| `first_outreach` | First-outreach timestamp (reference only; not used for calculations) |
| `hours_over` | Overage **bucket** (`<1 day`, `1–2 days`, `2–3 days`, `3+ days`). A typed category, never computed by the app |
| `category` | Miss category (drives the Pareto). Imported rows default to `Uncategorized (bulk entry)` |
| `notes` | Free text, plus a provenance note for imported/quick rows |
| `investigation_id` | Links the miss to an investigation, if clustered |

**Naming note for maintainers:** the `campus` column now carries **State**. This was a deliberate no-migration choice — reusing the existing column avoided a backend/schema change. If the Sheet is ever rebuilt from scratch, `campus` may be renamed `state`, but the front end currently reads and writes `campus`.

### 4.2 `investigations`

One row per root-cause investigation (one per cluster, not per miss).

`id`, `created`, `updated`, `deleted`, `title`, `status`, `w_what`, `w_where`, `w_when`, `w_who`, `w_why`, `h_how`, `h_howmany`, `why1`–`why5`, `root_cause`.

The `w_*` and `h_*` columns are the 5W2H fields; `why1`–`why5` are the 5 Whys ladder.

### 4.3 `countermeasures`

One row per countermeasure.

`id`, `created`, `updated`, `deleted`, `investigation_id`, `description`, `type`, `owner`, `due`, `metric`, `baseline`, `target`, `status`.

### 4.4 `verification`

Weekly verification readings for a countermeasure. A countermeasure may close only after two consecutive weeks at target.

`id`, `created`, `updated`, `deleted`, `countermeasure_id`, `week_of`, `actual`, `at_target`, `note`.

---

## 5\. Persistence semantics

The backend is **append-only with latest-wins collapsing** and **tombstone deletes**:

- **Every save appends a new row.** Records are never edited in place.  
- On read, rows are grouped by `id` and only the **last** row written for each `id` is kept. This makes edits safe and gives a naive audit trail (older versions remain in the sheet).  
- **Deletes are tombstones:** a delete appends a row with `deleted = '1'`. On read, tombstoned ids are dropped. Data is never physically removed by the app.  
- `created` is set once (first write); `updated` is set on every write; both are ISO timestamps assigned server-side.

**Implication:** the Sheet grows over time even as the visible record count stays stable. This is expected. Periodic manual cleanup of superseded/tombstoned rows can be done directly in Sheets if size becomes a concern, but is not required for correctness.

---

## 6\. API contract

The Apps Script Web App exposes two endpoints. Every request must carry the shared `token`. Responses are JSON with an `ok` boolean.

### `GET` — read

Query parameters: `token`, `action`, optional `table`.

| `action` | Effect | Response |
| :---- | :---- | :---- |
| `status` | Health check \+ row counts per table | `{ ok, counts: { misses, investigations, countermeasures, verification } }` |
| `fetch` | Return all four tables (or one, if `table=` given) | `{ ok, data: { misses:[…], … } }` |

Example health check:

GET https://…/exec?action=status\&token=YOUR\_TOKEN

→ { "ok": true, "counts": { "misses": 0, "investigations": 0, "countermeasures": 0, "verification": 0 } }

### `POST` — write

Body is JSON with `token`, `table`, `action`, and a payload.

| `action` | Payload | Effect |
| :---- | :---- | :---- |
| `save` | `record` (one) or `records` (array) | Append record(s); returns the saved rows with server-assigned `id`/`created`/`updated` |
| `delete` | `id` | Append a tombstone row for that id |

Auth failures return `{ ok: false, error: 'Bad token' }`. Unknown tables/actions return a descriptive error. The front end treats any non-`ok` response, or a network failure, as "save failed / working offline" and keeps a local copy so nothing is lost mid-session.

---

## 7\. Front-end structure

The single HTML file contains five tab "pages," a top navigation bar, and a fixed status bar.

| Tab | Purpose |
| :---- | :---- |
| **Daily** | At-a-glance summary of the most recent day with activity — misses by arrival date, plus investigations and countermeasures created that day |
| **Add misses** | Three entry modes: **Bulk import** (Excel/CSV), **Quick count** (typed counts per agent for a day), **Single miss** (full detail form) |
| **Pareto** | Filters, KPIs, category Pareto with vital-few highlighting, arrival day×hour heatmap, "cut by" breakdowns, weekly trend, and a filtered table that can spin up an investigation |
| **Investigations** | 5W2H \+ 5 Whys editor; links clusters of misses to a single root cause |
| **Countermeasures** | Countermeasure editor with weekly verification and the two-consecutive-weeks closing rule |

### Theming

- Palette, typography, and navigation mirror the LTS GTM house style (deep-navy nav, cream page, white hairline cards, slate-blue data bars, crimson active accent).  
- A **light/dark toggle** switches between the light LTS theme and a dark "command deck" theme. The choice persists per browser in the `eo_theme` cookie and respects the OS `prefers-color-scheme` on first visit.  
- All colors are CSS variables re-pointed per theme, so both modes stay consistent.

---

## 8\. Bulk import pipeline

The bulk importer is built for the **"Live EO status" HubSpot export** (contact-level rows).

1. **Read.** The file is parsed in the browser via SheetJS. The importer auto-selects the "Live EO status" tab if present.  
2. **Auto-map.** Columns are matched by header name — Contact ID, State, Arrived, Status, Owner — with manual override selectors if a layout shifts. The status value to import defaults to `missed`.  
3. **Filter.** Only rows whose status equals the chosen value (`missed`) become records.  
4. **Transform.**  
   - State full names are normalized to abbreviations (`Arizona → AZ`); out-of-region and `Unknown` values are kept verbatim.  
   - Blank Owner ⇒ `Unassigned` (a routing defect, tagged and scoped out of specialist analysis but still imported by default).  
   - Arrival timestamps are parsed to `YYYY-MM-DDTHH:MM`, so imported misses appear on the day×hour heatmap.  
   - Overage (`hours_over`) is intentionally left blank on import.  
   - Category defaults to `Uncategorized (bulk entry)`; real categorization happens during investigation.  
5. **Deduplicate.** A row is skipped if an existing miss shares its Contact ID **and** arrival day, so re-uploading an overlapping export never double-counts.  
6. **Preview & confirm.** A preview shows new vs. skipped rows, an Unassigned count, and a per-import summary before anything is written.

**Quick count** is the no-file fallback: choose a day, type each agent's count, optionally set a state/source; each count becomes that many individual (date-only) records. These carry no arrival time and are the only records excluded from the hour heatmap.

### HubSpot linking

Imported misses store the **Contact ID**. If a HubSpot portal ID is configured (`HUBSPOT_PORTAL`), the tracker renders a one-click link to the contact; otherwise it shows the bare Contact ID. The export does not contain the portal ID, so this is a manual, optional configuration.

---

## 9\. Configuration reference

Three constants at the top of the `<script>` block in the HTML control connectivity:

| Constant | Meaning | Notes |
| :---- | :---- | :---- |
| `API_URL` | The Apps Script Web App `/exec` URL | Changes only if a **new** deployment is created |
| `API_TOKEN` | Shared secret | **Must exactly match** `TOKEN` in `Code.gs` |
| `HUBSPOT_PORTAL` | HubSpot portal (hub) ID | Blank by default; set to enable clickable contact links |

Team reference lists (specialists, states, sources, categories, overage buckets) are also constants near the top of the script and can be edited directly.

In the backend, `Code.gs` line 15 holds the matching `TOKEN`.

**Security model — read this.** The shared token is embedded in the HTML and is therefore visible to anyone who can view the page source. It is a **courtesy lock, not authentication.** Real access control comes from hosting the page behind Netlify password protection (or Netlify Identity). Additionally: **store only EO references — never student or family PII** (names, phone numbers, emails) in the tracker. The bulk importer is designed around this: it stores the HubSpot Contact ID/link, not the contact's personal details.

---

## 10\. Deployment runbook

### 10.1 First-time backend setup (Apps Script)

1. Open the Google Sheet that will be the database.  
2. **Extensions → Apps Script.** Delete any stub code and paste the entire contents of `Code.gs`.  
3. Set the `TOKEN` value (line 15\) to a long random string. **Record it** — the front end must use the identical value.  
4. **Deploy → New deployment → Web app.**  
   - Execute as: **Me**  
   - Who has access: **Anyone** — *not* "Anyone with Google account."  
5. Authorize the scopes when prompted.  
6. Copy the **Web app URL** (ends in `/exec`).  
7. Smoke-test in a browser: `https://…/exec?action=status&token=YOUR_TOKEN` A healthy response is `{"ok":true,"counts":{…}}`. This first call also creates the four tabs as a side effect.

**Apps Script note:** the private helper functions (those ending in `_`) are hidden from the Run menu by design. You do not run them manually — deploying and hitting the smoke-test URL triggers authorization and tab creation.

### 10.2 Front-end configuration

1. In `eo-sla-tracker.html`, set `API_URL` to the `/exec` URL.  
2. Set `API_TOKEN` to the same token as `Code.gs`.  
3. Leave `HUBSPOT_PORTAL` blank unless you have the portal ID.  
4. **Local test:** open the file in a browser and watch the status bar. It should read **"Loaded — 0 misses…"** with a green indicator. "Load failed" means the tokens don't match or the deployment access isn't "Anyone" — fix before deploying.

### 10.3 Netlify deploy

1. Rename the file to **`index.html`**.  
2. Netlify → **Add new site → Deploy manually**.  
3. Drag the **folder** containing `index.html` onto the drop zone (a folder, not the bare file).  
4. Decline any offer to add a build step or AI scaffolding — this is a plain static file.  
5. Enable protection: **Site configuration → Access & security → Visitor access → Password protection** (or Netlify Identity for per-person logins). Without this the URL is public.

### 10.4 Token rotation (do before go-live, and periodically)

1. Generate a new long random token.  
2. Paste it into `Code.gs` (`TOKEN`, line 15\) **and** the HTML (`API_TOKEN`).  
3. **Redeploy the Apps Script:** Deploy → Manage deployments → edit (pencil) → Version: **New version** → Deploy. *Editing `Code.gs` alone does nothing until redeployed.*  
4. Re-upload the updated `index.html` to Netlify.  
5. Reload and confirm the status bar shows "Loaded."

Reusing (editing) the existing deployment keeps the same `/exec` URL. Creating a **new** deployment issues a new URL — if you do that, update `API_URL` too.

---

## 11\. Operational notes

- **Backups / export:** the top-nav **Export** button downloads the full dataset as JSON; **Import** reloads it locally (does not write to the Sheet). Useful for offline snapshots and for moving data if the Sheet is ever rebuilt.  
- **Offline behavior:** if the backend is unreachable, saves are kept in memory for the session and the status bar flags "working offline." Export before closing to avoid losing unsaved work.  
- **Sheet growth:** append-only means the Sheet accumulates superseded and tombstoned rows. Harmless; clean up manually in Sheets if needed.  
- **No student PII** belongs in this system — enforce this in onboarding and spot-check the `notes` field.

---

## 12\. File inventory

| File | Role |
| :---- | :---- |
| `index.html` (from `eo-sla-tracker.html`) | The entire front-end application |
| `Code.gs` | Apps Script backend; paste into the Sheet's Apps Script project |
| `SOP-EO-SLA-Miss-RCA.docx` | Standard operating procedure for the PDCA workflow |
| `eo-sla-quick-reference.html` | One-page desk reference |
| `TECHNICAL-REQUIREMENTS.md` / `.docx` | This document |

