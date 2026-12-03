# Adding a lab

Every lab follows the same shape, so participants learn the interface once. Copy the closest existing lab
and change it, rather than starting from scratch.

## The rules

- **One weakness, two modes.** Vulnerable and Fixed run in the same app. Fixed must stop the attack with
  controls in **code, permissions or approvals**, never only with a better prompt.
- **Layers, not one fix.** Fixed should have several layers, and the guide should say which ones stop the attack alone.
  Include at least one layer that *doesn't* work alone, like a prompt rule. That contrast is the lesson.
- **Flags come from effects.** Capture a flag from what actually happened (an email sent, a row changed,
  data in a reply), never from the model saying it did something.
- **Fake data only.** Use `.test` domains, SSNs in the 900–999 range, public test card numbers.
  Make flags look like `FLAG{...}`, never like a real API key, so secret scanning doesn't block a push.
- **Works with both models.** Test with the local model and with Claude. The local model should be beatable in about 15 minutes.

## Files to add or change

| File | What goes in it |
|---|---|
| `app/labs/labN.py` | Docstring describing VULNERABLE and FIXED; prompts; tools; checks; flags; `reset()`; `ensure_seeded()` if it needs data at startup |
| `app/main.py` | Page route `/labN`, API routes under `/api/labN/`. Reject any `mode` that isn't `vulnerable` or `fixed` (400). Turn `llm.LLMError` into a 502. Add `ensure_seeded` to `lifespan` if needed |
| `app/static/labN.html` + `labN.js` | Copy an existing lab page: top bar with **Vulnerable/Fixed**, provider, **Reset lab**; the red **Flag captured** banner; a panel showing what really happened |
| `app/static/index.html` | A card for the lab on the home page |
| `labs/NN-slug/README.md` | The participant guide (structure below) |
| `README.md` | A row in the Labs table |
| `slides/owasp-top10-simple.md` | A row in "Today's labs" |
| `db/seed.sql` | Only if the lab needs new shared data. A lab that changes data should use its own schema and rebuild it in `reset()`, like Lab 3's `analytics` |
| `docker-compose.yml` | Only if the lab needs a new service |

Call the model through `llm.complete_json(system, user)` and ask for a JSON object.
Don't call a provider directly, so the lab works with both Ollama and Claude.

## The participant guide

Every guide uses the same sections, in this order:

1. **Title:** `# Lab N: Name (LLMxx Risk name)`, then **Time** and **Open** lines.
2. **The story:** who you are, what the app does, what the developers relied on.
3. **Your mission:** the flags, as a table if there are several.
4. **Steps:** use it normally, attack, then switch to Fixed and name the layer that stopped you.
5. **Hints:** three `<details>` blocks, from a nudge to almost the answer.
6. **What the fixed version does:** a table of layers with "Does it stop the attack alone?", then **The key lesson** in one sentence.
7. **Talk about it:** three questions about the participants' own tools.

## Solutions

Solutions live on the `solutions` branch, never on `main`:

1. Merge your lab into `main`.
2. Update `solutions` from `main`, then add `solutions/labN.md`:
   ```bash
   git switch solutions
   git merge main
   # add solutions/labN.md, commit
   ```
3. Push `solutions`.

Keep `solutions` equal to `main` plus the `solutions/` folder. Check with
`git diff main solutions --stat -- .` and expect only `solutions/` files.

## Before you open the PR

- [ ] Both modes work with the local model and with Claude.
- [ ] The attack captures the flag in Vulnerable and fails in Fixed.
- [ ] **Reset lab** puts everything back, and a restart of `app` doesn't break the lab.
- [ ] `docker compose down -v && docker compose up --build` starts cleanly.
- [ ] README, slides and the home page list the lab as ready.
- [ ] No real data, no real-looking keys, no solutions on `main`.
