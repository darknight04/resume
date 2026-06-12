# Resume Toolkit — Riya Haché

A personal resume management and job-search toolkit powered by Claude Code agent workflows.
Maintains master resume templates, generates job-tailored versions, and produces Google dorks
for targeted job hunting.

---

## Project Structure

```
resume/
├── resume-c.html                        # Master template — clean, single-column, ATS-best
├── .agent/workflows/
│   ├── tailor-made-resume.md            # Workflow: AI-tailors resume to a job description
│   ├── generate-cover-letter.md         # Workflow: Generates a <100-word cover letter
│   └── generate-job-dorks.md            # Workflow: Generates Google search dorks for job hunting
├── versions/
│   ├── tailored/                        # Output dir (gitignored) — tailored resumes go here
│   └── cover_letter/                    # Output dir (gitignored) — cover letters go here
└── README.md
```

---

## Resume Version

| File | Style | ATS | Use Case |
|---|---|---|---|
| `resume-c.html` | Clean, justified, single-column | ✅ Best | Default for all applications |

The resume includes a hidden ATS optimization block (invisible to readers, extractable by
ATS text parsers) with full keyword coverage of your tech stack, achievements, and target roles.

---

## Converting HTML to PDF

### Recommended: Playwright (clean, no headers/footers)

**One-time setup:**
```bash
pip3 install playwright
python3 -m playwright install chromium
```

**Convert:**
```bash
python3 convert_to_pdf.py resume-c.html
# or specify output name:
python3 convert_to_pdf.py resume-c.html riya-hache-resume.pdf
```

### Alternative: Browser Print Dialog

1. Open `resume-c.html` in Chrome
2. `Ctrl+P`
3. Destination → Save as PDF
4. More settings → uncheck **Headers and footers**
5. Margins → **None** (the `@page` CSS handles margins)
6. Save

---

## Agent Workflows

These `.agent/workflows/` files run as slash commands inside Claude Code.

### Workflow 1: Tailor Resume to a Job Description

Rewrites summary, reorders skills and bullets by JD relevance, updates ATS block.
Never fabricates experience.

```
Tailor my resume for this job: [paste full JD here], save as resume-[company]-[role]
```

**Output:** `versions/tailored/resume-[company]-[role].html`

---

### Workflow 2: Generate Cover Letter

Generates a plain-text cover letter under 100 words — no filler, only content from your resume.

```
Generate a cover letter for this job: [paste full JD here], save as coverletter-[company]-[role]
```

**Output:** `versions/cover_letter/coverletter-[company]-[role].txt`

---

### Workflow 3: Generate Google Dorks for Job Hunting

Generates optimized Google search queries targeting specific ATS platforms and job boards.

```
Generate job dorks for full-time roles in Canada
```

---

## .gitignore (recommended)

```
versions/tailored/
versions/cover_letter/
*.pdf
```
