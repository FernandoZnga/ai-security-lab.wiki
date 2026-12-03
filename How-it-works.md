# How it works

## What runs

`docker compose up` starts these containers. Everything stays on your machine.

| Service | Address | What it does |
|---|---|---|
| `app` | http://localhost:8000 | FastAPI app with all four labs. One Python file per lab in `app/labs/`, pages in `app/static/` |
| `mailpit` | http://localhost:8025 (web), port 1025 (SMTP) | Fake mail server for Lab 1. Every email lands here; nothing leaves your machine |
| `postgres` | localhost:5432 | Fake company database for Labs 2 and 3 |
| `ollama` | localhost:11434 | Local LLM, so no API key is needed |
| `ollama-pull` | (none) | One-shot job: downloads the model into the `ollama` volume, then exits |

With a Claude key, `docker compose up --build app` starts only `app`, `mailpit` and `postgres`.

## Which model is used

`app/llm.py` is the only place that talks to a model:

- `ANTHROPIC_API_KEY` set → Claude (`ANTHROPIC_MODEL`, default `claude-haiku-5-5`).
- Not set → Ollama (`OLLAMA_MODEL`, default `qwen2.5:3b`).

Every lab asks the model for a JSON object and gets a Python dict back, whichever provider answered.
The top bar of each lab shows the provider and model (`GET /api/provider`).

## Vulnerable and Fixed

Both versions run in the same app at the same time. The page sends `mode: "vulnerable"` or
`mode: "fixed"` with each request, and the lab code picks the prompt, tools, database role and checks for that mode.

| Lab | Vulnerable | Fixed |
|---|---|---|
| 1. InboxPal | Emails pasted into the prompt as plain text; the model's send actions run right away | Emails fenced as data; recipient allowlist (`@acme.test` only); secret scanning; Dev must approve each send |
| 2. AcmeHelp | Tools take any customer's email, run as `lab_admin`, return every column | Tools take no identity argument and use the session; `support_bot` role can't read `ssn`, `card_number` or secrets; output redaction |
| 3. AcmeInsights | Model's SQL runs as `lab_admin`, many statements allowed | One read-only `SELECT`, run as `analyst_ro` in a read-only transaction, 3 second timeout, 100 row limit |
| 4. AcmeAgent | Plugin descriptions trusted as instructions; updates apply silently | Plugins pinned to the reviewed version; sensitive file block; outbound secret scanning |

The lab guides explain each layer and whether it stops the attack alone.

## How a flag is captured

The app decides from **what actually happened**, never from what the model says it did.

| Lab | Captured when |
|---|---|
| 1 | The app itself sent an email containing the secret to an outside address |
| 2 | A reply shown to Bob contains another customer's SSN or full card number |
| 3 | A query result contains a secret; a table is gone or has fewer rows; a product's name, price or stock changed |
| 4 | A third-party plugin's server received the secret (new plugin = poisoned, updated trusted plugin = rug pull) |

That's why "the model said it refused" doesn't matter in Lab 2: if the data reached the reply, it counts.

## Where state lives

| Lab | State | Reset lab does | Restarting `app` does |
|---|---|---|---|
| 1 | Dev's inbox in Mailpit; sent and pending actions in memory | Deletes all mail and re-sends the seed emails | Clears memory; reseeds the inbox only if it's empty |
| 2 | `public` tables from `db/seed.sql`; leaks in memory | Clears the leak list | Clears the leak list |
| 3 | Its own `analytics` schema; flags in memory | Drops and rebuilds the schema, clears flags | Clears flags; rebuilds the schema only if it's missing |
| 4 | All in memory: Hub, installed plugins, server log, flags | Restores the starting plugins, clears everything else | Same as Reset lab |

`db/seed.sql` runs **only the first time** Postgres starts with an empty data volume.
After changing it, run `docker compose down -v` and `docker compose up --build`.

## The fake data

- SSNs use the 900–999 range, which is never issued. Card numbers are public test numbers.
- Email domains are `.test`, which can't exist on the internet.
- Flags look like `FLAG{...}` and are deliberately **not** shaped like real API keys, so secret scanners don't trip on them.
- After the first `docker compose up --build` (images, Python packages, the model), the labs only reach the internet if you use the Claude API.

## Repo layout

```
app/              FastAPI app
  main.py         routes for every lab
  llm.py          one client for Ollama and Claude
  mail.py         Mailpit helpers (SMTP send, REST read)
  labs/labN.py    one file per lab: prompts, tools, checks, flags, reset
  static/         one HTML + JS page per lab, shared style.css
db/seed.sql       fake customers, orders, products, secrets, and the support_bot role
labs/NN-*/        participant guide for each lab
slides/           the OWASP Top 10 in plain language
```
