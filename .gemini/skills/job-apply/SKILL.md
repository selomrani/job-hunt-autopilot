---
name: job-apply
description: Apply to shortlisted jobs via LinkedIn Easy Apply, Stagiaires.ma 1-click apply, or targeted email (Gmail), flagging custom questions for user review.
---

# Job Apply Skill

## Modes
1. **Stagiaires.ma (1-Click Apply):**
   - Clicking `Postuler` submits immediately using the candidate's saved profile and `CV.pdf`.
   - Always confirm the list with the user before running a batch.
   - Watch for `"Complétez votre candidature"` follow-up emails in Gmail (some recruiters redirect to LinkedIn or email).
2. **LinkedIn (Easy Apply):**
   - Select the newest uploaded CV.
   - Answer standard factual questions (location, work authorization, languages, known skills) truthfully from `AGENTS.md`.
   - If a custom/unknown question appears (salary, specific PFE topic, essay), **do not guess** — close the modal without submitting, record `NEEDS_USER_INPUT`, and list the exact question(s) for the user at the end.
   - Verify `"Application submitted"` before marking `APPLIED`.
3. **Email Applications (Gmail):**
   - Use `templates/email-application-fr.md` or `templates/email-application-en.md`.
   - Avoid generic openers (never start with *"Actuellement..."*). Be polite, concise, and tailored to the company/industry, and include the candidate's GitHub URL.
   - Write the Markdown body to a UTF-8 file and send via `gmail mutate send --to ... --subject ... --md --body-file ...` (or `gmail mutate create-draft` if unattended).
