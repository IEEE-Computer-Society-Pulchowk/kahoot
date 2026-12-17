# IEEE CS Pulchowk SBC — live quiz (QuizDock)

Self-hosted Kahoot-style quiz server. The host runs the questions on the
projector; players join from their phones with a PIN (no accounts, no app
install). Built for the Backend 101 workshop.

- **Host area:** `http://<lan-ip>:18080/login` — sign in with the name
  **`IEEE CS Pulchowk SBC`** (the name is the key; whoever enters it becomes host).
- **Players:** scan the projector's QR code, or open `http://<lan-ip>:18080` and
  enter the PIN.
- **Capacity:** tested with 50 players in one lobby; upstream benchmarks cover
  30 players/lobby × 60 lobbies on one core.

## What's included

| Path | Purpose |
| --- | --- |
| `docker-compose.yml` | QuizDock + PostgreSQL 16 + Redis 7, published on port 18080 |
| `branding/logo.svg` | IEEE CS Pulchowk SBC logo (mounted into the app) |
| `quizzes/day2.zip`, `quizzes/day3.zip`, `quizzes/day4.zip` | Importable quizzes: 10, 10 and 20 multiple-choice questions |
| `patches/quizdock-0.20.1-local.patch` | Local changes: slower podium, live streak badge, sound effects on by default |
| `day3-note.md` | Source notes for the Day 3 quiz |
| `.env.example` | Configuration template |

The PDF deck behind Day 2 is not committed (copyright); the quiz is in
`quizzes/day2.zip`.

## Build the image

The stack runs a locally built QuizDock 0.20.1 with the patch applied:

```bash
git clone --depth 1 --branch v0.20.1 https://github.com/quizdock/quizdock.git /tmp/quizdock-src
cd /tmp/quizdock-src
git apply /path/to/patches/quizdock-0.20.1-local.patch
docker build -t quizdock-local:0.20.1 --build-arg APP_VERSION=0.20.1 .
```

The patch pins upstream v0.20.1 (commit `8137e64`); a newer upstream tag may
need the changes reapplied.

## Configure and run

```bash
cp .env.example .env
# set POSTGRES_PASSWORD, QUIZDOCK_DB_PASSWORD, APP_PUBLIC_URL and HOST_LAN_IPS
docker compose up -d --no-build
```

Open the host area, sign in as `IEEE CS Pulchowk SBC`, and pick a quiz.

If this machine's LAN IP changes, update `APP_PUBLIC_URL` and `HOST_LAN_IPS`,
then `docker compose up -d`.

## Import the quizzes

The host bank has an import button; the same thing over the API:

```bash
curl -X POST -H 'x-local-user: IEEE CS Pulchowk SBC' \
  -F file=@quizzes/day2.zip http://localhost:18080/api/v1/quizzes/import
curl -X POST -H 'x-local-user: IEEE CS Pulchowk SBC' \
  -F file=@quizzes/day3.zip http://localhost:18080/api/v1/quizzes/import
curl -X POST -H 'x-local-user: IEEE CS Pulchowk SBC' \
  -F file=@quizzes/day4.zip http://localhost:18080/api/v1/quizzes/import
```

An imported quiz lands as **draft**. Either switch it to **ready** in the host
bank, or take the `id` from the import response:

```bash
curl -X PATCH -H 'x-local-user: IEEE CS Pulchowk SBC' \
  -H 'content-type: application/json' -d '{"status":"ready"}' \
  http://localhost:18080/api/v1/quizzes/<id>/status
```

## Sound

New rooms start with the built-in sound effects on (answer tick, correct/wrong,
countdown, hint, fifty-fifty). Browsers block audio until the page itself is
clicked, so the projection shows **Turn audio on** once — click it before
presenting. In-room phones stay silent; the default audio target is the
projection plus remote players.

Background music is off by default: QuizDock ships no track, the host can add
one in the console's sound panel.

## Stop, logs, update, reset

```bash
docker compose stop          # stop, keep all data
docker compose start         # start again
docker compose logs -f quizdock
docker compose ps
```

To change the custom image, rebuild it with the same tag
(`quizdock-local:0.20.1`) and run `docker compose up -d --no-build`.

```bash
docker compose down -v       # wipe quizzes, players and sessions
docker compose up -d --no-build
```

Data lives in the named volumes `quizdock_pgdata`, `quizdock_redisdata`,
`quizdock_mediadata`, `quizdock_storedata`; `down -v` deletes them, so the
quizzes must be imported again.

## Firewall

Port 18080 must be reachable from the LAN. If phones cannot connect:

```bash
sudo ufw allow 18080/tcp
```

Docker's NAT rules often bypass `ufw` for published ports, so try first and add
the rule only if needed.

## Caveats

- `AUTH_MODE=none`: the first person to enter the host name holds the host seat.
  This is an event-LAN setup, not a public-internet one.
- The setup wizard is skipped (`SETUP_WIZARD=skip`); `qd setup.reopen` inside
  the container reopens it if ever needed.
- Answer positions are fixed in the quiz seeds (the app does not shuffle them):
  they vary across questions, and the correct option is never the longest.
