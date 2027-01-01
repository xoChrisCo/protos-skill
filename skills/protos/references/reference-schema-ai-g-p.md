# Database Schema: ai_g to ai_p

> The ai_g to ai_p tables and columns of Protos's library.db.

Applies to Protos 1.0.

This page lists the Protos database's `ai_*` tables whose names start with `ai_g` to `ai_p`, with each column's type and meaning. These tables hold what Protos computes and what you add. The other tables are on the [Database Schema](reference-schema.md) page.

## The ai_gem table

Your answers in Forgotten Gems: added to favorites, or ignored and never listed again; no row means no answer.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `state` | TEXT | gem (you made it a favorite in Forgotten Gems) or ignored (never listed there again). |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_idle_run table

Run When Idle: per recipe, how much of its Recommended Library Filter is left to read and whether it is held.

| Column | Type | Meaning |
|---|---|---|
| `recipe_key` | TEXT | The recipe (ai_model.key) that runs when the Mac is idle. |
| `unread` | INTEGER | Photos or faces in its Recommended Library Filter no version of it has answered, at the last count; empty while photos are left out. |
| `total` | INTEGER | Photos or faces in that filter at the last count; empty while photos are left out. |
| `counted_at` | TEXT | When it was counted; a count older than the last update is counted again. |
| `filter` | TEXT | The filter it was counted in. |
| `job_id` | INTEGER | The task running now (ai_job.id); NULL for none or a pass. |
| `held` | TEXT | stopped when you stopped it: it waits until you next open the app; stuck when a run left the count unchanged: it waits until the count changes. |
| `caught_up_at` | TEXT | When nothing was left to read in that filter. |

## The ai_import table

Each Import Protos Data: the file, what it did, and whether it was undone.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The import's number. |
| `source_path` | TEXT | The file it imported from. |
| `source_library` | TEXT | The Apple Photos library the other file was made from. |
| `source_built_at` | TEXT | When the other file was built. |
| `same_library` | INTEGER | 1 when the other file came from this same Apple Photos library. |
| `state` | TEXT | done or undone. |
| `counts` | TEXT | What it did, as JSON: per match tier, waiting, missing, and rows per table. |
| `started_at` | TEXT | When it started, as UTC text. |
| `finished_at` | TEXT | When it ended, as UTC text. |
| `use_imported` | INTEGER | 1 when the imported value won where both had one; a later match by hand follows it. |
| `parent_id` | INTEGER | For a match by hand: the import it finishes (ai_import.id). |

## The ai_import_held table

Rows from the other file held for photos still waiting to be matched.

| Column | Type | Meaning |
|---|---|---|
| `import_id` | INTEGER | The import (ai_import.id). |
| `old_uuid` | TEXT | The waiting photo's uuid in the other file. |
| `tbl` | TEXT | The table the row goes in. |
| `row` | TEXT | The row, as JSON, with ids of ours already mapped. |

## The ai_import_pending table

Photos an import could not match for sure, waiting in Match Imported Photos without needing the other file again.

| Column | Type | Meaning |
|---|---|---|
| `import_id` | INTEGER | The import (ai_import.id). |
| `old_uuid` | TEXT | The photo's uuid in the other file. |
| `facts` | TEXT | The photo as the other file had it, as JSON. |
| `pdq` | BLOB | Its PDQ fingerprint from the other file. |
| `reason` | TEXT | several when more than one photo here fits; looks when only how it looks matched. |
| `state` | TEXT | open, matched, none or skipped. |

## The ai_import_row table

Every row an import wrote, so it can be undone.

| Column | Type | Meaning |
|---|---|---|
| `import_id` | INTEGER | The import (ai_import.id). |
| `tbl` | TEXT | The table it wrote. |
| `pk` | TEXT | The row's key columns, as JSON. |
| `op` | TEXT | insert or replace. |
| `before` | TEXT | For a replace: the row it replaced, as JSON. |

## The ai_input table

Which pixels each result came from: one row per photo a version has processed, which is also how a photo counts as done.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `source` | TEXT | previews or originals. | – |
| `width` | INTEGER | The width of the image the model saw, in pixels. | px |
| `height` | INTEGER | The height of the image the model saw, in pixels. | px |
| `at` | TEXT | When, as UTC text. | – |
| `ms` | REAL | How long the photo took, in milliseconds. | ms |
| `confidence` | REAL | The model's confidence for the photo, where it gives one. | – |
| `from_version` | INTEGER | For an answer copied from an earlier run rather than read again: that run (ai_version.id). | – |

## The ai_input_companion table

The companion photos each photo was asked with, in the order the prompt numbered them, from a recipe's companion query.

| Column | Type | Meaning |
|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `position` | INTEGER | The companion's number in the prompt: 2, 3 and so on; the photo itself is 1. |
| `companion_uuid` | TEXT | The companion photo. |
| `role` | TEXT | What the query called it, such as before or after; empty when it gave none. |
| `sent_image` | INTEGER | 1 when its pixels were sent. |
| `sent_metadata` | INTEGER | 1 when its metadata was sent. |

## The ai_job table

The job queue: every model run over a set of photos, queued, running or finished.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `id` | INTEGER | The job's number. | – |
| `runner` | TEXT | The model it runs, such as qwen3-vl-4b-4bit. | – |
| `model_id` | INTEGER | The model this row belongs to (ai_model.id). | – |
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). | – |
| `run_id` | INTEGER | Its run (ai_run.id), once started. | – |
| `position` | REAL | Its place in the queue. | – |
| `scope` | TEXT | What it covers: all, result or photo. | – |
| `scope_label` | TEXT | That scope as shown. | – |
| `source` | TEXT | The pixels it reads: previews or originals. | – |
| `state` | TEXT | queued, running, paused, interrupted, failed, done or cancelled; awaiting or awaiting_held while its model is still to download. | – |
| `cursor` | INTEGER | The position of the last photo it committed; empty while photos are left out. | – |
| `batch` | INTEGER | How many photos it takes at a time. | – |
| `total` | INTEGER | How many photos it had left to do when queued; empty while photos are left out. | – |
| `done` | INTEGER | How many it did; empty while photos are left out. | – |
| `skipped` | INTEGER | How many it skipped; empty while photos are left out. | – |
| `failed` | INTEGER | How many failed; empty while photos are left out. | – |
| `flagged` | INTEGER | How many it flagged; empty while photos are left out. | – |
| `seconds` | REAL | Time spent running. | s |
| `runtime` | TEXT | What its last stretch ran on: the versions of the packages that can change an answer. A resume refuses when one of them has changed. | – |
| `weights` | TEXT | The model file it started with (size and date), kept as a record. | – |
| `error` | TEXT | What went wrong, if it failed. | – |
| `created_at` | TEXT | When the row was created, as UTC text. | – |
| `started_at` | TEXT | When it started, as UTC text. | – |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |
| `finished_at` | TEXT | When it finished, as UTC text. | – |
| `model_version` | TEXT | The model's version it started with (a pinned commit or file hash); a resume refuses if it has changed. | – |

## The ai_job_error table

Photos a job could not use: skipped (no preview, gone from the library), refused (a face its crop can never frame) or failed.

| Column | Type | Meaning |
|---|---|---|
| `job_id` | INTEGER | The job this row belongs to (ai_job.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `kind` | TEXT | skipped, refused or failed. |
| `error` | TEXT | What went wrong. |
| `at` | TEXT | When, as UTC text. |

## The ai_job_item table

The photos each job was given, in order, frozen when it was queued.

| Column | Type | Meaning |
|---|---|---|
| `job_id` | INTEGER | The job this row belongs to (ai_job.id). |
| `position` | INTEGER | Its place in the job's list. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |

## The ai_label table

Text per photo from each model version: descriptions, labels and OCR text.

| Column | Type | Meaning |
|---|---|---|
| `rowid` | INTEGER | The row's own number, in the order written: an answer's lines read in this order. |
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `kind` | TEXT | caption, label, landmark or ocr, or a recipe field's key such as markdown (Read Text). |
| `text` | TEXT | The text. |
| `confidence` | REAL | The model's confidence, where it gives one. |
| `from_version` | INTEGER | For an answer copied from an earlier run rather than read again: that run (ai_version.id). |

## The ai_label_mapped table

Older free-text answers mapped to a field's fixed list, such as Style's style; the original text stays in ai_label.

| Column | Type | Meaning |
|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `kind` | TEXT | The recipe field, such as style (Style). |
| `text` | TEXT | The list entry the answer maps to. |
| `source` | TEXT | The answer as written (ai_label.text); the mapping counts only while the answer still reads this. |
| `similarity` | REAL | How close the answer is to the entry, 0 to 1; 1 when an answer names the entry. |
| `margin` | REAL | How far the entry leads the next nearest; small means unsure. |
| `model` | TEXT | The text model that mapped it, or name when the answer names the entry. |
| `revision` | TEXT | That model's revision. |
| `mapped_at` | TEXT | When it was mapped, as UTC text. |

## The ai_location table

Locations you gave photos in No Location, one row per photo.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `latitude` | REAL | The location you gave, in degrees. | degrees |
| `longitude` | REAL | The location you gave, in degrees. | degrees |
| `slot_id` | TEXT | The place it came from (ai_tag_slot.id); NULL when dropped on a map. | – |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |
| `written_at` | TEXT | When Write Changes wrote it to Apple Photos, which holds it since; NULL until then. | – |

## The ai_location_history_import table

Each location history import (File ▸ Import…): the file, its format, the time it covered and how many rows it added.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `id` | INTEGER | The import's number. | – |
| `file_name` | TEXT | The file's name. | – |
| `formats` | TEXT | What it held: timeline, records or semantic, comma-separated. | – |
| `file_bytes` | INTEGER | The file's size, in bytes. | bytes |
| `first_t` | INTEGER | The first instant it covered, in Unix seconds (UTC). | Unix s |
| `last_t` | INTEGER | The last instant it covered, in Unix seconds (UTC). | Unix s |
| `points_added` | INTEGER | How many points it added. | – |
| `visits_added` | INTEGER | How many visits it added. | – |
| `skipped` | INTEGER | How many points and visits an earlier import already held. | – |
| `imported_at` | TEXT | When it was imported, as UTC text. | – |

## The ai_location_history_match table

Each photo without GPS matched to where your phone was when it was taken: the place, the kind of match (visit, still, moving, near) and a probability. Made again after each import and update.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `kind` | TEXT | visit, still, moving or near. | – |
| `latitude` | REAL | Where your phone was, in degrees. | degrees |
| `longitude` | REAL | Where your phone was, in degrees. | degrees |
| `probability` | REAL | How likely the match is right, 0 to 1. | 0 to 1 |
| `gap_seconds` | INTEGER | Seconds between the points either side of the photo; for near, to the one point. | s |
| `side` | TEXT | For near: before or after the photo. | – |
| `from_t` | INTEGER | For a visit: when the stay began, in Unix seconds. | Unix s |
| `to_t` | INTEGER | For a visit: when it ended, in Unix seconds. | Unix s |
| `place_name` | TEXT | The place's name, when the file gives one. | – |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |

## The ai_location_history_point table

Where your phone was, from an imported Google Maps Timeline or Takeout file: one row per instant and place, in E7 degrees (divide by 10,000,000).

| Column | Type | Meaning | Range |
|---|---|---|---|
| `t` | INTEGER | When, in Unix seconds (UTC). | Unix s |
| `lat_e7` | INTEGER | Latitude × 10,000,000. | – |
| `lon_e7` | INTEGER | Longitude × 10,000,000. | – |
| `accuracy_m` | INTEGER | How far off the phone said it could be, in meters. | – |
| `kind` | TEXT | raw (a reading), path (a point on a route) or activity (the start or end of a move). | – |
| `device` | TEXT | The phone it came from, when the file says. | – |
| `import_id` | INTEGER | The import that first brought it (ai_location_history_import). | – |

## The ai_location_history_visit table

Stays at a place from an imported Google Maps Timeline or Takeout file: when it began and ended, and the place, in E7 degrees.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `start_t` | INTEGER | When the stay began, in Unix seconds (UTC). | Unix s |
| `end_t` | INTEGER | When it ended. | Unix s |
| `lat_e7` | INTEGER | Latitude × 10,000,000. | – |
| `lon_e7` | INTEGER | Longitude × 10,000,000. | – |
| `place_id` | TEXT | Google's id for the place. | – |
| `place_name` | TEXT | The place's name, when the file gives one. | – |
| `semantic_type` | TEXT | Google's kind of place: HOME, WORK and so on. | – |
| `probability` | REAL | How sure Google was of the place, 0 to 1. | – |
| `import_id` | INTEGER | The import that first brought it (ai_location_history_import). | – |

## The ai_mark_score table

What AI Image's model gave a photo whose file's AI mark now scores it 9, kept to give back if you answer it or the mark goes.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `version_id` | INTEGER | The AI Image run, an ai_version id. | – |
| `photo_uuid` | TEXT | The photo whose file carries an AI mark. | – |
| `value` | REAL | The model's own score, 0 to 1; NULL when it said Not Applicable. | 0 to 100 |
| `confidence` | REAL | The model's confidence, or its Not Applicable share. | – |
| `na` | INTEGER | 1 when the model said Not Applicable. | – |

## The ai_measure table

Scores the Library uses like Apple's measures, a column added for each: each AI Album's active run as m<model id>, each run in the sidebar's AI Albums section as s<slot> (s1, s2 and on, as slots are used), so its columns differ from library to library. Made from ai_score.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo (photo.uuid). |

## The ai_measure_stats table

How each score model's active version is spread over the library, as measure_stats is for Apple's measures.

| Column | Type | Meaning |
|---|---|---|
| `model_id` | INTEGER | The model this row belongs to (ai_model.id). |
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). |
| `low` | REAL | The lowest value. |
| `high` | REAL | The highest value. |
| `n` | INTEGER | How many photos have a value; empty while photos are left out. |
| `p10` | REAL | The threshold for the bottom tenth, stepping over ties. |
| `p90` | REAL | The threshold for the top tenth, stepping over ties. |
| `histogram` | TEXT | 24 comma-separated bucket counts from low to high; empty while photos are left out. |

## The ai_media_info table

What Media Info read from each video's file, and each Live Photo's paired video: codecs, size, HDR, sound, and the container's own date and place.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `reader_version` | INTEGER | Media Info's version that read it. | – |
| `source` | INTEGER | 1 a video, 2 a Live Photo's paired video. | – |
| `status` | TEXT | ok, no_file (the original is only in iCloud) or failed. | – |
| `error` | TEXT | Why it failed. | – |
| `format` | TEXT | ffprobe's format name, such as mov,mp4,m4a,3gp,3g2,mj2. | – |
| `brand` | TEXT | The container's major brand, such as qt or mp42. | – |
| `duration` | REAL | Its length, in seconds. | s |
| `size` | INTEGER | The file's size, in bytes. | bytes |
| `bit_rate` | INTEGER | Bits a second, the whole file. | bits/s |
| `video_codec` | TEXT | Such as hevc, h264 or prores. | – |
| `video_profile` | TEXT | Such as Main 10 or High. | – |
| `width` | INTEGER | The width as stored, in pixels; rotation turns it. | px |
| `height` | INTEGER | The height as stored, in pixels. | px |
| `rotation` | INTEGER | Degrees, from the display matrix. | degrees |
| `frame_rate` | REAL | The average frames a second. | frames/s |
| `video_bit_rate` | INTEGER | Bits a second, the video alone. | bits/s |
| `pixel_format` | TEXT | Such as yuv420p10le. | – |
| `bit_depth` | INTEGER | Bits a color channel. | bits |
| `color_primaries` | TEXT | Such as bt2020. | – |
| `color_transfer` | TEXT | Such as arib-std-b67 (HLG) or smpte2084 (PQ). | – |
| `color_space` | TEXT | The video's color matrix, as ffprobe names it. | – |
| `hdr` | TEXT | Dolby Vision, HLG or HDR10; NULL for SDR. | – |
| `video_tracks` | INTEGER | How many video tracks it has. | – |
| `audio_codec` | TEXT | The sound's codec; NULL for no sound. | – |
| `audio_channels` | INTEGER | How many sound channels. | – |
| `audio_sample_rate` | INTEGER | Sound samples a second. | Hz |
| `audio_tracks` | INTEGER | How many sound tracks it has. | – |
| `created` | TEXT | The container's own creation time. | – |
| `latitude` | REAL | The container's own location, in degrees. | degrees |
| `longitude` | REAL | The container's own location, in degrees. | degrees |
| `altitude` | REAL | The container's own altitude, in meters. | m |
| `make` | TEXT | The device maker the container names. | – |
| `model` | TEXT | The device model the container names. | – |
| `software` | TEXT | The software the container names. | – |
| `tags` | TEXT | Every container tag, as JSON. | – |
| `streams` | TEXT | A summary of each stream, as JSON. | – |
| `at` | TEXT | When it was read, as UTC text. | – |

## The ai_model table

One row per model or recipe in AI Studio. A recipe the app no longer ships has kind retired: its runs and answers stay, and AI Studio no longer lists it.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The model's number. |
| `key` | TEXT | Its key, such as skiing, facenet or default.explicit. |
| `label` | TEXT | Its name as shown. |
| `kind` | TEXT | concept, face, nsfw, vlm or embed. |
| `runtime` | TEXT | What runs it: swift or python. |
| `backbone` | TEXT | What it builds on: sceneprint, or vector:<model key> for another model's vectors (an AI Album on SigLIP 2 embeddings: vector:meaning-siglip2-base-256). |
| `output` | TEXT | What it produces: score, label, vector or face. |
| `higher_is_better` | INTEGER | 1 if a higher score is better. |
| `config` | TEXT | Its settings, as JSON. |
| `active_version_id` | INTEGER | The version you chose to use (ai_version.id); NULL for none. |
| `created_at` | TEXT | When the row was created, as UTC text. |

## The ai_model_fit table

Whether each model loaded on this Mac when last tried.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `model` | TEXT | The model, by catalog id. | – |
| `fits` | INTEGER | 1 when it loaded. | – |
| `needed` | REAL | The memory it needs, in GB. | GB |
| `memory` | REAL | The Mac's memory, in GB. | GB |
| `budget` | REAL | The memory models may use, in GB. | GB |
| `chip` | TEXT | The Mac's chip. | – |
| `at` | TEXT | When it was tried, as UTC text. | – |

## The ai_not_applicable table

Photos you marked Not Applicable in a Tool, per attribute, such as a scan that has no place.

| Column | Type | Meaning |
|---|---|---|
| `attribute` | TEXT | What does not apply, such as location. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_person table

People you made in Name Faces that Apple Photos doesn't have.

| Column | Type | Meaning |
|---|---|---|
| `uuid` | TEXT | The person's id; a face names them as person:<uuid> (ai_face_name.person_key). |
| `name` | TEXT | Their name. |
| `created_at` | TEXT | When the row was created, as UTC text. |

## The ai_person_life table

When each person was born and died, as you entered them: a photo of them dated outside that span is suspect.

| Column | Type | Meaning |
|---|---|---|
| `person_uuid` | TEXT | The person (person.uuid). |
| `name` | TEXT | Their name when you dated them, for reading the table. |
| `born` | TEXT | When they were born: 2010, 2010-01 or 2010-01-01; NULL when unknown. |
| `died` | TEXT | When they died, written as born is; NULL when unknown. |
| `born_from` | TEXT | The first day born allows, YYYY-MM-DD. |
| `died_before` | TEXT | The day after the last one died allows, YYYY-MM-DD. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_person_name table

The names you give people in Settings ▸ People, shown everywhere in place of Apple Photos'.

| Column | Type | Meaning |
|---|---|---|
| `person_uuid` | TEXT | The person (person.uuid). |
| `name` | TEXT | The name you gave them, shown in place of Apple Photos'. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_photo_read table

The edit of each photo that the hash, the embeddings and Sensitive Photos last read: an edit in Apple Photos since then reads the photo again.

| Column | Type | Meaning |
|---|---|---|
| `reader` | TEXT | Which reader: hash, an embedding size, sensitive or matches. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `adjusted_at` | TEXT | The photo's edit time in Apple Photos when the reader read it. |

## The ai_photos_album_edit table

Renames and moves on their way to Apple Photos; the next update settles any a stopped write left here.

| Column | Type | Meaning |
|---|---|---|
| `album_id` | INTEGER | The album or folder here (ai_album.id). |
| `kind` | TEXT | rename or move. |
| `run_id` | INTEGER | The write that sent it (ai_photos_write_run.id). |
| `album_uuid` | TEXT | The album in Apple Photos it was sent to (album.uuid). |
| `sent` | TEXT | The name sent, or the folder here it was moved into (ai_album.id); empty for the top level. |
| `was` | TEXT | What Apple Photos had then, in the same form. |
| `at` | TEXT | When it was sent. |

## The ai_photos_album_send table

Album changes on their way to Apple Photos; the next write settles any a stopped one left here.

| Column | Type | Meaning |
|---|---|---|
| `run_id` | INTEGER | The write sending it (ai_photos_write_run.id). |
| `album_id` | INTEGER | The album here (ai_album.id). |
| `album_uuid` | TEXT | The album in Apple Photos it was sent to (album.uuid). |
| `photo_uuid` | TEXT | The photo added or removed (photo.uuid). |
| `op` | TEXT | add or remove. |

## The ai_photos_change table

Changes waiting to be written to Apple Photos: one row per photo, kind and keyword, with Apple Photos' value when staged. Album changes wait in ai_album_change.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The change's number. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `kind` | TEXT | What it sets: favorite, hidden, keyword, delete, date, location, title, caption or rotate. |
| `key` | TEXT | The keyword, for a keyword change; empty otherwise. |
| `value` | TEXT | The value to write: 1 or 0 for favorite, hidden, keyword and delete, the date as in photo.created, latitude,longitude, the text, or a rotation's clockwise turn in degrees (90, 180 or 270), @ and the photo's adjusted_at when staged. |
| `before` | TEXT | Apple Photos' value when the change was staged, in the same form. |
| `source` | TEXT | Where it came from: user, marks, dedup, merge, undo or script. |
| `state` | TEXT | pending, excluded (left out), applying (being written), failed, parked (collected in an album in Apple Photos) or dismissed (taken out of it there). |
| `run_id` | INTEGER | The write that last tried it (ai_photos_write_run.id). |
| `error` | TEXT | Why that write failed. |
| `staged_at` | TEXT | When it was staged, as UTC text. |
| `route` | TEXT | photos or album for this change alone; empty to follow its kind's choice in Write Changes. |
| `dismissed_at` | TEXT | When an update found it taken out of its album in Apple Photos, as UTC text. |
| `sent` | TEXT | The value on its way to Apple Photos and not recorded yet, JSON-quoted; for a rotation, the mark its edit carries there, kept with the line; else empty. |

## The ai_photos_parked table

Photos collected in one of the albums of changes to make in Apple Photos (Photos to Rotate Left, Photos to Hide…), instead of changed: which album, and when.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo (photo.uuid). |
| `kind` | TEXT | rotate, hidden or delete. |
| `role` | TEXT | The album it was collected in: todo:rotate:90, todo:rotate:180, todo:rotate:270, todo:hidden:1 or todo:delete:1. |
| `run_id` | INTEGER | The write that collected it (ai_photos_write_run.id). |
| `parked_at` | TEXT | When it was collected, as UTC text. |
| `adjusted_at` | TEXT | The photo's edit time then: a later edit that turned it counts as the rotation done. |
| `wide` | INTEGER | 1 when the photo was wider than tall then, 0 taller, empty square: a quarter turn swaps it. |

## The ai_photos_seen table

What Apple Photos last showed for each photo (its place, date and so on), to find the edits you make in Apple Photos.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `domain` | TEXT | Which value: place, date and so on. |
| `value` | TEXT | What Apple Photos showed, as JSON. |
| `seen_at` | TEXT | When it was read, as UTC text. |

## The ai_photos_sync table

Each library update that read those albums: how many collected changes it found done in Apple Photos, and how many it dismissed.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The update's number. |
| `built_at` | TEXT | The snapshot it read. |
| `read_at` | TEXT | When it read the albums, as UTC text. |
| `cleared` | INTEGER | Collected changes it found done in Apple Photos. |
| `dismissed` | INTEGER | Collected changes it found taken out of their album. |
| `needs_look` | INTEGER | Not used in this version. |

## The ai_photos_sync_entry table

The photos one update settled, and what it found: deleted, hidden, edited, dismissed or album_gone.

| Column | Type | Meaning |
|---|---|---|
| `sync_id` | INTEGER | The update (ai_photos_sync.id). |
| `photo_uuid` | TEXT | The photo (photo.uuid). |
| `kind` | TEXT | rotate, hidden or delete. |
| `role` | TEXT | Its album's role. |
| `outcome` | TEXT | deleted, hidden, edited, dismissed or album_gone. |

## The ai_photos_write table

Every change Write Changes sent to Photos: what it set, how, and whether it worked.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The write's number. |
| `run_id` | INTEGER | The run it belongs to (ai_photos_write_run.id); 0 for a rotation from a data copy that may already be in Apple Photos. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `album_id` | INTEGER | The album, for an album change (ai_album.id). |
| `kind` | TEXT | What it set: a kind of ai_photos_change, album_add or album_remove. |
| `key` | TEXT | The keyword, for a keyword change; empty otherwise. |
| `before` | TEXT | Apple Photos' value before the write. |
| `after` | TEXT | The value written. |
| `via` | TEXT | How: photokit, or applescript for keywords, titles and captions. |
| `result` | TEXT | done, failed, or skipped when Apple Photos already had the value. |
| `error` | TEXT | Why it failed. |
| `at` | TEXT | When it was written, as UTC text. |
| `before_altitude` | REAL | For a changed place, the altitude of the place before, in meters; empty when it had none. |

## The ai_photos_write_run table

Each time Write Changes ran: when, and how many changes it wrote, skipped or failed.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The run's number. |
| `state` | TEXT | running, finished, or stopped when canceled or cut short. |
| `staged` | INTEGER | How many changes it set out to write. |
| `done` | INTEGER | How many it wrote. |
| `failed` | INTEGER | How many failed. |
| `skipped` | INTEGER | How many Apple Photos already had, or that could not apply. |
| `started_at` | TEXT | When it started, as UTC text. |
| `finished_at` | TEXT | When it ended, as UTC text. |

## The ai_pixel_digest table

What Compare Duplicate Pixels found in each copy's original: a digest of the file and one of its pixels, or why there is none.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `reader_version` | INTEGER | Compare Duplicate Pixels' version that read it. | – |
| `decoder` | TEXT | The macOS build that decoded the picture: only pixels decoded by the same build are compared. | – |
| `status` | TEXT | ok, no_file (the original isn't on this Mac), failed or not_comparable. | – |
| `reason` | TEXT | Why it can't be compared: video, live, live_off, raw, edited, size, changed, cut_off, unreadable or large. With ok, why only the whole file can be: kind, several, extra, depth, samples, profile or video. | – |
| `file_name` | TEXT | The original's name in the library when it was read. | – |
| `file_bytes` | INTEGER | The original's size when it was read, in bytes. | bytes |
| `file_number` | INTEGER | The original's number on the disk, its inode. | – |
| `file_modified_ns` | INTEGER | When the original's bytes last changed, in nanoseconds since 1970. | Unix ns |
| `file_changed_ns` | INTEGER | When anything about the original last changed, in nanoseconds since 1970. | Unix ns |
| `file_sha256` | BLOB | SHA-256 of the whole file. | 32 bytes |
| `pixel_sha256` | BLOB | SHA-256 of the picture: its size, orientation, color profile, depth and every pixel. NULL when it holds more than one plain picture. | 32 bytes |
| `video_bytes` | INTEGER | The size of a Live Photo's video when it was read, in bytes. | bytes |
| `video_number` | INTEGER | The video's number on the disk, its inode. | – |
| `video_modified_ns` | INTEGER | When the video's bytes last changed, in nanoseconds since 1970. | Unix ns |
| `video_changed_ns` | INTEGER | When anything about the video last changed, in nanoseconds since 1970. | Unix ns |
| `video_sha256` | BLOB | SHA-256 of a Live Photo's whole video file; NULL while none was read. | 32 bytes |
| `at` | TEXT | When it was read. | – |

## The ai_place table

My Places: the places you named, each with its pin; their spots are in ai_place_spot.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `id` | TEXT | The place's id: the place slot that shows it (ai_tag_slot.id). | – |
| `name` | TEXT | Its name as shown. | – |
| `symbol` | TEXT | Its SF Symbol. | – |
| `latitude` | REAL | Its pin, in degrees. | degrees |
| `longitude` | REAL | Its pin, in degrees. | degrees |
| `detail` | TEXT | The detail of the slot it came from (ai_tag_slot.detail). | – |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |
| `origin` | TEXT | you, or lookup for a place Apple Maps named for a suggestion. | – |
| `address` | TEXT | Apple Maps' address for it; NULL on a lookup row when nothing was found there. | – |
| `looked_up_at` | TEXT | When Apple Maps was asked, as UTC text. | – |

## The ai_place_guess table

Place Guess's answer for each photo without a place, from its newest run: the place its ranker found likeliest and why, or, from older runs, the place copied from the photo the vision model matched.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). | – |
| `answer` | TEXT | place: the ranker found one; no_place: a document, screen or art with no place to find. Older runs: before, after or both, the neighbor it was taken with; elsewhere or not_applicable when none. | – |
| `probability` | REAL | How likely the place is within 1 km; suggested from 0.9. Older runs: the model's probability for its answer. | – |
| `latitude` | REAL | The ranker's place; older runs: copied from the matched photo, between the two by time for both; empty when none. | – |
| `longitude` | REAL | As latitude. | – |
| `before_uuid` | TEXT | The photo with a place taken just before it, as the companion query found it. | – |
| `after_uuid` | TEXT | The photo with a place taken just after it. | – |
| `gap_seconds` | INTEGER | Seconds to the matched photo; the nearer one for both. | – |
| `model` | TEXT | The model that answered, or the embedding the ranker read. | – |
| `updated_at` | TEXT | When, as UTC text. | – |
| `source` | TEXT | Where the ranker's place came from: time, knn (alike photos), album, imp (import), joined by commas. | – |
| `match_uuid` | TEXT | The photo the reason rests on: the nearest in time taken there, or the most alike. | – |
| `reason` | TEXT | Why, the first that holds: time_both, time_after, time_before, print_date, album, import or look. | – |
| `reason_n` | INTEGER | Minutes to the photo taken there (time), or how many of the most alike photos were taken there (look). | – |
| `reason_k` | INTEGER | Of how many alike photos (look). | – |
| `album_name` | TEXT | The album shared with photos taken there (album). | – |
| `ranker_probability` | REAL | The ranker's own probability, before your library's calibration; probability is what is suggested. | 0 to 1 |

## The ai_place_move table

Places you moved in Settings ▸ Places: a city into one of your regions, or an area into another city or a region, keyed by Apple Photos' own names.

| Column | Type | Meaning |
|---|---|---|
| `level` | TEXT | city or area. |
| `country_code` | TEXT | The country Apple Photos puts it in. |
| `raw` | TEXT | Apple Photos' name for it, as its row knows it. |
| `to_code` | TEXT | The country it sits in now, which is always its own. |
| `to_region` | INTEGER | The region it sits in now (ai_place_region.id), if any. |
| `to_city` | TEXT | An area only: Apple Photos' name of the city it sits in now. |
| `updated_at` | TEXT | When you moved it, as UTC text. |

## The ai_place_name table

Your names for Apple Photos' countries, cities and areas (Settings ▸ Places), keyed on Apple Photos' own names.

| Column | Type | Meaning |
|---|---|---|
| `level` | TEXT | country, city or area. |
| `country_code` | TEXT | The country it is in, as Apple Photos codes it. |
| `raw` | TEXT | Apple Photos' name for it (photo.place_country, place_city or place_landmark). |
| `name` | TEXT | Your name for it; renaming it to nothing deletes the row. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_place_region table

Your regions: a name of yours inside one country, such as "Lake District" in the United Kingdom, holding the cities and areas you moved into it.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The region's number; its sidebar row is placegroup:<id>. |
| `country_code` | TEXT | The country it sits in, as Apple Photos codes it. |
| `name` | TEXT | Its name, unique in its country. |
| `position` | INTEGER | Its place in your order within the country. |
| `created_at` | TEXT | When you made it, as UTC text. |

## The ai_place_reject table

Place Guess suggestions rejected in No Location: the place rejected for each photo, never suggested again within about 1 km.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `latitude` | REAL | The rejected place's latitude. |
| `longitude` | REAL | The rejected place's longitude. |
| `updated_at` | TEXT | When it was rejected, as UTC text. |
| `answer_id` | INTEGER | For a rejection carried from another photo's answer: that answer (ai_answer.id). |
| `derived` | INTEGER | 1 when carried from another photo's answer, 0 when you rejected it. |

## The ai_place_spot table

The spots of each of My Places: a center and a radius each; a photo inside any spot is at the place.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The spot's number. |
| `place_id` | TEXT | Its place (ai_place.id). |
| `latitude` | REAL | The spot's center, latitude. |
| `longitude` | REAL | The spot's center, longitude. |
| `radius_m` | REAL | How far from the center a photo counts as there, in meters, 25 to 5,000. |
| `position` | INTEGER | Its order in the place; spot 0 is the place's own pin. |
| `updated_at` | TEXT | When it last changed, as UTC text. |

## The ai_place_suggestion_retired table

Suggested places you hid in Settings ▸ Places: a suggestion within 250 m of one stays hidden.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `latitude` | REAL | The hidden suggestion's center, latitude. | degrees |
| `longitude` | REAL | The hidden suggestion's center, longitude. | degrees |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |

## The ai_prompt table

Saved prompts, reusable across recipes.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The prompt's number. |
| `mode` | TEXT | describe, score or classify. |
| `name` | TEXT | Its name. |
| `text` | TEXT | The prompt. |
| `created_at` | TEXT | When the row was created, as UTC text. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |
