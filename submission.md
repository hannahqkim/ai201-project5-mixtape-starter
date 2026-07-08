# Project 5 — Mixtape Bug Hunt · Submission

**Author:** Hannah Kim
**Branch:** `bugfix/mixtape`
**Bugs fixed:** #1 (streak resets), #4 (rating notifications), #5 (playlist last song) — 3 of 5 required.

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

## Summary of verification

Before fixes: `3 failed, 10 passed` (the Sunday-streak test and both playlist tests failed —
reproducing bugs #1 and #5). After fixes: **`13 passed`**, plus a manual check confirming bug #4's
rating notification is created for the sharer and skipped on self-rating. Each fix is a separate commit
on `bugfix/mixtape` in conventional-commit format.
