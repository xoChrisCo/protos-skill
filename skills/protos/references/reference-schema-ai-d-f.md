# Database Schema: ai_d to ai_f

> The ai_d to ai_f tables and columns of Protos's library.db.

Applies to Protos 1.0.

This page lists the Protos database's `ai_*` tables whose names start with `ai_d` to `ai_f`, with each column's type and meaning. These tables hold what Protos computes and what you add. The other tables are on the [Database Schema](reference-schema.md) page.

## The ai_data_version table

A change counter per table, raised by a trigger on every write, so Analytics knows which cached results are stale.

| Column | Type | Meaning |
|---|---|---|
| `name` | TEXT | The table's name. |
| `version` | INTEGER | Its change counter: it goes up on every write. |

## The ai_date_override table

Dates you corrected: the photo view shows them in place of Apple Photos' created and year until Write Changes writes them to Apple Photos.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `start` | TEXT | The first day it allows, YYYY-MM-DD, or wall-clock time YYYY-MM-DD HH:MM:SS for an hour or a minute. |
| `end` | TEXT | The last day it allows. |
| `precision` | TEXT | decade, year, month, day, hour, minute or range. |
| `slot_id` | TEXT | The No Date slot it came from (ai_tag_slot.id). |
| `updated_at` | TEXT | When the row last changed, as UTC text. |
| `written_at` | TEXT | When Write Changes wrote it to Apple Photos, which holds it since; NULL until then. |

## The ai_dedup_decision table

Which copy you kept and which you skipped in the Duplicates Tool.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `tier` | TEXT | The tier it was decided in: exact or near (similar before Similar Shots had its own table); a photo has one answer per tier. |
| `role` | TEXT | keep or skip. |
| `at` | TEXT | When, as UTC text. |

## The ai_dedup_distinct table

Photos you marked Not Duplicates: the photos of one mark are not copies of each other.

| Column | Type | Meaning |
|---|---|---|
| `set_id` | TEXT | One Not Duplicates mark: its photos are not copies of each other. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `tier` | TEXT | The tier it was marked in; for the record only. |
| `at` | TEXT | When, as UTC text. |

## The ai_dedup_merge table

What Approve in the Duplicates Tool carried to the photo you kept from another copy: one row per field taken, a shared row for one already in the same album of Photos, and a kept row for each copy marked in its place.

| Column | Type | Meaning |
|---|---|---|
| `keeper_uuid` | TEXT | The photo you kept (photo.uuid). |
| `field` | TEXT | What it took: a fact by name, keywords, or picks for albums; kept where it only stands for the copy. |
| `from_uuid` | TEXT | The copy it took it from (photo.uuid). |
| `at` | TEXT | When, as UTC text. |
| `mark_id` | TEXT | In a kept row, the deletion mark it explains (ai_rating.mark_id). |
| `mark_tool` | TEXT | In a kept row, the Tool that marked it: duplicates, similarShots or largerCopy. NULL: marked before this was kept; treated as a duplicate. |

## The ai_dq_bar table

Per Data Quality problem, the confidence above which Best Guess was right 9 times in 10.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `problem` | TEXT | The Data Quality problem. | – |
| `bar` | REAL | The confidence above which Best Guess was right 9 times in 10. | 0 to 1 |
| `measured_at` | TEXT | When it was measured, as UTC text. | – |

## The ai_dq_credit table

Per answer and fix, whether the fix's guess agreed with your answer: what ai_dq_weight learns from.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `answer_id` | INTEGER | Your answer (ai_answer.id). | – |
| `fix` | TEXT | The fix scored against it. | – |
| `hit` | INTEGER | 1 when the fix's guess agrees with your answer, 0 when not. | – |
| `confidence` | REAL | The fix's confidence then. | 0 to 1 |
| `from_candidates` | INTEGER | 1 when scored against the guess copied when you answered, 0 against one guessed later. | – |

## The ai_dq_decline table

Suggestions you declined in Data Quality: never suggested again for that photo.

| Column | Type | Meaning |
|---|---|---|
| `fix` | TEXT | The fix whose suggestion you declined. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `value` | TEXT | The declined answer, as ai_dq_fix_answer.value has it. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |
| `answer_id` | INTEGER | Your answer in the answer log (ai_answer.id). |
| `derived` | INTEGER | 1 when carried from another answer, 0 when you gave it. |

## The ai_dq_face_answer table

Data Quality's suggestions about faces: who a face is, or that it is not them (Ruled Out by Dates).

| Column | Type | Meaning | Range |
|---|---|---|---|
| `fix` | TEXT | The fix that suggests it. | – |
| `face_id` | INTEGER | The face (face.id). | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `person_key` | TEXT | Who: person:<uuid>, as ai_face_name has it. | – |
| `veto` | INTEGER | 1 for "not them" (Ruled Out by Dates), 0 for "them". | – |
| `confidence` | REAL | How sure the fix is, 0 to 1. | 0 to 1 |
| `why` | TEXT | The reason the suggestion shows. | – |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |

## The ai_dq_face_decline table

Face suggestions you declined: not this person, or the person's dates are wrong here.

| Column | Type | Meaning |
|---|---|---|
| `face_id` | INTEGER | The face (face.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `person_key` | TEXT | Who: person:<uuid>. |
| `veto` | INTEGER | 0 not this person; 1 the person's dates are wrong here. |
| `fix` | TEXT | The fix whose suggestion you declined. |
| `answer_id` | INTEGER | Your answer in the answer log (ai_answer.id). |
| `derived` | INTEGER | 1 when carried from a decline of a face alike, 0 when you gave it. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_dq_fix_answer table

Each Data Quality fix's suggested answers per photo: the value, how sure it is, and a date's range or a place's point.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `fix` | TEXT | The fix that suggests it, such as place.suggested. | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `value` | TEXT | The suggested answer, as text. | – |
| `confidence` | REAL | How sure the fix is, 0 to 1. | 0 to 1 |
| `date_from` | TEXT | A date fix's range: its first day. | – |
| `date_to` | TEXT | A date fix's range: its last day. | – |
| `latitude` | REAL | A place fix's place, in degrees. | degrees |
| `longitude` | REAL | A place fix's place, in degrees. | degrees |
| `why` | TEXT | A short reason, for the tooltip. | – |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |

## The ai_dq_guess table

Best Guess's answer per problem and photo: the value most fixes vote for, how sure it is, and the votes.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `problem` | TEXT | The Data Quality problem, such as no_location. | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `value` | TEXT | The answer most fixes vote for, as text. | – |
| `confidence` | REAL | How sure Best Guess is, 0 to 1. | 0 to 1 |
| `agree` | INTEGER | How many fixes voted for it. | – |
| `disagree` | INTEGER | How many voted against it. | – |
| `inputs` | TEXT | Every fix's vote, as JSON: fix, value and confidence. | – |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |

## The ai_dq_learned table

How far each problem's weights have been scored against your answers, per domain.

| Column | Type | Meaning |
|---|---|---|
| `problem` | TEXT | The Data Quality problem. |
| `domain` | TEXT | The answers' domain, such as place. |
| `credited_through` | INTEGER | The last answer scored in the domain (ai_answer.id). |
| `measured_at` | TEXT | When it was scored, as UTC text. |

## The ai_dq_prior table

Each fix's starting weight per problem, measured on photos set aside for checking.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `problem` | TEXT | The Data Quality problem. | – |
| `fix` | TEXT | The fix. | – |
| `weight` | REAL | Its starting weight: min(1, right ÷ confidence) on photos set aside for checking. | 0 to 1 |
| `samples` | INTEGER | How many photos it was measured on. | – |
| `measured_at` | TEXT | When it was measured, as UTC text. | – |

## The ai_dq_scope table

Wrong Location's photo sets, stored once so its lists open fast.

| Column | Type | Meaning |
|---|---|---|
| `scope` | TEXT | The set's name: wrong_location.photos or wrong_location.review. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |

## The ai_dq_scope_state table

When each stored photo set was filled and from what, so a stale set is never read.

| Column | Type | Meaning |
|---|---|---|
| `scope` | TEXT | The set's name. |
| `stamp` | TEXT | What it was made from (its definition's hash and its tables' change counters), so a stale set is never read. |
| `rows` | INTEGER | How many photos it held. |
| `filled_at` | TEXT | When it was filled, as UTC text. |

## The ai_dq_tune table

Weights Fine-Tune fitted to your answers for a Data Quality problem, kept only when they got more of your held-back answers right: per user, never shipped.

| Column | Type | Meaning |
|---|---|---|
| `tuner` | TEXT | Which model of the problem: lowres.kind. |
| `problem` | TEXT | The Data Quality problem it belongs to. |
| `format` | INTEGER | The weights' layout; another one is ignored. |
| `base` | TEXT | The default they were fitted on; when it changes they are ignored and Fine-Tune is offered again. |
| `weights` | BLOB | The fitted weights, as the problem reads them. |
| `answers` | INTEGER | How many of your answers it learned from. |
| `last_answer` | INTEGER | The newest answer it learned from (ai_answer.id). |
| `before` | REAL | The fraction of held-back answers right before, 0 to 1. |
| `after` | REAL | The fraction right after, each answer predicted by a fit that never saw it. |
| `trained_at` | TEXT | When, as UTC text. |

## The ai_dq_weight table

How far Best Guess trusts each fix per problem, learned from how often your answers proved it right (ai_dq_credit).

| Column | Type | Meaning | Range |
|---|---|---|---|
| `problem` | TEXT | The Data Quality problem. | – |
| `fix` | TEXT | The fix. | – |
| `weight` | REAL | How far Best Guess trusts it, 0 to 1: how often your answers proved it right. | 0 to 1 |
| `samples` | INTEGER | How many of your answers it was measured on. | – |
| `hits` | INTEGER | How many of those it got right. | – |
| `measured_at` | TEXT | When it was measured, as UTC text. | – |

## The ai_duplicate_group table

Groups of copies at your thresholds, one row per photo and tier.

| Column | Type | Meaning |
|---|---|---|
| `tier` | TEXT | exact, near or similar. |
| `group_id` | INTEGER | The group, from 1 within the tier, in capture order of its first photo. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |

## The ai_duplicate_pair table

Every pair of photos taken close enough to be copies, with how far apart their fingerprints and their scenes are.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid_a` | TEXT | One photo (photo.uuid), the lower uuid of the two. | – |
| `photo_uuid_b` | TEXT | The other photo (photo.uuid). | – |
| `bits` | INTEGER | How far apart their PDQ fingerprints are, least over a's variants; NULL when one has no trusted fingerprint. | 0–256 bits |
| `cosine` | REAL | How alike their sceneprints are, as a cosine; NULL when one has none. | −1 to 1 |

## The ai_elo table

Each photo's rating in each Rank in Pairs ranking, from the pairs you compared.

| Column | Type | Meaning |
|---|---|---|
| `ranking_id` | INTEGER | The ranking (ai_elo_ranking.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `rating` | REAL | Its Elo rating. |
| `matches` | INTEGER | How many pairs it has been in. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_elo_match table

Every pair you compared in Rank in Pairs, and how each rating moved.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `id` | INTEGER | The pair's number. | – |
| `left_uuid` | TEXT | The photo on the left (photo.uuid). | – |
| `right_uuid` | TEXT | The photo on the right (photo.uuid). | – |
| `result` | REAL | 1 left better, 0.5 equal, 0 right better; NULL skipped. | 0, 0.5, 1 |
| `left_delta` | REAL | How much the left photo's rating changed. | – |
| `right_delta` | REAL | How much the right photo's rating changed. | – |
| `at` | TEXT | When, as UTC text. | – |
| `ranking_id` | INTEGER | The ranking (ai_elo_ranking.id). | – |

## The ai_elo_ranking table

Rank in Pairs' rankings: each a question photos are compared on.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The ranking's number. |
| `name` | TEXT | Its name as shown. |
| `question` | TEXT | What you are asked of each pair. |
| `looks` | INTEGER | 1 when it is about how photos look, so Apple's score is compared with it. |
| `created_at` | TEXT | When the row was created, as UTC text. |

## The ai_event_name table

Names for your events, a row per photo: the event it was named with, the model's suggestion, your name and your answer.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `event` | TEXT | The event's key: its first photo (photo.uuid) when it was named. |
| `suggestion` | TEXT | The model's name for it. |
| `name` | TEXT | Yours when you edited it, else the suggestion once approved. |
| `status` | TEXT | review, approved or declined. |
| `edited` | INTEGER | 1 when you changed the model's name. |
| `model` | TEXT | The model that suggested it, by catalog id. |
| `facts` | TEXT | What the model was given, such as the date, place, 3 people, 12 labels and text in 2 photos. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_example table

Your labels: the photos you marked yes or no, or put in a class, for a model.

| Column | Type | Meaning |
|---|---|---|
| `model_id` | INTEGER | The model this row belongs to (ai_model.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `label` | INTEGER | 1 yes, 0 no. |
| `source` | TEXT | Where you labeled it: filter, photo, review or grid. |
| `created_at` | TEXT | When the row was created, as UTC text. |
| `version_id` | INTEGER | The version whose result you were reviewing, if any (ai_version.id). |
| `score` | REAL | That version's score for the photo when you labeled it. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |
| `min_confidence` | REAL | The confidence threshold the review was showing, if one was set. |
| `class` | TEXT | The class you put it in, for a Classify model. |
| `step` | INTEGER | A score run's answer as a step of its scale; NULL for a plain Approve or Decline. |
| `step_top` | INTEGER | The scale's top step: the answer is step of step_top. |

## The ai_face table

Faces as a face model saw them, with the person it suggests and your review of that suggestion.

| Column | Type | Meaning |
|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). |
| `face_id` | INTEGER | The face (face.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `dims` | INTEGER | The face vector's length. |
| `vector` | BLOB | The face vector, as raw bytes. |
| `person_id` | INTEGER | The person the model suggests (person.id). |
| `confidence` | REAL | The model's confidence in that person. |
| `review` | INTEGER | Your review of the suggestion: 0 pending, 1 accepted, −1 rejected. |

## The ai_face_age table

Estimated Age per face: the age estimated from it, in years.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `face_id` | INTEGER | The face (face.id). | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `person_uuid` | TEXT | Whose face it is (person.uuid). | – |
| `age` | REAL | The estimated age, in years. | years |
| `confidence` | REAL | The model's own confidence; NULL when it gave none. | – |
| `model` | TEXT | The model that estimated it, by catalog id. | – |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |
| `method` | TEXT | How it was read: zero-shot from embeddings; greedy or digits from a vision model before. | – |

## The ai_face_class table

The probability of each class for each face, from a face Classify run.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). | – |
| `face_id` | INTEGER | The face (face.id). | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `class` | TEXT | The class. | – |
| `probability` | REAL | How likely the face is in it, 0 to 1. | 0 to 1 |

## The ai_face_held table

Your answers about faces, set aside when an update couldn't tell which face they belong to now.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The row's number. |
| `source` | TEXT | The table the row came from. |
| `face_id` | INTEGER | The face's number when the row was made. |
| `face_uuid` | TEXT | Apple Photos' own identifier for the face (face.photos_id); NULL when it was not known. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `center_x` | REAL | Where the face's center was across the photo. |
| `center_y` | REAL | Where the face's center was in the other direction. |
| `size` | REAL | The face's size, 0 to 1. |
| `library_id` | TEXT | The Photos library the row was made in. |
| `row` | TEXT | The whole row, as JSON; for an answer in Name Faces also photos_person, whom Apple Photos had on the face. |
| `reason` | TEXT | gone: Apple Photos no longer has the face; other_face: its number is another face's now; unknown: no telling whose it was. |
| `held_at` | TEXT | When it was set aside, as UTC text. |

## The ai_face_label table

Text per face from each face recipe run, as ai_label holds it per photo.

| Column | Type | Meaning |
|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). |
| `face_id` | INTEGER | The face (face.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `kind` | TEXT | As ai_label's: a field's key, or not_applicable. |
| `text` | TEXT | The text. |
| `confidence` | REAL | The model's confidence, 0 to 1, where it gives one. |
| `from_version` | INTEGER | For an answer copied from an earlier run: that run (ai_version.id). |

## The ai_face_name table

Your Name Faces answers: who each face is, a stranger, or not a face.

| Column | Type | Meaning |
|---|---|---|
| `face_id` | INTEGER | The face (face.id). |
| `person_key` | TEXT | Who it is: person:<uuid>; NULL unless kind is name. |
| `kind` | TEXT | name, stranger or not_face. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_face_role table

Subject or Bystander's newest answer for each named face: the part it plays in its photo.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `face_id` | INTEGER | The face (face.id). | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `person_uuid` | TEXT | Whose face it is (person.uuid). | – |
| `role` | TEXT | Subject, Companion or Bystander. | – |
| `probability` | REAL | How likely that role is, 0 to 1. | 0 to 1 |
| `model` | TEXT | The recipe's model, by catalog id. | – |
| `updated_at` | TEXT | When the row last changed, as UTC text. | – |

## The ai_face_score table

A score per face from each face recipe run.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). | – |
| `face_id` | INTEGER | The face (face.id). | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `value` | REAL | The score. | 0 to 100 |
| `confidence` | REAL | The model's confidence, 0 to 1, where it gives one. | – |

## The ai_face_style table

Looks' answers per face: outfit, style, garments, colors and the rest, one row per list item.

| Column | Type | Meaning |
|---|---|---|
| `face_id` | INTEGER | The face (face.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `person_uuid` | TEXT | Whose face it is (person.uuid). |
| `field` | TEXT | outfit, style, garments, colours, palette, patterns, materials, footwear, accessories, hair, brands, formality, season, era or standout. |
| `value` | TEXT | The answer as the model wrote it; one row per list item. |
| `confidence` | REAL | The model's own confidence; NULL when it gave none. |
| `model` | TEXT | The model, by catalog id. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |

## The ai_face_style_read table

Faces Looks has read, with answers or without.

| Column | Type | Meaning |
|---|---|---|
| `face_id` | INTEGER | The face (face.id). |
| `model` | TEXT | The model that read it, by catalog id. |
| `others` | INTEGER | How many other faces stood inside its body box; 0 when it was alone in the crop. |
| `updated_at` | TEXT | When the row last changed, as UTC text. |
| `heads` | TEXT | The sha256 of the heads that read it; NULL for a vision model or older heads. |

## The ai_face_vector table

A vector per face from each face Embed recipe's version, of the face's crop.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `version_id` | INTEGER | The model version that produced this row (ai_version.id). | – |
| `face_id` | INTEGER | The face (face.id). | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `center_x` | REAL | The face's center as embedded, across; a different one now means the vector is stale. | – |
| `center_y` | REAL | The face's center as embedded, down. | – |
| `size` | REAL | The face's size as embedded. | – |
| `dims` | INTEGER | How many numbers the vector holds; 0 when skipped. | – |
| `vector` | BLOB | The vector, as 16-bit floats; NULL when skipped. | dims × 2 bytes |
| `skip` | TEXT | Why it was skipped, such as Can't crop. | – |

## The ai_file_import table

Every file the command line's import met: what became of it, the photo it made or the one it matched.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The row's number. |
| `run_id` | INTEGER | The run it belongs to (ai_file_import_run.id). |
| `path` | TEXT | The file, as a full path. |
| `paired` | TEXT | The files imported with it as one photo (a Live Photo's movie, a RAW), by semicolons. |
| `size` | INTEGER | The file's size in bytes when it was read. |
| `mtime` | REAL | When the file was last changed, in seconds since 1970. |
| `result` | TEXT | imported, duplicate, skipped or failed. |
| `photo_uuid` | TEXT | The photo it made in Photos. |
| `match_uuid` | TEXT | The photo it matched, for a duplicate. |
| `match_rule` | TEXT | How it matched: size+name, size+date, bytes, record, or this import for a copy of another file in it. |
| `error` | TEXT | Why it failed or was skipped, or a note on how it went in. |
| `texts` | TEXT | Its title, description and keywords: pending, written, or failed with why; empty when none were asked for. |
| `at` | TEXT | When it was recorded, as UTC text. |
| `paired_mtime` | TEXT | When each paired file was last changed, in seconds since 1970, in their order, by semicolons; empty for older rows. |

## The ai_file_import_run table

Each time the command line's import ran: what it was given, and how many files it imported, found already there or failed.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The run's number. |
| `state` | TEXT | running, finished, or stopped when canceled or cut short. |
| `source` | TEXT | The files and folders it was given, one per line. |
| `options` | TEXT | Its options, as JSON. |
| `total` | INTEGER | How many photos it set out to import. |
| `imported` | INTEGER | How many it imported. |
| `duplicate` | INTEGER | How many it left out as already in Photos. |
| `failed` | INTEGER | How many failed. |
| `started_at` | TEXT | When it started, as UTC text. |
| `finished_at` | TEXT | When it ended, as UTC text. |

## The ai_file_import_sending table

The files of an import on their way to Apple Photos; the next import looks for any a stopped run left here.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The row's number. |
| `run_id` | INTEGER | The run sending it (ai_file_import_run.id). |
| `path` | TEXT | The file, as a full path. |
| `paired` | TEXT | The files sent with it as one photo, by semicolons. |
| `size` | INTEGER | The file's size in bytes. |
| `mtime` | REAL | When the file was last changed, in seconds since 1970. |
| `texts` | TEXT | pending when it has a title, description or keywords to write. |
| `at` | TEXT | When it was sent, as UTC text. |
| `paired_mtime` | TEXT | When each paired file was last changed, in seconds since 1970, in their order, by semicolons; empty for older rows. |

## The ai_file_metadata table

What each still's original file says: creator, rights, EXIF facts Apple Photos lacks, and the file's own date, GPS, lens, title, caption and keywords.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `creator` | TEXT | Who made the photo: IPTC By-line, else XMP dc:creator, else EXIF Artist; several joined with "; ". | – |
| `creator_title` | TEXT | The creator's job title: IPTC By-line Title (XMP photoshop:AuthorsPosition). | – |
| `credit` | TEXT | IPTC Credit Line: how the photo is to be credited (XMP photoshop:Credit). | – |
| `source` | TEXT | IPTC Source: who supplied it, such as an agency (XMP photoshop:Source). | – |
| `copyright` | TEXT | The copyright notice: IPTC Copyright Notice, else XMP dc:rights, else EXIF Copyright. | – |
| `usage_terms` | TEXT | IPTC Rights Usage Terms: how the photo may be used (XMP xmpRights:UsageTerms). | – |
| `creator_email` | TEXT | The creator's work email, from IPTC Creator's Contact Info. | – |
| `creator_url` | TEXT | The creator's web address, from IPTC Creator's Contact Info. | – |
| `camera_owner` | TEXT | EXIF CameraOwnerName: the owner the camera was set up with. | – |
| `body_serial` | TEXT | The camera body's serial number: EXIF BodySerialNumber, else the maker's aux serial. | – |
| `lens_serial` | TEXT | The lens's serial number: EXIF LensSerialNumber. | – |
| `software` | TEXT | TIFF Software: the app or firmware that wrote the file. | – |
| `exposure_program` | INTEGER | EXIF ExposureProgram: 1 manual, 2 program, 3 aperture priority, 4 shutter priority, 5 creative, 6 action, 7 portrait, 8 landscape. | – |
| `metering_mode` | INTEGER | EXIF MeteringMode: 1 average, 2 centre-weighted, 3 spot, 4 multi-spot, 5 pattern, 6 partial. | – |
| `exposure_bias` | REAL | EXIF ExposureBiasValue: the exposure compensation, in EV. | EV |
| `taken` | TEXT | The file's own date taken (EXIF DateTimeOriginal, local time: 2025:10:27 21:57:08); photo.created may differ after a date change in Photos. | – |
| `taken_offset` | TEXT | EXIF OffsetTimeOriginal: the file's time zone offset, such as +02:00; NULL when it has none. | – |
| `latitude` | REAL | The file's own GPS latitude, signed degrees. Apple Photos' photo.latitude may differ after you change the location in Apple Photos. | degrees |
| `longitude` | REAL | The file's own GPS longitude, signed degrees. | degrees |
| `altitude` | REAL | The file's own GPS altitude, in metres above sea level. | m |
| `lens` | TEXT | EXIF LensModel, as the file has it. | – |
| `title` | TEXT | The file's own title: IPTC Object Name, else XMP dc:title. A title set in Apple Photos is not written to the file. | – |
| `caption` | TEXT | The file's own caption: IPTC Caption-Abstract, else XMP dc:description, else EXIF ImageDescription, which Apple Photos also takes as the caption. | – |
| `keywords` | TEXT | The file's own keywords, IPTC Keywords, else XMP dc:subject, as a JSON array: read them with json_each(keywords). | – |
| `at` | TEXT | When it was read, as UTC text. | – |
| `ai_mark` | TEXT | A sign in the file that AI made or changed the photo, such as "Content Credentials: Adobe Firefly"; NULL for none. AI Image scores it 9. | – |

## The ai_file_signature table

What File Signature read from each still photo's original file: its container, JPEG tables, color profile and EXIF software.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `reader_version` | INTEGER | File Signature's version that read it. | – |
| `status` | TEXT | ok, no_file (the original is only in iCloud) or failed. | – |
| `error` | TEXT | Why it failed. | – |
| `container` | TEXT | jpeg, heic, png, gif, webp or other. | – |
| `heic_brand` | TEXT | A HEIC's major and compatible brands, such as heic,mif1,MiHE,miaf,MiHB,heic. | – |
| `dqt_hash` | TEXT | The start of a sha256 of all its JPEG quantization tables. | – |
| `dqt_quality` | INTEGER | The JPEG quality those tables suggest, 0…100. | 0–100 |
| `app_markers` | TEXT | The JPEG APP markers it holds, such as APP0,APP1,APP2,APP14. | – |
| `icc_desc` | TEXT | Its color profile's name, such as Display P3. | – |
| `exif_software` | TEXT | EXIF's Software tag. | – |
| `exif_make` | TEXT | EXIF's Make tag. | – |
| `exif_model` | TEXT | EXIF's Model tag. | – |
| `maker_note` | INTEGER | 1 when EXIF holds a maker note. | – |
| `pixel_width` | INTEGER | The original's width, in pixels. | px |
| `pixel_height` | INTEGER | The original's height, in pixels. | px |
| `at` | TEXT | When it was read, as UTC text. | – |

## The ai_fingerprint table

Each photo's fingerprints, from Settings ▸ Duplicates: a 256-bit PDQ hash of its grid thumbnail (pdq), the rotated and mirrored variants chosen (pdq_variants). Photos a few bits apart look alike, at any size.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `reader_version` | INTEGER | The PDQ hasher's version that hashed it. | – |
| `variants` | INTEGER | The rotated and mirrored variants the job asked for, as a bitmask. | – |
| `quality` | INTEGER | PDQ's own quality, 0…100; under 50 the hash is unreliable. | 0–100 |
| `pdq` | BLOB | The 256-bit PDQ hash of the picture as it is, 32 bytes; NULL with no thumbnail. | 32 bytes |
| `pdq_variants` | BLOB | 32 bytes for each further variant in variants, in order. | – |
| `at` | TEXT | When it was hashed, as UTC text. | – |
