# PR Response Doc — CineLog Watchlist Feature

This document responds to the six review comments left by `@dev-lead` on the
watchlist PR, records the reasoning behind each change, and states the two
design decisions the review asked me to defend in writing.

---

## AI Usage

I used AI tools in three narrow, verifiable ways, and not to make the design
decisions for me:

1. **Orientation.** Before reading the review comments, I had an AI summarize
   `models.py`, `services/collection_service.py`, and `tests/test_collection.py`
   — "what is each file responsible for, what does each function return, and
   what does the deduplication check do." I then verified every claim against
   the code. This is how I learned that `add_to_collection()` raises
   `AlreadyInCollectionError` on a duplicate (rather than silently upserting),
   which is the pattern I mirrored for Comment 2.
2. **Commit-format check.** After rewriting history I pasted my
   `git log --oneline` output and asked whether the messages followed the
   Conventional Commits spec and whether any commit bundled more than one
   logical change. I then re-checked against
   https://www.conventionalcommits.org/ myself.
3. **Stress-testing the design arguments (Comments 4 and 5).** I wrote my own
   drafts first, then asked an AI to play a skeptical reviewer: "what
   counterargument would you raise, what tradeoff am I not acknowledging?" For
   Comment 4 it raised the "privacy-by-default is the industry norm (GDPR data
   minimization)" objection, which I did not originally name — I added an
   explicit paragraph engaging with it and explaining why I still keep the
   public default *given CineLog's current lack of any access-control layer*.
   For Comment 5 it argued that alphabetical is better for very long lists; I
   answered that by distinguishing a personal queue from the `/films` browse
   catalog. The reasoning and the final positions are my own; the AI only
   surfaced objections for me to answer.

---

## Comment 1 — Rename `save_to_watchlist()` → `add_to_watchlist()`

**What I did:** Renamed the function in `services/watchlist_service.py` and
updated its call site. The rest of the codebase uses a `verb_to_noun`
convention (`add_to_collection`, `remove_from_collection`, `get_collection`),
so `save_to_watchlist` was the odd one out.

**How I verified I caught every call site:** I ran a project-wide search
(`grep -rn "save_to_watchlist"` across `services/` and `routes/`, ignoring
`.venv`). There was exactly one caller — the import and the call inside
`add_film()` in `routes/watchlist/watchlist.py`. After the rename the same
search returned no matches (only stale `.pyc` bytecode, which is regenerated),
and the full test suite still passed.

_Commit:_ `fix: rename save_to_watchlist to add_to_watchlist for naming consistency`

---

## Comment 2 — Deduplication

**What I did:** `add_to_watchlist()` inserted a new row every time, so adding a
film already on the list created a duplicate. I followed
`add_to_collection()`'s pattern exactly: after confirming the film exists,
query for an existing `(user_id, film_id)` `WatchlistEntry`; if one is found,
raise a new `AlreadyInWatchlistError` instead of inserting. I also wired the
route to surface that error as HTTP `409 Conflict`, matching how
`routes/collection.py` handles `AlreadyInCollectionError`.

**Why an exception rather than a silent no-op:** the collection service treats
"already there" as a `409`, not a `200`. Making the watchlist behave the same
keeps the two endpoints consistent for API clients. (`CollectionEntry` also has
a DB-level `UniqueConstraint`; the watchlist does not yet, so the service-level
check is the safeguard. Adding the constraint would be a sensible follow-up.)

**How I verified:** manual end-to-end run with the Flask test client — first add
returns `201`, the duplicate add returns `409`, and only one row exists
afterward. See the manual-testing steps in the PR description below.

_Commit:_ `fix: prevent duplicate entries when adding to watchlist`

---

## Comment 3 — Missing test for a nonexistent `film_id`

**What I did:** Added `tests/test_watchlist.py`, modeled on
`tests/test_collection.py` — same `app` / `sample_user` / `sample_film`
fixtures (in-memory SQLite, created and torn down per test) and the same
`pytest.raises` assertion style. The required test,
`test_add_to_watchlist_nonexistent_film_raises`, is the direct equivalent of
`test_add_to_collection_nonexistent_film_raises`: it passes a
`"00000000-0000-0000-0000-000000000000"` film id (a valid-looking UUID that
isn't in the DB) and asserts `FilmNotFoundError` is raised. I used the same
fake-UUID literal as the collection test so it stays correct after the UUID
migration in Comment 6. I also added a small `..._creates_entry` test to
exercise the fixtures.

**How I verified:** `pytest tests/test_watchlist.py -v` (2 passed) and
`pytest tests/ -v` (6 passed).

_Commit:_ `test: cover nonexistent film_id and basic add for add_to_watchlist`

---

## Comment 4 — Default visibility (`public=True`)

**My position:** Keep `public=True` as the default for new watchlist entries.

**Reasoning (specific to CineLog):**

- CineLog describes itself as a *community film-tracking app*, and a watchlist
  is the most social object it has: it's a list of films a user *wants* to
  watch. That's low-sensitivity, forward-looking intent — very different from a
  viewing history that could expose what someone has actually watched. The
  product's core loop is discovery ("my friend wants to see this too — let's
  watch it together," "what's queued up on the accounts I follow"). Defaulting
  to private mutes that loop for the large majority of users who never open a
  settings screen, which undercuts the reason the feature exists.
- **The strongest CineLog-specific reason is an engineering one:** the app has
  no access-control layer today. `GET /watchlist/<user_id>` and
  `GET /collection/<user_id>` take a raw `user_id` in the path and return the
  data with no authentication and no ownership check. A `public=False` default
  would therefore be a *false promise of privacy* — the flag isn't even read on
  the read path yet. Defaulting to `True` is at least honest about what the
  platform currently enforces (nothing). Shipping a private-by-default flag
  that the API silently ignores would be worse than an honest public default,
  because users would rely on a guarantee that doesn't exist.
- I'm optimizing for the median user, who benefits from frictionless social
  discovery, over the minority who would manually lock a list down — and the
  minority is served by the fact that `public` is a real per-entry column they
  can set to `False`.

**Tradeoff acknowledged:** Public-by-default trades privacy for reach. A
privacy-conscious user who assumes their list is personal could be surprised
that it's visible, and a watchlist can leak taste or intent (e.g. films about a
sensitive personal topic). I also want to name the objection I stress-tested
this against: **privacy-by-default is the safer industry norm** (data
minimization, "off by default for anything that shares user data"). I find that
objection persuasive enough that this is the decision I'd revisit *first* as the
platform matures. My answer for now: (1) the sensitivity of an aspirational
watchlist is low; (2) more importantly, until real authentication and
per-request authorization exist, `public=False` can't be honored anyway, so the
right sequence is *ship access control first, then flip the default to private*.
Until then I keep the default public and, per the Comment 4 ask, I'm documenting
it as an intentional decision rather than an inherited one. (I'd also recommend
making the per-entry toggle explicit at the API — see the note in the PR
description on a possible `public` request parameter.)

---

## Comment 5 — Sort order (date-added vs. alphabetical)

**My position:** I agree with the maintainer and changed `get_watchlist()` to
order by `date_added` descending (newest first). It previously sorted
alphabetically by title.

**Engagement with the reviewer's point:** The reviewer's reasoning — "most users
want to see what they added recently" — is exactly right *for a watchlist
specifically*, and there's a concrete reason why. A watchlist is a queue of
intent, not a reference catalog. The typical action right after adding a film is
to go watch it, share it, or come back to it soon; the most recently added items
are the most actionable, so they belong at the top. Alphabetical order buries a
film you just added somewhere in the middle, forcing a scan for the thing you
were just thinking about.

**Reasoning (specific to CineLog):**

- **Consistency with the sibling list.** `get_collection()` already sorts
  `date_added` descending, and there's even a test enforcing it
  (`test_get_collection_returns_newest_first`). A user's collection and
  watchlist are two views of the same mental model; sorting them by different
  keys would be a jarring inconsistency. Matching the collection unifies the
  behavior.
- **Why not alphabetical, and why `/films` is different.** Alphabetical wins for
  a large, browse-heavy catalog where you look up a *known* title — which is
  exactly why `routes/films.py` sorts `/films` by `Film.title`. But that's a
  global browse surface, not a personal queue. A watchlist is short and
  recency-driven, so the alphabetical benefit doesn't apply here. I'm keeping
  the two surfaces intentionally different: browse catalog → alphabetical,
  personal queue → recency.
- **The third option, and why I didn't take it now.** The fully general answer
  is a user-selectable sort (a `?sort=` query param). I deliberately kept that
  out of this PR to avoid scope creep; `date_added.desc()` is the right default,
  and because the timestamp is already stored, adding a sort param later is
  cheap and non-breaking.

_Commit:_ `fix: order watchlist by date added instead of alphabetically`

---

## Comment 6 — Rebase onto updated `main`

**What conflicted:** While the PR was open, a refactor merged to `main`
(`refactor: migrate film IDs from integer to UUID`) that changed `Film.id` and
`CollectionEntry.film_id` from `db.Integer` to `db.String(36)`, and also rewrote
the `models.py` module docstring. My branch still defined
`WatchlistEntry.film_id` as `db.Integer`.

Two things fell out of the rebase:

1. **A semantic type conflict (the one the comment is about).**
   `WatchlistEntry.film_id` was a `db.Integer` foreign key pointing at
   `Film.id`, which is now a `String(36)` UUID — a mismatched foreign key.
   Git did not raise a text conflict marker for this because the column lives on
   a line the refactor never touched; it's the kind of conflict a three-way
   merge can't see. Left unresolved it would break on any real (non-SQLite)
   backend and is simply wrong.
2. **Because `main` rewrote the surrounding `models.py` docstring/header, the
   three-way merge of `models.py` did not cleanly preserve my appended
   `WatchlistEntry` block** — I had to make sure the class survived and was
   correct against the new file.

**How I resolved it:**

- Rebased `feature/watchlist` onto `origin/main` (`git fetch origin` +
  `git rebase origin/main`) so the branch sits directly on top of the UUID
  refactor with **no merge commit**.
- Changed `WatchlistEntry.film_id` to
  `db.Column(db.String(36), db.ForeignKey("film.id"), nullable=False)` so it
  matches `Film.id` and `CollectionEntry.film_id`.
- Updated the now-stale references to the old integer id: the `film_id (int)…
  pre-refactor` note in the service docstring became `film_id (str): UUID of the
  film`, and the route body example changed from `{ "film_id": <int> }` to
  `{ "film_id": "<uuid>" }`.
- This is isolated in its own commit,
  `fix: migrate watchlist film_id to UUID after main branch refactor`.

**A real bug I found while resolving this:** manual testing of `GET /watchlist`
after the rebase crashed with `AttributeError: 'WatchlistEntry' object has no
attribute 'film'`. `get_watchlist()` reads `entry.film`, but — unlike
`CollectionEntry`, which gets a `film` backref from
`Film.collection_entries` — `WatchlistEntry` had no such relationship. This was
a latent bug in the original feature (there was no watchlist test exercising the
read path). I added
`watchlist_entries = db.relationship("WatchlistEntry", backref="film")` to the
`Film` model, mirroring `collection_entries`, and folded it into the `feat`
commit via `git rebase -i` so the feature is correct from the commit that
introduces it.

**How I verified no conflict remains:**

- `git log --oneline` shows a linear history with **no merge commits**; the
  branch is based directly on `main`.
- All three model `film_id` columns are `String(36)`; `grep` finds no remaining
  `db.Integer` film-id references and no `<int>` in the watchlist code.
- `pytest tests/ -v` → 6 passed, and a manual end-to-end run of every endpoint
  (add → 201, duplicate → 409, nonexistent → 404, missing field → 400,
  `GET` → 200 with newest-first order) all behave correctly.

---

## Commit history

Rewritten with `git rebase -i` into Conventional Commits, one logical change
per commit, based on `main` with no merge commits:

```
docs: add pr-response.md with review responses and design decisions
test: cover nonexistent film_id and basic add for add_to_watchlist
fix: migrate watchlist film_id to UUID after main branch refactor
fix: order watchlist by date added instead of alphabetically
fix: prevent duplicate entries when adding to watchlist
fix: rename save_to_watchlist to add_to_watchlist for naming consistency
feat: add watchlist model, service, and REST endpoints
```

![git log --oneline screenshot](./git-log.png)

---

## PR Description

### What the watchlist feature does

Lets a CineLog user save films they *want to watch* (distinct from the
collection, which is films they've already watched). It adds:

- a `WatchlistEntry` model (`user_id`, `film_id`, `date_added`, `public`);
- `add_to_watchlist(user_id, film_id)` and `get_watchlist(user_id)` in
  `services/watchlist_service.py`, with duplicate protection and newest-first
  ordering;
- two REST endpoints under `/watchlist`:
  - `GET /watchlist/<user_id>` — the user's watchlist, newest first;
  - `POST /watchlist/<user_id>/add` — add a film (body `{ "film_id": "<uuid>" }`).

### Design decisions made (documented above)

1. **Default visibility (Comment 4):** watchlist entries default to
   `public=True`. This is an intentional choice, primarily because CineLog has
   no access-control layer yet, so a private default would be a promise the API
   can't keep. Full reasoning and the acknowledged privacy tradeoff are in the
   Comment 4 section.
2. **Sort order (Comment 5):** `get_watchlist()` returns entries ordered by
   `date_added` descending (newest first), agreeing with the maintainer and
   matching `get_collection()`'s existing behavior. Reasoning in the Comment 5
   section.

### How to manually test

```bash
python -m venv .venv
source .venv/Scripts/activate   # Windows Git Bash;  .venv\Scripts\activate.bat on cmd
pip install -r requirements.txt

# 1) Run the automated tests
pytest tests/ -v                # 6 passing

# 2) Run the app and exercise the endpoints
python app.py                   # serves http://127.0.0.1:5000
```

Because films and users are not seeded by an endpoint, create some rows and
grab their UUIDs first (Python shell), then hit the API with curl:

```python
# python shell, in the repo, with the venv active
from app import create_app, db
from models import User, Film
app = create_app()
with app.app_context():
    u = User(username="ada", email="ada@example.com")
    f1 = Film(title="Zodiac", year=2007)
    f2 = Film(title="Amelie", year=2001)
    db.session.add_all([u, f1, f2]); db.session.commit()
    print("USER", u.id); print("FILM1", f1.id); print("FILM2", f2.id)
```

```bash
USER=<user-uuid>; FILM1=<film1-uuid>; FILM2=<film2-uuid>

curl -s -X POST localhost:5000/watchlist/$USER/add -H "Content-Type: application/json" -d "{\"film_id\": \"$FILM1\"}"   # 201
curl -s -X POST localhost:5000/watchlist/$USER/add -H "Content-Type: application/json" -d "{\"film_id\": \"$FILM2\"}"   # 201
curl -s -X POST localhost:5000/watchlist/$USER/add -H "Content-Type: application/json" -d "{\"film_id\": \"$FILM1\"}"   # 409 duplicate
curl -s -X POST localhost:5000/watchlist/$USER/add -H "Content-Type: application/json" -d '{"film_id": "00000000-0000-0000-0000-000000000000"}'  # 404 nonexistent
curl -s -X POST localhost:5000/watchlist/$USER/add -H "Content-Type: application/json" -d '{}'                          # 400 missing film_id
curl -s localhost:5000/watchlist/$USER                                                                                  # 200, newest first (Amelie, then Zodiac)
```

Expected: the second `POST` of `$FILM1` returns `409`; the unknown UUID returns
`404`; the empty body returns `400`; and the final `GET` lists the most recently
added film first.
