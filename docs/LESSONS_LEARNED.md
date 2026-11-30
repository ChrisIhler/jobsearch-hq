# Lessons learned

These come from running an AI-assisted job search for about 11 weeks (Sep–Nov 2026). Claude Code agents scanned job boards, tailored materials and submitted applications. This app tracked everything. If you copy the app for your own search, start here.

## Strategy

1. **Volume isn't the bottleneck; attention is.** 569 applications produced 1 interview. That interview came from a person reading a resume sent through an ordinary Easy Apply. Pair applications with recruiter and referral outreach from week 1, not week 10.
2. **Plan around application caps.** Some large employers allow only about 10 active applications per candidate, or a few per rolling 30 days. Map the caps before building materials, spend those slots on your best fits, and reach their recruiters directly.
3. **Every application gets a tailored resume and cover letter,** even when the cover letter is optional. It's cheap to generate, and it's the part a human reads.
4. **Never invent facts, and never list gaps.** The agents write only from a verified fact bank. A missing fact sends the form to the person; it never gets guessed. Factual screening questions are still answered honestly.

## Process

5. **Write the definition of done down.** "Full scan" means every source on a written checklist. A narrow pass once got reported as "full." Every scan report now opens with a green/red coverage table.
6. **No backlog.** If an agent can submit without a human, it submits now. Stale listings get closed so the queue only holds real work.
7. **A short, fixed "needs a human" list:**
   - sign-ins, CAPTCHAs and one-time codes;
   - ID, payment and arbitration;
   - consent and signature boxes;
   - assessments and videos;
   - essays that need new facts.

   Everything else gets done automatically.
8. **Make the human's part a numbered list.** Every browser tab that needs the person gets a label with a number, an icon and the exact action, for example "👉 13 · Company: tick consent + Submit." A matching list goes in chat.
9. **Check before applying.** Search the inbox and the tracker for an earlier application, because the person sometimes applies on their own.
10. **One source of truth.** Every submit, hold, close and email event goes in D1. Every form answer goes in an archive for interview prep.
11. **Keep project docs lean.** Hourly log files once filled a project's knowledge limit. Logs belong in the database, not in hundreds of documents.

## Technical

12. **Browser automation runs on the person's own signed-in Chrome.** Cloud containers are blocked by most job sites.
13. **Uploading files without a file picker:**
    1. Put the PDF in as base64.
    2. Check its SHA-256 in the page. A copied character can corrupt it.
    3. Use DataTransfer to put it in `input.files`.
    4. Dispatch a `change` event.
14. **Each ATS has its own quirks:**

    | ATS | What to know |
    |---|---|
    | Greenhouse | Can ask for an emailed 8-character code at submit. |
    | iCIMS | Native selects submit on Enter, so use Tab. |
    | Paycor, Paylocity | Live in cross-origin iframes, so use real clicks. |
    | Workday | Needs accounts. Its resume autofill can mangle education. |
    | Jobvite | Rejects synthetic uploads. |

15. **Rate limits:** pace LinkedIn's guest search about 5 seconds apart, with backoff on HTTP 429.
16. **Keep categories canonical.** Agents wrote free-text categories ("PM", "pm", "Project Management", ...). The public page categorizes by title regex for that reason. A future cleanup should map the stored values to the 8 canonical categories in `src/lib.js`.
17. **Parallel agents:** three helpers is the safe number. Give each its own tab and a written brief with the rules, standard answers, holds and SQL. Warn the person not to move those tabs mid-form.
