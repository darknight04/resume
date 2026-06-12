# Workflow: Generate Cover Letter

## Purpose
Generate a concise, plain-text cover letter under 100 words using only content
traceable to `resume-c.html`. No filler, no fabrication.

---

## Instructions for Claude Code

1. Read `resume-c.html` in full.
2. Read the job description provided by the user.
3. Identify the 2–3 strongest alignment points between the resume and JD.
4. Write a single-paragraph cover letter following these rules:

### Rules
- Strictly **under 100 words**
- **Plain text only** — no headers, no bullet points, no markdown
- Only use content present in `resume-c.html` — never invent metrics or experience
- Mirror 2–3 key phrases from the JD naturally
- Open with the most relevant credential or achievement, not "I am writing to apply"
- Close with a forward-looking line (no "thank you for your time" clichés)

5. Save to: `versions/cover_letter/coverletter-[company]-[role].txt`

---

## Usage

Paste into Claude Code:

```
Generate a cover letter for this job: [paste full JD here], save as coverletter-[company]-[role]
```
