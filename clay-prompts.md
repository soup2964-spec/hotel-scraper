# Clay Copy-Paste Prompts — Hotel GM Workflow

Use these directly in Clay columns. Replace `{{column_name}}` with your actual column references via Clay's variable picker.

---

## Claygent — Find GM (fallback when LinkedIn search misses)

**Column name:** `Find GM via Claygent`  
**Run condition:** Only if `Find People` column is empty AND `website` is not empty

```
You are researching a specific hotel property for B2B outreach.

Property: {{business_name}}
Website: {{website}}
City: {{city}}, {{state}}
Phone: {{phone}}

Task: Find the General Manager (or Hotel General Manager) of THIS specific property — not someone at the parent brand's corporate headquarters.

Search the hotel website's "About", "Team", "Leadership", or "Contact" pages. Also check LinkedIn for people who list this exact property as their current employer.

Return ONLY valid JSON with no markdown:
{
  "full_name": "First Last",
  "title": "General Manager",
  "linkedin_url": "https://www.linkedin.com/in/...",
  "source": "website|linkedin|news"
}

If you cannot find a General Manager for this specific property, return:
{"full_name": null, "title": null, "linkedin_url": null, "source": null}
```

---

## Claygent — Find domain when website is missing

**Column name:** `Find Website from Name`  
**Run condition:** `website` is empty

```
Find the official website URL for this hotel property:

Business name: {{business_name}}
Address: {{address}}
City: {{city}}

Return ONLY the root domain URL (e.g. https://www.hotelname.com). 
If this is a major chain property without its own site, return the property-specific page on the brand site.
If no website exists, return "none".
```

---

## Find People — Search parameters

Use in **Actions → Find People at These Companies**:

| Parameter | Value |
|-----------|-------|
| Job titles | `General Manager`, `Hotel General Manager`, `Hotel Manager` |
| Seniority | Manager, Director |
| Max results per company | 1 |
| Location | `{{city}}, {{state}}` (pull from linked hotel row) |

---

## Waterfall email — Input mapping

When configuring **Work Email (Waterfall)**:

| Input field | Source column |
|-------------|---------------|
| LinkedIn Profile URL | `linkedin_url` from People table |
| Full Name | `full_name` |
| Company Domain | `website` (domain only) from linked Hotels table |
| Job Title | `title` |

**Provider order:** Apollo → Hunter → Dropcontact → Findymail

---

## AI outbound opener (optional post-enrichment)

**Column name:** `Personalized Opener`

```
Write a 1-sentence cold email opener for a General Manager at a hotel.

Hotel: {{business_name}} in {{city}}
GM: {{full_name}}
Google rating: {{rating}} ({{review_count}} reviews)

Reference something specific about their property (recent reviews, location, property type). 
Do not mention that you scraped their data. Keep it under 25 words. No greeting.
```

---

## Filter formulas

**Valid outreach row:**
```
AND(
  NOT(ISBLANK(email)),
  OR(CONTAINS(LOWER(title), "general manager"), CONTAINS(LOWER(title), "hotel manager")),
  NOT(CONTAINS(LOWER(email_status), "invalid"))
)
```

**Exclude corporate-domain matches (franchise hotels):**
```
NOT(OR(
  CONTAINS(LOWER(website), "marriott.com"),
  CONTAINS(LOWER(website), "hilton.com"),
  CONTAINS(LOWER(website), "ihg.com"),
  CONTAINS(LOWER(website), "hyatt.com")
))
```
> Adjust this list based on whether you're targeting independents only or all properties.
