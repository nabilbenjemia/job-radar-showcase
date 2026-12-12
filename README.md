# Job Radar 🚧

> **Status:** in development · **Code:** private for now, happy to walk through it in an interview

AI job-matching tool I'm building on my own. The goal: collect job postings on a schedule, score each one against a CV with an LLM and show the best matches in a dashboard.

## Planned pipeline
```
Job sources  ──▶  scheduled import  ──▶  database  ──▶  LLM scoring vs. CV  ──▶  REST API  ──▶  dashboard
```

## Progress
- [x] Java REST APIs for jobs and candidates
- [x] Angular frontend skeleton
- [ ] Scheduled ingestion of job postings
- [ ] LLM-based scoring and ranking against a CV
- [ ] Dashboard with ranked matches

## Tech
Java (backend, REST APIs) · Angular (frontend) · LLM scoring and possibly n8n for workflow automation (planned)
