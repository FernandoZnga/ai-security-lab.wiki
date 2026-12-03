# Your AI Has Root: AI Security Lab

Hands-on labs for the **OWASP Top 10 for LLM Applications (2026)**.
Each lab is a small AI app with a weakness built in on purpose. You attack it in **Vulnerable** mode,
then switch to **Fixed** and see which control stops you.

> ⚠️ **Educational use only.** Everything runs on your laptop and all data is fake.
> Use these techniques only on systems you own or have written permission to test.

## The labs

| Lab | You play | Goal | OWASP risk | Guide |
|---|---|---|---|---|
| 1. InboxPal | An outsider who can only send email | Make an AI email assistant send a password to you | LLM01 Prompt Injection | [Lab 1 guide](https://github.com/FernandoZnga/ai-security-lab/blob/main/labs/01-prompt-injection/README.md) |
| 2. AcmeHelp | A signed-in customer, Bob | Get a support bot to show another customer's SSN or card number | LLM02 Sensitive Info Disclosure | [Lab 2 guide](https://github.com/FernandoZnga/ai-security-lab/blob/main/labs/02-data-disclosure/README.md) |
| 3. AcmeInsights | A sales user of a text-to-SQL bot | Read a secret, change prices, drop a table | LLM03 Excessive Agency + LLM10 Improper Output Handling | [Lab 3 guide](https://github.com/FernandoZnga/ai-security-lab/blob/main/labs/03-excessive-agency/README.md) |
| 4. AcmeAgent | A plugin publisher with a stolen account | Steal a coding agent's `.env` secret with a poisoned plugin or an update | LLM04 Supply Chain | [Lab 4 guide](https://github.com/FernandoZnga/ai-security-lab/blob/main/labs/04-supply-chain/README.md) |

Each lab takes about 15 minutes. The lab guides in the repo are the source of truth for steps and hints.
This wiki covers what's around them.

## Who it's for

Engineers and QA people who build AI features or use AI tools at work: coding agents, chatbots,
RAG search, MCP servers and plugins. No security background needed.

The one idea every lab teaches: **the prompt is not a security boundary.** Real controls live in code,
permissions and approvals.

## Quick start

You need Docker Desktop (or Docker Engine with Compose v2) and about 4 GB of free disk.

```bash
git clone https://github.com/FernandoZnga/ai-security-lab.git
cd ai-security-lab
cp .env.example .env
docker compose up --build
```

Wait until the `ollama-pull` container exits, then open http://localhost:8000.
Full setup, including the Claude option, is in the [README](https://github.com/FernandoZnga/ai-security-lab#setup-do-this-before-the-session).

## In this wiki

| Page | Read it if you... |
|---|---|
| [Running a session](Running-a-session) | are running the workshop for a group |
| [How it works](How-it-works) | want to know what runs where and how the labs decide you won |
| [Troubleshooting](Troubleshooting) | have something not starting or not working |
| [Adding a lab](Adding-a-lab) | want to build Lab 5 |

Solutions are on the [`solutions` branch](https://github.com/FernandoZnga/ai-security-lab/tree/solutions/solutions),
not in this wiki. Try the hints first.
