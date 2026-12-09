# Job Hunt Autopilot

A reusable, agent-ready repository of **skills, workflows, email templates, and Google Sheets tracker schemas** for automating job discovery, tailored applications, and application tracking — built for **Antigravity** and compatible with any AI coding agent.

## Repository Structure

```text
job-hunt-autopilot/
├── AGENTS.md                              # Universal agent rules & candidate profile config
├── README.md                              # This guide
├── .gemini/
│   └── skills/
│       ├── job-search/SKILL.md            # Multi-platform job discovery (Stagiaires.ma, LinkedIn, Indeed)
│       ├── job-apply/SKILL.md             # Safe 1-click / Easy Apply & email application workflow
│       └── job-tracker/SKILL.md           # Google Sheets tracker & live Dashboard automation
├── templates/
│   ├── email-application-fr.md            # Targeted French application email template
│   ├── email-application-en.md            # Targeted English application email template
│   └── tracker-schema.json                # Sheet columns, dropdowns, and status colors
└── automations/
    └── daily-job-digest.json              # Antigravity scheduled sidecar template (cron)
```

## Quick Start with Antigravity

1. **Open this folder as your active workspace** in Antigravity.
2. **Customize `AGENTS.md`** with your own profile details, target roles, GitHub URL, and Google Sheet ID.
3. **Connect plugins** (in Antigravity Plugins Manager) if you want automated email & spreadsheet logging:
   - **Gmail** (`gmail` CLI) — for sending/drafting application emails and reading job alerts.
   - **Google Sheets** (`gsheets` CLI) — for logging every application and updating live KPIs.
4. **Ask Antigravity** anything using natural language:
   - *"Search LinkedIn and Stagiaires.ma for new junior AI & Full Stack offers"*
   - *"Apply to these offers using my CV and flag any custom questions"*
   - *"Send an application email for this offer and log it in my tracker"*
   - *"Set up the daily job-search automation at 12:00 PM"*
