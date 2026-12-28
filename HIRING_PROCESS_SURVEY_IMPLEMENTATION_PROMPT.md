# Copy-ready prompt: build and push the hiring process survey

Implement the hiring process feedback survey end to end. This is an implementation task, not a request for another plan. Build, test, document, commit, and push the finished code to **https://github.com/akizita/Hiring-Process-Survey.git**. This request authorizes the push to that repository. Do not push to the reference project's repository, force-push, or overwrite unrelated remote work.

## Starting points

- Reference website and code: `C:\Users\FPI - Aki\Documents\Email-Unsubscribe-Form` (GitHub remote: `https://github.com/akizita/Newsletter-Unsubscribe-Form.git`). Inspect its `README.md`, `IMPLEMENTATION_PLAN.md`, `index.html`, `src/`, `server/`, `api/`, `automation/`, `public/assets/`, `vercel.json`, `vite.config.js`, `.gitignore`, and tests before editing.
- Hiring implementation plan: `HIRING_PROCESS_SURVEY_IMPLEMENTATION_PLAN.md`, if available in the supplied project folder. Copy it into the hiring repository. If it is missing, create that plan in the hiring repository from the requirements below and continue; do not stop at the missing file.
- Destination: `https://github.com/akizita/Hiring-Process-Survey.git`. Inspect its current branch, files, and remote history first. It had a `main` branch and a starter README when this prompt was prepared, but its state may have changed. Clone or work in a separate checkout of the destination repository, preserve or merge any existing work, and make `origin` point to the destination URL.
- Question source: https://docs.google.com/forms/d/e/1FAIpQLSfIlPaMtJIkudecPpzgE2E62geyzfqBy7TklidMk4YkhKkhGA/viewform . Recheck it for changes before implementation. Its questions are specified below so the task can proceed if the page cannot be opened.

## Technology and design

Carry over this project's stack: Node.js 22, npm and lockfile, Vite 8, vanilla HTML/CSS/JavaScript modules, Vercel static hosting plus the Node.js `api/submit.js` function, n8n webhook workflow, Google Sheets `Responses` tab, Node's built-in test runner, and `playwright-core` with Chrome. Keep the existing npm scripts for development, build, workflow generation, unit/integration tests, and browser tests. Rename the package and site metadata for recruitment feedback.

Use the reference website's actual OPG visual design and behavior: logo and Heavitas typography, four-second splash and fallback, centered rounded card, gold accents, three-segment stepper, pill controls, responsive layout, animations, accessible focus handling, error/notice modals, and pre-submit privacy modal. The whole new site must be **light mode**, including page, splash video, fallback images, card, form controls, dropdown, privacy/error/success modals, hover and focus states. The current MP4s have a baked dark background: produce light-background variants of all needed portrait/compact/desktop/wide splash assets from the source animation, with no dark flash at the transition. Honor reduced motion and video-failure fallback. Check that the bundled font is licensed for website use before public deployment.

Keep **three steps**: (1) Recruiter, (2) Your ratings, (3) Your feedback. Preserve Back/Continue, answers when going back, step validation, keyboard/touch operation, progress and focus behavior. The longer ratings and textarea steps must remain reachable at short and narrow viewport sizes; allow safe internal scrolling instead of clipping content. Use an accessible single-choice recruiter dropdown, accessible 1–5 rating groups with visible endpoint labels, and multiline textareas styled to match the reference design.

## Exact form content

Title: **Recruitment Process Feedback Form**

Introduction: **Hi there! Kindly share your feedback on the recruitment process you’ve just completed, including any feedback for how the recruiter can improve efficiency and effectiveness.**

All six inputs are required:

| Step | Field | Prompt and values |
| --- | --- | --- |
| 1 | `recruiterName` | **Recruiter's Name** — Ella, Hanna, Allen, Joy, Liz, Paris, Karen, Fia, Glam. |
| 2 | `professionalismRating` | **1. Was the recruiter professional and respectful throughout the process?** — 1, 2, 3, 4, 5; endpoints **Very Poor** and **Excellent**. |
| 2 | `roleClarityRating` | **2. Did the recruiter clearly explain the role, requirements, and expectations?** — 1, 2, 3, 4, 5; endpoints **Very Poor** and **Excellent**. |
| 2 | `overallRating` | **3. How would you rate your overall experience with the recruiter?** — 1, 2, 3, 4, 5; endpoints **Very Poor** and **Excelllent** (the source form has three l's; preserve it for exact parity). |
| 3 | `recruiterFeedback` | **4. Feedback regarding your Recruiter's manner of handling your hiring process:** followed by **- What you liked** and **- What can be improved**; one required multiline answer. |
| 3 | `processImprovements` | **5. What aspects of this hiring process needs improvement?**; one required multiline answer. |

The source form's **END OF FEEDBACK. Thank you so much!** is display text, not a seventh field. The source form does not ask for the respondent's name or email, so remove the reference site's respondent `name` and `email` fields and their validation. Retain its hidden `website` honeypot.

## Modal behavior

Keep the reference site's pre-submit **Data Privacy Disclaimer** modal: the user must scroll through the notice, acknowledge it, then select **Confirm and submit**. Reset the acknowledgment when reopening. Rewrite the unsubscribe/marketing notice to accurately describe this recruitment feedback, its actual storage, access, and retention. Do not claim that responses cause automatic hiring decisions, recruiter coaching, or any other action that is not implemented.

Keep missing-answer and failed-save modals, focus trapping, Escape/close behavior, and return focus. After a confirmed Sheet save, show the **same** success modal for every answer combination: **“Thank you for your feedback. Your response has been saved.”** Remove answer-dependent success logic and the reference site's outreach/suppression wording. Do not show success before the backend has received `{ "ok": true, "status": "saved" }` from n8n after the Sheet write.

## Submission and workflow

Preserve the architecture: browser → same-origin `POST /api/submit` → Vercel function → authenticated n8n production webhook → new Google Sheets `Responses` tab. The browser sends exactly these string fields, with a UUID v4 `requestId` and empty honeypot:

```json
{
  "requestId": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee",
  "recruiterName": "Ella",
  "professionalismRating": "5",
  "roleClarityRating": "4",
  "overallRating": "5",
  "recruiterFeedback": "The recruiter explained the timeline clearly.",
  "processImprovements": "A clearer next-step email would help.",
  "website": ""
}
```

Derive a retry-stable `responseId` from the request ID **and all answers**. Send `responseId` and the answer fields to n8n, without the browser's `requestId`. Validate the exact key set, types, required values, allowed recruiter names and 1–5 ratings, and reasonable text lengths on both the Vercel function and n8n. Allow normal multiline feedback; normalize line endings; reject unsafe controls; use text rendering, never HTML interpolation. Increase the current 4 KiB request cap enough for both bounded feedback fields (for example, 4,000 characters per field and a 40 KiB body cap). Escape formula-like prefixes in **every free-text value** before writing to Sheets.

Generate a new hiring-specific n8n workflow and webhook path, with its own Header Auth credential and Sheet. Use Append or Update Row matching `response_id` and these columns, in order:

```text
response_id,recruiter_name,professionalism_rating,role_clarity_rating,overall_rating,recruiter_feedback,process_improvements,submitted_at
```

Generate `submitted_at` in n8n. Keep the workflow template free of real credentials. Disable saved success/error/manual execution data. The n8n endpoint returns `{ "ok": true, "status": "saved" }` only after Google Sheets succeeds; failures stay generic to the browser. Document that concurrent identical submissions can still race because Sheets is not a transactional uniqueness store.

## Security and release setup

Preserve same-origin/Origin, method, content type, exact path, request-size, honeypot, UUID, upstream timeout, no-redirect, generic-error, no-store, fixed-category/no-personal-data logging, CSP, frame protection, HSTS, referrer, permissions, and server-only secret controls from the reference site. Keep `N8N_WEBHOOK_URL` and `N8N_WEBHOOK_SECRET` out of the frontend and Git. Production accepts only an HTTPS `/webhook/` URL; the local adapter may use a listening HTTPS `/webhook-test/` URL. Configure a Vercel Firewall rate limit for POST `/api/submit` of 10 requests per 10 minutes per IP as the starting rule. Limit access to n8n and the responses Sheet. Keep the privacy notice and retention description truthful to the actual setup.

Run `npm ci`, `npm run workflows:build`, `npm test`, `npm run test:browser`, and `npm run build`. Adapt meaningful server, workflow, build, and browser tests to all six fields, required-step behavior, light-mode assets, short/mobile layouts, privacy gate, failed save/retry with the same ID, generic success, formula injection, invalid/oversized/cross-origin requests, and absence of secrets in browser/build output. Fix failures and review screenshots at desktop, 390×844, 320×568, 320×480, and 667×375. Update the README with the new architecture, local setup, n8n/Sheet/Vercel setup, privacy/retention notes, and deployment verification.

## GitHub destination and completion

Work in a checkout of **https://github.com/akizita/Hiring-Process-Survey.git**, merging its current README/history rather than replacing the repository. Ensure `.gitignore` excludes `.env`, `.env.local`, `node_modules`, `dist`, test artifacts, `.vercel`, real webhook URLs/secrets, and response exports. Commit the adapted source, required assets, tests, lockfile, documentation, and generated workflow template. Check the staged diff for secrets and unsubscribe-specific copy. Push to the destination repository's `main` branch without force-pushing; if remote changes appear, fetch and integrate them safely, then push. Verify the pushed commit is visible on the destination remote. Do not change the reference repository's `origin` or push this work to `Newsletter-Unsubscribe-Form`.

Connect the destination GitHub repository to Vercel when account access is available, using Vite, `npm run build`, `dist`, and the `api/submit.js` function. Configure production server-only environment variables, the n8n credential/workflow, Google Sheet, and Firewall when the necessary account access and values are available. Do not invent secrets, spreadsheet IDs, deployment status, or a live write. If external setup cannot be completed, finish and push the working code and provide exact remaining account steps. In the final report, give the destination repository URL and pushed commit, tests run, deployment status, and any specific external setup still needed.
