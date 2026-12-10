# WordFlip — Project Guide

Word puzzle PWA. Flip 4-letter tiles to find hidden words; daily challenge, solo,
online/local multiplayer, coin economy, cosmetics, achievements, leaderboard.

## Architecture (read this first)

- **Single-file app: `index.html`** (~6500 lines) holds the entire React app in one
  `<script type="text/babel">` block. **No build step** — React 18, ReactDOM, and
  Babel-standalone are loaded as self-hosted UMD bundles (`react.min.js`,
  `react-dom.min.js`, `babel.min.js`, `supabase.min.js`) and Babel transforms the
  JSX **in the browser at runtime**.
- **Styling is inline** (`style={{…}}`) with CSS custom properties (`--wf-*`) for
  theming. No CSS framework, no separate stylesheet.
- **PWA**: `sw.js` (service worker) + `manifest.json`. HTML is network-first (always
  fresh), assets cache-first. Static legal pages: `privacy.html`, `terms.html`.
- **Deploy = push to `main`** → Netlify auto-deploys (site: wordflipgame.netlify.app).
- `netlify.toml` proxies `/sb-proxy/*` → the Supabase project. The client calls
  Supabase through this **same-origin proxy** to survive browser tracking-prevention
  / CDN blocking.

### ⚠️ Two rules for every deploy
1. **Bump `VERSION` in `sw.js`** (e.g. `wordflip-v105` → `v106`) — this is what forces
   installed PWAs to pick up the new build. Skipping it means users stay on the old
   version.
2. **Syntax-check the JSX before pushing.** There's no compiler to catch errors. Load
   `babel.min.js` in Node via `vm`, extract the `text/babel` script block from
   `index.html`, and call `Babel.transform(code, { presets: ['react'] })`. If it
   throws, the app is broken. (A throwaway `check.js` in the scratchpad does this;
   re-create it as needed.)

## Backend — Supabase (project ref `vznuengepsbnmgwfyadr`)

Postgres + Auth (JWT) + Realtime + Edge Functions. Edge functions in
`supabase/functions/`: `create-checkout` (Stripe), `stripe-webhook` (credits coins),
`send-reminders` (web push).

- **`supabase-migrations.sql`** is a **re-runnable disaster-recovery RECORD** of the
  whole schema, organized in numbered sections (§1…§20). It is NOT auto-applied.
- **Applying SQL**: there is usually **no Supabase MCP tool in-session** — the user
  runs SQL manually in the Supabase SQL editor. Hand them paste-ready SQL and, for
  anything you want verified, a self-checking harness (see Testing below).

### Data model (key tables)
- `wallets(user_id, balance)` — coins.
- `player_progress(user_id, career_points)` — cumulative career total (rewards ladder).
- `token_transactions(user_id, amount, reason)` — ledger. **`UNIQUE(user_id, reason)`
  is the idempotency key** for every grant/spend.
- `inventories(user_id, hint, xray, freezes, megahint, undo)` — power-ups (note the
  column is `freezes`, plural — FREEZE is a reserved word).
- `item_prices(kind, item_id, price)` — server-owned prices (kind: powerup/theme/tileback).
- `earn_rules(event, flat, rate, max_score, adds_career, clamp_over)` — server-owned
  payouts: `amount = flat + floor(rate*score)`, per-event score ceiling.
- `powerup_rewards(reward_id, item, amount, points_required)` — career reward ladder.
- `daily_scores(user_id, day_key, score, turns, elapsed, wrong_guesses, blocks, helps)`
  — leaderboard rows. `blocks` is the 🟩🟨🟥 emoji string.
- `profiles(id, username, display_name)` — note the PK is **`id`**, not `user_id`;
  join it as `profiles.id = daily_scores.user_id`. `promo_codes`.
- `daily_scores_archive` — service-role-only backup of `daily_scores` (§21).

## Economy — SERVER IS AUTHORITATIVE (core security invariant)

The server owns **every coin amount and price**. The client sends **intent only**
(an event key / item id / reward id) — **never a value**. This is deliberate and must
not be loosened (real-money purchases exist).

- **Earn**: `grant_earn(p_event, p_ref, p_score?)` → looks up `earn_rules`, enforces
  the per-event ceiling (reject for hard-bounded daily, clamp for unbounded solo),
  grants coins **and** career under the **one** `(user_id, reason=p_ref)` idempotency
  key. Client wrapper: `grantEarn` / `grantEarnIfSignedIn`.
- **Buy cosmetic**: `purchase_cosmetic(p_kind, p_id)` → server price from `item_prices`.
- **Buy power-up**: `buy_powerup(p_item)` → server price. Client wrapper: `buyItem`.
- **Claim ladder reward**: `claim_powerup_reward(p_reward_id)` → verifies
  `career_points ≥ threshold` server-side.
- All RPCs are `SECURITY DEFINER`, use `auth.uid()`, RLS enabled. Price/earn tables are
  **read-only** to authenticated (writes REVOKEd).
- **Legacy RPCs `add_tokens` / `spend_tokens` / `buy_item` / `add_career_points` are
  REVOKEd from `PUBLIC, anon, authenticated`** — do not resurrect them. (Revoking from
  `anon, authenticated` alone is NOT enough: `CREATE FUNCTION` grants EXECUTE to
  `PUBLIC` by default, so you must revoke from `PUBLIC` too.)
- Future multiplayer→career must route through `grant_earn` (an `adds_career` event),
  never a standalone career-writing RPC.

### Auth gotcha
Wrap **every** signed-in read/write in `ensureFreshSession()`. A day-old JWT 401s
silently, and the catch blocks fall back to empty/default state — which historically
caused "my purchase disappeared" bugs. The economy client wrappers already do this.

## Gameplay & scoring

- **Daily**: `getDailyWords()` → 4 words from `ALL_WORDS_4`, date-seeded. `maxTurns=16`.
- **Solo**: `startSolo(large)` → 4 or 9 words (`ALL_WORDS_9`). **No turn cap.**
- **Scoring dials** (one block near `DAILY_HELP_LIMIT` — change them there, never
  inline): `MAX_GUESSES=16`, `SPARE_GUESS_PTS=100`, `BONUS_WORD_PTS=100`,
  `HELP_PENALTY=50`.
- **`scoreCalc(ms, wordResults, turns, bonusPts, helpsUsed)`** =
  `green×300 + yellow×100 + timeBonus + efficiencyBonus + bonusPts − helpPenalty`,
  clamped at 0.
  - `timeBonus = timeBonusOf(ms)` = spare seconds × `TIME_BONUS_RATE`, where spare =
    `TIME_BONUS_SECS` (600) − seconds taken. The in-game clock **counts the spare time
    down** (10:00 → 0:00, then dims); it's not a round timer, play goes on. Every
    mention of the time bonus (receipt, help, tutorial, `maxScoreFor`) reads these
    dials, so changing the window or rate is a two-constant edit.
  - `efficiencyBonus = max(0, (MAX_GUESSES − turns) × SPARE_GUESS_PTS)`
  - `helpPenalty = helpsUsed × HELP_PENALTY`
- **The "spare guesses" model**: you start with 16 guesses; **every 4-tile attempt —
  correct word, wrong guess, OR bonus word — spends one.** `turns` = total attempts.
  Four words need four guesses, so **12 are spare**, and each unused one pays 100 →
  max 1,200. Explain it that way to players: `(16 − turns)` describes a
  16-unused-guess run nobody can play, which is how the old "800 pt" copy went wrong.
- **`BONUS_WORD_PTS` MUST equal `SPARE_GUESS_PTS`.** A bonus word spends a guess, so
  paying back exactly one spare guess is what keeps it net 0 — free rather than a
  hidden penalty. Change one, change both.
- **Maxima**: daily 3,000; solo-9 4,000 (9 words need 9 guesses → only 7 spare).
  Both sit under the `earn_rules` ceilings (10,000 / 12,000) — worth rechecking if
  the dials move, since daily **rejects** above ceiling while solo clamps.
- Three places re-implement the formula independently: `scoreCalc`, `ScoreReceipt`,
  and `ScoreInfoTip` (dead code). They all read the dials now — keep it that way.
- `wrongGuesses` = **true misses only** (guesses forming no valid word). Used for
  achievements (`no_wrong` / Sharpshooter, `butterfingers`) — NOT for scoring.
- Share/leaderboard show `turns` as "N guesses" (total used) + a derived bonus-word
  count. Solo shows the guess count on the results screen (no share/leaderboard).
- **Career points** = cumulative score; drives `REWARD_LADDER` (cosmetics + power-ups).
  Added server-side inside `grant_earn` for daily/solo.
- Coins are **signed-in only**; client `TOKENS`/price constants are **display-only**
  mirrors of `earn_rules`/`item_prices` (keep them in sync or the preview lies).

### Lucky start (letters are dealt, not fixed)
- A face-down tile's letter is **not fixed until it is seen**. In the opening guesses
  the dealer (`dealPick`, a pure function `GameBoard`'s `dealTile` calls) may swap
  which never-seen tile sits under a tap (by tile id
  `"<wordIdx>-<letterIdx>"`, so hints stay accurate). Seen tiles (flipped, X-rayed,
  hinted: `seenRef`) never move. Don't add code that assumes the initial `tiles`
  layout is final, and save `tiles` with daily progress (the dealer changes it).
- `makeLuckPlan` + the `SKILL_LEVELS` table set the help, from a hidden per-device
  **skill rating** (`wf_skill`: each solo/daily game's score ÷ that game's max — words
  40%, unused guesses 40%, speed 20% on a 4-word game). Games 1–3 are averaged
  equally, then the newest counts `SKILL_ALPHA` (30%). Unfinished games count as
  losses, scored like running out of guesses: solo quit after `QUIT_MIN_GUESSES`,
  a daily left unfinished once its day is over (`settleUnfinishedDailies`). Applies
  to **solo and the daily**, Mario Kart style. The first game gets the most help.
  The daily rolls once per player per day (account id, else a device id `wf_luck_id`),
  so luck differs between players but is fixed for the day. Off for
  challenges/tutorial (fixed boards) and a resumed daily.

  | Per game | Expert | Strong | Steady | Learning | Struggling |
  |---|---|---|---|---|---|
  | Skill rating | 80%+ | 70–80% | 60–70% | 50–60% | <50% |
  | Free word in order 🟩 (guess 1 or 2) | 15% | 12% | 8% | 5% | 3% |
  | Free word scrambled 🟨 (same roll) | — | — | — | 50% | 80% |
  | 3-letter starts in order (a free word counts as one) | 1 | 1 | 1 | 2 | 3 |
  | No yellows while exploring (first 4 guesses) | ✓ | ✓ | ✓ | — | — |
  | Remember, all game (yellow) | — | — | — | ✓ | ✓ |
  | Comeback, ≤2 spare guesses (yellow) | — | — | ✓ | ✓ | ✓ |
  | Hot streak: every guess so far found a word → next guess gets a 3-letter start | ✓ | ✓ | ✓ | ✓ | ✓ |

- **Help finishes puzzles; it must not out-score skill.** The free word's green chance
  rises with skill. Everything weaker players are handed (the scrambled free word,
  Remember, Comeback) is dealt out of order → yellow (+100), never green (+300).
  Keep it that way if you touch `dealPick`.
- **The top three levels never get a yellow while exploring** (the first
  `LUCK_WINDOW` = 4 guesses, on face-down tiles): a 4th tap that would finish a word
  out of order flips a different never-seen tile. For them a yellow only costs points.
- **A perfect game (4 words in 4 guesses) must stay possible, rare, and no rarer
  than with no help.** The no-yellow rule alone made it ~5× rarer than an unaided
  board for the top three levels; `HOT_STREAK` fixes that. Measured by running
  `dealPick` + `rollLuckPlan` on random taps (exact for a perfect game: every tap
  is on a face-down tile), stage by stage with resampling:

  | 4 words in 4 guesses | No help | Expert | Strong | Steady | Learning | Struggling |
  |---|---|---|---|---|---|---|
  | Any colours | 1 in 6,300 | 1 in 126 | 1 in 146 | 1 in 170 | 1 in 41 | 1 in 29 |
  | All green | ~1 in 135M | 1 in 210 | 1 in 232 | 1 in 286 | 1 in 320 | 1 in 627 |

  (Without the streak: Expert 1 in 33,000 / Steady 1 in 47,000 any colours.) Rerun
  it if you change the table, the window or the dealer.
- The words banner lights flipped letters green while the guess spells that word from
  its first letter (on course for 🟩), yellow otherwise.
- **Every point reaches the score as coins** (`COIN_PTS` = 100 each): the source
  `owe`s the points, then `flyCoin` arcs a coin from an element up over
  `[data-score]` and drops it in (`COIN_FLY_MS`, `COIN_ARC_PX`), which counts it when
  it lands (live score = earned − `owed`). A found word's coins stream from the dot of
  the guess that found it (`payFromDot`: 🟩 3, 🟨 1, bonus word 1, `WORD_COIN_GAP_MS`
  apart), so the board stays free and play goes on; the tutorial does the same. On a
  win each unused guess's dot sends one (`CASH_*`), then the gold clock drains its
  spare time as coins (`TIME_*`, `timeCoinPlan`, the last coin carries the
  remainder). Purely visual: `scoreCalc` already pays all of it, and the board's
  final total must equal the results screen's.

## localStorage keys (client cache)

`wf_profile`, `wf_balance`, `wf_career`, `wf_inv_*` (power-up counts), `wf_achievements`,
`wf_ach_paid`, `wf_rewards_claimed`, `wf_rewards_seen`, `wf_games_played`, `wf_tileback`,
`wf_skill` (hidden skill rating → level), `wf_luck_id` (daily luck roll when signed out),
`wf_career_migrated_<uid>`, and date-scoped `<dateKey>_done` / `_helps` (every
power-up use today — Hint, Mega Hint, X-ray **and** Undo — capped by `DAILY_HELP_LIMIT`;
`0` is what earns the leaderboard's "no hints" badge).

## Testing economy RPCs (impersonation harness)

To test RLS/REVOKE/`auth.uid()` behavior against the live DB safely: run inside a
`BEGIN … ROLLBACK` transaction, impersonate a real user with
`set_config('request.jwt.claims', json_build_object('sub', <uid>, 'role','authenticated')::text, true)`,
and `SET LOCAL ROLE authenticated` for privilege/lock tests. Collect PASS/FAIL into a
transaction-local GUC (`set_config('tt.rN', …, true)` — any role can) and `SELECT` them
at the end (the SQL editor hides `RAISE NOTICE` and blocks temp-table writes under the
`authenticated` role). Everything rolls back — safe on prod.

## Conventions

- Match surrounding code: inline styles, `'JetBrains Mono'` for mono text, `'Fraunces'`
  for headings, terse comments explaining *why*.
- **Icons are custom glyphs, not emoji.** `<Glyph name="coin" />` draws from `GLYPHS`
  (inner markup of a 24×24 SVG; solid fill, darker rim and a highlight, like the
  coins). Default size `1.2em`, so it drops in where an emoji sat. Text that leaves
  the app (share text, `blocks`, push notifications) keeps real emoji; in the app,
  `<BlockGlyphs blocks={…} />` draws a 🟩🟨🟥 string as glyph squares. Every
  screen is converted; `ACHIEVEMENTS[].icon` holds a glyph name. Emoji left on
  purpose: the stored/shared results squares, `SHOP_ITEMS[].icon` fallbacks and the
  dead `ScoreInfoTip`. One glyph per meaning: reuse an existing one before drawing
  a new one. The green and yellow squares share the same tick; colour alone tells
  in-order from any-order.
- Commit + push to `main` to ship. Keep commit messages descriptive.
- Prices/payouts change → update BOTH the DB (`earn_rules`/`item_prices`) and the
  display-only client constants.
