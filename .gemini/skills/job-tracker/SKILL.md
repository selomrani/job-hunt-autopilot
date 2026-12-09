---
name: job-tracker
description: Log submitted job applications into the Google Sheets tracker and keep the live Dashboard formulas up to date.
---

# Job Tracker Skill

## Spreadsheet Layout
- **Tab 1: `Applications`** (Main log, frozen row 1 + columns A:B, filter on `A:K`)
  - Columns: `# | Offer Title | Company | Offer Type | Domain | Platform | Status | City | Date Applied | Summary / Key Stack & Mission | Offer Link`
  - Use `=HYPERLINK("<url>","Open Offer")` for `Offer Link`.
- **Tab 2: `Dashboard`** (Live analytics)
  - Uses `COUNTA`, `COUNTIF`, `SUM`, and percentage formulas referencing `Applications!A2:K500`.

## Logging New Applications
1. Read `Applications!A2:A500` to find the next row number and `#` index.
2. Write the new row(s) using `gsheets mutate batch <SPREADSHEET_ID> -f rows.json`.
3. Apply matching row height (`36px`), `Roboto 9pt`, `WRAP` on Title & Summary, and `CLIP` on other columns.
4. Validated dropdown values:
   - **Offer Type:** `CDI`, `CDD / Freelance`, `Stage Pré-embauche`, `Stage PFE`, `Stage`, `Candidature spontanée`
   - **Domain:** `AI / GenAI / Data`, `Full Stack / Dev`, `Hybrid (AI + Full Stack)`, `Other`
   - **Platform:** `Stagiaires.ma`, `LinkedIn`, `Indeed`, `Email / Direct`
   - **Status:** `En attente`, `Action Required`, `Viewed`, `Interview`, `Offer`, `Rejected`
