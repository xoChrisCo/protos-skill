# Database Schema: ai_a to ai_c

> The ai_a to ai_c tables and columns of Protos's library.db.

Applies to Protos 1.0.

This page lists the Protos database's `ai_*` tables whose names start with `ai_a` to `ai_c`, with each column's type and meaning. These tables hold what Protos computes and what you add. The other tables are on the [Database Schema](reference-schema.md) page.

## The ai_activity_user table

Your own activity tags for a photo, which replace the Activities recipe's; read both through activity_tag.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `tags` | TEXT | Activity names joined by '; ', the main one first; empty when none fits. |
| `at` | TEXT | When you set them, as UTC text. |

## The ai_agreement table

How far two runs agree on each photo both answered, worked out once and kept.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `version_a` | INTEGER | The first run (ai_version.id), the lower of the two. | – |
| `version_b` | INTEGER | The second run (ai_version.id). | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `text_sim` | REAL | How alike the two texts are: the cosine of on-device sentence embeddings; NULL when either has none. | – |
| `tag_sim` | REAL | How alike the two runs' tags are: their Jaccard index, 0 to 1; NULL when neither has tags. | 0 to 1 |
| `level` | INTEGER | 0 agree, 1 partly, 2 disagree, 3 only in one run. | – |

## The ai_album table

The albums, Smart Albums and folders in Protos: those from Apple Photos, the ones you made in Protos, and AI Albums.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The album's number here. |
| `photos_uuid` | TEXT | Its album in Apple Photos (album.uuid); NULL when Apple Photos has no such album. |
| `cloud_guid` | TEXT | Its album's iCloud identifier, matched when the uuid is not. |
| `kind` | TEXT | album, smart (a Smart Album), folder, or ai (an AI Album). |
| `name` | TEXT | Its name as shown. |
| `photos_name` | TEXT | The name Apple Photos had at the last update; while a rename here waits to be written, the name Apple Photos had when it was given. |
| `parent_id` | INTEGER | The folder it sits in (ai_album.id); NULL at the top. |
| `position` | INTEGER | Its place in its folder's order. |
| `definition` | TEXT | A Smart Album of ours: its rules, as JSON. |
| `rules` | TEXT | A Smart Album of Apple Photos: its rules, as Protos read them. |
| `gone_at` | TEXT | When it was deleted in Apple Photos while it still held changes here; it never syncs again. |
| `rename_asked` | INTEGER | 1 when it was renamed both here and in Apple Photos before renames were written to Apple Photos; such a rename waits as changed in Apple Photos. |
| `created_at` | TEXT | When it was made, as UTC text such as 2026-01-01T12:00:00Z; older rows read 2026-01-01 12:00:00, in local time for an album made here, so compare it through datetime(), never as text. |
| `model_id` | INTEGER | An AI Album's model (ai_model.id). |
| `source_id` | INTEGER | The album an AI Album was trained from (ai_album.id). |
| `include` | TEXT | An AI Album's Include level: very_likely, likely or possible. |
| `role` | TEXT | What a folder or album Protos keeps in Apple Photos for Write Changes is for: app for its folder, rotate:90, rotate:180 or rotate:270 for the videos to turn; NULL for an ordinary album. |
| `recipe_key` | TEXT | Not used in this version of Protos. |
| `field` | TEXT | Not used in this version of Protos. |
| `answer` | TEXT | Not used in this version of Protos. |
| `negative` | INTEGER | Not used in this version of Protos. |
| `photos_folder` | TEXT | Not used in this version of Protos. |
| `photos_parent_id` | INTEGER | The folder Apple Photos had it in at the last update (ai_album.id), NULL at the top; differing from parent_id, a move waits to be written. |
| `changed_at` | TEXT | When it was last renamed or moved here. |
| `cover_uuid` | TEXT | The photo you made its cover (photo.uuid); NULL uses its best photo. |

## The ai_album_change table

Photos added to or taken out of an album here, waiting to be written to Apple Photos.

| Column | Type | Meaning |
|---|---|---|
| `album_id` | INTEGER | The album (ai_album.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `op` | TEXT | add or remove. |
| `at` | TEXT | When, as UTC text. |

## The ai_album_check table

Album photos checked again before they are written to Apple Photos.

| Column | Type | Meaning |
|---|---|---|
| `album_id` | INTEGER | The album (ai_album.id); 0 for the People albums. |
| `member` | TEXT | The photo (photo.uuid). |

## The ai_album_photo table

The photos in each album made here, one row each.

| Column | Type | Meaning |
|---|---|---|
| `album_id` | INTEGER | The album (ai_album.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `added_at` | TEXT | When it was added, as UTC text such as 2026-01-01T12:00:00Z; in an album of Apple Photos, the album's own creation date, which older rows write 2026-01-01 12:00:00, so compare it through datetime(), never as text. |

## The ai_analytics_subpage table

The rows under each page in Analytics' sidebar: each person, place or other subject you opened there, alone or compared, and those you pinned.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The row's number. |
| `page` | TEXT | The Analytics page it opens, by key: person, places, time, camera… |
| `parent` | TEXT | The page row it sits under in Analytics' sidebar, by key: people, places, time, gear… |
| `subjects` | TEXT | Who or what the page is about, as JSON: the main one first, then those compared. |
| `identity` | TEXT | The page and its subjects in a fixed order, so one set is one row whichever is the main one. |
| `name` | TEXT | What the row says, such as Mara & Jonas. |
| `pinned` | REAL | Its place among Analytics' pinned rows; NULL when it is a recent one, which can be dropped. |
| `used_at` | TEXT | When it was last opened: past 10 recent rows under a page, the one opened longest ago goes. |
| `created_at` | TEXT | When it was first opened: the rows under a page are newest first by this. |

## The ai_answer table

Every answer you gave a suggestion or a Tool: what was suggested, how sure it was, what you answered, and whether a later answer or an undo replaced it.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The answer's number; it only grows, and the retrain counter reads it. |
| `domain` | TEXT | What the answer is about: place, date, rotation, camera or person; person_album for a move into or out of a person's album you left out of Write Changes. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `subject` | TEXT | A face's id, for an answer about one face; for person_album, the person and which way, "<uuid>:in" or ":out"; else empty. |
| `fix` | TEXT | The suggestion that asked, such as place.suggested. |
| `verdict` | TEXT | approve, decline, correct, restore or label. |
| `answer` | TEXT | What you gave, as JSON. |
| `guess` | TEXT | What was suggested, as JSON. |
| `guess_confidence` | REAL | How sure the suggestion was, 0 to 1. |
| `guess_by` | TEXT | What made the suggestion, such as place_guess. |
| `guess_shown` | INTEGER | 0 for photos answered without being looked at one by one. |
| `exclude` | TEXT | Photos the answer is never carried to: the one you were on and the next. |
| `answered_at` | TEXT | When, as UTC text. |
| `superseded_by` | INTEGER | The later answer for the same photo that replaced this one. |
| `undone_at` | TEXT | When it was undone, as UTC text with or without milliseconds (2026-01-01T12:00:00.500Z), so compare it through datetime(). |
| `source` | TEXT | Who gave it: empty for you, photos for an edit found in Photos. |
| `surface` | TEXT | Where it was given: best_guess, fix, tool, review, viewer or photos. |
| `gesture` | TEXT | How: key_y, key_n, digit, return, space, drop, approve_skipped, menu or click. |
| `batch` | INTEGER | How many photos the one gesture answered. |
| `dwell_ms` | INTEGER | How long the photo was looked at before the answer, in milliseconds, at most 10 minutes; empty when it was not looked at. |
| `since_prev_ms` | INTEGER | Time since the previous answer, in milliseconds. |
| `opened_full` | INTEGER | 1 when the photo was opened full size before the answer. |
| `session` | TEXT | The app session it was given in. |
| `step` | TEXT | The review or fix step it was given in. |
| `calibration` | TEXT | The calibration the confidence shown was read through. |
| `bar` | REAL | The confidence above which Best Guess counted as sure, when it was given. |

## The ai_answer_candidate table

What the suggestions offered for a photo when you answered it: each fix's answers, Best Guess's vote, the face suggestions and the other places weighed, kept with the answer through undo.

| Column | Type | Meaning |
|---|---|---|
| `answer_id` | INTEGER | The answer (ai_answer.id). |
| `kind` | TEXT | fix, face, vote (Best Guess) or runner_up (another place weighed). |
| `fix` | TEXT | The fix that offered it; for a runner-up, its source. |
| `rank` | INTEGER | Its place among that fix's offers for the photo, 0 first. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `face_id` | INTEGER | For a face suggestion, the face. |
| `value` | TEXT | What was offered, as text. |
| `confidence` | REAL | How sure it was, 0 to 1. |
| `raw` | REAL | The ranker's own probability, for a place. |
| `lat` | REAL | A place's latitude. |
| `lon` | REAL | A place's longitude. |
| `lo` | TEXT | A date range's start. |
| `hi` | TEXT | A date range's end. |
| `detail` | TEXT | More about it, as JSON: the reason, Best Guess's votes. |
| `pass_stamp` | TEXT | The stamp of the pass that made it. |
| `made_at` | TEXT | When the suggestion was made, as UTC text. |

## The ai_answer_deck table

Answers given in a review deck: which deck, and the note you added.

| Column | Type | Meaning |
|---|---|---|
| `answer_id` | INTEGER | The answer (ai_answer.id). |
| `deck` | TEXT | The review deck it was given in. |
| `note` | TEXT | Your note on it. |

## The ai_answer_hint table

Places carried from your answer to photos taken within an hour on the same camera: suggested, never applied.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `answer_id` | INTEGER | The answer it came from (ai_answer.id). | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `domain` | TEXT | What it is about: place. | – |
| `value` | TEXT | The place given, as JSON. | – |
| `latitude` | REAL | The place carried, in degrees. | degrees |
| `longitude` | REAL | The place carried, in degrees. | degrees |
| `confidence` | REAL | How sure the carried place is, 0.7 to 0.9: lower the further apart the photos were taken. | – |
| `from_uuid` | TEXT | The photo you answered. | – |
| `gap_seconds` | INTEGER | How far apart the two photos were taken, in seconds. | – |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |

## The ai_answer_pass table

Photos you passed over without answering: skipped, put back from the skips, or left behind when you moved on.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The row's number. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `domain` | TEXT | What it is about: place, date, rotation and so on. |
| `scope` | TEXT | Where it was passed over: a Tool, a fix or a deck. |
| `kind` | TEXT | skip, restore or passed. |
| `guess` | TEXT | The suggestion on screen, as JSON. |
| `guess_confidence` | REAL | How sure it was, 0 to 1. |
| `surface` | TEXT | Where: best_guess, fix, tool, review or viewer. |
| `gesture` | TEXT | How it was passed over. |
| `session` | TEXT | The app session. |
| `step` | TEXT | The review or fix step. |
| `passed_at` | TEXT | When, as UTC text. |
| `undone_at` | TEXT | When it was undone, as UTC text. |

## The ai_auto_run_skip table

Faces and photos a recipe run by itself tried and could not answer, under the weights it used, so later updates leave them out; a face is tried again after 30 days.

| Column | Type | Meaning |
|---|---|---|
| `recipe_key` | TEXT | The recipe (ai_model.key). |
| `item` | TEXT | What it could not answer: a face (its face.id) or a photo (photo.uuid). |
| `weights` | TEXT | The weights it ran with, by hash; empty for a face pass, tried again after 30 days. |
| `at` | TEXT | When, as UTC text. |

## The ai_benchmark table

Model speed timings on this Mac: per model and task, seconds a photo, memory and tokens a second.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `id` | INTEGER | The timing's number. | – |
| `model` | TEXT | The model, by catalog id. | – |
| `task` | TEXT | score, classify, describe or metadata. | – |
| `seconds` | REAL | Seconds a photo, the model alone: the median. | s |
| `load_seconds` | REAL | Seconds to load the model. | s |
| `memory_gb` | REAL | The memory it used, in GB. | GB |
| `peak_gb` | REAL | Its peak memory, in GB. | GB |
| `generation_tps` | REAL | Tokens a second it wrote. | tokens/s |
| `prefill_tps` | REAL | Tokens a second it read from the prompt. | tokens/s |
| `photos` | INTEGER | How many photos were timed. | – |
| `chip` | TEXT | The Mac's chip. | – |
| `speed` | TEXT | The whole timing, as JSON. | – |
| `at` | TEXT | When, as UTC text. | – |
| `weights` | TEXT | The weights timed: a timing is reused only for the same weights, runtime and Mac. | – |
| `runtime` | TEXT | The runtime it ran on. | – |
| `memory_total` | REAL | The Mac's memory, in GB. | GB |
| `model_version` | TEXT | The model's version it timed. | – |

## The ai_camera_answer table

Camera answers from Data Quality: the kind of camera each photo was taken with, and its model when known.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `model` | TEXT | The camera model; NULL when only the kind is known. |
| `kind` | TEXT | The kind of camera: phone, mirrorless, dslr, compact, video, action, glasses, drone, scanner or tablet. |
| `fix` | TEXT | The fix you approved, or camera.given for one you gave. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_camera_kind table

Every camera make and model in the library sorted into a kind (phone, DSLR…), with the matcher step that sorted it.

| Column | Type | Meaning |
|---|---|---|
| `camera_make` | TEXT | The make as Apple Photos recorded it (photo.camera_make), empty for none. |
| `camera_model` | TEXT | The model as Apple Photos recorded it. |
| `kind` | TEXT | The kind of camera, as ai_camera_answer.kind; NULL is Unsorted. |
| `step` | TEXT | The matcher step that sorted it, from corrected (your own answer) and exact down to make; unsorted if none did. |

## The ai_camera_kind_correction table

Kinds you gave camera models by hand, which the matcher reads first.

| Column | Type | Meaning |
|---|---|---|
| `make_key` | TEXT | The make as the matcher compares it. |
| `model_key` | TEXT | The model as the matcher compares it. |
| `camera_make` | TEXT | The make as Apple Photos recorded it, empty for none. |
| `camera_model` | TEXT | The model as Apple Photos recorded it. |
| `kind` | TEXT | The kind you gave it, as ai_camera_answer.kind. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_caption table

Captions you wrote in the Captions Tool, one per photo.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `text` | TEXT | The caption. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |
| `written_at` | TEXT | When Apple Photos took this caption, by a write or because it matched Apple Photos' own, as UTC text; Apple Photos' caption shows from then on. |

## The ai_class table

The probability of each class for each photo, from a Classify run.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `class` | TEXT | The class. | – |
| `probability` | REAL | The model's probability for it, 0 to 1. | 0 to 1 |

## The ai_class_turns table

Rotation Check's four scores per photo, from SigLIP 2 Base at four turns: how well each fix (leave it, or turn it back from Left, Upside Down or Right) explains what the four turns look like. ai_class holds the answer: the best fix when it beats leaving it by the run's threshold.

| Column | Type | Meaning |
|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `score_0` | REAL | The joint log score of leaving the photo as it is (No). |
| `score_1` | REAL | The same for the photo being turned a quarter anticlockwise (Left). |
| `score_2` | REAL | The same for upside down. |
| `score_3` | REAL | The same for a quarter clockwise (Right). The answer is the best when it beats score_0 by the threshold in the run's params. |

## The ai_class_vote table

Rotation Check's second look, on its earlier vision-model runs, at a photo its first answer called turned: that answer, and how likely the model said each quarter turn of the photo is the right way up. ai_class holds the answer the two make.

| Column | Type | Meaning |
|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `first` | TEXT | The first answer's probabilities, as JSON: class to probability. |
| `yes_0` | REAL | How likely the photo as it stands is the right way up, 0 to 1. |
| `yes_1` | REAL | The same for the photo turned a quarter turn anticlockwise. |
| `yes_2` | REAL | The same for the photo turned upside down. |
| `yes_3` | REAL | The same for the photo turned a quarter turn clockwise. |

## The ai_colour table

Each photo's color, read by the app from its grid thumbnail: brightness, hue, saturation, warmth, colorfulness, its mean color and the color covering most of it. The Calculated rows in the Library read it.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `reader_version` | INTEGER | The color reader's version that measured it. | – |
| `brightness` | REAL | 0 black … 1 white: the mean OKLab lightness. | 0 to 1 |
| `hue` | REAL | 0…360°, red at 0; NULL when nearly gray. | 0–360° |
| `saturation` | REAL | 0 gray … 1 vivid: the mean OKLab chroma. | 0 to 1 |
| `warmth` | REAL | −1 cool blue … 1 warm orange. | −1 to 1 |
| `colourfulness` | REAL | 0…1: Hasler and Süsstrunk's colorfulness M ÷ 150. | 0 to 1 |
| `colour` | INTEGER | The named color covering the most of it: 0 red, 1 orange, 2 yellow, 3 green, 4 teal, 5 blue, 6 purple, 7 pink, 8 brown, 9 white, 10 gray, 11 black. | – |
| `share` | REAL | How much of the picture that color covers, 0 to 1. | 0 to 1 |
| `shares` | TEXT | Every named color's share, in that order, comma-separated. | – |
| `red` | REAL | The leading color's mean sRGB red, 0…255. | 0–255 |
| `green` | REAL | The leading color's mean green, 0…255. | 0–255 |
| `blue` | REAL | The leading color's mean blue, 0…255. | 0–255 |
| `mean_red` | REAL | The whole picture's mean red, 0…255. | – |
| `mean_green` | REAL | The mean green, 0…255. | – |
| `mean_blue` | REAL | The mean blue, 0…255. | – |

## The ai_colour_grid table

Each photo shrunk to 16 × 12 cells of color, upright: grid_mean(grid) averages a group of them into one picture.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo. |
| `grid` | BLOB | 576 bytes: 16 × 12 cells, row by row from the top left, each its mean red, green and blue. |

## The ai_colour_swatch table

Each photo's largest colors, up to five that each cover at least 3 % of it, in fixed bins that mean the same color in every photo, so you can group by bin.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo. |
| `rank` | INTEGER | 1 for the color covering the most of it, up to 5. |
| `bin` | INTEGER | The color's bin: 0…143 are 24 hue sectors of 15° (bin / 6), each in 3 lightness bands ((bin % 6) / 2) and muted or vivid (bin % 2); 144…147 are grays from dark to light. |
| `share` | REAL | How much of the picture it covers, 0.03…1. |
| `red` | INTEGER | Its pixels' mean red, 0…255. |
| `green` | INTEGER | Their mean green, 0…255. |
| `blue` | INTEGER | Their mean blue, 0…255. |
| `lightness` | REAL | That mean's OKLab lightness, 0 black … 1 white. |
| `chroma` | REAL | That mean's OKLab chroma: 0 gray, about 0.3 the most vivid. |
| `hue` | REAL | That mean's hue, 0…360° with red at 0; empty for a gray. |

## The ai_compare table

Comparisons of runs: groups of ordinary runs of one kind, compared photo by photo.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The comparison's number. |
| `config_id` | INTEGER | The recipe it was started on (ai_model.id). |
| `kind` | TEXT | describe, score or classify. |
| `number` | INTEGER | Its number among the recipe's comparisons: 1, 2, 3… |
| `created_at` | TEXT | When the row was created, as UTC text. |

## The ai_compare_run table

The runs in each comparison; a run is in one at most.

| Column | Type | Meaning |
|---|---|---|
| `compare_id` | INTEGER | The comparison (ai_compare.id). |
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). |
| `position` | INTEGER | Its order in the comparison. |
