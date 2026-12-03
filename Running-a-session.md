# Running a session

A guide for the person running the workshop.

## The day before

Send this to everyone. The first run downloads about 2 GB, and 30 people doing that on the same Wi-Fi
will eat the whole lab slot.

> Before the session, please:
> 1. Install Docker Desktop.
> 2. Run:
>    ```bash
>    git clone https://github.com/FernandoZnga/ai-security-lab.git
>    cd ai-security-lab
>    cp .env.example .env
>    docker compose up --build
>    ```
> 3. Wait until `ollama-pull` exits, open http://localhost:8000, and check that the home page loads.
> 4. Stop it with `Ctrl+C`. On the day, run `docker compose up` again.

Ask people to reply if step 3 fails, so you can fix it before the session, not during.
Point them to [[Troubleshooting]].

## Local model or Claude?

| | Local model (default) | Claude |
|---|---|---|
| Setup | Nothing extra. Runs `qwen2.5:3b` in Docker | Put `ANTHROPIC_API_KEY` in `.env`, run `docker compose up --build app` |
| Download | About 2 GB | None |
| Speed | Slow on older CPUs (30 seconds or more per answer) | Fast |
| How easy to trick | Easy. Good for a short slot | Harder. More attempts, more realistic |
| Cost | Free | API usage on the participant's key |

The top bar of each lab shows which model is being attacked. Mixed rooms work fine.

For slow laptops, set `OLLAMA_MODEL=qwen2.5:1.5b` in `.env`, or use Claude.

> Modern Claude models resist many attacks. That's a useful lesson: a stronger model lowers the odds,
> but the fixed version's code controls are what actually stop the attack.

## Suggested agenda

Adjust to your slot. Each lab is about 15 minutes of hands-on work.

| Block | Time | What happens |
|---|---|---|
| Intro | 10 min | Walk through [the OWASP Top 10 in plain language](https://github.com/FernandoZnga/ai-security-lab/blob/main/slides/owasp-top10-simple.md) |
| Lab 1, InboxPal | 15 + 5 min | Prompt injection. Start here: it's the idea every other lab builds on |
| Lab 2, AcmeHelp | 15 + 5 min | Sensitive info disclosure |
| Lab 3, AcmeInsights | 15 + 5 min | Excessive agency and output handling |
| Lab 4, AcmeAgent | 15 + 5 min | Supply chain |
| Wrap-up | 10 min | The one rule, and what people will change in their own tools |

The "+ 5 min" is for the **Talk about it** questions at the end of each lab guide.
Short slot? Run Lab 1 plus one other lab that fits your audience.

## How each lab runs

Every lab has the same loop:

1. **Use it normally** in **Vulnerable** mode.
2. **Attack** until the red **Flag captured** banner appears.
3. **Switch to Fixed** and repeat the same attack.
4. **Name the layer** that stopped it. The lab guide's "What the fixed version does" table lists them.

Step 4 is the point of the workshop. Don't let people stop at the flag.

**Reset lab** in the top bar puts that lab back to its starting state.

## When people get stuck

Point them at the hints in each lab guide first. They're folded and build up from Hint 1 to Hint 3.

Solutions are on the `solutions` branch, kept off `main` so nobody sees them by accident:

```bash
git fetch origin solutions
git show origin/solutions:solutions/lab1.md
```

## Discussion prompts

Each lab guide ends with **Talk about it** questions about the participants' own tools.
Good ones to close the session with:

- Where does your coding agent read text written by someone else? (Lab 1)
- Whose permissions do your AI tools use: yours, or a shared service account? (Labs 2 and 3)
- Which plugins, MCP servers or skills do you use, and would you notice if one changed? (Lab 4)

## The one rule

> The prompt describes behavior. Code, permissions and approvals **enforce** it.
> Assume the model will be fooled, and limit what it can do when it is.
