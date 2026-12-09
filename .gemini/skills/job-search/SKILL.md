---
name: job-search
description: Search and deduplicate junior/entry-level AI, Data, and Full Stack job offers across Stagiaires.ma, LinkedIn, and Indeed.
---

# Job Search Skill

## Workflow
1. **Check existing tracker first:** Read `Applications!B2:C200` and `Applications!K2:K200` from the Google Sheet (using `gsheets readonly read`) so you never return offers the candidate already applied to.
2. **Search by platform:**
   - **Stagiaires.ma:** Use the browser agent to sweep contract filters (`CDI`, `CDD`, `Premier Emploi`, `Stage Pré-embauche`) and keywords (`IA`, `AI`, `GenAI`, `Data`, `Full Stack`, `Python`, `React`, `Next.js`).
   - **LinkedIn:** Use the browser agent with `Easy Apply` + `Entry level / Internship` filters in Morocco (or EMEA/Worldwide Remote).
   - **Indeed / Gmail Alerts:** Read job-alert emails via `gmail readonly search` or search `ma.indeed.com`.
3. **Filter strictly:**
   - Keep **0–2 years** / Junior / Entry-level / Stage PFE / Stage Pré-embauche.
   - Exclude closed postings (`Not currently accepting applications`) and 3+ year senior roles.
4. **Output format:** Return a deduplicated table with:
   - Role Title, Company, Contract Type, City & Work Mode, Posted Recency, 1-line Tech Stack summary, and Direct URL.
