# Workflow: Tailor Resume to a Job Description

## Purpose
Optimize `resume-c.html` for a specific job posting. Reorders content by relevance,
rewrites the summary to mirror JD language, updates the hidden ATS block.
Never fabricates experience, dates, companies, or skills the candidate does not have.

---

## Instructions for Claude Code

1. Read `resume-c.html` in full.
2. Read the job description provided by the user.
3. Identify the top 8–12 keywords and phrases from the JD (role title, required tools,
   responsibilities, seniority signals).
4. Apply the following changes — **only from the allowed list below**:

### Allowed changes
| What | How |
|---|---|
| Professional summary | Rewrite to mirror JD language and target role title |
| Skills order | Reorder within each skills row so JD-matching tools appear first |
| Bullet points per role | Reorder bullets so most JD-relevant ones appear first |
| Hidden ATS block | Fully rewrite to match this specific JD's keywords, tools, and role |
| HTML `<title>` tag | Set to: `Riya Haché — [Company Name]` |

### Forbidden changes
- Do not add skills, tools, companies, or metrics not present in the source resume
- Do not change dates, company names, or role titles
- Do not modify HTML structure, CSS, or layout
- Do not change contact information

5. Save the tailored file to:
   `versions/tailored/resume-[company]-[role].html`
   (use lowercase, hyphens, no spaces — e.g. `resume-clio-bi-analyst.html`)

6. Confirm what was changed in 3–5 bullet points.

---

## Usage

Paste into Claude Code:

```
Tailor my resume for this job: [paste full JD here], save as resume-[company]-[role]
```

Add `"both versions"` to also generate a `-b` variant if you have one.
