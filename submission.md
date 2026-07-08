# Mixtape — Project 5 Submission

## AI Usage

I used Claude for this project mainly for codebase orientation and understanding code I didn't write.

For orientation I pasted service files and asked things like "what is this module doinggit?" and "trace how a song gets added to a playlist." That helped me build a mental model fast without reading every line cold.

During debugging I gave Claude suspicious functions and asked things like "what edge cases could make this return the wrong value?" It was useful for explaining what python functions like `weekday()` actually return. But I always checked by reading the code myself before touching anything, sometimes Claude pointed at the right area but I had to confirm the exact line myself.

---

## Codebase Map

**Main files:**
- `app.py`: Flask app factory. Sets up the DB and registers the 4 route blueprints.
- `models.py`: All SQLAlchemy models: User, Song, Tag, Playlist, ListeningEvent, Rating, Notification. Also has 3 association tables: `friendships`, `song_tags`, `playlist_entries` (which also stores position and who added the song).
- `seed_data.py`: Populates the DB with 5 users, 25 songs, 3 playlists, listening events, and one sample notification.

**Routes (routes/):** Four blueprint files (songs, playlists, users, feed). They don't do any real logic — just parse the request, call a service function, and return JSON.

**Services (services/):** All the actual business logic lives here.
- `streak_service.py`: Records listening events and updates the user's streak counter.
- `feed_service.py`: "Friends listening now" feed and general activity feed.
- `search_service.py`: Song search by title or artist.
- `notification_service.py`: Creates notifications. Also owns `rate_song()` and `add_to_playlist()` because those are what trigger notifications.
- `playlist_service.py`: Creates playlists and retrieves songs in playlist order.

**Pattern:** Every route immediately delegates to a service. Routes handle parsing and formatting; services handle all the logic.

**Data flow — user rates a song:**
`POST /songs/<id>/rate` → `routes/songs.py` parses user_id and score → calls `notification_service.rate_song()` → saves a `Rating` to the DB.

**Data flow — user adds song to a playlist:**
`POST /playlists/<id>/songs` → `routes/playlists.py` → `notification_service.add_to_playlist()` → appends song to `playlist.songs`, commits → calls `create_notification()` for the song's original sharer.

---

## Root Cause Analysis

### Issue #1: My listening streak keeps resetting

**How I reproduced it:** Kenji's seed data has `listening_streak=12`. I hit `POST /songs/<song_id>/listen` with his user ID on a Sunday, then `GET /users/<user_id>/streak`. It returned 1 instead of 13.

**How I found the root cause:** Went straight to `streak_service.py` → `update_listening_streak()` and read the `elif` branch for consecutive-day listening. Saw an extra condition: `and today.weekday() != 6`.

**Root cause:** `datetime.weekday()` returns 6 for Sunday. So the condition `days_since_last == 1 and today.weekday() != 6` is always False on Sunday. The code falls into the `else` branch and resets the streak to 1, even though the user listened on consecutive days.

**Fix and side-effect check:** Removed `and today.weekday() != 6`. Now the streak increments whenever `days_since_last == 1`, any day of the week. The other two branches (`== 0` for already-listened-today, `else` for a real skip) are unchanged.

### Issue #2: Friends Listening Now shows people from yesterday

**How I reproduced it:** The seed data creates listening events from the night before (2+ hours ago). Hit `GET /feed/<nova_id>/listening-now` in the morning and darius showed up even though his last listen was from the previous evening.

**How I found the root cause:** Went to `feed_service.py` → `get_friends_listening_now()`. Saw `cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD` and scrolled up to find `RECENT_THRESHOLD = timedelta(hours=24)`.

**Root cause:** The cutoff was a rolling 24-hour window, not "today." If a friend listened at 11pm and you check at 9am the next morning, that's only 10 hours ago — well within 24 hours — so they still appear. The feature is supposed to show who listened *today*, not *in the last 24 hours*.

**Fix and side-effect check:** Changed the cutoff to midnight of the current day: `now.replace(hour=0, minute=0, second=0, microsecond=0)`. Now only events from today (UTC) are included. The rest of the function (deduplication, ordering) is unchanged.

### Issue #3: The same song keeps showing up twice in search

**How I reproduced it:** Hit `GET /songs/search?q=Anthem`. "Crown Heights Anthem" came back 3 times in the results. Songs with no tags or one tag came back once.

**How I found the root cause:** Went to `search_service.py` → `search_songs()`. Saw the query does an `outerjoin` on the `song_tags` table. That's the join that connects songs to their tags — and it creates one row per tag per song.

**Root cause:** The `outerjoin` on `song_tags` multiplies rows. A song with 3 tags produces 3 joined rows, so SQLAlchemy returns that song 3 times. Songs with 0 or 1 tag aren't affected as much. The join isn't even needed for filtering — it was only there to pull in tags, but `Song.to_dict()` already loads tags via the `tags` relationship defined on the model.

**Fix and side-effect check:** Added `.distinct()` to the query so each song is returned only once regardless of how many tags it has. Checked that `to_dict()` still returns the full tags list (it does, via the model relationship). Songs with 0 tags still appear correctly.

### Issue #4: Got notified for playlist add but not for a rating

**How I reproduced it:** Hit `POST /songs/<song_id>/rate` with a user who didn't share the song, score 5. Then hit `GET /users/<sharer_id>/notifications`. The rating was saved but no notification appeared.

**How I found the root cause:** Went to `notification_service.py` since that's where both `rate_song()` and `add_to_playlist()` live. Read `add_to_playlist()` — it calls `create_notification()` at the end. Read `rate_song()` — it saves the rating and returns, no notification call anywhere.

**Root cause:** `rate_song()` was never wired up to send a notification. The logic to do so just wasn't there — the function saves the `Rating` to the DB and stops. `add_to_playlist()` has the same structure but includes the notification call; `rate_song()` was missing it entirely.

**Fix and side-effect check:** Added a `create_notification()` call after `db.session.commit()`, mirroring the pattern in `add_to_playlist()`. Added the same guard (`song.shared_by != user_id`) so you don't notify someone for rating their own song. Verified playlist notifications still work and are unaffected.

### Issue #5: The last song in a playlist never shows up

**How I reproduced it:** Hit `GET /playlists/<playlist_id>/songs` on the seeded "Friday Energy" playlist which has 7 songs. Only 6 came back. Added a new song, re-fetched — still 6, but now the previously missing song appeared and the new one was gone.

**How I found the root cause:** Went to `playlist_service.py` → `get_playlist_songs()`. The query looked fine. Then I saw the return line: `return [song.to_dict() for song in songs[:-1]]`.

**Root cause:** `songs[:-1]` is Python slice notation that returns everything except the last element. So no matter how many songs are in the playlist, the last one is always dropped. Adding a new song "frees" the previous last song because it's no longer last — but the new one takes its place as the one that gets cut.

**Fix and side-effect check:** Changed `songs[:-1]` to `songs`. All songs in the playlist are now returned. Verified the ordering (by position) still works correctly and that adding songs still works as expected.

---

## Git Log

![git log --oneline](commit-screenshot.jpg)
