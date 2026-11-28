# ApplyQueue Jobs

A free, auto-updated index of US internships, co-ops, new-grad and early-career jobs, pulled directly from employers' public job boards (Greenhouse, Lever, Ashby, SmartRecruiters, Workday).

Every posting is classified by level and field, and early-career postings include what the description requires: GPA minimum, degree level, graduation window, citizenship or clearance, visa sponsorship, AI-use bans, pay range and deadline.

## Use it

Base URL: `https://b3llabug33.github.io/applyqueue-jobs/`

| File | What it holds |
| --- | --- |
| `meta.json` | Build time, counts, and the list of every data file (`shards`) |
| `jobs/internship.json` | Internships |
| `jobs/coop.json` | Co-ops |
| `jobs/new_grad.json` | New-grad and early-career programs |
| `jobs/entry/<field>.json` | Entry-level roles, one file per field |
| `jobs/experienced/<field>.json` | Other roles, one file per field |
| `boards.json` | Every company board the index reads |

Fields: `software`, `data_ml`, `hardware`, `engineering`, `quant`, `product`, `design`, `it_security`, `finance`, `accounting`, `business`, `marketing`, `sales`, `operations`, `hr`, `legal`, `science_health`, `trades`, `other`.

## Row format

```json
{
  "id": "greenhouse:stripe:8172510",
  "ats": "greenhouse",
  "company": "Stripe",
  "title": "Software Engineer Intern, Summer 2027",
  "url": "https://job-boards.greenhouse.io/stripe/jobs/8172510",
  "locations": ["Seattle, WA"],
  "remote": false,
  "type": "internship",
  "fields": ["software"],
  "term": "Summer 2027",
  "postedAt": "2026-09-09T10:50:29-04:00",
  "firstSeen": "2026-11-27",
  "req": {
    "gpaMin": 3.0,
    "degrees": ["bachelor"],
    "gradYears": [2027, 2028],
    "sponsors": false,
    "pay": { "min": 45, "max": 55, "unit": "hour" }
  }
}
```

`req` fields are read from the description by pattern matching, so treat them as hints and check the posting before relying on one. Descriptions themselves are not republished.

## Sources

Postings come straight from each employer's public job board API. Community lists such as SimplifyJobs are used only to discover which companies have boards; their listings are not copied.
