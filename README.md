# Bright Bridge

Bright Bridge is a GitHub-ready local MVP for autistic adults and parents/caregivers in the United States. It includes account sign-in, autism resource directories, broad CMS provider search, opt-in community connections, member chat, self-reported provider reviews, and an AI resource navigator.

## Run locally

Requires Node.js 18 or newer. Provider lookup and the AI assistant need internet access.

1. Copy `.env.example` to `.env`.
2. To enable the AI assistant, add an API key from your OpenAI Platform account to `OPENAI_API_KEY` in `.env`. Set `OPENAI_MODEL` if you want to use a different model. Keep `.env` private and never commit it.
3. Start the app:

```sh
npm start
```

Open `http://localhost:3000`, create an account, and log in. Without an API key, the rest of the app works; the assistant page explains that it needs server configuration.

## Included features

- **Login and account creation:** adult autistic individual or parent/caregiver roles, password hashing, 12-hour sessions, password change, export, and account deletion.
- **Provider and resource discovery:** autism-focused AutismSource and profession-specific credential directories are linked first. Supplemental CMS NPI search covers individual providers and organizations nationwide by specialty, name, state, city, and ZIP. It can load up to 1,200 search results per query.
- **Community:** opt-in member discovery, connection requests, accept/decline, and chat between accepted connections. Chat polls for new messages and supports block/report actions.
- **Provider reviews:** signed-in users can post one firsthand-experience review per NPI, update it, or delete it. Reviews are community self-reports, not independently verified service experiences. Users can report reviews; reports are stored locally for a future moderation workflow.
- **AI resource navigator:** uses the OpenAI Responses API from the server. It helps users navigate directories and prepare neutral questions for providers; it is instructed not to diagnose or recommend treatment. Chat is kept in the browser tab by this app and sent to the configured AI service; the API request uses `store: false`.

## Data and source limits

AutismSource and profession directories open on their own sites; this app links to them rather than copying their listings. The CMS NPI Registry is a broad identity directory, not an autism-specific or license-verification service. Listing information is reported to CMS and may be incomplete or outdated. An NPI does not verify qualifications, current availability, insurance participation, or autism experience. Confirm provider details directly.

Community accounts, messages, reviews, and reports are stored in `work/bright-bridge.json`. Messages are stored as readable text on the server. Reviews rely on a user attestation and are not verified. Reports are recorded locally, but this MVP has no moderation dashboard or response team.

## GitHub and deployment notes

The ZIP contains source files only; it excludes account data and secrets. `.gitignore` excludes `.env` and local JSON data. For a public deployment, do not use the JSON file as the production database. Add a managed database, HTTPS, verified email and password recovery, rate limiting, CSRF/session hardening, backups, monitoring, moderation/reporting operations, provider credential verification, privacy/security review, and the legal/compliance work appropriate to the service. Configure `OPENAI_API_KEY` as a private deployment secret, not in GitHub source. The GitHub project itself does not create a hosted public website.
