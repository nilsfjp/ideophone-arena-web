# Ideophone Arena Web

React, Vite, and TypeScript frontend for **Ideophone Arena**, the companion
client to [`ideophone-arena-api`](https://github.com/nilsfjp/ideophone-arena-api):
a gamified 2AFC experiment grown out of an MA thesis on Japanese ideophones
and script iconicity.

Like the backend, this repository is a **finished course instrument** and is
feature-frozen (defect and compliance fixes only, never publicly deployed).
It stays as the thesis-faithful frontend reference implementation.

## Development

Install dependencies:

```bash
pnpm install --frozen-lockfile
```

Start the Vite development server:

```bash
pnpm dev
```

The development server runs at:

```text
http://localhost:5174
```

## Backend API

The frontend expects the Spring Boot API at:

```text
http://localhost:8081
```

Set the API base URL when running directly against the backend:

```text
VITE_API_BASE_URL=http://localhost:8081
```

If you intentionally use the local Vite proxy for `/api` and `/stimuli`, leave
`VITE_API_BASE_URL` empty in `.env.local`. `.env.local` should stay untracked.

## Trial flow

See the **Development** and **Backend API** sections above for server setup and
proxy configuration. Leave `VITE_API_BASE_URL` empty to use the Vite proxy for
`/api` and `/stimuli`; set it to `http://localhost:8081` to call the backend
directly.

**Mode select.** After sign-in the app lands on a home screen listing game
modes. Meaning Match, Rating Lab, Perception Ladder, and Word Mint are
playable. Mode switching is plain view state in `src/App.tsx` (no router);
the registry lives in `src/modes.ts`.

**Perception Ladder.** The Choosing Task served one modality "floor" at a time,
in hierarchy order (Sound → Sight → Touch → Inner states). A vertical floor
stack (`src/components/PerceptionLadder.tsx`) shows each floor's progress; a
floor-intro dialog picks the presentation condition, then the ordinary trial
board plays the floor (reused unchanged - the ladder only adds a frame). Floor
ordinals come from the API array position (`GET /api/game/ladder/floors`), never
persisted; completion shows a "you vs thesis floor mean" benchmark. Copy lives
in `src/ladderText.ts`.

**Rating Lab.** The thesis Rating Task as a mode: listen to a word you have
met, read its meaning, and rate the resemblance on a 1–7 scale (frozen
Gorilla-verbatim copy in `src/experimentText.ts`). The word pool comes from
answered Choosing rounds - feedback is the only place the word→meaning mapping
is revealed, so unplayed words can never leak meanings into naive guessing.
The pool is served per account by `GET /api/game/me/ratable-words`
(`src/ratingPool.ts` is a thin client of it), so it follows the login across
browsers and devices. Ratings POST
to `/api/ratings` (one per word - re-rating returns 409 and is shown
read-only); after each submit the mode reveals the word's public "Arena
record" from `GET /api/research/divergence`, and a Lab record table joins
your ratings with those aggregates. A "Rate these words" call-to-action also
appears on the Choosing completion panel.

**Verbatim rendering.** Each round option carries `displayForm` (the visible
pre-answer script, already flipped by the backend for mismatch rounds) and
`canonicalForm` (revealed at feedback together with romaji and meaning). The
frontend renders both verbatim - no kana conversion or detection is performed
client-side. A missing or blank field surfaces the round-problem error state.

**Per-word audio.** Stimulus playback uses per-word audio files
(`/stimuli/audio/<file>.m4a`) fetched through the bearer-aware backend client.
Trial pacing is driven by the media `ended` event. A sound check is required
before the timed round sequence starts.

**Script Lab.** Three presentation options are available before session start:
Audio only (`CONDITION_1_SOKUON`), Script match (`CONDITION_2_SOKUON`), and
Script mismatch (`CONDITION_3_SOKUON`). Audio only shows neutral A/B placeholders
pre-answer; script conditions show the backend `displayForm`. Difficulty is fixed
at `1`; the numeric condition enum and `TEXT_ONLY` are never exposed.

**Practice rounds.** An "Include 2 practice rounds (not scored)" checkbox in
the Script Lab section (default ON) sends `includePractice: true` with the
session start. The backend then serves 2 practice rounds (`practice: true`,
p-prefix stimuli) before scored round 1. Practice rounds show a "Practice
round" header with a "Not scored" badge instead of the round counter and score
readout; feedback works exactly as in scored rounds, but nothing is persisted
and scored play still begins at "Round 1 / 21" (a stratified 21-round session:
7 auditory, 7 visual, 7 interoceptive) with the score at 0.

**Leaderboard.** `GET /api/leaderboard?page&size` returns a paginated wrapper
(`entries`, `page`, `size`, `totalElements`, `totalPages`). Entries rank each
user's best *completed* session (`bestSessionCorrect`, `bestSessionAnswered`,
`bestSessionAccuracy` as a 0–1 fraction; contract change 2026-06-11). The
frontend reads `.entries`, renders "Best session" and "Accuracy" columns, and
shows a Previous/Next pager when `totalPages > 1`.

### Browser path

1. Open `http://localhost:5174`.
2. Register or log in.
3. Run the sound check.
4. Keep Audio only selected, or select Script match / Script mismatch. Keep
   the practice checkbox on for 2 unscored warm-up rounds, or untick it to
   start at Round 1 immediately.
5. Start Game.
6. Watch the fixation, left word, right word, and choice phase. In the choice
   and feedback phases each card carries a replay button (top-right circular
   arrow) to re-hear that word; replay never changes the phase, timing, or
   selection.
7. Choose one card.
8. Confirm backend feedback identifies selected and correct card details.
9. Click `Next round` to continue.
10. Finish the session and see the completion summary.
11. Use the completion tabs for leaderboard or recent attempts.
12. Start a new game and confirm the demo setup resets cleanly.

## Visual identity

Design tokens live in `src/styles/tokens.css` ("laboratory ink and paper":
warm paper surfaces, sumi ink, vermillion accent, modality accents derived
from the thesis figure palette). `src/styles/app.css` consumes tokens only.
Fonts are self-hosted woff2 via @fontsource (OFL 1.1): LINE Seed JP (body 400
and stimulus kana Bold 700) and Zen Maru Gothic (display headings), with
Zen Kaku Gothic New retained as the body fallback; imported in `src/main.tsx`.
A dev-only style guide at `http://localhost:5174/styleguide.html` renders the
palette, font-pairing candidates, and feedback states; it is not part of the
production build or the player flow.

## Landing

The logged-out entry is a public landing page (`src/components/Landing.tsx`,
`src/styles/landing.css`) - an eight-strip, research-framed composition
(`docs/specs/SPEC-view-designs.md` §3): hero, the thesis numbers, how it works,
the guessing/rating dissociation, the Script Lab teaser, the Observatory, a
six-mode grid, and provenance. Its primary CTA ("Prove it - play a round") sends
visitors through auth (register tab) straight into the Meaning Match
instructions; the header carries a "Log in" affordance for returning players. It
is a new public `"landing"` AppView in the `src/App.tsx` view state machine,
rendered full-bleed outside the width-constrained `.site-main`. Logged-in
visitors land on the mode grid as before. The public/auth boundary: the landing
and the Observatory are public; everything else stays behind auth.

## The Observatory

A read-only research surface - publicly reachable from the landing (plus the
in-app header link and "See where this session
lands" from the completion panel) charting the whole arena's record: guessing
accuracy per modality against the thesis means, the guessing/rating divergence
scatter over a McLean 2023 backdrop, and per-word perceptual-strength radar
profiles from the Iida & Akita norms. Live data comes solely from the public
`GET /api/research/divergence`; the reference layers are vendored JSON in
`src/data/observatory/`, regenerated from the licensed CSVs in
`data/observatory-sources/` by `node scripts/build-observatory-data.mjs`.
Spec: `docs/specs/SPEC-stats-dashboard.md`.

## Scripts

```bash
pnpm dev
pnpm lint
pnpm test
pnpm build
pnpm preview
node scripts/verify-presentation-logic.mjs
node scripts/verify-token-purity.mjs
node scripts/build-observatory-data.mjs
```
