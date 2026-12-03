# TranscribeHere 1.1 — Gemini result assistant

This project keeps the normal JavaScript stenography assessment as the source of truth. Gemini is **not** called automatically when a result page opens. The candidate chooses when to use Gemini by pressing **Check with Gemini**.

## What the Gemini button does

- The first click opens the floating chat panel and runs one inspection of flagged word substitutions and possible false omissions.
- The Worker stores the inspection against the exam attempt. Reopening the panel or refreshing the result page does not start a second inspection.
- The browser independently validates Gemini's proposed corrections through the existing JavaScript correction function and recalculates the displayed result. Gemini never edits the passage or candidate transcription.
- The panel can be closed and reopened without losing the report or locally stored conversation.
- The candidate can send up to five follow-up chat messages for that exam attempt. The initial inspection is not counted. The Cloudflare Worker checks and increments this limit on the server.
- The server attempt record expires after 30 days.
- If Gemini is unavailable, the original JavaScript result remains available.

The inspection is deliberately conservative: it checks possible same-word spelling variants and possible omissions where a typed addition may be the omitted word. It does not independently re-score punctuation, invent a correction, or clear an ordinary typo.

## Privacy

The initial inspection sends only flagged word pairs, possible omission candidates, and short nearby context—not the entire passage or complete transcription. Follow-up chat sends the candidate's message and the limited flagged context retained for that attempt. Review Google's current Gemini API data-use terms and provide any required candidate disclosure/consent before using this on real assessments.

Never put `GEMINI_API_KEY` in browser JavaScript, HTML, GitHub, or `wrangler.toml`. It must remain a Cloudflare Worker secret.

## Cloudflare setup (required)

The updated Worker requires a Cloudflare KV namespace binding named `ATTEMPT_STORE`. This is where the server keeps the one-time inspection and the five-message counter across page refreshes.

### 1. Keep your existing Gemini secret

In Cloudflare Dashboard:
1. Open **Workers & Pages**.
2. Open your existing `transcribehere-ai-verifier` Worker.
3. Open **Settings → Variables and Secrets**.
4. Confirm a secret named `GEMINI_API_KEY` exists. If it does not, add it as a Secret. Do not share the key in chat or put it in the website files.

### 2. Create the KV namespace

1. In Cloudflare Dashboard, open **Storage & databases → Workers KV**.
2. Choose **Create namespace**.
3. Name it `transcribehere-attempts` (the name is only for your reference).
4. Create it and keep the namespace available for the next step.

### 3. Bind the namespace to the Worker

1. Return to **Workers & Pages → transcribehere-ai-verifier**.
2. Open **Settings → Bindings** (or **Settings → Variables and Secrets → KV namespace bindings**, depending on the dashboard layout).
3. Choose **Add binding → KV namespace**.
4. Set the variable/binding name to exactly `ATTEMPT_STORE`.
5. Select the `transcribehere-attempts` namespace you just created.
6. Save and deploy the Worker settings.

### 4. Update the Worker code

1. Open the Worker **Edit code** screen.
2. Replace the old Worker code with the complete contents of `cloudflare-worker/worker.js` from this project.
3. Save and deploy.

The website already points to your existing Worker URL in `script.js`:
`https://transcribehere-ai-verifier.anandkumar54321678.workers.dev`

Do not change that URL unless your Cloudflare Worker URL has changed.

### 5. Confirm the allowed website origin

The Worker uses the `ALLOWED_ORIGINS` variable. It must contain your GitHub Pages **origin only**, without the repository path. Example:

`https://your-github-username.github.io`

Use your actual GitHub Pages origin. Do not add a trailing repository folder.

## If you deploy with Wrangler instead of the dashboard

The `cloudflare-worker/wrangler.toml` file includes an `ATTEMPT_STORE` KV binding placeholder. Create a KV namespace, replace `REPLACE_WITH_KV_NAMESPACE_ID` with its actual namespace ID, then run:

```bash
npx wrangler secret put GEMINI_API_KEY
npx wrangler deploy
```

The secret command prompts for the key securely. Never paste the key into a source file.

## Publish the website

Upload/commit the updated website files to the same GitHub repository:
- `script.js`
- `result.html`
- `style.css`
- `sw.js`

The `sw.js` cache version was increased to `transcribehere-v6` so the updated result page and script are fetched after deployment. On Android, if an old page remains visible, close the site tab and reopen it; if needed, clear the site's cached data in the browser.

## Important notes about the five-message cap

The count is stored by the Worker using the attempt ID and survives ordinary refreshes and reopening the same result. The Worker increments the count before asking Gemini to answer, so a failed follow-up request still uses one of the five prompts. A new exam attempt receives a new attempt ID and a new allowance.

Cloudflare KV is server-side storage, but it is eventually consistent; simultaneous requests sent at exactly the same time can race. For normal one-at-a-time chat use, the Worker enforces the five-message limit. If strict atomic enforcement against deliberately parallel requests becomes necessary, migrate this per-attempt counter to a Durable Object.

## Assessment integrity

- JavaScript still performs alignment, scoring, punctuation assessment, and all original error classification.
- Gemini cannot rewrite the reference passage or candidate's typed text.
- The browser accepts only returned IDs belonging to submitted candidates.
- For omissions, JavaScript independently confirms that the proposed typed word is exactly the expected word after normalization before clearing the omission/addition pair.
- Gemini does not award marks or create penalties.
- If the Worker/Gemini fails, the original JavaScript assessment remains visible.
