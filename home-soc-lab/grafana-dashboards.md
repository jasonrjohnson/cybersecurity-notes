# Grafana Dashboards — Home SOC Phase 2

Grafana at `http://192.168.1.21:3000`  
Data sources: OpenSearch (Wazuh), Loki, IRIS API (via Infinity plugin)

---

## Existing Dashboards

| Dashboard | Source | Status |
|-----------|--------|--------|
| Wazuh Summary | OpenSearch | Live |
| IRIS SOC Dashboard | IRIS API | Phase 2 — this guide |

---

## Setup — Already Completed

| Step | Status |
|------|--------|
| Install Infinity plugin (`grafana-cli plugins install yesoreyeram-infinity-datasource`) | Done |
| Configure IRIS API data source in Grafana | Done |
| Verify health check passes | Done |

### IRIS API Data Source Settings (for reference)

| Setting | Value |
|---------|-------|
| Name | `IRIS API` |
| Base URL | `https://192.168.1.22` |
| Auth | Custom headers |
| Header 1 | `Authorization: Bearer <your_api_key>` |
| Header 2 | `Content-Type: application/json` |
| TLS | Skip TLS verify (self-signed cert) |
| Allowed hosts | `https://192.168.1.22` |

### Confirmed Working API Endpoints

| Purpose | Method | Endpoint | Root Path |
|---------|--------|----------|-----------|
| List all cases | GET | `https://192.168.1.22/manage/cases/list` | `data` |
| List all alerts | GET | `https://192.168.1.22/alerts/filter` | `data.alerts` |

---

## Dashboard: IRIS SOC Dashboard

One dashboard combining IRIS cases and AI-enriched alerts in a single view.

**To create the dashboard:**
1. In Grafana, click **Dashboards** in the left sidebar
2. Click **New** (top right) → **New dashboard**
3. Click the **settings gear icon** (top right of the dashboard)
4. Set **Name** to `IRIS SOC Dashboard`
5. Set **Description** to `DFIR-IRIS cases and AI-enriched Wazuh alerts`
6. Click **Save dashboard**

---

## Section 1 — Cases Panels

---

### Panel 1 — Open Cases (Stat)

**What it shows:** A single number showing how many cases are currently open.

**Step 1 — Add the panel:**
1. Click **Add** (top right of dashboard) → **Visualization**
2. In the top-left dropdown, select **IRIS API** as the data source

**Step 2 — Configure the Infinity query:**
1. Set **Type** → `JSON`
2. Set **Parser** → `Frontend`
3. Set **Source** → `URL`
4. Set **Format** → `Table`
5. Set **Method** → `GET`
6. Set **URL** → `https://192.168.1.22/manage/cases/list`
7. Set **Root/Rows path** → `data`

**Step 3 — Add columns** (click **+ Add column** for each):

| Selector | Name | Type |
|----------|------|------|
| `case_id` | `case_id` | Number |
| `case_name` | `case_name` | String |
| `state_name` | `state_name` | String |
| `owner` | `owner` | String |
| `case_open_date` | `case_open_date` | String |

8. Click **Run query** — confirm both cases appear in the preview table at the bottom

**Step 4 — Add transformations** (click the **Transformations** tab, then **Add transformation** for each):

Transformation 1:
- Select **Filter data by values**
- Field: `state_name`
- Condition: `Equals`
- Value: `Open`
- Click the checkmark to confirm

Transformation 2:
- Select **Reduce**
- Mode: `Reduce all fields`
- Calculations: check `Count` only (uncheck everything else)

Transformation 3:
- Select **Filter fields by name**
- Uncheck every field except `case_id (count)`

**Step 5 — Set visualization type:**
1. In the right panel, click the visualization dropdown at the top
2. Select **Stat**

**Step 6 — Configure the Stat panel (right panel options):**
1. Under **Panel options** → Title: `Open Cases`
2. Under **Value options** → Show: `Calculate` → Calculation: `Last *`
3. Under **Thresholds** (click **+ Add threshold**):
   - Base: Green
   - Add threshold at `5` → Yellow
   - Add threshold at `10` → Red
4. Under **Standard options** → Unit: `none`

**Step 7 — Save:**
1. Click **Apply** (top right)
2. Drag the panel to the top-left of the dashboard
3. Click the **Save icon** (floppy disk top right of dashboard)

---

### Panel 2 — Total Cases (Stat)

**What it shows:** Total number of cases ever created in IRIS (all time).

**Step 1 — Add the panel:**
1. Click **Add** → **Visualization**
2. Select **IRIS API** as the data source

**Step 2 — Configure the Infinity query** (same as Panel 1):
1. Type: `JSON`
2. Parser: `Frontend`
3. Source: `URL`
4. Format: `Table`
5. Method: `GET`
6. URL: `https://192.168.1.22/manage/cases/list`
7. Root/Rows path: `data`

**Step 3 — Add the same columns as Panel 1**

**Step 4 — Add transformations:**

Transformation 1:
- Select **Reduce**
- Mode: `Reduce all fields`
- Calculations: `Count` only

Transformation 2:
- Select **Filter fields by name**
- Keep only `case_id (count)`

> Note: No filter transformation this time — we want ALL cases, not just open ones.

**Step 5 — Set visualization:**
- Select **Stat**

**Step 6 — Configure:**
1. Title: `Total Cases`
2. Thresholds: leave default (no color coding needed)
3. Unit: `none`

**Step 7 — Save:**
1. Click **Apply**
2. Place to the right of Panel 1

---

### Panel 3 — Cases by State (Pie Chart)

**What it shows:** Donut chart breaking down cases by their current state (Open, Closed, etc.).

**Step 1 — Add the panel:**
1. Click **Add** → **Visualization**
2. Select **IRIS API**

**Step 2 — Infinity query** (same cases endpoint):
1. Type: `JSON`
2. Parser: `Frontend`
3. Source: `URL`
4. Format: `Table`
5. Method: `GET`
6. URL: `https://192.168.1.22/manage/cases/list`
7. Root/Rows path: `data`

**Step 3 — Add columns:**

| Selector | Name | Type |
|----------|------|------|
| `case_id` | `case_id` | Number |
| `state_name` | `state_name` | String |

**Step 4 — Add transformations:**

Transformation 1:
- Select **Group by**
- Group by field: `state_name`
- Under `case_id`, set calculation to `Count`

**Step 5 — Set visualization:**
- Select **Pie chart**

**Step 6 — Configure:**
1. Title: `Cases by State`
2. Under **Pie chart options** → Type: `Donut`
3. Under **Legend** → Placement: `Right`

**Step 7 — Save:**
1. Click **Apply**
2. Place to the right of Panel 2

---

### Panel 4 — Open Cases Table

**What it shows:** A detailed table listing all currently open cases with a clickable link to open each case directly in IRIS.

**Step 1 — Add the panel:**
1. Click **Add** → **Visualization**
2. Select **IRIS API**

**Step 2 — Infinity query:**
1. Type: `JSON`
2. Parser: `Frontend`
3. Source: `URL`
4. Format: `Table`
5. Method: `GET`
6. URL: `https://192.168.1.22/manage/cases/list`
7. Root/Rows path: `data`

**Step 3 — Add columns:**

| Selector | Name | Type |
|----------|------|------|
| `case_id` | `case_id` | Number |
| `case_name` | `case_name` | String |
| `state_name` | `state_name` | String |
| `owner` | `owner` | String |
| `case_open_date` | `case_open_date` | String |

**Step 4 — Add transformations:**

Transformation 1:
- Select **Filter data by values**
- Field: `state_name`
- Condition: `Equals`
- Value: `Open`

Transformation 2:
- Select **Organize fields**
- Drag fields to this order: `case_id`, `case_name`, `state_name`, `owner`, `case_open_date`
- Rename `case_open_date` to `Opened`
- Rename `state_name` to `State`

**Step 5 — Set visualization:**
- Select **Table**

**Step 6 — Configure:**
1. Title: `Open Cases`
2. Under **Column width** → set to `Auto`
3. Add a data link on `case_name`:
   - In the right panel, scroll down to **Data links**
   - Click **+ Add link**
   - Title: `Open in IRIS`
   - URL: `https://192.168.1.22/case?cid=${__data.fields.case_id}`
   - Enable **Open in new tab**

**Step 7 — Save:**
1. Click **Apply**
2. Stretch this panel to full width below the stat panels

---

## Section 2 — Alerts Panels

| Panel | Status |
|-------|--------|
| Panel 5 — Total Alerts (Stat) | **Done** |
| Panel 6 — Unreviewed Alerts (Stat) | **Done** |
| Panel 7 — Alert Volume Over Time (Time Series) | **Done** |
| Panel 8 — Recent Alerts Table | Pending |

---

### Panel 5 — Total Alerts (Stat)

**What it shows:** Total number of AI-enriched alerts received from Wazuh.

**Step 1 — Add the panel:**
1. Click **Add** → **Visualization**
2. Select **IRIS API**

**Step 2 — Infinity query:**
1. Type: `JSON`
2. Parser: `Frontend`
3. Source: `URL`
4. Format: `Table`
5. Method: `GET`
6. URL: `https://192.168.1.22/alerts/filter`
7. Root/Rows path: `data.alerts`

**Step 3 — Add columns:**

| Selector | Name | Type |
|----------|------|------|
| `alert_id` | `alert_id` | Number |
| `alert_title` | `alert_title` | String |
| `severity.severity_name` | `severity` | String |
| `status.status_name` | `status` | String |
| `alert_creation_time` | `alert_creation_time` | String |
| `alert_tags` | `alert_tags` | String |

8. Click **Run query** — confirm all 7 alerts appear

**Step 4 — Add transformations:**

Transformation 1:
- Select **Reduce**
- Mode: `Reduce all fields`
- Calculations: `Count` only

Transformation 2:
- Select **Filter fields by name**
- Keep only `alert_id (count)`

**Step 5 — Set visualization:**
- Select **Stat**

**Step 6 — Configure:**
1. Title: `Total Alerts`
2. Thresholds:
   - Base: Green
   - Add at `10` → Yellow
   - Add at `25` → Red
3. Unit: `none`

**Step 7 — Save:**
1. Click **Apply**
2. Place below the Open Cases table, on the left

---

### Panel 6 — New/Unreviewed Alerts (Stat)

**What it shows:** Count of alerts with status "New" — alerts not yet triaged by an analyst.

**Step 1 — Add the panel:**
1. Click **Add** → **Visualization**
2. Select **IRIS API**

**Step 2 — Infinity query** (same as Panel 5):
1. Type: `JSON`
2. Parser: `Frontend`
3. Source: `URL`
4. Format: `Table`
5. Method: `GET`
6. URL: `https://192.168.1.22/alerts/filter`
7. Root/Rows path: `data.alerts`

**Step 3 — Add the same columns as Panel 5**

**Step 4 — Add transformations:**

Transformation 1:
- Select **Filter data by values**
- Field: `status`
- Condition: `Equals`
- Value: `New`

Transformation 2:
- Select **Reduce**
- Mode: `Reduce all fields`
- Calculations: `Count` only

Transformation 3:
- Select **Filter fields by name**
- Keep only `alert_id (count)`

**Step 5 — Set visualization:**
- Select **Stat**

**Step 6 — Configure:**
1. Title: `Unreviewed Alerts`
2. Thresholds:
   - Base: Green
   - Add at `5` → Yellow
   - Add at `15` → Red
3. Unit: `none`

**Step 7 — Save:**
1. Click **Apply**
2. Place to the right of Panel 5

---

### Panel 7 — Alert Volume Over Time (Time Series)

**What it shows:** A time series bar chart showing how many alerts were created per day — lets you spot spikes in activity.

**Step 1 — Add the panel:**
1. Click **Add** → **Visualization**
2. Select **IRIS API**

**Step 2 — Infinity query:**
1. Type: `JSON`
2. Parser: `Frontend`
3. Source: `URL`
4. Format: `Table`
5. Method: `GET`
6. URL: `https://192.168.1.22/alerts/filter`
7. Root/Rows path: `data.alerts`

**Step 3 — Add columns:**

| Selector | Name | Type |
|----------|------|------|
| `alert_id` | `alert_id` | Number |
| `alert_creation_time` | `alert_creation_time` | Time |

> Important: Set `alert_creation_time` type to **Time** — this enables Grafana to group by time.

**Step 4 — Add transformations:**

Transformation 1:
- Select **Group by**
- Group by field: `alert_creation_time`
- Under `alert_id`, set calculation to `Count`

**Step 5 — Set visualization:**
- Select **Time series**

**Step 6 — Configure:**
1. Title: `Alert Volume Over Time`
2. Under **Graph styles**:
   - Style: `Bars`
   - Line width: `1`
   - Fill opacity: `80`
3. Under **Standard options** → Unit: `short`
4. Under **Legend** → Mode: `Hidden`

**Step 7 — Save:**
1. Click **Apply**
2. Stretch to full width below the two stat panels

---

### Panel 8 — Recent Alerts Table

**What it shows:** A full table of all alerts with title (including AI severity prefix), status, creation time, and tags. Each alert title is clickable and opens directly in IRIS.

**Step 1 — Add the panel:**
1. Click **Add** → **Visualization**
2. Select **IRIS API**

**Step 2 — Infinity query:**
1. Type: `JSON`
2. Parser: `Frontend`
3. Source: `URL`
4. Format: `Table`
5. Method: `GET`
6. URL: `https://192.168.1.22/alerts/filter`
7. Root/Rows path: `data.alerts`

**Step 3 — Add columns:**

| Selector | Name | Type |
|----------|------|------|
| `alert_id` | `alert_id` | Number |
| `alert_title` | `alert_title` | String |
| `severity.severity_name` | `severity` | String |
| `status.status_name` | `status` | String |
| `alert_creation_time` | `alert_creation_time` | Time |
| `alert_tags` | `alert_tags` | String |
| `alert_source_ref` | `rule` | String |

**Step 4 — Add transformations:**

Transformation 1:
- Select **Organize fields**
- Set display order: `alert_id`, `alert_title`, `severity`, `status`, `alert_creation_time`, `rule`, `alert_tags`
- Rename `alert_creation_time` to `Created`
- Rename `alert_title` to `Alert`
- Hide `alert_id` (toggle the eye icon off — we only need it for the data link URL)

Transformation 2:
- Select **Sort by**
- Field: `Created`
- Order: Descending

**Step 5 — Set visualization:**
- Select **Table**

**Step 6 — Configure:**
1. Title: `Recent Alerts (AI Triaged)`
2. Under **Column styles** → select `status` column:
   - Display mode: **Color background**
   - Add value mappings:
     - `New` → Red background
     - `Assigned` → Orange
     - `In Progress` → Yellow
     - `Closed` → Green
3. Add a data link on `Alert` column:
   - Scroll to **Data links** in right panel
   - Click **+ Add link**
   - Title: `Open in IRIS`
   - URL: `https://192.168.1.22/alerts?alert_id=${__data.fields.alert_id}`
   - Enable **Open in new tab**

**Step 7 — Save:**
1. Click **Apply**
2. Stretch to full width at the bottom of the dashboard

---

## Final Dashboard Layout

```
Row 1 (Cases):
┌──────────────┬──────────────┬──────────────────────────┐
│  Open Cases  │ Total Cases  │    Cases by State (pie)  │
│    (stat)    │   (stat)     │                          │
└──────────────┴──────────────┴──────────────────────────┘
Row 2 (Cases table):
┌─────────────────────────────────────────────────────────┐
│                  Open Cases Table                       │
└─────────────────────────────────────────────────────────┘
Row 3 (Alerts stats):
┌──────────────┬──────────────────────────────────────────┐
│ Total Alerts │      Unreviewed Alerts                   │
│   (stat)     │         (stat)                           │
└──────────────┴──────────────────────────────────────────┘
Row 4 (Alerts trend):
┌─────────────────────────────────────────────────────────┐
│              Alert Volume Over Time                     │
└─────────────────────────────────────────────────────────┘
Row 5 (Alerts table):
┌─────────────────────────────────────────────────────────┐
│           Recent Alerts (AI Triaged)                    │
└─────────────────────────────────────────────────────────┘
```

---

## Troubleshooting

### "Requested URL not allowed" error
- Go to **Connections → Data Sources → IRIS API → Security tab**
- Ensure `https://192.168.1.22` is in the **Allowed Hosts** list (must include `https://`)

### Panel shows multiple "1" values instead of a single count
- The Reduce transformation is counting every column
- Add a **Filter fields by name** transformation after Reduce
- Keep only the `<fieldname> (count)` field

### Time series panel shows no data
- Ensure `alert_creation_time` column type is set to **Time** in the Infinity column config
- Change time range (top right of dashboard) to **Last 7 days** or **Last 30 days**

### Nested fields like `severity.severity_name` show empty
- In the Infinity column Selector field, type exactly `severity.severity_name` (dot notation)
- Ensure Parser is set to `Frontend` not `UQL`

### Alert/case count stays at zero after filtering
- Check the exact string value being filtered — use a Table visualization first to see raw values
- For cases: filter `state_name = Open` (capital O)
- For alerts: filter `status = New` (capital N)

---

## Next Steps — Resume Here

### Immediate — Panel 8 (Remaining)
- [ ] **Panel 8 — Recent Alerts Table** — full instructions are in the Panel 8 section above

### After Panel 8 is complete
- [ ] Add MISP threat intel panel (events per feed over time) using Infinity + MISP API
- [ ] Add IRIS → Wazuh correlation panel (alert rule that triggered each case)

---

## Session Progress Log

| Date | Work Done |
|------|-----------|
| Feb 21, 2026 | Built Wazuh native dashboards (01–05 NDJSON), Unifi firewall decoder, CoreDNS adblock decoder, committed to git |
| Feb 23, 2026 | Infinity plugin installed, IRIS API data source configured, Cases panels 1–4 built (Open Cases, Total Cases, Cases by State, Open Cases Table) |
| Feb 23, 2026 | Alerts panels 5–7 built (Total Alerts, Unreviewed Alerts, Alert Volume Over Time). Paused before Panel 8. |
