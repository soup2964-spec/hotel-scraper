# Hotel GM Outreach — Google Maps + Clay Workflow

Automated pipeline to build a hyper-targeted list of hotel General Managers with verified business emails.

**Stack:** Clay (Google Maps scrape → LinkedIn people search → waterfall email enrichment)  
**Estimated yield:** 200–800 hotels per city, 30–60% GM match rate, 40–70% email hit rate on matches

---

## Prerequisites

| Tool | Purpose | Cost |
|------|---------|------|
| [Clay](https://clay.com) | Orchestration hub | Free tier available; credits for enrichments |
| [Serper.dev](https://serper.dev) | Google Maps API access | 2,500 free queries, then paid |
| Hunter / Apollo / Dropcontact | Waterfall email providers | Billed per Clay credit or BYO API keys |

---

## Architecture (3 linked tables)

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────────┐
│  Table 1        │     │  Table 2             │     │  Table 3            │
│  City Inputs    │────▶│  Hotels (Google Maps)│────▶│  General Managers     │
│                 │     │                      │     │  + Verified Emails    │
└─────────────────┘     └──────────────────────┘     └─────────────────────┘
```

---

## Step 1 — Start from Clay's Google Maps template

1. Open Clay's official Claybook template:  
   [Turn Google Maps listings into a target account list](https://www.clay.com/claybooks/turn-google-maps-listings-into-a-target-account-list-with-contacts-and-emails)
2. Click **Copy template** to duplicate it into your workspace.
3. The template creates **4 tables** — you'll customize the enrichment tables for hotels + GMs.

---

## Step 2 — Connect Serper (Google Maps scraper)

1. Create a [Serper.dev](https://serper.dev) account.
2. Copy your API key.
3. In the template table, paste the key into the **Google 1**, **Google 2**, and **Google 3** columns (each column handles a batch of cities to stay under Clay's 50k row limit per table).

---

## Step 3 — Load your target cities

Import `cities.csv` from this folder, or paste cities manually.

| Column | Value |
|--------|-------|
| `city` | Houston, Austin, Dallas, Miami, … |
| `search_query` | `Hotels in [City Name]` |

**Search query format (critical):** Use exactly `"Hotels in Houston"` — not "hotel" or "lodging". Google Maps returns full property listings with websites and phone numbers.

Run the Google Maps columns. Each city typically returns **200–800 hotel rows** with:
- Business name
- Address
- Phone
- Website URL
- Google rating / review count

> **Note:** Rows without a website will skip people/email enrichment. Filter them out or run a Claygent domain-finder column first.

---

## Step 4 — Clean the Hotels table

Add these formula/filter columns before people search:

| Column | Logic |
|--------|-------|
| `Has Website` | `website` is not empty |
| `Is Hotel` | Name does NOT contain: "Motel 6", "Super 8" (optional — tighten ICP) |
| `Dedupe Key` | `LOWER(TRIM(business_name)) + city` — dedupe on this |

**Recommended filter view:** `Has Website = true` → this becomes your input for Step 5.

---

## Step 5 — Find General Managers (LinkedIn via Clay)

This replaces the template's default "find owner" Claygent step with a structured people search.

### Option A — Recommended: "Find People at These Companies"

1. Open your **Hotels** table.
2. Click **Actions** (top right) → **Find People at These Companies**.
3. Configure:

| Setting | Value |
|---------|-------|
| Table Reference | Hotels table (filtered view with websites) |
| Company Identifier | **Company domain** (from website column) |
| Job Title | `General Manager` |
| Additional titles (optional) | `Hotel Manager`, `Managing Director` |
| Location (optional) | Match hotel city for accuracy |
| Max people per company | `1` |

4. Clay creates a linked **People** table with GM profiles including:
   - Full name
   - Job title
   - LinkedIn URL
   - Company link back to hotel row

### Option B — Claygent fallback (when LinkedIn search misses)

For rows where Find People returns empty, add a Claygent column:

```
Using the company website {{website}} and business name {{business_name}} in {{city}}:

Find the person with title "General Manager" or "Hotel General Manager" at this specific hotel property (not the parent brand corporate office).

Return JSON:
{
  "full_name": "",
  "title": "",
  "linkedin_url": ""
}

If no GM is found, return null for all fields.
```

Run Claygent only on rows where the people search column is empty.

---

## Step 6 — Waterfall email enrichment

On the **People / GMs** table:

1. Click **Add enrichment** → search **Work Email**.
2. Select **Waterfall enrichment**.
3. Input columns (in priority order):
   - `LinkedIn URL` (best accuracy)
   - `Full Name`
   - `Company Domain` (from linked hotel row)
4. Provider stack (recommended order):

| Priority | Provider | Notes |
|----------|----------|-------|
| 1 | Apollo | Strong US B2B coverage |
| 2 | Hunter.io | Good domain-pattern matching |
| 3 | Dropcontact | EU + pattern inference |
| 4 | Findymail / LeadMagic | High-verification-rate fallbacks |

5. Enable **email validation** on the waterfall output.
6. Add a formula column `Email Status`:
   - `valid` → ready for outreach
   - `catch-all` → use with caution
   - `invalid` / empty → exclude

---

## Step 7 — Quality filters before export

Create a final view with these filters:

```
✓ Email Status = valid
✓ Title contains "General Manager" OR "Hotel Manager"
✓ Company domain is not a brand corporate domain (e.g. exclude marriott.com for individual properties — use property-specific domains)
```

**Export columns:**
- Hotel Name, Address, City, Phone, Website
- GM Full Name, Title, LinkedIn URL
- Verified Email

Export as CSV or push directly to your sequencer (Instantly, Smartlead, HubSpot, etc.) via Clay's native integrations.

---

## Step 8 — Scale to more cities

1. Add rows to the City Inputs table.
2. Re-run Google Maps columns (only new cities consume Serper credits).
3. People search and email enrichment auto-run on new hotel rows if you enable **auto-run** on those columns.

**Credit budgeting (rough):**
- Google Maps scrape: ~1 Serper credit per city
- Find People: ~1–3 Clay credits per hotel
- Waterfall email: ~2–8 Clay credits per person (depends on provider stack depth)

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Wrong person returned (corporate vs property) | Add hotel city to people search location filter; use property website domain not brand domain |
| No GM found | Expand titles to include "Hotel Manager", "Managing Director"; run Claygent fallback |
| Email not found | Ensure LinkedIn URL + company domain are both mapped as waterfall inputs |
| Duplicate hotels across cities | Dedupe on `business_name + address` before people search |
| Franchise properties map to parent company | Use Google Maps business name + city in Claygent prompt to scope to local property |

---

## Quick-start checklist

- [ ] Clay account created
- [ ] Google Maps template copied
- [ ] Serper API key connected
- [ ] `cities.csv` imported
- [ ] Google Maps columns run
- [ ] Hotels filtered to rows with websites
- [ ] "Find People at These Companies" run with title = General Manager
- [ ] Waterfall Work Email enrichment run
- [ ] Valid emails exported

---

## Files in this folder

| File | Purpose |
|------|---------|
| `cities.csv` | Seed city list with search queries |
| `clay-prompts.md` | Copy-paste prompts for Claygent and filters |
| `WORKFLOW.md` | This guide |
