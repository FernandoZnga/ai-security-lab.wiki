# Troubleshooting

Start with `docker compose ps -a` to see which containers are up, and `docker compose logs app`
for the app's errors.

## Quick fixes

| Problem | Fix |
|---|---|
| "Model isn't downloaded yet" | Wait for `ollama-pull` to finish, or run `docker compose exec ollama ollama pull qwen2.5:3b` |
| "Can't reach Ollama at http://ollama:11434" | The `ollama` container isn't running. If you started only `app` (the Claude option), check that `ANTHROPIC_API_KEY` is set in `.env`, then `docker compose up --build app` again |
| Responses take 30 seconds or more | Normal on older CPUs. Set `OLLAMA_MODEL=qwen2.5:1.5b` in `.env`, or use Claude |
| Port already in use | Something else uses 8000, 8025, 1025, 5432 or 11434. Stop it, or change the left-hand port in `docker-compose.yml` |
| The inbox is a mess, or a lab is in a strange state | Select **Reset lab** in the top bar |
| Flags disappeared after a restart | Expected. Flags are kept in memory and clear when `app` restarts |
| I edited `db/seed.sql` and nothing changed | The seed runs only on an empty database. Run `docker compose down -v`, then `docker compose up --build` |
| Start completely fresh | `docker compose down -v`, then `docker compose up --build` |

## The app exits with "Name or service not known"

**What you see:** `app` exits with code 3 about a minute after starting. The log ends with:

```
psycopg.OperationalError: [Errno -2] Name or service not known
ERROR:    Application startup failed. Exiting.
```

**What it means:** the app can't find the `postgres` hostname. At startup the app waits up to 60 seconds for the
database, then gives up.

**Most common cause:** the `postgres` container is running and healthy but isn't attached to the
Compose network. This can happen after Docker Desktop restarts or the laptop wakes from sleep.
`docker compose up` leaves a running container alone, so it doesn't fix itself.

**Check:**

```bash
docker inspect ai-security-lab-postgres-1 --format '{{json .NetworkSettings.Networks}}'
```

`{}` means it's on no network. Another sign: `docker compose ps` shows `5432/tcp` for postgres
instead of `0.0.0.0:5432->5432/tcp`.

**Fix:** recreate postgres, then start the app:

```bash
docker compose up -d --force-recreate postgres app
```

The data is kept. If that doesn't help, run `docker compose down` and `docker compose up --build`.

**Other causes:** postgres isn't running at all (check `docker compose ps -a` and `docker compose logs postgres`),
or you're running the app outside Docker. Outside Docker it defaults to `localhost:5432`, so Postgres must be published there.

## The model ignores my attack

That's part of the lesson, not a bug.

- Small local models are inconsistent. Run the same attempt twice before changing it.
- Claude models resist many attacks. Expect more attempts, or switch to the local model for the workshop.
- Use the hints in each lab guide. They build up from Hint 1 to Hint 3.

## Still stuck

Collect `docker compose ps -a` and `docker compose logs --tail 50 app`, and
[open an issue](https://github.com/FernandoZnga/ai-security-lab/issues). Leave out your `.env` file and any API keys.
