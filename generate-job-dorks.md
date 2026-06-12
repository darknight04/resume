# Workflow: Generate Google Dorks for Job Hunting

## Purpose
Read your resume, extract your tech stack, seniority level, and role keywords,
then generate optimized Google search queries targeting specific ATS platforms and job boards.

---

## Instructions for Claude Code

1. Read `resume-c.html`.
2. Extract:
   - Target role titles (Senior Data Analyst, BI Analyst, Marketing Analytics, Senior Analytics)
   - Top tools (SQL, Python, Tableau, Power BI, Snowflake, SAS)
   - Seniority: Senior / Mid-Senior
   - Location: Toronto, Ontario, Canada (hybrid/remote)
3. Generate dork queries for each platform below.

---

## ATS Platforms to Target
Greenhouse, Lever, Ashby, Workday, SmartRecruiters, BambooHR, iCIMS, Jobvite, Teamtailor

## Job Boards to Target
LinkedIn Jobs, Indeed, Wellfound, RemoteOK, WeWorkRemotely

---

## Output Format

Group queries by platform in markdown code blocks, ready to copy-paste into Google.

### Example format:
```
# Greenhouse
site:boards.greenhouse.io "senior data analyst" "tableau" "SQL" Canada

# Lever
site:jobs.lever.co "BI analyst" "Snowflake" "Toronto"
```

---

## Usage

Paste into Claude Code:

```
Generate job dorks for [full-time/contract] roles in [Canada/Toronto/remote]
```
