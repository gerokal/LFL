# League Admin -- Implementation Plan

**Created:** December 2026
**Status:** Planned, not started
**Goal:** Replace the manual Google Sheets → JSON export with a small custom admin where non-technical editors enter fixtures and results, and the public Standings, Results and Fixtures pages update instantly.

---

## 1. Summary of the decision

| Decision | Choice | Why |
|---|---|---|
| Admin technology | Vanilla JS single page + small PHP API | Host runs PHP; no framework or third-party service; full control over the match-night UI |
| Storage | One JSON file per season on the server (no database) | ~15 teams, ~100 matches, a few hundred goals per season ≈ 30 KB. A file with locking, versioning and backups is enough for a handful of editors |
| What editors enter | Fixtures and match results only (score + scorers) | Standings, top scorers, results and fixtures lists are all **computed** from matches. No more hand-maintained tables |
| Login | Username + password per editor, PHP sessions | Editors are not technical; no GitHub accounts needed |
| Public pages | Static Eleventy pages that fetch the live season JSON and compute tables in the browser | Updates are live immediately after save; no build or deploy step for data |
| Who does what | Developer: code, deploy, user accounts. Editors: fixtures, results, teams, players | |

A database (SQLite/MySQL) is **not** needed. Revisit only if the admin grows into player registrations, payments, many simultaneous editors or cross-season statistics. Even then, SQLite (a single file, built into PHP via PDO) would be the first step.

---

## 2. Architecture

```
            EDITORS                                      PUBLIC VISITORS
               │                                               │
   /admin/  (static HTML + vanilla JS)          table.html / results.html / fixture.html
               │  fetch + session cookie + CSRF header          │  fetch
               ▼                                               ▼
   /admin/api/*.php  ──validate──▶  STORAGE (outside web root)  /league-data/current.json
     session.php  (login/logout/me)     seasons/<id>.json   ──publish──▶ (public copy, read-only)
     season.php   (GET / PUT)           backups/<id>/<ts>.json
     users        (CLI only)            users.php, audit.log, ratelimit/
                                               ▲
                     scripts/league.js  (shared: validation + standings/scorers/fixtures computation)
                     used by admin (live preview) and by public pages
```

Key points:

- **Single source of truth:** `storage/seasons/<season-id>.json`. Only `season.php` writes it.
- **Public copy:** on every successful save, the API writes `league-data/current.json` (public fields only) atomically. Public pages read only this file.
- **Shared logic:** `scripts/league.js` contains the data validation and the computations. It runs in the browser (admin preview, public pages) and in Node (tests). PHP repeats the *structural* validation (types, references, allowed values) so the server never trusts the client.
- **Deploy safety:** live data lives outside `_site/`. Uploading a new build must never overwrite `storage/` or `league-data/` (see §8).

---

## 3. Data model

One file per season, e.g. `storage/seasons/2026-autumn.json`:

```json
{
  "schema": 1,
  "version": 42,
  "updatedAt": "2026-09-06T21:14:03Z",
  "updatedBy": "maria",
  "season": {
    "id": "2026-autumn",
    "name": "Autumn Season SEPT to DEC 2026",
    "start": "2026-09-06",
    "end": "2026-12-13",
    "points": { "win": 3, "draw": 1, "loss": 0 },
    "tiebreakers": ["points", "goalDifference", "goalsFor", "headToHead", "name"],
    "walkoverScore": [5, 0]
  },
  "venues":    [{ "id": "clapham", "name": "Clapham Common" }],
  "divisions": [{ "id": "south", "name": "Clapham Common SOUTH Division", "venueId": "clapham" }],
  "teams":     [{ "id": "indo-ldn", "name": "INDO LDN", "divisionId": "south", "logo": "img/TEAMS/2024/indo-fc.png" }],
  "players":   [{ "id": "radostin", "name": "Radostin", "teamId": "indo-ldn", "photo": null }],
  "matches": [
    {
      "id": "m-0001",
      "divisionId": "south",
      "matchweek": 1,
      "date": "2026-09-06",
      "time": "19:00",
      "venueId": "clapham",
      "homeId": "indo-ldn",
      "awayId": "ajax-brasil",
      "status": "played",
      "homeGoals": 7,
      "awayGoals": 4,
      "scorers": [
        { "playerId": "radostin", "teamId": "indo-ldn", "goals": 3 },
        { "playerId": null, "teamId": "indo-ldn", "goals": 1, "ownGoal": true }
      ],
      "notes": ""
    }
  ]
}
```

Plus `storage/seasons/index.json`: `{ "current": "2026-autumn", "seasons": ["2022-autumn", "2026-autumn"] }`.

**Match status values:** `scheduled`, `played`, `postponed`, `cancelled`, `walkover-home`, `walkover-away`.

**Validation rules** (in `league.js`, structural subset mirrored in PHP):

- IDs unique within their list; all references (`divisionId`, `teamId`, `venueId`, `homeId`, `awayId`, `playerId`) exist.
- `homeId !== awayId`; both teams in the match's division.
- `played` ⇒ `homeGoals`/`awayGoals` are integers 0–99. `scheduled`/`postponed`/`cancelled` ⇒ no scores.
- Scorer goals per team ≤ that team's goals (≤, not =, because editors may not know every scorer).
- Scorer `playerId` belongs to the scoring team (own goals: `playerId` null, `ownGoal: true`, `teamId` = team credited).
- Warnings, not errors: the same pairing twice in one matchweek; a team playing twice on the same date.
- String lengths capped (names 60, notes 280); whole file ≤ 1 MB.

---

## 4. Computations (`scripts/league.js`)

Pure functions, no DOM access, exported for browser (`window.League`) and Node (`module.exports`):

- `validate(data)` → `{ errors: [], warnings: [] }`
- `standings(data, divisionId)` → rows `{ position, teamId, name, played, won, drawn, lost, gf, ga, gd, points }`
  - Counts `played` and `walkover-*` matches only; walkovers use `season.walkoverScore`.
  - Sorted by `season.tiebreakers`. Head-to-head is computed as a mini-table among the tied teams only.
  - Teams with equal values on every tiebreaker share a position (e.g. `3=`).
- `topScorers(data, { limit })` → `{ position, playerId, name, teamName, goals }`, excluding own goals.
- `results(data, divisionId?)` → played matches grouped by matchweek, newest first.
- `fixtures(data, divisionId?)` → scheduled/postponed matches grouped by date, soonest first.
- `roundRobin(teamIds, { startDate, weekdays, times, doubleRound })` → generated scheduled matches (circle method; adds a "bye" for odd team counts).

---

## 5. PHP API

Location: `php/admin/api/` in the repo → copied to `_site/admin/api/` at build. All responses are JSON. Requires PHP ≥ 8.1 (confirm on the host).

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `session.php` | `POST {action:"login", username, password}` | — | Verify with `password_verify`; `session_regenerate_id(true)`; returns `{ user, role, csrfToken }` |
| `session.php` | `POST {action:"logout"}` | session + CSRF | Destroy session |
| `session.php` | `GET` | session | Current user + CSRF token (for page reloads) |
| `season.php` | `GET ?id=<season>` | session | Full season JSON incl. `version` |
| `season.php` | `PUT ?id=<season>` body `{ baseVersion, data }` | session + CSRF | Validate → compare `baseVersion` with stored `version` (mismatch ⇒ `409 Conflict`) → backup old file → write new file (`version+1`, `updatedBy`, `updatedAt`) → publish `league-data/current.json` → append to audit log |
| `seasons.php` | `GET` | session | List seasons + current |
| `seasons.php` | `POST {action:"create"\|"setCurrent"}` | session + CSRF + role `admin` | New season (optionally copying teams/venues) / switch current season |
| `backups.php` (phase 6) | `GET` / `POST {action:"restore"}` | role `admin` | List and restore backups |

Shared include `php/admin/lib/bootstrap.php`:

- Loads `config.php` (paths to storage, public data dir, allowed origin). `config.php` is **not** committed; `config.example.php` is.
- Session hardening: `session.use_strict_mode=1`, cookie `Secure`, `HttpOnly`, `SameSite=Strict`, `Path=/admin/`, 8-hour idle timeout.
- CSRF: random token in session, required in `X-CSRF-Token` header for every non-GET request; also check `Origin` header matches the site.
- Login rate limiting: file-based counter per IP + username in `storage/ratelimit/`; 5 failures ⇒ 15-minute lockout. Generic "invalid username or password" message.
- Writes: `flock(LOCK_EX)` on a lock file, write to temp file, `rename()` into place (atomic).
- Backups: keep the last 200 versions per season in `storage/backups/<season>/<timestamp>-v<version>.json`, prune older.
- Audit log: one line per save/login/failed login: timestamp, user, IP, action, season, version, short summary (e.g. "m-0001: scheduled → played 7-4").
- Errors: never expose stack traces; log server-side, return `{ error: "message" }` with a proper status code.

User management is **CLI only** (developer runs it via SSH or locally then uploads):

```
php tools/user.php add <username> [--role admin|editor]     # prompts for password
php tools/user.php passwd <username>
php tools/user.php remove <username>
```

Users are stored in `storage/users.php` (a PHP file returning an array, so it can't be served as text even if misconfigured) with `password_hash()` (bcrypt/argon2id).

Roles: `editor` (fixtures, results, teams, players) and `admin` (plus season settings, create/switch season, restore backups).

---

## 6. Admin UI (`/admin/`)

Separate minimal layout `src/_includes/admin-base.njk` (not `base.njk`): no CookieYes, no analytics, no social feed, `<meta name="robots" content="noindex">`. Mobile-first, since results are entered pitch-side on phones.

Files:

- `src/admin.njk` → `/admin/index.html`
- `css/admin.css`
- `scripts/admin.js` (app shell, routing by `#hash`, API client, state), `scripts/admin-views.js` (screens). Flat file names so the existing `build-js.js` (top-level `scripts/*.js` only) minifies them without changes.
- Reuses `scripts/league.js`.

Screens:

1. **Login.** Username, password. Shows lockout message when rate-limited.
2. **Match night** (default after login). Matches for a chosen date (defaults to today or the next date with fixtures), grouped by venue and time:
   ```
   Sat 06 Sep · Clapham Common                       [◀ date ▶]
   19:00  Indo LDN   [7] – [4]  Ajax Brasil   [Played ▾]   + scorer
          Radostin ×3 · Own goal (Indo LDN) ×1
   20:00  Gremio FC  [ ] – [ ]  Intergen FC   [Scheduled ▾]
   ──────────────────────────────────────────────────────────────
   ⚠ Gremio FC: scorers total 3 but score is 2            [Preview] [Save all]
   ```
   - Entering a score auto-sets status to `played`.
   - "+ scorer" opens a picker filtered to that match's two teams' players, with "Add new player" inline (name only, attached to the team).
   - Validation messages appear live (from `league.validate`). Errors block saving; warnings don't.
   - **Preview** shows the resulting standings table(s) and highlights position changes.
   - **Save all** sends one PUT. Unsaved changes are kept in `localStorage` so a lost signal or closed tab doesn't lose them; a banner offers to restore them.
3. **Fixtures.** List by matchweek with filters (division, status). Add / edit / delete a match; postpone (status + new date). **Generate season** button: pick division, start date, weekday, kick-off times, single/double round → preview generated fixtures → confirm.
4. **Teams & players.** Add/rename teams, assign division, pick logo from existing `img/TEAMS/` files (a server endpoint lists them). Players list per team; merge duplicates (re-points scorers then deletes the duplicate).
5. **Season settings** (admin role). Name, dates, points, tiebreaker order, walkover score, divisions, venues; create new season; set current season.
6. **History** (phase 6). Recent audit entries and restore a backup.

Conflict handling: if a save returns `409`, the UI reloads the latest season, re-applies the editor's unsaved changes to matches nobody else touched, and lists any matches both people edited for the editor to resolve.

---

## 7. Public pages

- `src/table.njk`: keep the existing table markup and CSS. Divisions are rendered dynamically from the data (no hard-coded "Group A/B"). The season name heading comes from `season.name`. Top scorers keep the photo column (fallback `img/player.png`).
- `src/results.njk`: replace the hand-written HTML with an empty container rendered by JS: matchweek headings, date, home, score, away, scorers line.
- `src/fixture.njk`: replace "coming soon" with upcoming fixtures grouped by date and venue; postponed matches flagged.
- New `scripts/league-public.js`: fetches `/league-data/current.json` (`cache: "no-cache"`), runs `league.js`, renders with the existing `escapeHTML()` approach. Shows a "Last updated …" line, a friendly message on fetch failure, and a `<noscript>` notice.
- Remove `scripts/standings.js` and `data/lfl-standings-*.json`, `data/lfl-scorers.json` (keep a copy of the 2022 files in `docs/` or git history only).
- `sw.js`: bump `CACHE_NAME`; explicitly bypass the cache for `/admin/` and `/league-data/` (network only).

---

## 8. Server, security and deployment

`.htaccess` changes:

- `/league-data/`: `Header set Cache-Control "no-cache"` (revalidate with ETag; files are small).
- `/admin/`: `Header set Cache-Control "no-store"`, `X-Robots-Tag "noindex, nofollow"`, and a strict CSP: `default-src 'self'; script-src 'self'; style-src 'self' https://fonts.googleapis.com; font-src https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self'; frame-ancestors 'none'; form-action 'self'; base-uri 'none'`.
- `/admin/api/lib/`, `/admin/api/config.php` and `tools/`: `Require all denied`.
- If storage can't be placed outside the web root: `storage/.htaccess` with `Require all denied`, and a test confirming it returns 403.
- `robots.txt`: add `Disallow: /admin/` and `Disallow: /league-data/`.
- Optional: restrict `/admin/` by Basic Auth as a second layer if editors are few.

Storage location on the host (decide in phase 0), preferably one level above the web root:

```
/home/<account>/lfl-storage/      ← not web-accessible
    seasons/  backups/  ratelimit/  users.php  audit.log
/home/<account>/public_html/      ← upload of _site/ goes here
    admin/  league-data/  (writable by PHP)  ...
```

Deployment rules (add to `docs/GUIDE.md` and `CLAUDE.md`):

- Uploading `_site/` must **not** use "delete files on server that aren't in the upload" (mirror/sync delete), or it will remove `league-data/`.
- `league-data/` and `config.php` are never in `_site/`.
- First deploy: create storage folders, set permissions (PHP-writable, not world-readable), copy `config.example.php` → `config.php`, run `php tools/user.php add <you> --role admin`.

---

## 9. Implementation phases

### Phase 0 -- Prerequisites (developer, ~0.5 day)

- [ ] Confirm host PHP version (≥ 8.1), whether SSH is available, whether a folder above the web root is writable, and that PHP sessions work over HTTPS.
- [ ] Confirm league rules: points, tiebreaker order, walkover score, own goals counted for scorers table (no).
- [ ] List the editors and who gets the `admin` role.
- [ ] Decide season ID naming (`2026-autumn`).

### Phase 1 -- Shared league logic + tests (~1 day)

- [ ] `scripts/league.js` with `validate`, `standings`, `topScorers`, `results`, `fixtures`, `roundRobin`.
- [ ] `test/league.test.js` using Node's built-in `node:test` (no new dependency); `npm test` runs it. Cover: points, GD, every tiebreaker including head-to-head, walkovers, shared positions, own goals, validation errors, round-robin with odd/even team counts.
- [ ] `storage-sample/seasons/2026-autumn.json` sample season for local development.

**Done when:** `npm test` passes; sample data produces correct tables.

### Phase 2 -- Public pages read the new data (~1 day)

- [ ] `scripts/league-public.js`; update `table.njk`, `results.njk`, `fixture.njk`.
- [ ] Local dev: `league-data/current.json` copied from the sample by a small `npm run dev:data` script.
- [ ] Remove `standings.js` and old JSON; update `sw.js`, `robots.txt`.

**Done when:** all three pages render from `current.json`, work on mobile, no console errors, failure message shows when the file is missing.

### Phase 3 -- PHP API (~1.5 days)

- [ ] `php/admin/lib/bootstrap.php` (config, session, CSRF, JSON responses, locking, rate limiting, audit log).
- [ ] `php/admin/lib/validate.php` (structural validation mirroring §3).
- [ ] `session.php`, `season.php`, `seasons.php`, logo-list endpoint.
- [ ] `tools/user.php` CLI.
- [ ] `.eleventy.js`: passthrough `php/admin` → `admin/`.
- [ ] `.htaccess` rules from §8.

**Done when** (tested on XAMPP or `php -S`):
- Login/logout work; wrong passwords are rate-limited.
- PUT without CSRF ⇒ 403; stale `baseVersion` ⇒ 409; invalid data ⇒ 422 with messages.
- A save creates a backup, updates `league-data/current.json` and writes an audit line.
- `storage/` and `lib/` are not reachable over HTTP.

### Phase 4 -- Admin UI (~2–3 days)

- [ ] `admin-base.njk`, `admin.njk`, `css/admin.css`, `scripts/admin.js`, `scripts/admin-views.js`.
- [ ] Login, Match night (with preview, local draft recovery), Fixtures (with generator), Teams & players, Season settings.
- [ ] 409 conflict handling.

**Done when:** an editor on a phone can log in, enter a full match night (scores + scorers) and see the public table update on refresh; two simultaneous editors don't overwrite each other.

### Phase 5 -- Hardening, docs, go-live (~1 day)

- [ ] Security review of the PHP (`/security-review`), CSP verified in the browser console, `storage` 403 check on production.
- [ ] Editor guide `docs/ADMIN-GUIDE.md` (one page, with screenshots): logging in, match night, postponements, walkovers, adding players.
- [ ] Update `CLAUDE.md`, `docs/TECHNICAL.md`, `docs/GUIDE.md` (deployment rules, storage, user CLI).
- [ ] Production setup per §8; create editor accounts; enter the current season's teams and generate fixtures.
- [ ] Dry run: one match night entered on staging/production before announcing.

### Phase 6 -- Later / optional

- [ ] History screen with backup restore.
- [ ] Logo and player photo upload (type/size checks, re-encode with GD/Imagick, random filenames).
- [ ] Past seasons archive page (`/table.html?season=2022-autumn`).
- [ ] SEO: a PHP-rendered or cron-generated static snapshot of the tables for crawlers.
- [ ] Email or WhatsApp-friendly summary of the night's results generated from the data.

**Total estimate:** about 7–9 working days for phases 0–5.

---

## 10. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Deploy overwrites or deletes live data | Data outside `_site/`; no mirror-delete on upload; documented in GUIDE.md |
| Editors overwrite each other | `version` check ⇒ 409 + merge UI |
| Bad data entered (typos, wrong score) | Live validation, preview before save, backups of every version, audit log of who changed what |
| Stolen/guessed password | Per-user accounts, strong hashes, rate limiting, HTTPS-only secure cookies, optional Basic Auth layer, remove accounts via CLI |
| XSS in admin or public pages | All rendering via `textContent`/`escapeHTML()`; strict CSP on `/admin/`; no third-party scripts in admin |
| Storage folder exposed by misconfiguration | Prefer outside web root; otherwise `Require all denied` + explicit 403 test at go-live |
| Public tables invisible to search engines | Accepted for now; snapshot option in phase 6 |
| Host changes / PHP upgrade | Plain PHP 8.1+, no extensions beyond defaults, no Composer dependencies |
