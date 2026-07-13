# Project 5 — Mixtape Bug Hunt · Submission

**Author:** Hannah Kim
**Branch:** `bugfix/mixtape`
**Bugs fixed:** #1 (streak resets), #4 (rating notifications), #5 (playlist last song),
#2 (stale "listening now" feed), #3 (duplicate search results) — all 5 (3 required + 2 stretch).

> **AI disclosure:** I used an AI assistant to help orient myself in the codebase (summarizing each
> service file and tracing call chains) and to sanity-check my root-cause reasoning. Every fix was
> reproduced with a failing test/observation first and verified with the test suite afterward. The
> reproductions, root-cause conclusions, and the wording of each fix are documented below.

---

## Milestone 1 — Codebase Map

### Main files and their roles

**`app.py`** — Flask application factory (`create_app`). Creates the `SQLAlchemy` instance (`db`),
reads config (SQLite by default via `DATABASE_URL`), registers four blueprints under URL prefixes
(`/songs`, `/playlists`, `/users`, `/feed`), and calls `db.create_all()`. The app is started with
`FLASK_APP=app:create_app flask run` — **not** `python app.py`, which double-imports `db` and breaks
SQLAlchemy.

**`models.py`** — Defines the data model as SQLAlchemy models plus three association tables:

- **Models:** `User`, `Tag`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`.
- **Association tables:** `friendships` (symmetric user↔user), `song_tags` (song↔tag many-to-many),
  and `playlist_entries` (playlist↔song **with an explicit `position` integer column**, plus
  `added_by` and `added_at`). Song order in a playlist is stored positionally, not by insertion order.
- Ratings are a first-class model (`Rating`) with a `UniqueConstraint(user_id, song_id)` — a user has
  at most one rating per song. There is no separate "streak" table: `listening_streak` and
  `last_listened_at` live directly on `User`.

**`routes/`** — Thin HTTP layer. Each route parses input, calls exactly one service function, and
formats the JSON response. `songs.py` (search, get, rate, listen), `playlists.py` (create, list,
get songs, add song), `users.py` (profile, streak, notifications), `feed.py` (listening-now, activity).

**`services/`** — Where all business logic (and all five bugs) live:

- `streak_service.py` — records listening events and updates `listening_streak`.
- `feed_service.py` — "Friends Listening Now" (recency-filtered) and the general activity feed.
- `search_service.py` — song search by title/artist.
- `notification_service.py` — creates/retrieves notifications; also hosts `add_to_playlist` and
  `rate_song`.
- `playlist_service.py` — playlist creation and ordered song retrieval.

**`seed_data.py`** — populates the DB with test users, songs, playlists, friendships, and events.

**`tests/`** — pytest suites for streaks, search, and playlists using an in-memory SQLite DB.

### Data flow — user rates a song (and *should* get notified)

1. Client sends `POST /songs/<song_id>/rate` with JSON `{user_id, score}`.
2. `routes/songs.py::rate()` validates the body and calls
   `notification_service.rate_song(user_id, song_id, score)`.
3. `rate_song()` validates the score range (1–5), loads the `Song` and rating `User`, then either
   updates the existing `Rating` row or inserts a new one, and commits.
4. **It should then create a `Notification`** for `song.shared_by` (the original sharer) — this is the
   exact pattern `add_to_playlist()` uses right above it. Bug #4 was that this final step was missing.
5. Later, `GET /users/<id>/notifications` → `notification_service.get_notifications()` returns the
   recipient's notifications, newest first.

### Patterns I noticed

- **Routes delegate immediately to services.** Routes never touch `db` directly; they do input parsing
  and response shaping only. All logic — and therefore all bugs — lives in `services/`. This is why the
  README says "if something is broken in an endpoint, trace it back to the service it calls."
- **`to_dict()` on every model** is the single serialization boundary; routes just `jsonify` the dicts.
- **Datetimes are UTC-aware** (`datetime.now(timezone.utc)`), but values read back from SQLite come
  back naive, so the code re-attaches `tzinfo=timezone.utc` before comparing (see `streak_service`).
- **Notifications are a cross-cutting concern** created as a side effect inside action functions
  (`add_to_playlist`, and now `rate_song`) rather than by a dedicated dispatcher — so a missing call
  silently means "no notification," with no error anywhere.

---

## Milestone 2 — Root Cause Analyses

Each entry covers: **Reported symptom · Reproduction · Root cause · Fix · Verification.**

### Bug #1 — Listening streak resets every Sunday
*File: `services/streak_service.py` · Commit: `fix: remove Sunday exclusion from streak increment`*

**Reported symptom (user impact).** kenji listens every day; on Sunday morning his 12-day streak
dropped to 1. Reported twice, both on a Sunday. The whole streak is thrown away even though no day was
skipped.

**Reproduction.** The existing test `test_streak_increments_on_sunday` (Saturday then Sunday) asserts
the streak becomes 2 but it came back as **1** — reproducing the report deterministically without
needing a real Sunday.

**Root cause.** In `update_listening_streak`, the "consecutive day" branch was guarded by an extra
condition:

```python
elif days_since_last == 1 and today.weekday() != 6:
    user.listening_streak += 1
else:
    user.listening_streak = 1
```

`weekday() == 6` is Sunday. So whenever *today* is Sunday, a genuinely consecutive listen (yesterday =
Saturday, `days_since_last == 1`) failed the `and` and fell through to the `else`, resetting the streak
to 1. The day-gap math was correct; the calendar-day check was polluted with a weekday condition that
has nothing to do with whether a day was skipped.

**Fix.** Remove the `and today.weekday() != 6` clause so consecutive days increment regardless of which
day of the week it is:

```python
elif days_since_last == 1:
    user.listening_streak += 1
```

**Verification.** `test_streak_increments_on_sunday` now passes, and the other streak tests
(new-user = 1, consecutive increment, same-day no-double-count, skipped-day reset) still pass — so the
reset-on-skip behavior is intact.

---

### Bug #4 — No notification when a friend rates your song
*File: `services/notification_service.py` · Commit: `fix: create notification when a song is rated`*

**Reported symptom (user impact).** aaliya gets a notification when someone adds her shared song to a
playlist, but when kenji rated her song 5 stars she got nothing — no delay, just no notification, and
nothing in `GET /users/<id>/notifications`. The rating itself saved fine.

**Reproduction.** Rated a shared song as a different user, then read the sharer's notifications:
the list was empty. Meanwhile `add_to_playlist` on the same song produced a notification, confirming
the notification machinery works — only the rating path was silent.

**Root cause (architectural, not a typo).** Comparing the two action functions line-by-line:
`add_to_playlist()` performs its action **and then** calls `create_notification(...)` for
`song.shared_by`. `rate_song()` performed its action (upsert the `Rating`, commit) but **never called
`create_notification` at all** — the notify step was simply absent from that code path. So the rating
persisted while no notification was ever generated, for anyone.

**Fix.** Mirror the `add_to_playlist` pattern: after committing the rating, create a `song_rated`
notification for the original sharer, and — matching the existing guard — only when the rater isn't the
sharer:

```python
if song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_rated",
        body=f"{rater.username} rated your song '{song.title}' {score} star{'s' if score != 1 else ''}.",
    )
```

**Verification.** A script that rates another user's song now shows one `song_rated` notification on the
sharer with the expected body; a self-rating correctly produces **no** notification (count stays 1).
The full test suite stays green.

---

### Bug #5 — The last song in a playlist never shows up
*File: `services/playlist_service.py` · Commit: `fix: stop dropping last song in get_playlist_songs`*

**Reported symptom (user impact).** darius's "Friday Energy" playlist reports 7 songs but only 6 render;
the missing one is always the most recently added. Adding another song "frees" the previous one and
hides the new one — the playlist always hides exactly the last song by position.

**Reproduction.** The existing tests `test_playlist_returns_all_songs` (5 songs seeded → expects 5) and
`test_playlist_returns_songs_in_order` failed: the function returned only **4** songs, dropping
`Track 5`, exactly matching "always hides the last one added."

**Root cause.** `get_playlist_songs` queries songs correctly ordered by `position`, but the return line
slices off the final element:

```python
return [song.to_dict() for song in songs[:-1]]
```

`songs[:-1]` drops the last item of the position-ordered list — i.e. the most recently added song. The
docstring even says "returns all songs in the playlist," so the slice directly contradicts the intended
behavior. (This also explains the "adding a song frees the previous one" symptom: whatever is last by
position is the one hidden, so a new addition becomes the new last/hidden song.)

**Fix.** Return the full ordered list:

```python
return [song.to_dict() for song in songs]
```

**Verification.** Both playlist tests now pass (5 songs, correct order `Track 1…Track 5`), and the
empty-playlist test still returns `[]` without error.

---

### Bug #2 — "Friends Listening Now" shows people from yesterday
*File: `services/feed_service.py` · Commit: `fix: scope listening-now feed to today, not a rolling 24h window`*

**Reported symptom (user impact).** nova opened her feed around 9am and saw darius "listening now" to a
song he'd played at 11pm the night before, then gone to bed. Anything from the previous evening keeps
hanging around in the feed until the *same time* the next day.

**Reproduction.** I seeded a friend (darius) with a single `ListeningEvent` timestamped ~1 hour before
midnight (i.e. late "yesterday"), then called `get_friends_listening_now(nova.id)` at a simulated
morning "now." The friend still showed up. The "until the same time the next day" detail in the report
is the tell — it's exactly the signature of a fixed-length rolling window, not a per-day reset.

**Root cause.** The recency filter was a **rolling 24-hour window**, not "today":

```python
RECENT_THRESHOLD = timedelta(hours=24)
...
cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD
```

A listen at 11pm is only ~10 hours old at 9am the next morning, so `listened_at >= cutoff` is still
true and the event stays in the feed. It only ages out at 11pm the following night — precisely the
"lingers until the same time the next day" behavior nova described. The window's *length* was fine; its
*anchor* was wrong. "Listening now" should reset at the day boundary, but the code anchored the cutoff
to a moving point 24 hours behind the current instant instead of to the start of the current day.

**Fix.** Anchor the cutoff to the start of the current calendar day (UTC) instead of subtracting a
fixed 24h, and drop the now-unused `RECENT_THRESHOLD`:

```python
cutoff = datetime.now(timezone.utc).replace(hour=0, minute=0, second=0, microsecond=0)
```

Now last night's 11pm listen falls before today's midnight and is excluded; a listen at 00:30 this
morning is included.

**Side-effect check.** I confirmed both sides of the new boundary: a friend who listened *after*
midnight today still appears, and a friend whose only listen was *before* midnight is dropped. I also
checked `get_activity_feed()` in the same file, which is intentionally **not** recency-filtered (its
docstring says so) — it returned both events unchanged, confirming I only altered the "listening now"
path and didn't accidentally narrow the general activity feed. The empty-friends early return still
short-circuits to `[]`.

---

### Bug #3 — The same song shows up multiple times in search
*File: `services/search_service.py` · Commit: `fix: drop needless song_tags join that duplicated search results`*

**Reported symptom (user impact).** simone searched "Anthem" and *Crown Heights Anthem* by Borough Kings
came back three times — identical entries. Songs with fewer tags appear once; the repeat count tracks
the number of tags on the song.

**Reproduction.** The duplication is driven by tag count, so I built a song with three tags
(`rap`, `hip-hop`, `boom bap`) and searched its title. At the SQL level the query returns **3 rows** for
that single song — one per tag — which is the source of the duplicates. (See the "found the root cause"
note below for why the wrapped function currently masks this in one API mode: the reproduction of the
underlying duplicate-row generation is the deterministic, version-independent one.)

**How I found the root cause.** I read `search_songs` top-down. The `.filter()` only matches on
`Song.title` / `Song.artist` — it never references tags — yet the query begins with
`.outerjoin(song_tags, Song.id == song_tags.c.song_id)`. A left join against a many-to-many association
table emits one row per matching child, so a song with N tags yields N rows. I confirmed the mechanism
three ways on a 3-tag song: the raw SQL join returns **3** rows; SQLAlchemy 2.0's
`select(Song)...scalars().all()` returns **3**; but the code's legacy `db.session.query(Song).all()`
returns **1**, because the legacy `Query` API silently de-duplicates ORM entities by primary key. That
last fact is what makes this fragile rather than fine: the duplicate rows are really being produced, and
the only thing hiding them is an implicit behavior of the older query API that disappears the moment
anyone migrates a line to the recommended 2.0 `select()` style.

**Root cause.** The `outerjoin(song_tags)` is dead weight — it contributes nothing to filtering or to
the selected columns (tags are loaded separately via the `Song.tags` relationship inside `to_dict()`),
and it fans a single logical match out into one row per tag. The join, not the serialization, is what
multiplies the results.

**Fix.** Remove the `outerjoin(song_tags)` entirely (and the now-unused `song_tags` import) so the query
selects each matching `Song` exactly once, independent of tag count and independent of which query API
is used:

```python
results = (
    db.session.query(Song)
    .filter(db.or_(Song.title.ilike(f"%{query}%"), Song.artist.ilike(f"%{query}%")))
    .all()
)
```

I preferred dropping the join over slapping `.distinct()` on top because the join served no purpose;
`.distinct()` would have papered over an unnecessary join and still left the fan-out in the SQL.

**Side-effect check.** After the change I confirmed tags are still present in each result
(`to_dict()` reads them from the relationship, not the removed join), that a zero-tag song and a
one-tag song each still return exactly once, and that `select(Song)...scalars().all()` now returns 1 —
i.e. the fix holds even under the 2.0 API where the old code would have shown the duplicates. All four
`test_search_*` cases (including the multi-tag "exactly once" assertion) and the full suite stay green.

---

## Summary of verification

Before fixes: `3 failed, 10 passed` (the Sunday-streak test and both playlist tests failed —
reproducing bugs #1 and #5). After all fixes: **`13 passed`**, plus targeted manual checks for the
three bugs without a failing seeded test:

- **#4** — the rating notification is created for the sharer and skipped on self-rating.
- **#2** — a friend who listened after midnight today appears; a friend whose only listen was before
  midnight is excluded; the unfiltered `get_activity_feed` is unaffected.
- **#3** — the multi-tag song returns exactly once through `search_songs`, tags remain populated, and
  the query returns a single row even under the SQLAlchemy 2.0 `select()` API (where the original join
  would have surfaced the duplicates). Note: because the code uses the legacy `Query` API, whose
  implicit primary-key de-duplication masked the duplicate rows in this environment, I reproduced #3 at
  its source (the join emitting one row per tag) rather than through visibly-tripled endpoint output.

Each fix is a separate commit on `bugfix/mixtape` in conventional-commit format.
