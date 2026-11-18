# QuizCadia

**QuizCadia** ([quizcadia.com](https://quizcadia.com)) is a quiz platform: timed, adaptive and live multiplayer
quizzes, daily puzzles, friend challenges and party games. It is built as Spring Boot microservices that talk over
Kafka, with an Angular frontend behind nginx.

The code lives in [`Quizcadia/`](https://github.com/faz2658/QuizKing/tree/master/Quizcadia). This page is the
overview; the [README](https://github.com/faz2658/QuizKing/blob/master/Quizcadia/README.md) and the
[deploy guide](https://github.com/faz2658/QuizKing/blob/master/Quizcadia/deploy/README.md) have the details.

---

## Contents

- [Ways to play](#ways-to-play)
- [Where the questions come from](#where-the-questions-come-from)
- [Architecture](#architecture)
- [Services](#services)
- [Kafka topics](#kafka-topics)
- [Accounts and sign-in](#accounts-and-sign-in)
- [Input rules](#input-rules)
- [Running it locally](#running-it-locally)
- [Testing](#testing)
- [Deployment](#deployment)
- [Configuration](#configuration)

---

## Ways to play

| Mode | How it works |
|---|---|
| **Timed** | Questions run from easy to advanced, each with its own time limit and points. The server scores. |
| **Adaptive** | Starts easy. 60% or better on a block of 4 moves you up a level; under 30% moves you down. |
| **Multiplayer** | 2–4 players get the same question; the first correct answer takes the points, a wrong one costs 5. |
| **Challenge a friend** | Send a link; you both play the same questions in your own time (within 7 days) and the higher score wins. |
| **International** | Any topic with questions from every country, instead of mostly your own. |
| **Custom quiz** | Mix several topics, one difficulty or mixed, 5 to 20 questions. |
| **AI quiz** | Type any topic and the AI writes a quiz you can share. |
| **Puzzle of the Day** | Four daily puzzles, the same for everyone. No sign-up needed. |
| **Know me** | Write a "How well do you know me?" quiz and share it with friends. |
| **Party & rooms** | Multiplayer on a big screen, or a private room with a code to share. |
| **World & Arena** | Quick Match, who's online where, open lobbies, and live last-one-standing Arena rounds. |
| **Country Cup** | A weekly cup where countries score their best players' XP. |

Players also have **XP leaderboards** (by period and topic, plus the Daily Challenge board), **stats and badges**,
and **invite links** that earn rewards when friends sign up. Guests can play without an account.

## Where the questions come from

A game is a **topic plus a difficulty mix**, not a fixed list. Each time someone plays, the engine draws a fresh
set from the topic's pool: questions that player has never seen come first, then the ones seen longest ago.
Multiplayer prefers questions none of the players have seen.

Questions come from:
- the **Open Trivia DB** import (about 5,300 questions in 24 categories, CC BY-SA 4.0, shown with attribution),
  which runs on first start and takes about 10 minutes;
- **Wikidata** templates (capitals, currencies, US presidents);
- questions added by **admins**, and AI-drafted questions that an admin reviews.

Every topic with at least 12 questions gets a solo game and a multiplayer game automatically.

## Architecture

```
Browser (Angular)
   │  HTTPS
   ▼
Caddy (TLS) ──► nginx (serves the app, routes /api/* to services, rate-limits sign-in)
                   │
     ┌─────────────┼──────────────────────────────────────────────┐
     ▼             ▼                 ▼                ▼              ▼
  login       game engines      game manager    question gen.   reporting, users,
 (JWTs)    (timed/adaptive/MP)   (games)         (questions)   recommendations, …
     │             │                 │                │              │
     └───────────── Kafka (events between services) ─────────────────┘
        MongoDB · MySQL/H2 (login) · Neo4j (recommendations)
```

- Each service owns its data and checks the player's token itself (the shared `quizcadia-security` module).
- Services find each other through **Eureka** and get settings from the **config server**.
- Every service exposes `/actuator/prometheus`; **Prometheus** and **Grafana** come with the Docker setup.

## Services

| Service | Folder | Port | Store | Main API |
|---|---|---|---|---|
| Discovery (Eureka) | `Quiz-app` | 8082 | – | – |
| Config server | `configuration-service` | 8083 | bundled `config-repo` | – |
| Question generator | `questionGenerator` | 9090 | MongoDB | `/api/v1/question-generator` |
| Game manager | `GameManager` | 9091 | MongoDB | `/api/game` |
| Game engine (timed) | `game` | 9092 | MongoDB | `/api/v1/games`, `/api/v1/sessions` |
| Multiplayer engine | `MultiplayerGameEngine` | 9093 | MongoDB | `/api/v1/matches` |
| Adaptive engine | `AdaptiveGameEngine` | 9094 | MongoDB | `/api/v1/adaptive/sessions` |
| Recommendations | `recommendations` | 9095 | Neo4j | `/api/v1/recommendation` |
| Search | `SearchService` | 9096 | – | `/api/v1/search` |
| Login | `login` | 9097 | H2 / MySQL | `/api/v1/auth` |
| User profiles | `UserService-master` | 9098 | MongoDB | `/api/v1/users` |
| Reporting | `GameReporting` | 9099 | MongoDB | `/api/v1/reports` |
| Player matcher | `PlayerMatcher` | 9089 | in memory | `/api/v1/matching` |
| Frontend | `frontend` | 4280 (Docker), 4200 (dev) | – | nginx routes `/api/*` |

## Kafka topics

```
question generator --QuestionGen.t--> game manager --gameManager.t--> game engine, adaptive engine
                                       game manager <--GameEng.t----- game engine (asks for a game)
login --new-user-created.t--> user service, recommendations
game manager --created-new-game.t / created-new-multiplayer-game.t / deleted-game-by-id.t--> recommendations, multiplayer engine
player matcher --players-matched.t--> multiplayer engine
engines --Results3.t / multiplayerresult.ts / AdaptiveResult.t--> reporting, recommendations
```

## Accounts and sign-in

Players sign up with an email and password, **Sign in with Google**, or play as a **guest** (no account stored).
"Forgot password" emails a one-time link that works for 30 minutes.

**Tokens.** The login service signs a short **access token** (JWT, HS256, 15 minutes) that every service checks on
its own. Signing in also sets a **refresh token** in the `qc_refresh` cookie:

- HttpOnly (page scripts can't read it), SameSite=Strict, sent only to `/api/v1/auth`, Secure on HTTPS;
- swapped at `POST /api/v1/auth/refresh` for a new access token and the next refresh token; a used-up token that
  comes back later ends that whole sign-in (it was copied);
- a sign-in ends after **30 days unused** or **90 days** in all; guests after **1 day**.

The app renews the access token a minute before it runs out and retries once after a 401. It signs the player
out only when the server says the sign-in has ended.

**Signing out.** `POST /api/v1/auth/logout` ends this browser's sign-in; `/logout/all` ends every sign-in of the
account, and so does a password reset. Other services check only the access token, so an ended sign-in can still
reach them for up to 15 minutes.

**Who may do what.**
- A player can only act as themselves: someone else's session, match, stats or profile gets 403.
- Admins (emails in `QUIZCADIA_ADMIN_EMAILS`) manage the question bank, AI drafts and games, and see the
  **Admin** pages (users and activity, questions and games, website analytics).
- Public without signing in: browsing games, topic counts, Puzzle of the Day.

## Input rules

The same rules and messages are checked in the app (`frontend/src/app/core/validation.ts`) and on the server
(`login` `InputRules.java`, `UserService-master` `ProfileChanges.java`). A broken request gets a **400** problem
detail whose `detail` is shown to the player as is, with an `errors` map of field → message.

| Field | Rule |
|---|---|
| Name (sign-up, guest, profile) | 1–60 characters after trimming; letters in any language, numbers, spaces and `. ' _ -`; starts with a letter or number |
| Email (sign-up) | `name@domain.tld`, at most 254 characters |
| Email (log in, forgot password) | just the shape `x@y`, so older accounts still work |
| New password | 8–72 characters |
| Confirm password (reset) | required and must match |
| Profile | about-me ≤ 500, location ≤ 100, image link ≤ 500, at most 20 favorite categories |

## Running it locally

Needs **JDK 21+**, **Node 24.15+** and **Docker**.

Everything in Docker:

```bash
cd Quizcadia
cp .env.example .env          # set QUIZCADIA_JWT_SECRET to 32+ random characters
./mvnw -DskipTests package    # builds the service jars
docker compose up --build     # then open http://localhost:4280
```

Frontend dev server (proxies `/api/*` to the services):

```bash
cd Quizcadia/frontend && npm ci && npm start   # http://localhost:4200
```

A single service on its own, without Kafka or Eureka:

```bash
cd Quizcadia/game && KAFKA_ENABLED=false EUREKA_ENABLED=false DEMO_DATA=true ../mvnw spring-boot:run
```

Register with an email listed in `QUIZCADIA_ADMIN_EMAILS` to get the admin pages.

## Testing

```bash
cd Quizcadia && ./mvnw verify                    # all backend tests (Testcontainers tests skip without Docker)
cd Quizcadia/frontend && npm test                # frontend unit tests (Vitest)
cd Quizcadia/frontend && npx ng build            # production build
```

## Deployment

The live site runs on one Oracle Cloud Always Free server (ARM) with Docker Compose; Caddy handles HTTPS.

- **Continuous deployment:** after CI passes on `master` (a merged pull request), GitHub Actions builds every
  image on an ARM runner, pushes them to `ghcr.io`, and restarts only the services whose image changed.
- **Health alerts:** a workflow checks the site, disk, memory and containers every 15 minutes and opens a
  `site-alert` issue when something is wrong.
- **Memory:** each container has a memory ceiling, so one service running out restarts instead of freezing the
  server.

Setup steps, secrets and manual commands are in the
[deploy guide](https://github.com/faz2658/QuizKing/blob/master/Quizcadia/deploy/README.md).

## Configuration

Every setting has a local default and can be overridden with an environment variable. The main ones:

| Variable | What it sets |
|---|---|
| `QUIZCADIA_JWT_SECRET` | Signing key for tokens (32+ bytes). **Required.** |
| `QUIZCADIA_JWT_LIFETIME` | Access token lifetime (default `15m`) |
| `QUIZCADIA_SESSION_IDLE` / `_ABSOLUTE` / `_GUEST` | Sign-in limits (defaults `30d`, `90d`, `1d`) |
| `QUIZCADIA_ADMIN_EMAILS` | Emails that get the admin role when they register |
| `PUBLIC_URL` | The site's address, used in emails; `https://` also makes the session cookie Secure |
| `CORS_ALLOWED_ORIGINS` | Origins allowed to call the APIs |
| `GOOGLE_CLIENT_ID` | Enables "Sign in with Google" |
| `MAIL_HOST` (+ `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM`) | Outgoing email; without it, password reset is hidden |
| `GA_MEASUREMENT_ID` | Google Analytics 4; players opt in first, and no names, emails or ids are sent |
| `MONGODB_URI`, `DATABASE_URL`, `NEO4J_URI` | Databases |
| `KAFKA_BOOTSTRAP_SERVERS`, `EUREKA_URL`, `CONFIG_SERVER_URL` | Infrastructure |
| `QUIZCADIA_HTTP_PORT` | Local Docker port for the site (default `4280`) |

