# Database Schema: ai_q to ai_z

> The ai_q to ai_z tables and columns of Protos's library.db.

Applies to Protos 1.0.

This page lists the Protos database's `ai_*` tables whose names start with `ai_q` to `ai_z`, with each column's type and meaning. These tables hold what Protos computes and what you add. The other tables are on the [Database Schema](reference-schema.md) page.

## The ai_rating table

Your own ratings: 1 to 5 stars, or marked for deletion.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `rating` | INTEGER | 1 to 5 stars, or −1 marked for deletion. | −1, 1 to 5 |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |
| `mark_id` | TEXT | Whose deletion mark it is: own for yours, else the ID its kept rows in ai_dedup_merge have. NULL on a mark: not known, so Write Changes holds the photo. | – |

## The ai_rating_guess table

Assign Ratings' suggested rating for each analyzed photo: from where its Overall Aesthetics, blended with what your favorites and ratings teach, falls among the library's.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `value` | REAL | The suggested rating, 1.0 to 5.0, not rounded. | 1 to 5 |
| `aesthetics` | REAL | Where its Overall Aesthetics falls in the library, 0 to 1. | 0 to 1 |
| `taste` | REAL | Where a model trained on your favorites and ratings puts it, 0 to 1; NULL until such a model passes its check. | 0 to 1 |
| `elo` | REAL | How far Rank in Pairs moves it, in stars; NULL under 3 matches. | stars |
| `favourite` | INTEGER | 1 if it is a favorite. | – |

## The ai_recipe_recommended table

Each recipe's recommended models, in order: the first is the recipe's model.

| Column | Type | Meaning |
|---|---|---|
| `recipe_id` | INTEGER | The recipe (ai_model.id). |
| `model` | TEXT | The model, by catalog id. |
| `comment` | TEXT | Why it is listed, as shown. |
| `basis` | TEXT | Not used in this version of Protos. |
| `position` | INTEGER | Its place in the list; the first is the recipe's model. |
| `added_at` | TEXT | When it was added, as UTC text. |

## The ai_rekey table

How each photo, face and person of an imported file was matched to one here.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `import_id` | INTEGER | The import (ai_import.id). | – |
| `kind` | TEXT | photo, face or person. | – |
| `old_key` | TEXT | Its key in the other file. | – |
| `new_key` | TEXT | Its key here; empty when nothing here matches. | – |
| `tier` | TEXT | How it was matched: uuid, cloud, file, facts, looks, position or name. | – |
| `distance` | INTEGER | For a match by looks: how many PDQ bits apart. | 0–256 bits |
| `state` | TEXT | matched, ambiguous, unmatched, accepted or rejected. | – |

## The ai_rotation_clue table

What the Rotated fix's background read found in each photo: the text lines or faces voting for each quarter turn.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `method` | TEXT | What voted: text (the lines read on it) or face. | – |
| `pass` | INTEGER | The reading's version; a photo read by an older one is read again. | – |
| `adjusted_at` | TEXT | photo.adjusted_at when it was read; a photo edited since is read again. | – |
| `long_side_px` | INTEGER | The long side read, in pixels; NULL when it had no image. | px |
| `voters` | INTEGER | How many words or faces voted; 0 for none. | – |
| `vote_upright` | REAL | The votes for leaving it as it is. | – |
| `vote_left` | REAL | The votes for Left. | – |
| `vote_upside_down` | REAL | The votes for Upside Down. | – |
| `vote_right` | REAL | The votes for Right. | – |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |

## The ai_rotation_override table

Turns you gave photos from the Rotated fix: every grid, viewer and model shows the photo turned until Apple Photos edits it.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `quarters` | INTEGER | Quarter turns clockwise from Photos: 1, 2 or 3. |
| `adjusted_at` | TEXT | photo.adjusted_at when it was set, empty for none: an edit in Apple Photos since ends it. |
| `fix` | TEXT | The fix that asked, or rotated.given for a turn you gave. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_run table

Each time a version was trained or run over photos.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `id` | INTEGER | The run's number. | – |
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). | – |
| `kind` | TEXT | train, score, embed or label. | – |
| `status` | TEXT | running, paused, done, failed, interrupted or cancelled. | – |
| `total` | INTEGER | How many photos it had to do; empty while photos are left out. | – |
| `done` | INTEGER | How many it did; empty while photos are left out. | – |
| `failed` | INTEGER | How many failed; empty while photos are left out. | – |
| `started_at` | TEXT | When it started, as UTC text. | – |
| `finished_at` | TEXT | When it finished, as UTC text. | – |
| `seconds` | REAL | How long it ran. | s |
| `error` | TEXT | What went wrong, if it failed. | – |

## The ai_run_speed table

What each run measured about its model's speed.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `run_id` | INTEGER | The run (ai_run.id). | – |
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). | – |
| `model` | TEXT | The model, by catalog id. | – |
| `source` | TEXT | Which pixels it read: previews or originals. | – |
| `pixels` | INTEGER | The long side of what the model saw, in pixels. | px |
| `load_seconds` | REAL | Seconds to load the model. | s |
| `memory_gb` | REAL | The memory it used, in GB. | GB |
| `peak_gb` | REAL | Its peak memory, in GB. | GB |
| `items` | INTEGER | How many photos were timed, warm-up left out. | – |
| `seconds` | REAL | Seconds a photo, the model alone: the median. | s |
| `seconds_low` | REAL | The 10th percentile of seconds a photo. | s |
| `seconds_high` | REAL | The 90th percentile of seconds a photo. | s |
| `tokens` | REAL | Tokens a photo: the median. | – |
| `generation_tps` | REAL | Tokens a second it wrote. | tokens/s |
| `prefill_tps` | REAL | Tokens a second it read from the prompt. | tokens/s |
| `shared` | INTEGER | 1 when another run or a compute task held the Mac at some point. | – |
| `thermal` | INTEGER | The worst thermal state seen: 0 nominal … 3 critical. | 0 to 3 |
| `low_power` | INTEGER | 1 when Low Power Mode was on. | – |
| `on_battery` | INTEGER | 1 when the Mac ran on battery. | – |
| `chip` | TEXT | The Mac's chip. | – |
| `memory_total` | REAL | The Mac's memory, in GB. | GB |
| `os` | TEXT | The macOS version. | – |
| `runtime` | TEXT | The runtime it ran on. | – |
| `samples` | TEXT | The whole timing, as JSON. | – |
| `at` | TEXT | When, as UTC text. | – |
| `factors` | TEXT | What the run asked, as JSON, so runs can be compared factor by factor. | – |

## The ai_score table

A score per photo from each model version, with the model's confidence where it gives one.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `value` | REAL | The score, 0 to 100: step k of a scale of steps is k × 100 ÷ its top; an age is in years. | 0 to 100; years for an age |
| `confidence` | REAL | The model's confidence in the score, 0 to 1; NULL where it gives none, never 0. | 0 to 1 |

## The ai_search table

Every search typed in the Library: what, when, and how many photos its words and its meaning found.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The search's number. |
| `at` | TEXT | When, as UTC text. |
| `query` | TEXT | What was typed. |
| `norm` | TEXT | The same, lower-cased, accents folded and spaces collapsed. |
| `scoped` | INTEGER | 1 when other filters narrowed the Library. |
| `word_hits` | INTEGER | How many photos its words found. |
| `best_hits` | INTEGER | How many photos both its words and its meaning found. |
| `meaning_hits` | INTEGER | How many photos its meaning found; NULL without a Meaning Index. |
| `meaning_version` | INTEGER | The Meaning Index's version that searched. |
| `top_score` | REAL | The best meaning score among its results. |
| `opened` | INTEGER | 1 when a result was opened. |

## The ai_search_doc table

Which run of Make keywords for better search each photo's search keywords come from.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `version_id` | INTEGER | The run whose keywords are indexed. |
| `updated_at` | TEXT | When, as UTC text. |

## The ai_search_fts table

The search keywords' full-text index: each photo's keywords, caption and the words they expand to.

| Column | Meaning |
|---|---|
| `photo_uuid` | The photo this row is about (photo.uuid). |
| `keywords` | The keywords, most important first, separated by ' ; '. |
| `caption` | The one-sentence caption. |
| `expanded` | The synonyms and broader words of the keywords, from Open English WordNet. |

## The ai_search_fts_config table

Part of SQLite's full-text index over ai_search_fts; not for reading directly.

| Column | Meaning |
|---|---|
| `k` | SQLite's own data for the full-text index over ai_search_fts; not for reading. |
| `v` | SQLite's own data for the full-text index over ai_search_fts; not for reading. |

## The ai_search_fts_content table

Part of SQLite's full-text index over ai_search_fts; not for reading directly.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | SQLite's own data for the full-text index over ai_search_fts; not for reading. |
| `c0` | – | SQLite's own data for the full-text index over ai_search_fts; not for reading. |
| `c1` | – | SQLite's own data for the full-text index over ai_search_fts; not for reading. |
| `c2` | – | SQLite's own data for the full-text index over ai_search_fts; not for reading. |
| `c3` | – | SQLite's own data for the full-text index over ai_search_fts; not for reading. |

## The ai_search_fts_data table

Part of SQLite's full-text index over ai_search_fts; not for reading directly.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | SQLite's own data for the full-text index over ai_search_fts; not for reading. |
| `block` | BLOB | SQLite's own data for the full-text index over ai_search_fts; not for reading. |

## The ai_search_fts_docsize table

Part of SQLite's full-text index over ai_search_fts; not for reading directly.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | SQLite's own data for the full-text index over ai_search_fts; not for reading. |
| `sz` | BLOB | SQLite's own data for the full-text index over ai_search_fts; not for reading. |

## The ai_search_fts_idx table

Part of SQLite's full-text index over ai_search_fts; not for reading directly.

| Column | Meaning |
|---|---|
| `segid` | SQLite's own data for the full-text index over ai_search_fts; not for reading. |
| `term` | SQLite's own data for the full-text index over ai_search_fts; not for reading. |
| `pgno` | SQLite's own data for the full-text index over ai_search_fts; not for reading. |

## The ai_search_open table

The results opened from each search.

| Column | Type | Meaning |
|---|---|---|
| `search_id` | INTEGER | The search (ai_search.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `section` | TEXT | The results section it was in: best, text or meaning. |
| `rank` | INTEGER | Its place in that section. |
| `at` | TEXT | When it was opened, as UTC text. |

## The ai_setting table

AI Studio settings: the schema version and what it has learned, such as each model's speed.

| Column | Type | Meaning |
|---|---|---|
| `key` | TEXT | The setting's name. |
| `value` | TEXT | Its value, as text. |

## The ai_shot_decision table

Which shots you kept and which groups you skipped in Similar Shots.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `tier` | TEXT | Always similar: Similar Shots' groups. |
| `role` | TEXT | keep (a shot you kept, or Keep All) or skip. |
| `at` | TEXT | When, as UTC text. |

## The ai_sidebar_run table

The runs in the Library sidebar's AI Albums section, one row each, with the name it shows and how its scores are spread.

| Column | Type | Meaning |
|---|---|---|
| `version_id` | INTEGER | The run (ai_version.id). |
| `model_id` | INTEGER | Its recipe (ai_model.id). |
| `name` | TEXT | The row's name: the recipe's, then "<name> 2", "<name> 3" for later runs; never renumbered. |
| `slot` | INTEGER | Its column in ai_measure, s<slot>; a removed row's slot is used again. NULL for a Classify or Describe run's AI Album, which scores nothing. |
| `position` | REAL | Its place in the section, newest highest. |
| `low` | REAL | The lowest value. |
| `high` | REAL | The highest value. |
| `n` | INTEGER | How many photos have a value; empty while photos are left out. |
| `p10` | REAL | The threshold for the bottom tenth, stepping over ties. |
| `p90` | REAL | The threshold for the top tenth, stepping over ties. |
| `histogram` | TEXT | 24 comma-separated bucket counts from low to high; empty while photos are left out. |
| `added_at` | TEXT | When it was added to the sidebar. |

## The ai_tag_group table

Assign Tags' tag groups, in your order.

| Column | Type | Meaning |
|---|---|---|
| `id` | TEXT | The group's id. |
| `name` | TEXT | Its name as shown. |
| `key` | TEXT | The prefix before ":" its tags share; NULL for plain tags. |
| `position` | INTEGER | Its place in your order. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_tag_ignored table

Photos set aside in a Tool, or skipped in a fix, so they stay out of its list until let back.

| Column | Type | Meaning |
|---|---|---|
| `mode` | TEXT | The Tool, such as locations, or the fix's scope it is set aside in. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_tag_slot table

The slots along each Tool's bar, in order: places and maps, ratings, tags, albums or dates to drop photos on.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `id` | TEXT | The slot's id; a place slot's is its ai_place.id. | – |
| `mode` | TEXT | The Tool it belongs to, such as locations, or a tag group's scope. | – |
| `position` | INTEGER | Its place along the bar; 0 is the leftmost. | – |
| `kind` | TEXT | place, map, rating, tag, pick (an album) or date. | – |
| `name` | TEXT | Its name as shown. | – |
| `symbol` | TEXT | Its SF Symbol. | – |
| `latitude` | REAL | A place's point, or a map's center. | degrees |
| `longitude` | REAL | A place's point, or a map's center. | degrees |
| `span` | REAL | A map's height, in degrees. | degrees |
| `locked` | INTEGER | A map: 1 when it holds its region. | – |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |
| `detail` | TEXT | A date slot's span, such as decade\|1990-01-01\|1999-12-31; on a map, its automatic name while it has one. | – |

## The ai_task_run table

Every Background Task run: what ran, on what, how long, and how it ended.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `id` | INTEGER | The run's number. | – |
| `task` | TEXT | The task, such as a built-in task's key or an AI job's runner. | – |
| `title` | TEXT | Its name as shown. | – |
| `ai_job_id` | INTEGER | For an AI job: the job (ai_job.id). | – |
| `state` | TEXT | done, cancelled or failed. | – |
| `started_at` | TEXT | When it started, as UTC text. | – |
| `finished_at` | TEXT | When it ended, as UTC text. | – |
| `done` | REAL | How much it did, in unit; empty while photos are left out. | – |
| `total` | REAL | How much it had to do, in unit; empty while photos are left out. | – |
| `unit` | TEXT | What done and total count. | – |
| `seconds` | REAL | Time spent running, in seconds. | s |
| `scope` | TEXT | What it ran on, in words. | – |
| `engine` | TEXT | The model, program or service it used. | – |
| `prompt` | TEXT | For a task with a prompt: the prompt as sent. | – |
| `prompt_hash` | TEXT | That prompt's hash. | – |
| `shipped_hash` | TEXT | The hash of the prompt the app ships, so a run says whether it used it. | – |
| `error` | TEXT | Why it failed. | – |
| `locked_row` | TEXT | For an AI run whose photos came from a locked row: that row's id. While the rows are locked, its counts read Locked. | – |

## The ai_temp_album table

The temporary albums opened from Analytics or a search, newest first; past the newest 100, the oldest go.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The temporary album's number. |
| `origin` | TEXT | Where it was opened from: analytics or search. |
| `source` | TEXT | The Analytics card it came from, such as person.unfortunate. |
| `name` | TEXT | Its name as shown, such as Odd Moments · Anna. |
| `definition` | TEXT | Its filter as JSON, keys sorted: one row per filter. |
| `parameters` | TEXT | The card's values, such as its person, as JSON. |
| `photos` | INTEGER | How many photos it held when last opened. |
| `created_at` | TEXT | When the row was created, as UTC text. |
| `opened_at` | TEXT | When it was last opened, as UTC text. |

## The ai_term_alias table

Synonyms you approved: each word read as its canonical one, one level deep.

| Column | Type | Meaning |
|---|---|---|
| `term` | TEXT | The word. |
| `canonical` | TEXT | The word it is read as; never itself a term. |
| `origin` | TEXT | Where it came from: synonyms. |
| `run_id` | INTEGER | The run that suggested it (ai_term_run.id). |
| `similarity` | REAL | How alike the two words are. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_term_link table

Categories: broader words over narrower ones, such as dog over golden retriever.

| Column | Type | Meaning |
|---|---|---|
| `child` | TEXT | The narrower word, such as dog. |
| `parent` | TEXT | The broader word, such as animal. |
| `origin` | TEXT | apple, model or you. |
| `run_id` | INTEGER | The run that suggested it (ai_term_run.id). |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_term_link_rejected table

Links you declined, never suggested again.

| Column | Type | Meaning |
|---|---|---|
| `child` | TEXT | The narrower word. |
| `parent` | TEXT | The broader word. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_term_link_suggestion table

The links each Categories run suggested.

| Column | Type | Meaning |
|---|---|---|
| `run_id` | INTEGER | The run (ai_term_run.id). |
| `child` | TEXT | The narrower word. |
| `parent` | TEXT | The broader word. |
| `origin` | TEXT | apple or model. |
| `support` | REAL | 1 for a link Apple's own words imply; NULL for one the model suggested. |
| `photos` | INTEGER | How many photos have the narrower word. |

## The ai_term_rejected table

Pairs of words you said are not synonyms, never suggested together again.

| Column | Type | Meaning |
|---|---|---|
| `term` | TEXT | One word, the one that sorts first. |
| `other` | TEXT | The other word. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_term_run table

Each Find Synonyms or Categories run over your labels and keywords.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `id` | INTEGER | The run's number. | – |
| `kind` | TEXT | synonyms (Find Synonyms) or hierarchy (Categories). | – |
| `model` | TEXT | The model, by catalog id. | – |
| `revision` | TEXT | The model's revision. | – |
| `method` | TEXT | How it grouped, such as mutual-top10-leader or apple-subsumption. | – |
| `threshold` | REAL | The similarity a pair needed; 0 for Categories. | – |
| `sources` | TEXT | Which words it compared. | – |
| `terms` | INTEGER | How many words it compared. | – |
| `groups` | INTEGER | How many groups, or parent words, it suggested. | – |
| `seconds` | REAL | How long it took, in seconds. | s |
| `created_at` | TEXT | When the row was created, as UTC text. | – |

## The ai_term_suggestion table

The synonym groups each Find Synonyms run suggested.

| Column | Type | Meaning |
|---|---|---|
| `run_id` | INTEGER | The run (ai_term_run.id). |
| `group_no` | INTEGER | The group, by number within the run. |
| `term` | TEXT | A word in the group. |
| `canonical` | TEXT | The word the group would be read as. |
| `similarity` | REAL | How alike the word is to the canonical one. |
| `photos` | INTEGER | How many photos have the word. |

## The ai_text_vector table

Kept text vectors, so each text is embedded once: Find Synonyms' words, Estimated Age's sentences.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `model` | TEXT | The model, by catalog id. | – |
| `revision` | TEXT | The model's revision. | – |
| `purpose` | TEXT | What the vectors are for, such as Estimated Age's sentences. | – |
| `text` | TEXT | The text embedded. | – |
| `dims` | INTEGER | How many numbers the vector holds. | – |
| `vector` | BLOB | The vector, as 32-bit floats. | dims × 4 bytes |
| `created_at` | TEXT | When the row was created, as UTC text. | – |

## The ai_title table

Suggested Title's title for each photo, from its newest run.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `version_id` | INTEGER | The run that wrote it. |
| `title` | TEXT | The title the model suggested; Apple Photos' own title is photo.title. |
| `model` | TEXT | The model that answered. |
| `updated_at` | TEXT | When, as UTC text. |

## The ai_tool_mark table

Which Tool marked a photo for deletion (Cull or Similar Shots), and when.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `mode` | TEXT | The Tool that marked it: cull or similarShots. |
| `at` | TEXT | When, as UTC text: the same as the photo's ai_rating row. |

## The ai_training_face table

Not used in this version of Protos.

| Column | Type | Meaning |
|---|---|---|
| `album_id` | INTEGER | The training album (ai_album.id). |
| `face_id` | INTEGER | The face (face.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `added_at` | TEXT | When it was added, as UTC text. |

## The ai_training_face_no table

Not used in this version of Protos.

| Column | Type | Meaning |
|---|---|---|
| `recipe_key` | TEXT | The recipe (ai_model.key). |
| `field` | TEXT | The field, as on ai_album; empty for a Classify recipe. |
| `answer` | TEXT | The answer, as on ai_album; empty for None of These. |
| `negative` | INTEGER | 1 for None of These. |
| `face_id` | INTEGER | The face you said No to (face.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `at` | TEXT | When, as UTC text. |

## The ai_training_no table

Not used in this version of Protos.

| Column | Type | Meaning |
|---|---|---|
| `recipe_key` | TEXT | The recipe (ai_model.key). |
| `field` | TEXT | The field, as on ai_album; empty for a Classify recipe. |
| `answer` | TEXT | The answer, as on ai_album; empty for None of These. |
| `negative` | INTEGER | 1 for None of These. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `at` | TEXT | When you said No, as UTC text. |

## The ai_travel_verdict table

Your answers in Wrong Location: what is wrong with each photo, or that it is fine.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `box` | TEXT | What you said is wrong: time, location or person; fine when nothing is. | – |
| `created` | TEXT | The photo's date when you answered. | – |
| `latitude` | REAL | Its latitude when you answered. | degrees |
| `longitude` | REAL | Its longitude when you answered. | degrees |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |

## The ai_turn_vector table

Rotation Check's vectors of each photo at each quarter turn.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `turn` | INTEGER | Quarter turns anticlockwise, 0 to 3; 0 only without Base's upright vector. | – |
| `dims` | INTEGER | How many numbers the vector holds. | – |
| `vector` | BLOB | The vector, as 16-bit floats. | dims × 2 bytes |

## The ai_usage table

Your own use of the app, per day: commands run, pages, photos and sets opened, and time spent. It stays on this Mac.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `day` | TEXT | The local day, YYYY-MM-DD. | – |
| `kind` | TEXT | command, page, photo or set. | – |
| `key` | TEXT | What was used: an action's id, a page, a photo's uuid, or a set such as album:12, tool:faces or fix:place.suggested. | – |
| `label` | TEXT | What it was called when last used; NULL for a photo. | – |
| `uses` | INTEGER | How many times that day. | – |
| `first_at` | TEXT | The first use that day, as ISO 8601 text. | – |
| `last_at` | TEXT | The last use that day, as ISO 8601 text. | – |
| `seconds` | REAL | Time on the page or in the set while the app was in front and in use. | s |

## The ai_user_table table

The tables you pasted or brought in, ai_table_<name>, and how their rows found photos.

| Column | Type | Meaning |
|---|---|---|
| `name` | TEXT | The table's name: ai_table_<name>. |
| `title` | TEXT | Its name as you typed it. |
| `matched_by` | TEXT | How its rows found their photos: uuid, filename or none; NULL while photos are left out. |
| `key_column` | TEXT | The pasted column that matched; NULL while photos are left out. |
| `source` | TEXT | clipboard, or the file's name. |
| `rows` | INTEGER | How many rows were pasted. |
| `matched` | INTEGER | How many rows found a photo; NULL while photos are left out. |
| `created` | TEXT | When it was made, as UTC text. |

## The ai_user_tag table

Tags you gave by hand in Assign Tags: any words, many a photo.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `tag` | TEXT | The tag, as you typed it. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |
| `written_at` | TEXT | When Write Changes wrote it to Apple Photos as a keyword; Apple Photos' keywords hold it since. NULL until then. |

## The ai_user_weight table

Weights learned from your answers in this library by Update Suggestions and Best Guess: per user, never shipped.

| Column | Type | Meaning |
|---|---|---|
| `domain` | TEXT | What they calibrate: place, or one Data Quality fix as dq.fix:<id>. |
| `key` | TEXT | slope, bias, or cell:<id> for one area's bias. |
| `weight` | REAL | The learned value. |

## The ai_vector table

A vector per photo from each embedding model version.

| Column | Type | Meaning |
|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `dims` | INTEGER | The vector's length. |
| `vector` | BLOB | The vector, as raw bytes. |

## The ai_verdict table

Your verdict on each run's answer to each photo: right or wrong, and for classify the right class.

| Column | Type | Meaning |
|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `approved` | INTEGER | 1 when the run's answer is right, 0 when it is wrong. |
| `class` | TEXT | For a classify run: the photo's class, when you said it. |
| `at` | TEXT | When you gave it, as UTC text. |
| `step` | INTEGER | A score run's answer as a step of its scale; NULL for a plain verdict. |

## The ai_version table

Each version of a model. Every result hangs off a version, so nothing is ever overwritten.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The version's number across all models. |
| `model_id` | INTEGER | The model this row belongs to (ai_model.id). |
| `number` | INTEGER | 1, 2, 3… within its model. |
| `status` | TEXT | training, running, done, interrupted, failed or pruned. |
| `depends_on` | INTEGER | The embedding version a trained model was trained on. |
| `params` | TEXT | How it was made, as JSON: runner, source, prompt, classes. |
| `metrics` | TEXT | How well it did, as JSON. |
| `weights` | BLOB | A trained model's weights, if any. |
| `pinned` | INTEGER | 1 if pinned. |
| `note` | TEXT | A note on the version. |
| `created_at` | TEXT | When the row was created, as UTC text. |
| `finished_at` | TEXT | When it finished, as UTC text. |
| `run_name` | TEXT | The run's name, if you gave it one. |

## The ai_white_balance table

Each photo's white balance from its grid thumbnail: Temperature (cool to warm) and Tint (green to magenta). The Library's White Balance row reads it.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo. | – |
| `reader_version` | INTEGER | The version of the measuring that read it; an older one is read again. | – |
| `adjusted_at` | TEXT | When the photo was last edited in Apple Photos as of the reading; a later edit reads it again. | – |
| `temperature` | REAL | How far its near-gray areas lean from neutral, cool to warm: minus is cooler, plus warmer, 0 neutral. Empty when it has no thumbnail. | Lab b*, signed |
| `tint` | REAL | The same from green to magenta: minus is greener, plus more magenta, 0 neutral. | Lab a*, signed |
| `off_neutral` | REAL | The distance from neutral on both scales together. | Lab units |
| `neutral` | INTEGER | 1 when a near-gray area was found; 0 when there was none, so the values are the scene's own color. | – |
| `chroma_p95` | REAL | How colorful its most colorful twentieth is: near 0 for a black-and-white picture. | – |
| `hue_focus` | REAL | How much its colored parts share one hue, 0…1: near 1 for a toned black-and-white picture. | 0 to 1 |
