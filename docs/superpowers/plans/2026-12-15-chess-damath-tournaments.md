# Chess & Damath Tournament Tracker Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A local Next.js site where one organizer runs Chess and Damath tournaments, enters pairings and results by hand each round, and sees standings and per-player round-by-round score cards.

**Architecture:** Pure scoring logic lives in `src/lib/domain` (no I/O, unit-tested). A thin data layer in `src/lib/data` reads/writes SQLite through Drizzle and calls the domain for validation and computation (integration-tested against in-memory SQLite). Pages are Server Components that read via the data layer; forms post to Server Actions in `src/lib/actions`, which call the data layer and surface `UserError` messages next to the form.

**Tech Stack:** Next.js 16.5 (App Router, TypeScript, Tailwind v4, React 19), Drizzle ORM 0.45 + drizzle-kit 0.31, better-sqlite3 13, Vitest 5, tsx 4, Playwright 1.66. Node 22.13+.

**Spec:** `docs/superpowers/specs/2026-12-15-chess-damath-tournaments-design.md`

## Global Constraints

- Two sections only, named exactly **Chess** and **Damath**, at `/chess` and `/damath`. `GameType` is `'chess' | 'damath'`.
- Single organizer, no logins, no external services. Runs with `npm install` + `npm run dev`.
- Database: SQLite file at `process.env.DB_PATH ?? 'data/app.db'`; `/data` is git-ignored; `PRAGMA foreign_keys = ON`. Migrations live in `drizzle/` (committed) and run automatically when the DB is opened.
- Chess points 1 / ½ / 0. Damath match points 1 / ½ / 0; higher Damath total wins, equal totals draw.
- Damath scores are signed, rounded to 2 decimal places, stored as **integer hundredths** — never floats in the DB.
- Bye = 1 point, 0 Damath points, not a win. Forfeit win = 1 point, not a "win" for the chess tiebreak, 0 Damath points for both; stays on both score cards.
- Standings order — Chess: points → wins at the board → name. Damath: match points → total Damath points → name. Name compare: `localeCompare(…, undefined, { sensitivity: 'base' })`, then player id.
- Standings and score cards are always computed from stored games, never stored.
- Sides: chess `White` / `Black` (player 1 is White); Damath `Player 1` / `Player 2`.
- Points render via `formatPoints` (`2½`); Damath scores via `formatDamathScore` (`-2.25`).
- Next 16: page `params` and `searchParams` are Promises — `await` them. Every page that reads the DB has `export const dynamic = 'force-dynamic'`.
- User-caused failures throw `UserError` (from `src/lib/errors.ts`) with the exact messages in this plan; actions show them in a `role="alert"` element next to the form. Unknown ids in URLs → `notFound()`.
- UI copy the e2e test relies on (exact): nav `Home`, `Chess`, `Damath`, `Players`; section heading `Chess tournaments` / `Damath tournaments`; fields `Name`, `Date`, `Location`, button `Create tournament`; tournament tabs `Standings`, `Rounds`, `Players` (via `?tab=standings|rounds|players`, default standings); entrant controls `Existing player` + `Add to tournament`, `New player name` + `Add new player`, `Withdraw` / `Reinstate`, `Remove`; `Add round`, `Delete last round`; add-game selects labelled `White`/`Black` or `Player 1`/`Player 2` (second one has option `Bye`) + `Add game`; result select `Result` + `Save result`; Damath inputs `Player 1 score`, `Player 2 score` + `Save scores`; badge `Rematch`; players page field `Name` + `Add player`.
- Standings table columns, in order: `#`, `Player`, `Pts`, `W`, `D`, `L`, `Byes`, (`Damath pts` — Damath only), `Played`. Footnote: "W counts games won at the board; forfeit wins and byes count only in Pts."

## Review Focus

1. **Unplayed games mid-tournament** (paired, no result yet) must not add points, count as played, or move the score-card running total. → Tasks 2, 3.
2. **Damath scores typed oddly** (`" 7 "`, `".5"`, `"+4"`, `"-0"`, `"2.335"`, `"3,5"`, `"1e3"`) are accepted and rounded, or rejected with "Enter scores like 12, 3.5 or -2.25." — never NaN or float drift. → Task 1 (parser), Task 10 (e2e alert).
3. **Switching a Damath game between scores and forfeit** leaves no stale scores and the outcome always matches what's stored. → Task 5.
4. **Bad URLs** (`/tournaments/abc`, `/tournaments/999`, a round that doesn't exist, a player not in the tournament) show the 404 page, not a crash. → Task 7 (`parseId`), Tasks 8–9 (smoke curls).
5. **Removing people with history** (delete a player who is entered somewhere; remove an entrant who has games) is refused with a clear message and nothing is lost. → Tasks 4, 5.

---

## File Structure

```
next.config.ts  vitest.config.ts  drizzle.config.ts  playwright.config.ts
drizzle/                         generated SQL migrations (committed)
scripts/seed.ts                  demo data into DB_PATH (refuses non-empty DB)
e2e/smoke.spec.ts                Playwright end-to-end flows
src/lib/errors.ts                UserError
src/lib/params.ts                parseId
src/lib/labels.ts                display labels/options
src/lib/domain/types.ts          shared domain types
src/lib/domain/scoring.ts        per-game points, Damath parse/format, point format
src/lib/domain/standings.ts      computeStandings
src/lib/domain/scorecard.ts      buildScoreCard
src/lib/domain/pairing.ts        checkNewGame, rematchGameIds
src/lib/db/schema.ts             Drizzle tables
src/lib/db/client.ts             createDb, getDb, Db
src/lib/data/players.ts          roster CRUD
src/lib/data/tournaments.ts      tournaments + entrants
src/lib/data/rounds.ts           rounds + games + results
src/lib/data/views.ts            standings / score card / player history read models
src/lib/actions/run.ts           FormState, attempt, readId (not "use server")
src/lib/actions/{players,tournaments,rounds}.ts   "use server" actions
src/components/action-form.tsx   ActionForm, SubmitButton, ConfirmSubmit (client)
src/components/{section-page,tournament-list,standings-table,score-card-table,game-row}.tsx
src/app/layout.tsx  page.tsx  chess/page.tsx  damath/page.tsx
src/app/players/page.tsx  players/[pid]/page.tsx
src/app/tournaments/[id]/page.tsx  [id]/edit/page.tsx  [id]/rounds/[n]/page.tsx  [id]/players/[pid]/page.tsx
```

Tests are colocated as `*.test.ts` next to the module.

---

### Task 1: Scaffold the app and the scoring primitives

**Files:**
- Create (scaffold): whole Next.js app via create-next-app
- Create: `vitest.config.ts`, `src/lib/domain/types.ts`, `src/lib/domain/scoring.ts`, `src/lib/domain/scoring.test.ts`
- Modify: `package.json` (scripts), `.gitignore`, `next.config.ts`

**Interfaces:**
- Produces: all types in `types.ts` below; `pointsFor(game: GameRecord, playerId: number): number | null`; `damathOutcome(p1: number, p2: number): 'P1_WIN' | 'P2_WIN' | 'DRAW'`; `parseDamathScore(input: string): number | null` (hundredths); `formatDamathScore(hundredths: number): string`; `formatPoints(points: number): string`.

- [ ] **Step 1: Scaffold into the existing folder** (`docs/` is allowed by create-next-app)

Run: `npx create-next-app@16.5.1 . --ts --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm --no-react-compiler --no-agents-md --disable-git --yes`
Expected: "Success! Created chess", `docs/` untouched.

- [ ] **Step 2: Install dependencies**

Run: `npm i drizzle-orm better-sqlite3 && npm i -D drizzle-kit @types/better-sqlite3 vitest tsx`

- [ ] **Step 3: Configure tooling**

- `vitest.config.ts`: `environment: 'node'`, `include: ['src/**/*.test.ts']`, alias `@` → `./src`.
- `package.json` scripts: add `"test": "vitest run"`, `"db:generate": "drizzle-kit generate"`, `"seed": "tsx scripts/seed.ts"`.
- `.gitignore`: add `/data`, `/test-results`, `/playwright-report`.
- `next.config.ts`: `serverExternalPackages: ['better-sqlite3']`.

- [ ] **Step 4: Start version control and commit the scaffold**

```bash
git init && git add -A && git commit -m "chore: scaffold Next.js app with test tooling"
```

- [ ] **Step 5: Write `src/lib/domain/types.ts`**

```ts
export type GameType = 'chess' | 'damath';
export type TournamentStatus = 'upcoming' | 'ongoing' | 'finished';
export type Outcome = 'P1_WIN' | 'P2_WIN' | 'DRAW' | 'P1_FORFEIT_WIN' | 'P2_FORFEIT_WIN';
export const OUTCOMES: readonly Outcome[] = ['P1_WIN', 'P2_WIN', 'DRAW', 'P1_FORFEIT_WIN', 'P2_FORFEIT_WIN'];

/** A game as the domain sees it. player2Id null = bye. Scores are Damath hundredths. */
export interface GameRecord {
  id: number; round: number; player1Id: number; player2Id: number | null;
  result: Outcome | null; p1Score: number | null; p2Score: number | null;
}
export interface Entrant { playerId: number; name: string; withdrawn: boolean }
export interface StandingRow {
  rank: number; playerId: number; name: string; withdrawn: boolean;
  played: number; wins: number; forfeitWins: number; draws: number; losses: number; byes: number;
  points: number; damathPoints: number; // hundredths
}
export type ScoreCardResult = 'Won' | 'Lost' | 'Draw' | 'Bye' | 'Won (forfeit)' | 'Lost (forfeit)' | 'Not played';
export interface ScoreCardRow {
  round: number; gameId: number; opponentId: number | null; opponentName: string | null;
  side: 'White' | 'Black' | 'Player 1' | 'Player 2' | null;
  result: ScoreCardResult; points: number | null; total: number;
  myScore: number | null; oppScore: number | null; // Damath hundredths; null for chess
}
```

- [ ] **Step 6: Write the failing tests** `src/lib/domain/scoring.test.ts`

```ts
import { describe, expect, it } from 'vitest';
import { pointsFor, damathOutcome, parseDamathScore, formatDamathScore, formatPoints } from './scoring';
import type { GameRecord } from './types';

const game = (o: Partial<GameRecord>): GameRecord =>
  ({ id: 1, round: 1, player1Id: 1, player2Id: 2, result: null, p1Score: null, p2Score: null, ...o });

describe('pointsFor', () => {
  it('wins are 1/0', () => { const g = game({ result: 'P1_WIN' }); expect([pointsFor(g, 1), pointsFor(g, 2)]).toEqual([1, 0]); });
  it('draws are ½ each', () => { const g = game({ result: 'DRAW' }); expect([pointsFor(g, 1), pointsFor(g, 2)]).toEqual([0.5, 0.5]); });
  it('forfeit wins are 1/0', () => { const g = game({ result: 'P2_FORFEIT_WIN' }); expect([pointsFor(g, 1), pointsFor(g, 2)]).toEqual([0, 1]); });
  it('a bye is 1', () => expect(pointsFor(game({ player2Id: null }), 1)).toBe(1));
  it('an unplayed game is null', () => expect(pointsFor(game({}), 1)).toBeNull());
});

describe('damathOutcome', () => {
  it('higher total wins, equal draws', () => {
    expect(damathOutcome(1050, 300)).toBe('P1_WIN');
    expect(damathOutcome(-200, 0)).toBe('P2_WIN');
    expect(damathOutcome(800, 800)).toBe('DRAW');
  });
});

describe('parseDamathScore', () => {
  it.each([['12', 1200], ['3.5', 350], ['-3.5', -350], ['2.333', 233], ['2.335', 234], ['-2.335', -234],
    [' 7 ', 700], ['.5', 50], ['+4', 400], ['5.', 500]])('parses %j as %i', (s, n) => expect(parseDamathScore(s)).toBe(n));
  it.each(['-0', '-0.004'])('returns +0 for %j', (s) => expect(Object.is(parseDamathScore(s), 0)).toBe(true));
  it.each(['', '  ', 'abc', '3,5', '1e3', '--1', '1.2.3'])('rejects %j', (s) => expect(parseDamathScore(s)).toBeNull());
});

describe('formatting', () => {
  it.each([[350, '3.5'], [1200, '12'], [-233, '-2.33'], [5, '0.05'], [-5, '-0.05'], [0, '0']])
    ('formatDamathScore(%i) = %j', (n, s) => expect(formatDamathScore(n)).toBe(s));
  it.each([[0, '0'], [0.5, '½'], [1, '1'], [2.5, '2½']])('formatPoints(%d) = %j', (n, s) => expect(formatPoints(n)).toBe(s));
});
```

- [ ] **Step 7: Run to verify failure** — `npm test -- src/lib/domain/scoring.test.ts` → FAIL (cannot resolve `./scoring`).

- [ ] **Step 8: Implement `src/lib/domain/scoring.ts`**

`parseDamathScore`: trim, match `/^([+-]?)(\d*)(?:\.(\d*))?$/` requiring at least one digit; do the rounding on digit strings (integer part × 100 + first two fraction digits, +1 if the third fraction digit ≥ 5 — i.e. half away from zero), then apply the sign and normalize `-0` to `0`. No `parseFloat`.

- [ ] **Step 9: Run to verify pass** — `npm test` → all PASS.

- [ ] **Step 10: Commit** — `git add -A && git commit -m "feat: domain types and scoring primitives"`

---

### Task 2: Standings

**Files:** Create `src/lib/domain/standings.ts`, `src/lib/domain/standings.test.ts`

**Interfaces:**
- Consumes: `pointsFor` (Task 1), types.
- Produces: `computeStandings(gameType: GameType, entrants: Entrant[], games: GameRecord[]): StandingRow[]` — one row per entrant (even with no games), sorted per Global Constraints, `rank` = position (1-based).

- [ ] **Step 1: Write the failing tests**

```ts
import { describe, expect, it } from 'vitest';
import { computeStandings } from './standings';
import type { Entrant, GameRecord, Outcome, StandingRow } from './types';

const E = (playerId: number, name: string, withdrawn = false): Entrant => ({ playerId, name, withdrawn });
let id = 1;
const G = (round: number, p1: number, p2: number | null, result: Outcome | null, s1: number | null = null, s2: number | null = null): GameRecord =>
  ({ id: id++, round, player1Id: p1, player2Id: p2, result, p1Score: s1, p2Score: s2 });
const names = (rows: StandingRow[]) => rows.map((r) => r.name);

describe('computeStandings', () => {
  it('ranks by points, then name', () => {
    const rows = computeStandings('chess', [E(1, 'Ana'), E(2, 'Ben'), E(3, 'Dina'), E(4, 'Carl')],
      [G(1, 1, 2, 'P1_WIN'), G(1, 3, 4, 'DRAW')]);
    expect(names(rows)).toEqual(['Ana', 'Carl', 'Dina', 'Ben']);
    expect(rows.map((r) => r.rank)).toEqual([1, 2, 3, 4]);
    expect(rows[0]).toMatchObject({ points: 1, wins: 1, draws: 0, losses: 0, played: 1 });
    expect(rows[1]).toMatchObject({ points: 0.5, draws: 1 });
  });

  it('chess tiebreak counts wins at the board, not forfeit wins or byes', () => {
    const rows = computeStandings('chess', [E(1, 'Aaron'), E(2, 'Zed'), E(3, 'Opp1'), E(4, 'Opp2'), E(5, 'Bea')],
      [G(1, 1, 3, 'P1_FORFEIT_WIN'), G(1, 2, 4, 'P1_WIN'), G(1, 5, null, null)]);
    expect(names(rows)).toEqual(['Zed', 'Aaron', 'Bea', 'Opp1', 'Opp2']);
    expect(rows[1]).toMatchObject({ points: 1, wins: 0, forfeitWins: 1 });
    expect(rows[2]).toMatchObject({ points: 1, wins: 0, byes: 1, played: 1 });
    expect(rows[3]).toMatchObject({ points: 0, losses: 1 });
  });

  it('damath ranks by match points, then total Damath points', () => {
    const rows = computeStandings('damath', [E(1, 'Pia'), E(2, 'Quin'), E(3, 'Rex'), E(4, 'Sol')],
      [G(1, 1, 2, 'P1_WIN', 1050, 300), G(1, 3, 4, 'P1_WIN', 2000, 1900)]);
    expect(names(rows)).toEqual(['Rex', 'Pia', 'Sol', 'Quin']);
    expect(rows.find((r) => r.name === 'Sol')!.damathPoints).toBe(1900);
  });

  it('damath byes and forfeits add no Damath points', () => {
    const rows = computeStandings('damath', [E(1, 'A'), E(2, 'B'), E(3, 'C')],
      [G(1, 1, null, null), G(1, 2, 3, 'P2_FORFEIT_WIN')]);
    expect(rows.every((r) => r.damathPoints === 0)).toBe(true);
    expect(rows.find((r) => r.name === 'C')).toMatchObject({ points: 1, forfeitWins: 1 });
    expect(rows.find((r) => r.name === 'B')).toMatchObject({ points: 0, losses: 1 });
  });

  it('unplayed games count for nothing', () => {
    const rows = computeStandings('chess', [E(1, 'A'), E(2, 'B')], [G(1, 1, 2, null)]);
    for (const r of rows) expect(r).toMatchObject({ played: 0, points: 0, wins: 0, draws: 0, losses: 0 });
  });

  it('lists every entrant and carries withdrawn', () => {
    const rows = computeStandings('chess', [E(1, 'Ana'), E(2, 'Ben', true)], []);
    expect(rows.map((r) => [r.name, r.withdrawn])).toEqual([['Ana', false], ['Ben', true]]);
  });
});
```

- [ ] **Step 2: Run to verify failure** — `npm test -- src/lib/domain/standings.test.ts` → FAIL (module not found).
- [ ] **Step 3: Implement `computeStandings`** — check bye (`player2Id === null`) before checking `result === null`.
- [ ] **Step 4: Run to verify pass** — `npm test` → PASS.
- [ ] **Step 5: Commit** — `git add -A && git commit -m "feat: standings computation for chess and damath"`

---

### Task 3: Score card

**Files:** Create `src/lib/domain/scorecard.ts`, `src/lib/domain/scorecard.test.ts`

**Interfaces:**
- Consumes: `pointsFor`, types.
- Produces: `buildScoreCard(gameType: GameType, playerId: number, games: GameRecord[], names: Map<number, string>): ScoreCardRow[]` — only the player's games, sorted by round; `total` is the running sum of non-null `points`.

- [ ] **Step 1: Write the failing tests** (reuse the `G` helper from Task 2's test, copied locally)

```ts
const names = new Map([[1, 'You'], [2, 'Ana Cruz'], [3, 'Ben Reyes'], [4, 'Cy']]);
const view = (rows: ScoreCardRow[]) => rows.map((r) => [r.round, r.opponentName, r.side, r.result, r.points, r.total]);

it('matches the spec example: sides, bye, running total; input order does not matter', () => {
  const rows = buildScoreCard('chess', 1, [G(3, 1, null, null), G(1, 1, 2, 'P1_WIN'), G(2, 3, 1, 'DRAW')], names);
  expect(view(rows)).toEqual([[1, 'Ana Cruz', 'White', 'Won', 1, 1], [2, 'Ben Reyes', 'Black', 'Draw', 0.5, 1.5], [3, null, null, 'Bye', 1, 2.5]]);
});
it('shows unplayed games without changing the total', () => {
  const rows = buildScoreCard('chess', 1, [G(1, 1, 2, 'P2_WIN'), G(2, 4, 1, null)], names);
  expect(rows.map((r) => [r.result, r.points, r.total])).toEqual([['Lost', 0, 0], ['Not played', null, 0]]);
});
it('labels forfeits for both players', () => {
  const g = G(1, 1, 2, 'P1_FORFEIT_WIN');
  expect(buildScoreCard('chess', 1, [g], names)[0].result).toBe('Won (forfeit)');
  expect(buildScoreCard('chess', 2, [g], names)[0].result).toBe('Lost (forfeit)');
});
it('damath: Player 1/2 sides and own score first', () => {
  const [row] = buildScoreCard('damath', 1, [G(1, 2, 1, 'P1_WIN', 1050, -225)], names);
  expect(row).toMatchObject({ side: 'Player 2', result: 'Lost', myScore: -225, oppScore: 1050, opponentId: 2 });
});
it('chess rows have null scores and skip other players\' games', () => {
  const rows = buildScoreCard('chess', 1, [G(1, 1, 2, 'DRAW'), G(1, 3, 4, 'P1_WIN')], names);
  expect(rows).toHaveLength(1);
  expect(rows[0]).toMatchObject({ myScore: null, oppScore: null });
});
```

- [ ] **Step 2: Run to verify failure** — `npm test -- src/lib/domain/scorecard.test.ts` → FAIL.
- [ ] **Step 3: Implement `buildScoreCard`.**
- [ ] **Step 4: Run to verify pass** — `npm test` → PASS.
- [ ] **Step 5: Commit** — `git add -A && git commit -m "feat: per-player score card"`

---

### Task 4: Database, players and tournaments

**Files:**
- Create: `drizzle.config.ts`, `src/lib/errors.ts`, `src/lib/db/schema.ts`, `src/lib/db/client.ts`, `drizzle/*` (generated), `src/lib/data/players.ts`, `src/lib/data/players.test.ts`, `src/lib/data/tournaments.ts`, `src/lib/data/tournaments.test.ts`

**Interfaces:**
- Produces:
  - `class UserError extends Error` (`name = 'UserError'`).
  - Tables (Drizzle `sqlite-core`, integer `id` autoincrement PKs):
    `players(name text not null)`;
    `tournaments(gameType text enum not null, name text not null, date text null /*YYYY-MM-DD*/, location text null, notes text null, status text enum not null default 'upcoming')`;
    `entries(tournamentId → tournaments cascade, playerId → players restrict, withdrawn boolean not null default false, unique(tournamentId, playerId))`;
    `rounds(tournamentId → tournaments cascade, number int not null, unique(tournamentId, number))`;
    `games(roundId → rounds cascade, player1Id → players restrict, player2Id → players restrict null, result text enum null, p1Score int null, p2Score int null)`.
  - `type Db`; `createDb(filename: string): Db` (opens, `foreign_keys = ON`, WAL unless `:memory:`, runs migrations from `path.join(process.cwd(), 'drizzle')`); `getDb(): Db` (singleton on `globalThis`, file from `DB_PATH ?? 'data/app.db'`, creates the directory).
  - `type Player = { id: number; name: string }`; `type Tournament = { id; gameType: GameType; name; date: string | null; location: string | null; notes: string | null; status: TournamentStatus }`; `type TournamentInput = { name: string; date: string | null; location: string | null; notes: string | null }`.
  - players.ts: `createPlayer(db, name): Player`, `listPlayers(db): Player[]` (by name, case-insensitive), `getPlayer(db, id): Player | undefined`, `renamePlayer(db, id, name): void`, `deletePlayer(db, id): void`.
  - tournaments.ts: `createTournament(db, gameType, input): Tournament` (status `upcoming`), `updateTournament(db, id, input & { status: TournamentStatus }): void`, `deleteTournament(db, id): void`, `listTournaments(db, gameType, limit?): Tournament[]` (date desc, undated last, then id desc), `getTournament(db, id): Tournament | undefined`, `listEntrants(db, tournamentId): Entrant[]` (by name), `addEntrant(db, tournamentId, playerId): void`, `addNewPlayerAsEntrant(db, tournamentId, name): Player` (one transaction), `setWithdrawn(db, tournamentId, playerId, withdrawn: boolean): void`, `removeEntrant(db, tournamentId, playerId): void`.
  - Messages: `Name is required.` · `A player named "<name>" already exists.` (case-insensitive, trimmed; renaming to a new case of your own name is allowed) · `Remove this player from their tournaments before deleting them.` · `Tournament name is required.` · `Date must be YYYY-MM-DD.` · `<name> is already in this tournament.`

- [ ] **Step 1: Write `schema.ts`, `client.ts`, `drizzle.config.ts`** (`dialect: 'sqlite'`, `schema: './src/lib/db/schema.ts'`, `out: './drizzle'`), then run `npm run db:generate` → creates `drizzle/0000_*.sql`.

- [ ] **Step 2: Write the failing tests** (both files start with `let db: Db; beforeEach(() => { db = createDb(':memory:'); });` and `const input = (o = {}) => ({ name: 'Blitz Night', date: '2026-12-20', location: null, notes: null, ...o });`)

```ts
// players.test.ts
it('creates trimmed players and lists them by name', () => {
  createPlayer(db, '  zoe '); createPlayer(db, 'Ana');
  expect(listPlayers(db).map((p) => p.name)).toEqual(['Ana', 'zoe']);
});
it('rejects blank names', () => {
  expect(() => createPlayer(db, '   ')).toThrow(UserError);
  expect(() => createPlayer(db, '   ')).toThrow('Name is required.');
});
it('rejects duplicate names ignoring case', () => {
  createPlayer(db, 'Ana');
  expect(() => createPlayer(db, ' ana ')).toThrow('A player named "ana" already exists.');
});
it('allows renaming to a new case of the same name, not to another player\'s', () => {
  const a = createPlayer(db, 'ana'); createPlayer(db, 'Ben');
  renamePlayer(db, a.id, 'Ana'); expect(getPlayer(db, a.id)!.name).toBe('Ana');
  expect(() => renamePlayer(db, a.id, 'ben')).toThrow('A player named "ben" already exists.');
});
it('refuses to delete an entered player; deletes one with no tournaments', () => {
  const a = createPlayer(db, 'Ana'), b = createPlayer(db, 'Ben');
  addEntrant(db, createTournament(db, 'chess', input()).id, a.id);
  expect(() => deletePlayer(db, a.id)).toThrow('Remove this player from their tournaments before deleting them.');
  deletePlayer(db, b.id); expect(listPlayers(db).map((p) => p.name)).toEqual(['Ana']);
});

// tournaments.test.ts
it('creates as upcoming and lists only under its own section', () => {
  const t = createTournament(db, 'damath', input());
  expect(t).toMatchObject({ gameType: 'damath', name: 'Blitz Night', status: 'upcoming' });
  expect(listTournaments(db, 'chess')).toEqual([]);
  expect(listTournaments(db, 'damath').map((x) => x.id)).toEqual([t.id]);
});
it('lists newest date first, undated last, and honours limit', () => {
  createTournament(db, 'chess', input({ name: 'A', date: '2026-01-01' }));
  createTournament(db, 'chess', input({ name: 'B', date: '2026-06-01' }));
  createTournament(db, 'chess', input({ name: 'C', date: null }));
  expect(listTournaments(db, 'chess').map((t) => t.name)).toEqual(['B', 'A', 'C']);
  expect(listTournaments(db, 'chess', 2)).toHaveLength(2);
});
it('validates name and date', () => {
  expect(() => createTournament(db, 'chess', input({ name: ' ' }))).toThrow('Tournament name is required.');
  expect(() => createTournament(db, 'chess', input({ date: '20/12/2026' }))).toThrow('Date must be YYYY-MM-DD.');
});
it('updates fields and status', () => {
  const t = createTournament(db, 'chess', input());
  updateTournament(db, t.id, { ...input({ name: 'Renamed', location: 'Hall' }), status: 'finished' });
  expect(getTournament(db, t.id)).toMatchObject({ name: 'Renamed', location: 'Hall', status: 'finished' });
});
it('manages entrants', () => {
  const t = createTournament(db, 'chess', input()), ana = createPlayer(db, 'Ana');
  addEntrant(db, t.id, ana.id);
  expect(() => addEntrant(db, t.id, ana.id)).toThrow('Ana is already in this tournament.');
  const ben = addNewPlayerAsEntrant(db, t.id, 'Ben');
  expect(() => addNewPlayerAsEntrant(db, t.id, 'ana')).toThrow('A player named "ana" already exists.');
  setWithdrawn(db, t.id, ben.id, true);
  expect(listEntrants(db, t.id)).toEqual([{ playerId: ana.id, name: 'Ana', withdrawn: false }, { playerId: ben.id, name: 'Ben', withdrawn: true }]);
  removeEntrant(db, t.id, ana.id);
  expect(listEntrants(db, t.id).map((e) => e.name)).toEqual(['Ben']);
});
it('deleting a tournament removes its entries but keeps players', () => {
  const t = createTournament(db, 'chess', input()); const p = addNewPlayerAsEntrant(db, t.id, 'Ana');
  deleteTournament(db, t.id);
  expect(getTournament(db, t.id)).toBeUndefined(); expect(getPlayer(db, p.id)).toBeDefined();
});
```

- [ ] **Step 3: Run to verify failure** — `npm test -- src/lib/data` → FAIL (functions not exported).
- [ ] **Step 4: Implement `errors.ts`, `players.ts`, `tournaments.ts`.**
- [ ] **Step 5: Run to verify pass** — `npm test` → PASS.
- [ ] **Step 6: Commit** — `git add -A && git commit -m "feat: sqlite schema, players and tournaments data layer"`

---

### Task 5: Rounds, games and results

**Files:** Create `src/lib/domain/pairing.ts`, `src/lib/domain/pairing.test.ts`, `src/lib/data/rounds.ts`, `src/lib/data/rounds.test.ts`; Modify `src/lib/data/tournaments.ts` (`removeEntrant` game check)

**Interfaces:**
- Consumes: Task 4 data layer; `damathOutcome` (Task 1).
- Produces:
  - `checkNewGame(roundGames: GameRecord[], entrants: Entrant[], player1Id: number, player2Id: number | null): string | null` — first failing rule, in this order: `A player can't play against themself.` · `That player isn't in this tournament.` · `<name> has withdrawn from this tournament.` · `<name> is already paired in this round.` (check player 1 before player 2 for each rule).
  - `rematchGameIds(games: GameRecord[]): Set<number>` — non-bye games whose two players already met in an earlier round (either side).
  - rounds.ts: `type RoundSummary = { id: number; number: number; games: number; finished: number }` (byes count as finished); `listRounds(db, tournamentId): RoundSummary[]`; `getRound(db, tournamentId, number): { id: number; number: number } | undefined`; `addRound(db, tournamentId): number` (new number = max + 1, first is 1); `deleteLastRound(db, tournamentId): void` (no-op if none); `listGames(db, tournamentId): GameRecord[]` (by round, then id); `addGame(db, roundId, player1Id, player2Id: number | null): number`; `deleteGame(db, gameId): void`; `setResult(db, gameId, result: Outcome | null): void` (always clears scores); `setDamathScores(db, gameId, p1: number, p2: number): void` (hundredths; stores `damathOutcome`).
  - Messages: `A bye has no result to record.` · `Enter both Damath scores to record a result.` (Damath `setResult` with a non-forfeit outcome) · `Scores are only recorded for Damath games.` · `<name> has games in this tournament. Mark them withdrawn instead.` (from `removeEntrant`).

- [ ] **Step 1: Write the failing pairing tests** (`E`, `G` helpers as in Task 2)

```ts
const entrants = [E(1, 'Ana'), E(2, 'Ben'), E(3, 'Cy'), E(4, 'Dee', true)];
const round = [G(2, 1, 2, null)];
it('accepts free entrants, including a bye', () => expect(checkNewGame(round, entrants, 3, null)).toBeNull());
it.each([
  [[], 1, 1, "A player can't play against themself."],
  [[], 1, 99, "That player isn't in this tournament."],
  [[], 1, 4, 'Dee has withdrawn from this tournament.'],
  [round, 3, 2, 'Ben is already paired in this round.'],
  [round, 1, null, 'Ana is already paired in this round.'],
])('rejects %#', (games, p1, p2, msg) => expect(checkNewGame(games as GameRecord[], entrants, p1 as number, p2 as number | null)).toBe(msg));
it('flags rematches from earlier rounds on either side, not first meetings or byes', () => {
  const a = G(1, 1, 2, 'P1_WIN'), b = G(2, 2, 1, null), c = G(2, 3, null, null), d = G(3, 3, null, null), e = G(2, 3, 4, null);
  expect(rematchGameIds([a, b, c, d, e])).toEqual(new Set([b.id]));
});
```

- [ ] **Step 2: Write the failing rounds tests** — `setup(gameType)` creates a tournament, players Ana, Ben, Cy, Dee, enters all, and returns `{ t, ana, ben, cy, dee }`.

```ts
it('numbers rounds from 1 and deletes only the last, with its games', () => {
  const { t, ana, ben } = setup('chess');
  expect([addRound(db, t.id), addRound(db, t.id)]).toEqual([1, 2]);
  addGame(db, getRound(db, t.id, 2)!.id, ana.id, ben.id);
  deleteLastRound(db, t.id);
  expect(listRounds(db, t.id).map((r) => r.number)).toEqual([1]);
  expect(listGames(db, t.id)).toEqual([]);
  expect(addRound(db, t.id)).toBe(2);
});
it('addGame enforces pairing rules including withdrawn players', () => {
  const { t, ana, ben, cy, dee } = setup('chess'); const r = getRound(db, t.id, addRound(db, t.id))!;
  addGame(db, r.id, ana.id, ben.id);
  expect(() => addGame(db, r.id, ben.id, cy.id)).toThrow('Ben is already paired in this round.');
  setWithdrawn(db, t.id, dee.id, true);
  expect(() => addGame(db, r.id, cy.id, dee.id)).toThrow('Dee has withdrawn from this tournament.');
});
it('chess: records, clears and refuses results correctly', () => {
  const { t, ana, ben, cy } = setup('chess'); const r = getRound(db, t.id, addRound(db, t.id))!;
  const g = addGame(db, r.id, ana.id, ben.id), bye = addGame(db, r.id, cy.id, null);
  setResult(db, g, 'DRAW'); expect(listGames(db, t.id)[0].result).toBe('DRAW');
  setResult(db, g, null); expect(listGames(db, t.id)[0].result).toBeNull();
  expect(() => setResult(db, bye, 'P1_WIN')).toThrow('A bye has no result to record.');
  expect(() => setDamathScores(db, g, 100, 0)).toThrow('Scores are only recorded for Damath games.');
  expect(listRounds(db, t.id)[0]).toMatchObject({ games: 2, finished: 1 });
});
it('damath: scores store hundredths and derive the outcome; switching to forfeit and back leaves no stale data', () => {
  const { t, ana, ben } = setup('damath'); const r = getRound(db, t.id, addRound(db, t.id))!;
  const g = addGame(db, r.id, ana.id, ben.id);
  setDamathScores(db, g, 1050, -225);
  expect(listGames(db, t.id)[0]).toMatchObject({ p1Score: 1050, p2Score: -225, result: 'P1_WIN' });
  setResult(db, g, 'P2_FORFEIT_WIN');
  expect(listGames(db, t.id)[0]).toMatchObject({ p1Score: null, p2Score: null, result: 'P2_FORFEIT_WIN' });
  setDamathScores(db, g, 800, 800);
  expect(listGames(db, t.id)[0]).toMatchObject({ p1Score: 800, p2Score: 800, result: 'DRAW' });
  expect(() => setResult(db, g, 'P1_WIN')).toThrow('Enter both Damath scores to record a result.');
});
it('removeEntrant refuses a player with games; deleteTournament removes rounds and games', () => {
  const { t, ana, ben } = setup('chess'); addGame(db, getRound(db, t.id, addRound(db, t.id))!.id, ana.id, ben.id);
  expect(() => removeEntrant(db, t.id, ana.id)).toThrow('Ana has games in this tournament. Mark them withdrawn instead.');
  deleteTournament(db, t.id);
  expect(listRounds(db, t.id)).toEqual([]); expect(listGames(db, t.id)).toEqual([]);
});
```

- [ ] **Step 3: Run to verify failure** — `npm test -- src/lib/domain/pairing.test.ts src/lib/data/rounds.test.ts` → FAIL.
- [ ] **Step 4: Implement `pairing.ts`, `rounds.ts`, and the `removeEntrant` check.** `addGame` loads the round's tournament, entrants and the round's games, then throws `new UserError(msg)` if `checkNewGame` returns one. `setResult`/`setDamathScores` look up the game's tournament `gameType` through `rounds`.
- [ ] **Step 5: Run to verify pass** — `npm test` → PASS.
- [ ] **Step 6: Commit** — `git add -A && git commit -m "feat: rounds, pairings and results data layer"`

---

### Task 6: Read models and demo seed

**Files:** Create `src/lib/data/views.ts`, `src/lib/data/views.test.ts`, `scripts/seed.ts`

**Interfaces:**
- Consumes: Tasks 2–5.
- Produces: `getStandings(db, tournamentId): StandingRow[]`; `getScoreCard(db, tournamentId, playerId): ScoreCardRow[]`; `type PlayerHistoryRow = { tournamentId: number; tournamentName: string; gameType: GameType; date: string | null; status: TournamentStatus; rank: number; entrants: number; points: number; played: number; withdrawn: boolean }`; `getPlayerHistory(db, playerId): PlayerHistoryRow[]` (date desc, undated last). Exported `seedDemo(db): void` in `scripts/seed.ts` and a CLI entry that opens `getDb()`, refuses with exit code 1 and `Database already has data; set DB_PATH to a new file.` if any player exists, else seeds and prints `Seeded: 6 players, 2 tournaments`.

**Seed contents** (fresh DB ⇒ these ids; UI tasks grep for them):
- Players 1–6: Ana Cruz, Ben Reyes, Carla Santos, Dan Lim, Ella Tan, Gio Ramos.
- Tournament 1, chess, "Demo Blitz Night", 2026-12-05, "Community Hall", finished. Entrants: Ana, Ben, Carla, Dan, Ella.
  R1 Ana–Ben `P1_WIN`, Carla–Dan `DRAW`, Ella bye · R2 Ben–Carla `P2_WIN`, Dan–Ella `P1_FORFEIT_WIN`, Ana bye · R3 Ana–Carla `DRAW`, Ella–Ben `P2_WIN`, Dan bye.
  Expected standings: Ana 2½, Dan 2½, Carla 2, Ben 1, Ella 1.
- Tournament 2, damath, "Demo Damath Cup", 2026-12-12, no location, ongoing. Entrants: Ana, Ben, Ella, Gio.
  R1 Gio–Ana scores 1050 / -225, Ben–Ella 800 / 800 · R2 Ana–Ben `P2_FORFEIT_WIN`, Gio–Ella unplayed.
  Expected standings: Ben 1½, Gio 1, Ella ½, Ana 0.

- [ ] **Step 1: Write the failing tests** (`beforeEach`: `db = createDb(':memory:'); seedDemo(db);`)

```ts
it('chess standings from the seed', () => {
  expect(getStandings(db, 1).map((r) => [r.name, r.points])).toEqual(
    [['Ana Cruz', 2.5], ['Dan Lim', 2.5], ['Carla Santos', 2], ['Ben Reyes', 1], ['Ella Tan', 1]]);
});
it('damath standings from the seed', () => {
  expect(getStandings(db, 2).map((r) => [r.name, r.points, r.damathPoints])).toEqual(
    [['Ben Reyes', 1.5, 800], ['Gio Ramos', 1, 1050], ['Ella Tan', 0.5, 800], ['Ana Cruz', 0, -225]]);
});
it('score card with opponent names', () => {
  expect(getScoreCard(db, 1, 1).map((r) => [r.round, r.opponentName, r.result, r.total])).toEqual(
    [[1, 'Ben Reyes', 'Won', 1], [2, null, 'Bye', 2], [3, 'Carla Santos', 'Draw', 2.5]]);
});
it('player history lists each tournament, newest first', () => {
  expect(getPlayerHistory(db, 1).map((h) => [h.tournamentName, h.rank, h.entrants, h.points])).toEqual(
    [['Demo Damath Cup', 4, 4, 0], ['Demo Blitz Night', 1, 5, 2.5]]);
  expect(getPlayerHistory(db, 6).map((h) => h.tournamentName)).toEqual(['Demo Damath Cup']);
});
```

- [ ] **Step 2: Run to verify failure** — `npm test -- src/lib/data/views.test.ts` → FAIL.
- [ ] **Step 3: Implement `views.ts` and `scripts/seed.ts`** (seed uses only data-layer functions). Guard the CLI entry so importing `seedDemo` in tests does not run it (e.g. `if (process.argv[1]?.endsWith('seed.ts'))`).
- [ ] **Step 4: Run to verify pass** — `npm test` → PASS.
- [ ] **Step 5: Check the CLI**

```bash
rm -f data/seed-check.db* && DB_PATH=data/seed-check.db npm run seed   # → Seeded: 6 players, 2 tournaments
DB_PATH=data/seed-check.db npm run seed; echo "exit $?"                 # → Database already has data…  exit 1
rm -f data/seed-check.db*
```

- [ ] **Step 6: Commit** — `git add -A && git commit -m "feat: read models and demo seed script"`

---

### Task 7: App shell, sections, and tournament create/edit/delete

**Files:**
- Create: `src/lib/params.ts`, `src/lib/params.test.ts`, `src/lib/labels.ts`, `src/lib/actions/run.ts`, `src/lib/actions/tournaments.ts`, `src/components/action-form.tsx`, `src/components/section-page.tsx`, `src/components/tournament-list.tsx`, `src/app/chess/page.tsx`, `src/app/damath/page.tsx`, `src/app/tournaments/[id]/edit/page.tsx`, `src/app/tournaments/[id]/page.tsx` (placeholder: header only; tabs come in Task 8)
- Modify: `src/app/layout.tsx`, `src/app/page.tsx`, `src/app/globals.css` (drop create-next-app demo styles)

**Interfaces:**
- Produces:
  - `parseId(raw: string): number | null` — `/^[1-9]\d*$/` only.
  - labels.ts: `SECTION_LABEL: Record<GameType, string>` (`Chess`, `Damath`); `STATUS_LABEL: Record<TournamentStatus, string>` (`Upcoming`, `Ongoing`, `Finished`); `CHESS_RESULT_OPTIONS` = `['', 'Not played'], ['P1_WIN', '1–0'], ['DRAW', '½–½'], ['P2_WIN', '0–1'], ['P1_FORFEIT_WIN', '1–0 (forfeit)'], ['P2_FORFEIT_WIN', '0–1 (forfeit)']`; `DAMATH_FORFEIT_OPTIONS` = `['', 'Not played / clear'], ['P1_FORFEIT_WIN', 'Player 1 wins by forfeit'], ['P2_FORFEIT_WIN', 'Player 2 wins by forfeit']`.
  - run.ts: `type FormState = { error?: string } | undefined`; `attempt(work: () => void): Promise<FormState>` — runs `work`, on success `revalidatePath('/', 'layout')` and returns `{}`, on `UserError` returns `{ error: message }`, rethrows anything else; `readId(fd: FormData, key: string, message: string): number` (throws `UserError(message)` unless `parseId` succeeds). Actions call `redirect()` only after `attempt` succeeds (never inside it).
  - action-form.tsx (`'use client'`): `ActionForm({ action, children, className })` where `action: (prev: FormState, fd: FormData) => Promise<FormState>` — wraps `useActionState`, renders `state.error` in `<p role="alert">`; `SubmitButton({ children })` disabled while pending (`useFormStatus`); `ConfirmSubmit({ message, children })` — submit button that cancels unless `confirm(message)`.
  - tournaments actions (bound args first): `createTournamentAction(gameType, prev, fd)` fields `name`, `date`, `location` → redirect `/tournaments/<id>`; `updateTournamentAction(tournamentId, prev, fd)` fields `name`, `date`, `location`, `notes`, `status` → redirect `/tournaments/<id>`; `deleteTournamentAction(tournamentId, gameType, prev, fd)` → redirect `/<gameType>`. Empty strings become `null`.
  - `SectionPage({ gameType })`: heading `<Section> tournaments`, create form (Global copy), `TournamentList` of all tournaments. `TournamentList({ tournaments })`: name (link), date, location, status badge; empty state "No tournaments yet."
  - Layout: header with site title "Chess & Damath Tournaments" and nav `Home`, `Chess`, `Damath`, `Players`; page content inside a single `<main>`. Home: one card per section with `listTournaments(db, gameType, 5)` and a "View all" link.
  - Edit page: form prefilled with all fields and a status select; `ConfirmSubmit` "Delete tournament" with message "Delete this tournament and all its rounds and results?".

- [ ] **Step 1: Write the failing test** `src/lib/params.test.ts`

```ts
it.each([['1', 1], ['42', 42]])('parseId(%j) = %i', (s, n) => expect(parseId(s)).toBe(n));
it.each(['0', '-1', '01', '1.5', 'abc', ''])('parseId(%j) = null', (s) => expect(parseId(s)).toBeNull());
```

- [ ] **Step 2: Run to verify failure** — `npm test -- src/lib/params.test.ts` → FAIL.
- [ ] **Step 3: Implement everything listed above.** Tournament and edit pages: `parseId(id)` → `notFound()` if null or `getTournament` is undefined.
- [ ] **Step 4: Verify tests, types, lint, build** — `npm test && npx tsc --noEmit && npm run lint && npm run build` → all succeed.
- [ ] **Step 5: Smoke-check against seeded data** (start the server in the background; stop it at the end). Next serves most of a page as one HTML line, so count distinct matches with `grep -o … | sort -u`, not `grep -c`.

```bash
rm -f data/smoke.db* && DB_PATH=data/smoke.db npm run seed
DB_PATH=data/smoke.db npx next dev -p 3200            # background
curl -s localhost:3200/ | grep -o -e 'Demo Blitz Night' -e 'Demo Damath Cup' | sort -u   # → both names
curl -s localhost:3200/chess | grep -c 'Demo Blitz Night'                       # → ≥1
curl -s localhost:3200/damath | grep -c 'Demo Blitz Night'                      # → 0
for u in /tournaments/abc /tournaments/999 /tournaments/1/edit; do curl -s -o /dev/null -w "$u %{http_code}\n" localhost:3200$u; done
# → 404, 404, 200
```

Then in a browser at `localhost:3200`, create a tournament under Chess (lands on its page), edit it, delete it (lands on `/chess`). Stop the dev server.

- [ ] **Step 6: Commit** — `git add -A && git commit -m "feat: app shell, sections and tournament management"`

---

### Task 8: Tournament page, entrants, rounds list, players pages

**Files:**
- Create: `src/lib/actions/players.ts`, `src/components/standings-table.tsx`, `src/app/players/page.tsx`, `src/app/players/[pid]/page.tsx`
- Modify: `src/lib/actions/tournaments.ts`, `src/app/tournaments/[id]/page.tsx`; Create `src/lib/actions/rounds.ts` (round actions only)

**Interfaces:**
- Consumes: Tasks 4–7.
- Produces:
  - tournaments actions: `addEntrantAction(tournamentId, prev, fd)` field `playerId` (message `Choose a player.`); `addNewEntrantAction(tournamentId, prev, fd)` field `name`; `setWithdrawnAction(tournamentId, playerId, withdrawn, prev, fd)`; `removeEntrantAction(tournamentId, playerId, prev, fd)`.
  - rounds actions: `addRoundAction(tournamentId, prev, fd)` → redirect `/tournaments/<id>/rounds/<n>`; `deleteLastRoundAction(tournamentId, prev, fd)` → redirect `/tournaments/<id>?tab=rounds` (ConfirmSubmit message "Delete the last round and all its games?").
  - players actions: `createPlayerAction(prev, fd)` field `name`; `renamePlayerAction(playerId, prev, fd)` field `name`; `deletePlayerAction(playerId, prev, fd)` → redirect `/players`.
  - `StandingsTable({ tournamentId, gameType, rows })` — columns and footnote per Global Constraints; player name links to `/tournaments/<id>/players/<pid>`; withdrawn rows show "(withdrawn)".
  - Tournament page: header (name, section badge, date, location, status, notes, `Edit` link), tab links, then: **Standings** → `StandingsTable`; **Rounds** → each round "Round N — finished/games finished" linking to its page, `Add round`, `Delete last round` (only if a round exists); **Players** → entrants with `Withdraw`/`Reinstate` and `Remove`, `Existing player` select (roster minus entrants) + `Add to tournament`, `New player name` + `Add new player`.
  - `/players`: `Name` + `Add player`, roster list linking to profiles. `/players/[pid]`: rename form, `ConfirmSubmit` "Delete player", history table from `getPlayerHistory` (tournament → score-card link, section, date, "rank of entrants", points via `formatPoints`, played, withdrawn).

- [ ] **Step 1: Implement everything above.** `/players/[pid]` → `notFound()` for bad id or unknown player.
- [ ] **Step 2: Verify** — `npm test && npx tsc --noEmit && npm run lint && npm run build` → all succeed.
- [ ] **Step 3: Smoke-check** (fresh `data/smoke.db` + seed + dev server on 3200 as in Task 7)

```bash
curl -s localhost:3200/tournaments/1 | grep -o -e 'Ana Cruz' -e 'Dan Lim' -e 'Carla Santos' -e 'Ben Reyes' -e 'Ella Tan' | head -5
# → Ana Cruz, Dan Lim, Carla Santos, Ben Reyes, Ella Tan (in that order)
curl -s localhost:3200/tournaments/2 | grep -o -e '10.5' -e '-2.25' | sort -u    # → both values
curl -s 'localhost:3200/tournaments/1?tab=rounds' | grep -c 'Round 3'  # → ≥1
curl -s localhost:3200/players/1 | grep -o -e 'Demo Blitz Night' -e 'Demo Damath Cup' | sort -u  # → both names
for u in /players/abc /players/999; do curl -s -o /dev/null -w "$u %{http_code}\n" localhost:3200$u; done  # → 404, 404
```

In the browser: add a player on `/players`; add an existing and a new player to a tournament; withdraw/reinstate; try `Remove` on Ana in tournament 1 → alert "Ana Cruz has games in this tournament. Mark them withdrawn instead."; try deleting Ana on `/players/1` → alert. Stop the dev server.

- [ ] **Step 4: Commit** — `git add -A && git commit -m "feat: tournament page, entrants, players pages"`

---

### Task 9: Round page and score card page

**Files:**
- Create: `src/components/game-row.tsx`, `src/components/score-card-table.tsx`, `src/app/tournaments/[id]/rounds/[n]/page.tsx`, `src/app/tournaments/[id]/players/[pid]/page.tsx`
- Modify: `src/lib/actions/rounds.ts`

**Interfaces:**
- Consumes: Tasks 5–8.
- Produces:
  - rounds actions: `addGameAction(tournamentId, roundId, prev, fd)` fields `player1Id`, `player2Id` (value `bye` → `null`; message `Choose a player.`); `deleteGameAction(tournamentId, gameId, prev, fd)`; `setResultAction(tournamentId, gameId, prev, fd)` field `result` (`''` → `null`; anything not in `OUTCOMES` → `UserError('Choose a result.')`); `setDamathScoresAction(tournamentId, gameId, prev, fd)` fields `p1Score`, `p2Score` via `parseDamathScore` — either null → `UserError('Enter scores like 12, 3.5 or -2.25.')`.
  - Round page: heading "Round N" with previous/next round links and a link back to the tournament; `<ul>` of `GameRow`s; add-game form whose selects list only entrants who are not withdrawn and not yet paired this round (second select adds `Bye`); "Not paired yet: …" line listing remaining eligible entrants. `notFound()` for bad tournament id, non-numeric `n`, or a round that doesn't exist.
  - `GameRow({ tournamentId, gameType, game, names, isRematch })` renders an `<li>`: sides and names (`White: Ana Cruz — Black: Ben Reyes`, or `Ella Tan — bye`), `Rematch` badge when `isRematch`, then — not for byes — chess: `Result` select from `CHESS_RESULT_OPTIONS` defaulting to the stored result + `Save result`; Damath: `Player 1 score` / `Player 2 score` inputs (`inputMode="decimal"`, prefilled with `formatDamathScore`) + `Save scores`, and a `Result` select from `DAMATH_FORFEIT_OPTIONS` + `Save result`; plus `ConfirmSubmit` "Delete game" ("Delete this game?").
  - Score card page: `/tournaments/[id]/players/[pid]` → player name, tournament name, rank and total points (from `getStandings`), link to the player profile, `ScoreCardTable({ gameType, rows })` with columns Round, Opponent, Side, Result, Pts, Total, plus `My score`, `Opp. score` for Damath; bye/not-played cells show "–". `notFound()` unless the player is an entrant.

- [ ] **Step 1: Implement everything above.**
- [ ] **Step 2: Verify** — `npm test && npx tsc --noEmit && npm run lint && npm run build` → all succeed.
- [ ] **Step 3: Smoke-check** (fresh seeded smoke server as in Task 7)

```bash
curl -s localhost:3200/tournaments/1/players/1 | grep -c '2½'                 # → ≥1
curl -s localhost:3200/tournaments/2/players/1 | grep -o -e '10.5' -e '-2.25' | sort -u # → both values
curl -s localhost:3200/tournaments/1/rounds/2 | grep -c 'Dan Lim'             # → ≥1
for u in /tournaments/1/rounds/9 /tournaments/1/rounds/x /tournaments/2/players/3 /tournaments/999/players/1; do
  curl -s -o /dev/null -w "$u %{http_code}\n" localhost:3200$u; done           # → all 404
```

In the browser on tournament 1: add round 4, pair Ana vs Ben (both free), give Carla a bye, try pairing Ana again (alert), record 1–0 and change it to 0–1, check standings and Ana's score card update; pair Ben vs Ana in a later round → `Rematch` badge. On tournament 2 round 2: enter `9.75` / `-1` for Gio vs Ella → standings update; switch it to "Player 2 wins by forfeit" → scores cleared. Stop the dev server.

- [ ] **Step 4: Commit** — `git add -A && git commit -m "feat: round entry and score card pages"`

---

### Task 10: End-to-end test and README

**Files:** Create `playwright.config.ts`, `e2e/smoke.spec.ts`; Modify `package.json` (script `"e2e": "playwright test"`), `README.md` (replace create-next-app text), `vitest.config.ts` (exclude `e2e/` if needed)

**Interfaces:** Consumes the UI copy in Global Constraints.

- [ ] **Step 1: Install Playwright** — `npm i -D @playwright/test && npx playwright install chromium`
- [ ] **Step 2: Configure** `playwright.config.ts`: `testDir: 'e2e'`, `use.baseURL: 'http://localhost:3100'`, `webServer: { command: 'rm -f data/e2e.db* && DB_PATH=data/e2e.db npx next dev -p 3100', url: 'http://localhost:3100', reuseExistingServer: false, timeout: 120_000 }`. (Stop any other `next dev` in this folder first — Next allows only one dev server per project.)
- [ ] **Step 3: Write the tests** `e2e/smoke.spec.ts`

```ts
import { expect, test, type Page } from '@playwright/test';

async function createTournament(page: Page, section: 'chess' | 'damath', name: string, players: string[]) {
  await page.goto(`/${section}`);
  await page.getByLabel('Name').fill(name);
  await page.getByRole('button', { name: 'Create tournament' }).click();
  await expect(page.getByRole('heading', { name })).toBeVisible();
  const base = page.url().split('?')[0];
  await page.goto(`${base}?tab=players`);
  for (const p of players) {
    await page.getByLabel('New player name').fill(p);
    await page.getByRole('button', { name: 'Add new player' }).click();
    await expect(page.getByRole('main').getByText(p, { exact: true })).toBeVisible();
  }
  await page.goto(`${base}?tab=rounds`);
  await page.getByRole('button', { name: 'Add round' }).click();
  await expect(page).toHaveURL(/\/rounds\/1$/);
  return base;
}

test('chess: pair, record, standings, score card', async ({ page }) => {
  const base = await createTournament(page, 'chess', 'E2E Open', ['Alice', 'Bob', 'Cara']);
  await page.getByLabel('White').selectOption({ label: 'Alice' });
  await page.getByLabel('Black').selectOption({ label: 'Bob' });
  await page.getByRole('button', { name: 'Add game' }).click();
  await page.getByLabel('White').selectOption({ label: 'Cara' });
  await page.getByLabel('Black').selectOption({ label: 'Bye' });
  await page.getByRole('button', { name: 'Add game' }).click();
  const game = page.getByRole('listitem').filter({ hasText: 'Bob' });
  await game.getByLabel('Result').selectOption('P1_WIN');
  await game.getByRole('button', { name: 'Save result' }).click();
  await expect(game.getByLabel('Result')).toHaveValue('P1_WIN');
  await page.goto(base);
  await expect(page.locator('tbody tr td:nth-child(2)')).toHaveText([/Alice/, /Cara/, /Bob/]);
  await page.getByRole('link', { name: 'Alice' }).click();
  const row = page.getByRole('row').filter({ hasText: 'Bob' });
  await expect(row).toContainText('White');
  await expect(row).toContainText('Won');
});

test('damath: decimal and negative scores, bad input rejected', async ({ page }) => {
  const base = await createTournament(page, 'damath', 'E2E Damath', ['Dan', 'Eve']);
  await page.getByLabel('Player 1', { exact: true }).selectOption({ label: 'Dan' });
  await page.getByLabel('Player 2', { exact: true }).selectOption({ label: 'Eve' });
  await page.getByRole('button', { name: 'Add game' }).click();
  const game = page.getByRole('listitem').filter({ hasText: 'Eve' });
  await game.getByLabel('Player 1 score').fill('3,5');
  await game.getByLabel('Player 2 score').fill('1');
  await game.getByRole('button', { name: 'Save scores' }).click();
  await expect(game.getByRole('alert')).toHaveText('Enter scores like 12, 3.5 or -2.25.');
  await game.getByLabel('Player 1 score').fill('10.5');
  await game.getByLabel('Player 2 score').fill('-2.25');
  await game.getByRole('button', { name: 'Save scores' }).click();
  await page.goto(base);
  const first = page.locator('tbody tr').first();
  await expect(first).toContainText('Dan');
  await expect(first).toContainText('10.5');
});
```

- [ ] **Step 4: Run** — `npm run e2e` → 2 passed. If a selector fails because UI copy differs from Global Constraints, fix the UI, not the test.
- [ ] **Step 5: Write `README.md`** — what it is (one paragraph), `npm install`, `npm run dev` → http://localhost:3000, where data lives (`data/app.db`; back it up by copying the file), `npm run seed` with `DB_PATH=data/demo.db` to try demo data, `npm test`, `npm run e2e`, and "after changing `src/lib/db/schema.ts` run `npm run db:generate`".
- [ ] **Step 6: Full verification** — `npm test && npx tsc --noEmit && npm run lint && npm run build && npm run e2e` → all succeed.
- [ ] **Step 7: Commit** — `git add -A && git commit -m "test: end-to-end flows; docs: README"`
