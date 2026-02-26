## Cursor Cloud specific instructions

This is a Node.js LINE chatbot powered by the OpenAI completions API, deployed as a Vercel serverless function.

### Quick reference

| Action | Command |
|---|---|
| Install deps | `npm ci` |
| Lint | `npx eslint .` |
| Test | `npm test` |
| Dev server | `npm run dev` (listens on port 3000) |

### Non-obvious caveats

- **`OPENAI_API_KEY` is required for both tests and the webhook endpoint.** The Jest test (`assistant/index.test.js`) makes a real HTTP call to the OpenAI completions API — there are no mocks. Without a valid key, the test fails with HTTP 401 and the webhook endpoint will crash the process with an unhandled rejection.
- **`APP_ENV` must be `local`** (set in `.env`) for the Express server to call `app.listen()`. In production mode, the app exports the Express instance for Vercel serverless without binding to a port.
- **LINE API calls are skipped in local mode.** When `APP_ENV=local`, the webhook handler returns the response object directly instead of calling the LINE reply API, so `LINE_API_KEY` can be empty for local development.
- The ESLint config extends `airbnb` which includes React rules; the "React version not detected" warning is harmless and can be ignored.
- The `.env` file is created from `.env.example` (`cp .env.example .env`) and is gitignored.
