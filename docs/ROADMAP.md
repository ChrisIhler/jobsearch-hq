# Roadmap and suggestions

## Next up
1. **Email sync on every run:** scheduled agents already read Gmail and Outlook. Have each run post `confirmation`, `interview_invite`, `assessment` and `rejection` events so "Confirmed by email" and "No confirmation" stay current.
2. **Interview prep loop:** each run checks `GET /api/interviews` for `prep_status = requested`, writes a one-page brief (company, product, recent news, the role's must-haves mapped to Chris's verified stories, questions to ask) and sets it to `ready`.
3. **Post-interview prompt:** the evening agent asks for a 1–5 rating and notes on any interview that happened that day, and records them.
4. **Normalize categories:** map the free-text `roles.category` values the agents wrote ("PM", "pm", "Project Management"...) to the 8 canonical categories, and validate on `POST /api/roles`.
5. **Application caps:** track per-employer caps (e.g. 10 active applications) and show used/available slots in the admin.
6. **Outreach tracking:** log recruiter and referral messages as their own event kind so response rates can be compared with cold applications.
7. **Custom domain:** `chrisihler.dev` (about $11 the first year) for the portfolio.

## Career profile (planned core feature)
The part that makes tailored applications possible: one verified source of truth about the person.
- **Profile vault:** professional accounts (LinkedIn, GitHub, portfolio, job-board profiles) as links and usernames only, never passwords; master resumes and past versions; certifications and education.
- **Work-history interview:** a guided chat that walks through each job, project and venture and asks follow-up questions (scope, numbers, tools, results, what you'd say in an interview), so nothing depends on an old resume.
- **Fact bank:** the interview output split into small, atomic bullet points, each tagged by employer, dates, skill and role family, and marked *verified* (the person confirmed it) or *draft*. Includes screening-question answers ("years of SaaS support: 1.5") and a do-not-claim list.
- **Resume and answer builder:** AI assembles a resume, cover letter or application answer for one posting using only verified bullets, and shows which bullet each line came from.
- **Feeds the pipeline:** the scheduled agents read the fact bank instead of scattered documents, so every automatic application stays inside verified facts.

## Connectors worth adding
- **LinkedIn:** there is no public API for applications. Keep using the signed-in browser for Easy Apply and read LinkedIn's confirmation emails for status.
- **Indeed, Wellfound, Built In:** same pattern: apply in the browser, confirm by email.
- **Greenhouse / Ashby / Lever:** public job-board APIs are already used for scanning; candidate-side status pages need sign-in, so email stays the source of truth.
- **Calendar:** create calendar holds for interview invites and read them back into `interviews.scheduled_at`.

## Product ideas
- Response-rate and time-to-reply by category and by source (job board vs. LinkedIn vs. referral).
- Weekly email digest of the public stats for people who were approved through the access form.
- Approved requesters get a read-only link with more detail (company list, pipeline) through a signed, expiring URL.
- CSV export from the admin.
- Cloudflare Access (free) in front of `/admin` for single sign-on in addition to the password.
- GitHub Actions: run `npm test` on every push and deploy on merge to `main`.
- Playwright smoke test of the public page and admin sign-in.
