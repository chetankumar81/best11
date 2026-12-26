# best11: private fantasy cricket with Splitwise settlement

## Context
The user wants a Dream11-style fantasy cricket app for a **private, invite-only friends group**. It should use Dream11's T20 scoring rules, update points live during a match, and record the results in Splitwise after the match as net debts from a fixed buy-in. No money moves through the app.

**Feasibility: yes.** Every piece exists: live ball-by-ball cricket APIs, a published points system to copy as game mechanics, and a Splitwise API that can create expenses. Known risks, which the user has accepted as their own call:
- **Legal:** India's Promotion and Regulation of Online Gaming Act 2025 bans fantasy games played for money. Recording winnings as Splitwise debts still counts as a money stake. Keep the app invite-only and non-commercial, and make Splitwise settlement a **per-contest toggle**, so the app works with points only.
- **Splitwise terms:** the self-serve API is rate-limited and not meant for commercial use. Read the API terms (dev.splitwise.com) for acceptable-use or gambling clauses before relying on it.
- **Branding:** copy only the scoring rules. The app has its own name (best11) and UI, with no Dream11 logos or look-alike screens.

V1 scope: T20 only, web app / PWA.

## Stack
- **Next.js (App Router) + TypeScript**: UI and API routes. A PWA manifest so it installs on phones.
- **Postgres** (Neon or Supabase) with **Drizzle ORM**.
- **Worker process** (Node, same repo): polls the score provider and recomputes points. Runs as a long-lived process or as a cron every 30–60s during live matches.
- **Live updates:** the client reads a Server-Sent Events endpoint, with polling as a fallback.
- **Auth:** "Sign in with Splitwise" (OAuth2). This also gives each user's Splitwise user id.

## Repo layout (new, empty dir `/Users/chetan/src/proj/best11`)
```
app/                    Next.js routes: matches, create-team, contest, leaderboard
src/scoring/
  rules/t20.v1.json     versioned points config (never hardcode numbers)
  engine.ts             pure fn: (scorecard, rules) -> per-player points breakdown
src/providers/
  types.ts              ScoreProvider interface + normalized Scorecard type
  sportmonks.ts         live provider
  replay.ts             feeds saved JSON snapshots (for dev and tests)
src/contest/
  validateTeam.ts       11 players, credits, per-team and per-role limits, C/VC
  settle.ts             ranks -> net amounts -> Splitwise payload
src/splitwise/client.ts OAuth2 + create_expense + get_group
worker/poll.ts          poll loop
db/schema.ts
```

## Points engine (the core)
- Store rules as **versioned per-format JSON**, so each contest is scored by the rules version it started with.
- Seed values, taken from Dream11's T20 page as search results show it (the page returned 502 when fetched). **Check every number against the official page before go-live.**
  - **Batting:** +1 per run, +4 boundary bonus, +6 six bonus, 25/50/75/100-run bonuses of +4/+8/+12/+16, −2 duck (BAT/WK/AR only).
  - **Bowling:** +30 per wicket (run-outs excluded), LBW/bowled bonus, 3/4/5-wicket haul bonuses, +12 maiden, +1 dot ball.
  - **Fielding:** +8 catch, 3-catch bonus, +12 stumping, run-out direct and indirect.
  - **Other:** +4 announced XI, +4 impact/concussion substitute who plays, captain 2×, vice-captain 1.5×.
  - **Rates:** economy-rate brackets (minimum 2 overs) and strike-rate brackets (minimum balls faced, bowlers excluded).
  - Older 2021 tables differ (for example 25 per wicket, +1 boundary), which is why rules must be config.
- `engine.ts` is a **pure function of the full scorecard snapshot**. It recomputes from scratch on every poll and never adds up ball events one by one. That makes it idempotent, so missed polls and the provider's later corrections fix themselves.
- Output is a points breakdown for each player (runs, boundaries, wickets and so on), shown in the UI so friends can check the math.

## Live data
- `ScoreProvider` interface: `listUpcoming()`, `getSquads(matchId)`, `getScorecard(matchId)` → normalized `Scorecard`.
- **Primary: Sportmonks Cricket** (ball-by-ball on every plan, roughly €29/mo). Use CricketData.org's free tier or saved replays for development.
- **Check before committing to a provider** that it supplies every field the rules need:
  - dot balls and maidens per bowler
  - how each batter was dismissed (to tell LBW/bowled apart from catches and stumpings)
  - fielder credit on run-outs, direct versus indirect
  - the announced XI after the toss
  - impact and concussion substitutes
  
  Rules the provider can't support get disabled in the config, with a note.
- **Worker loop:**
  - Every 30–60s for matches that are live.
  - Store the raw snapshot, run the engine, write `player_match_points`, then each team's total (C/VC multipliers applied) and the leaderboard. Push the change over SSE.
  - Stop when the match status is final.

## Contests and teams
- **Contest:** match, buy-in amount, payout split (configurable, e.g. winner takes all or 60/30/10), a Splitwise group id, and a settlement on/off toggle.
- **Team rules:** exactly 11 players, at most N from one real team, and 1–8 per role (WK/BAT/AR/BOWL). N and the role limits live in the config; check them against Dream11. Pick a captain and vice-captain.
- **Credits:** Dream11's per-player credit values are proprietary. Use our own defaults: a 100-credit budget, player prices by role or recent form, editable by the group admin.
- **Lock:** teams freeze at the scheduled start, enforced on the server. Abandoned or no-result match → contest voided, no settlement.

## Splitwise settlement
- Each user connects with OAuth2, and we store their token and Splitwise user id. Every contest member must belong to the chosen Splitwise group (checked with `get_group`).
- **Settle only after the match has been final for a short grace period** (e.g. 30–60 min, since providers revise scorecards). The contest creator can also confirm it by hand.
- **Settlement steps:**
  - For each user, net = prize − buy-in.
  - Make **one** `create_expense` in the group, paid with the contest creator's token:
    - cost = the sum of the positive nets
    - for each user, `paid_share` = max(net, 0) and `owed_share` = max(−net, 0)
    - description, e.g. "best11: MI vs CSK, 27 Dec"
  - Store the returned expense id for idempotency, so a re-run never posts twice.
- Ties split the tied places' prize equally. Round to 2 decimals and give the leftover paisa to rank 1, so the shares add up to the cost exactly.

## Step 0 (do now): create the GitHub repo with the structure and plan
- Run `git init` in `/Users/chetan/src/proj/best11` on branch `main`. Set a repo-local identity: `user.name "Chetan Kumar"`, `user.email chetank4u@icloud.com`. Leave the global config alone.
- Scaffold **only the structure**:
  - the directories from the layout above, each with a short stub file or `.gitkeep` saying what goes there
  - `README.md` with a one-paragraph summary and a link to the plan
  - `docs/PLAN.md`, a copy of this plan
  - `.gitignore` for Node/Next.js/.env
  - no app code and no dependencies installed yet
- The active `gh` account is `Chetan-Kumar_cons`. Run `gh auth switch --user chetankumar81`, then `gh repo create chetankumar81/best11 --private --source . --remote origin`, then switch `gh` back to `Chetan-Kumar_cons` afterwards.
- Make one commit ("Initial structure and project plan", with the Co-Authored-By trailer), then `git push -u origin main`. The push goes over SSH via the `github.com` host, which uses `~/.ssh/id_ed25519`, the personal key.
- Check with `gh repo view chetankumar81/best11 --json visibility,url` (expect PRIVATE) and confirm the files are listed.

## Build order
1. Schema, the replay provider, and the points engine with tests (no UI needed).
2. Next.js pages: match list, team builder with validation, contest create/join.
3. The worker plus SSE live leaderboard, driven first by the replay provider "playing" a saved match.
4. Splitwise OAuth and settlement, tested against a throwaway Splitwise group.
5. Switch to the live provider and run it on one real match.

## Verification
- **Engine tests:** replay a finished T20 scorecard and check every player's points against the official per-player fantasy points published for that match. Unit tests for the edge cases: duck on a bowler, the minimum overs for economy rate, the 25 and 50 bonuses stacking, the captain multiplier on negative points.
- **Live simulation:** the replay provider plays snapshots at 10× speed. Watch the leaderboard update over SSE, and check that a "correction" snapshot changes totals correctly.
- **Settlement:**
  - Unit-test that shares add up to the cost for 2–10 users, with ties.
  - End-to-end against a test Splitwise group: one expense is created, the balances match, and running it again creates nothing.
- **Team validation:** an API test rejects over-budget teams, teams with too many players from one side, teams breaking role limits, and edits after the lock.
