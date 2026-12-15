# Chess & Damath Tournament Tracker — Design

Date: 2026-12-15
Status: Approved by owner 2026-12-15

## Intent

A small hobby website for running chess and Damath tournaments and keeping each
player's round-by-round score card. The owner organizes the games, decides who
plays whom each round, and records results; the site keeps the score cards and
standings so nobody has to track them on paper.

## Goals

- Two fixed sections (groupings): **Chess** and **Damath**. Each holds its own
  tournaments/events.
- Create, edit and delete tournaments inside a section.
- Add players to a tournament.
- For each round, the organizer enters the pairings by hand and then the results.
- Each player has a **score card** per tournament: their result round by round
  with a running total.
- Each tournament has a **standings** table, ranked by the section's scoring rules.
- Data persists across restarts (local database file).

## Non-goals (for now)

- Logins, accounts, or multiple editors.
- Hosting online / public viewing (should stay easy to add later).
- Automatic pairing (round robin, Swiss, knockout).
- Move-by-move game records (chess scoresheets / notation).
- Ratings (Elo), clocks, time controls.

## Anti-goals

- Losing results. Data must survive restarts and browser changes.
- Slow result entry. Entering a round's results should be one screen, a few clicks.
- Heavy setup. It must run with `npm install` + `npm run dev`, no external services.

## Scoring rules

**Chess** — each game ends 1–0, 0–1 or ½–½. Player gets 1 / ½ / 0 points.

**Damath** (regular, whole-number Damath — owner's choice) — each game records
both players' Damath point totals. Totals can be decimals (division) or negative
(subtraction), so scores are entered as signed numbers rounded to 2 decimal
places and stored exactly (as whole hundredths, so equal totals compare reliably).
The higher total wins; equal totals are a draw. Match points are 1 / ½ / 0, same
as chess.

**Bye** — a player with no opponent in a round gets 1 point (and, in Damath,
0 Damath points scored). *(Builder's call; easy to change.)*

**Forfeit** — a paired game where a player didn't show up can be recorded as a
forfeit win for the other player (both sections). The winner gets 1 point; a
forfeit does not count as a "win" in the chess tiebreak, and carries 0 Damath
points for both players. The game stays on both players' score cards, marked
"Forfeit". *(Builder's call; easy to change.)*

**Withdrawn players** — a player can be marked *withdrawn* in a tournament. They
stay in the standings (marked) with the results they already have, and stop
appearing in the pairing picker for new rounds. *(Builder's call.)*

**Standings order** *(builder's call; easy to change)*:
- Chess: points → number of wins → name.
- Damath: match points → total Damath points scored → name.

## Approaches considered

| Approach | Trade-off | Decision |
|---|---|---|
| **A. Next.js + local SQLite file** | Durable, zero external setup, easy to move online later (swap to a hosted DB). | **Chosen** (builder's call; owner left the "how" to the builder). |
| B. Next.js + browser localStorage | Simplest, but data is tied to one browser and easily lost; can never be shared. | Rejected: conflicts with "don't lose results". |
| C. Next.js + hosted DB (e.g. Supabase) | Shareable from day one, but needs accounts, setup and auth. | Rejected for now: more than a hobby project needs. |

## Decided by the owner

- Groupings are exactly **Chess** and **Damath**; tournaments are created under each.
- "Score card" means a player's **round-by-round results** in a tournament.
- Pairings are **entered by hand** by the organizer each round.
- Damath is the **regular (whole-number)** variant, not fraction Damath.
- Single organizer, no logins, runs locally first.

## Builder's calls

- **Stack:** Next.js 16 (App Router, TypeScript), Tailwind CSS, Drizzle ORM with
  `better-sqlite3`. Database file at `data/app.db` (git-ignored). Server
  Components for reading, Server Actions for writing.
- **Shared player roster.** Players are created once and can enter any tournament
  in either section, so a player page can show their history across tournaments.
  A player can also be added inline while setting up a tournament.
- **Rounds are open-ended.** The organizer adds rounds one at a time; no fixed
  round count is required. A tournament has a status: upcoming, ongoing, finished
  (set by hand).
- **Pairing checks.** A player can't be paired with themself or appear twice in one
  round. Rematches are allowed but flagged with a warning.
- **Sides.** Chess games record White and Black; Damath games record Player 1 and
  Player 2. Shown on the score card.
- **Editing.** Any result can be edited or cleared later; standings and score cards
  are always computed from the stored games, never stored separately. Deleting a
  round deletes its games. A player can only be removed from a tournament if they
  have no games in it.
- **Tests:** unit tests (Vitest) for scoring and standings logic.

## Pages

```
/                         Home: Chess and Damath sections, recent tournaments in each
/chess, /damath           Section: list of its tournaments + "New tournament"
/tournaments/[id]         Tournament: Standings | Rounds | Players
/tournaments/[id]/rounds/[n]        Enter/edit one round's pairings and results
/tournaments/[id]/players/[pid]     A player's score card for this tournament
/players                  Roster
/players/[pid]            Player profile: tournaments played, results in each
```

Score card (example, chess):

```
Round | Opponent      | Side  | Result | Pts | Total
  1   | Ana Cruz      | White | Won    |  1  |  1
  2   | Ben Reyes     | Black | Draw   |  ½  |  1½
  3   | (bye)         |   –   | Bye    |  1  |  2½
```

Damath score card adds "My score" and "Opp. score" columns.

## Data (shape, not final schema)

- **Player**: name.
- **Tournament**: game type (chess | damath), name, date, optional location/notes,
  status.
- **Entry**: which players are in which tournament.
- **Round**: tournament, round number.
- **Game**: round, player 1 (White), player 2 (Black, or none for a bye), result.
  Chess: 1-0 / 0-1 / ½-½ / forfeit win for either side / not played yet. Damath:
  player 1 score, player 2 score (empty until played), or forfeit win for either
  side. A stored result field is kept alongside Damath scores so forfeits fit.

## Left to the builder

Visual styling, component structure, exact schema and migrations, empty states,
form layouts, and navigation details.
