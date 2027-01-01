# Database Schema

> The tables and columns copied from Apple Photos in Protos's library.db, and the value_code table.

Applies to Protos 1.0.

This page lists the tables and columns of Protos's database, with each column's type and meaning. The database is a SQLite file named library.db, and you can query it in Data Studio.

The tables named `ai_*` hold what Protos computes and what you add, and every update carries them across. Most other tables, listed on this page, are read from Apple Photos and made again by every update; `meta` and `measure_stats` are Protos's own notes on that read, made with it, and `score` and `embedding` stay empty. The views and `value_code` are made each time the database is opened, from the tables and your answers, and are never stored. A few tables are in the file and can be queried but are not listed, and may change: the `ai_eval*` tables of internal evaluation runs, the weather and ground-height caches (`ai_weather`, `ai_weather_day`, `ai_weather_look`, `ai_ground_elevation`, and the `photo_environment` and `photo_ground` views over them), the `scope` view (the rows of `photo` in the library, for Analytics), and in a library from before place regions, `ai_place_group` and `ai_place_group_member`, which nothing reads now. Protos changes the Apple Photos library only when you write changes back with File ▸ Write Changes to Apple Photos….

## Where the photo and face tables are listed

- [The photo table](reference-schema-photo.md): its columns and codes have a page of their own.
- [The face table](reference-schema-face.md): its columns and codes have a page of their own.

## Where the ai tables are listed

The `ai_*` tables are split over 4 pages by the letter after `ai_`.

- [Tables a to c](reference-schema-ai-a-c.md): 26 tables, from `ai_activity_user` to `ai_compare_run`.
- [Tables d to f](reference-schema-ai-d-f.md): 42 tables, from `ai_data_version` to `ai_fingerprint`.
- [Tables g to p](reference-schema-ai-g-p.md): 48 tables, from `ai_gem` to `ai_prompt`.
- [Tables q to z](reference-schema-ai-q-z.md): 49 tables, from `ai_rating` to `ai_white_balance`.

## Apple's coded columns and the value_code table

Some columns copied from Apple Photos hold a number that stands for a word: `face.pose`, `face.eyes_state`, `photo.hdr_type` and others. The `value_code` table below holds the words, and each coded column's codes are listed under its table. [Database](database.md#show-words-for-apples-code-numbers) shows how to join it.

## The activity_group table

Every activity the Activities recipe knows, with its group. A temporary view.

| Column | Meaning |
|---|---|
| `tag` | An activity. |
| `grp` | Its group: Sport, Social, Travel or Everyday. |

## The activity_photo table

The activities each photo shows: yours from Assign Tags first, else the Activities recipe's latest answer. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `tags` | – | The activities, joined by "; "; empty for Not Applicable. |
| `source` | – | you for yours, model for the recipe's. |

## The activity_tag table

activity_photo with one row per activity, its group and its place in the photo's list. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `tag` | – | One activity. |
| `grp` | – | Its group: Sport, Social, Travel or Everyday. |
| `rank` | – | Its place in the photo's list, from 1. |
| `source` | – | you for yours, model for the recipe's. |

## The album table

Apple Photos' own albums, Smart Albums and folders, read from Apple Photos and never written to it.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | Apple Photos' own number for the album (Z_PK); a Smart Album's album rule names another by uuid. |
| `uuid` | TEXT | Apple Photos' identifier for the album. |
| `cloud_guid` | TEXT | Apple Photos' other identifier for the album (ZCLOUDGUID); a Smart Album's album rule names an album by it. |
| `title` | TEXT | The album's name in Photos. |
| `kind` | TEXT | album, smart (a Smart Album) or folder. |
| `parent_id` | INTEGER | The folder it is in (album.id), NULL at the top level. |
| `position` | INTEGER | Its place among the albums and folders of its folder, as Apple Photos orders them. |
| `created_at` | TEXT | When it was made, UTC. |
| `photos` | INTEGER | How many photos are in it (an album only). |
| `rules` | TEXT | A Smart Album's rules as JSON: match, then each rule's key, type, value, value2 and op, as Apple Photos stores them. |
| `rules_raw` | BLOB | A Smart Album's rules as Apple Photos stores them, a protobuf. |

## The contributor table

The people in your Shared Library who added photos: their names as Apple Photos shows them, never their email or phone. You are is_me.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | This database's number for the contributor; it can change. |
| `uuid` | TEXT | Apple Photos' id for the participant, the same across rebuilds. |
| `given_name` | TEXT | Their given name, as Apple Photos shows it. |
| `family_name` | TEXT | Their family name, as Apple Photos shows it. |
| `is_me` | INTEGER | 1 for you. |

## The embedding table

Not used in this version of Protos; model vectors are in ai_vector.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `model` | TEXT | The model that made it. |
| `dims` | INTEGER | The vector's length. |
| `vector` | BLOB | The vector, as raw bytes. |

## The face_group table

Apple Photos' detected face groups, as Apple Photos stores them.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The group's number. |
| `uuid` | TEXT | Apple Photos' own identifier for the group. |
| `person_id` | INTEGER | The person the group belongs to (person.id). |
| `key_face` | INTEGER | The face Apple Photos shows for the group (face.id). |
| `unnamed_face_count` | INTEGER | How many of its faces have no name. |

## The face_person table

Who each face is: one row per visible human face, your Name Faces answers first.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo (photo.uuid). |
| `face_id` | INTEGER | The face (face.id). |
| `person_uuid` | – | The person (person.uuid, or one you made in Name Faces); NULL for a face in no one. |
| `answer` | TEXT | Your Name Faces answer on the face: name or stranger; NULL when you gave none. |
| `name` | – | The person's name as shown; NULL when unnamed. |
| `is_me` | – | 1 for the person who is you, else 0. |
| `hidden` | – | 1 when the person is hidden in People (person.type −1), else 0. |

## The face_person_shown table

Who each face is, as Analytics reads it: face_person less people you hid in Apple Photos and faces dated before the person's birth. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo (photo.uuid). |
| `face_id` | INTEGER | The face (face.id). |
| `person_uuid` | – | The person (person.uuid, or one you made in Name Faces); NULL for a face in no one. |
| `answer` | TEXT | Your Name Faces answer on the face: name or stranger; NULL when you gave none. |
| `name` | – | The person's name as shown; NULL when unnamed. |
| `is_me` | – | 1 for the person who is you, else 0. |
| `hidden` | – | Always 0: the faces of hidden people are left out. |

## The face_rejected_person table

Faces you told Apple Photos are not a given person.

| Column | Type | Meaning |
|---|---|---|
| `face_id` | INTEGER | The face (face.id). |
| `person_id` | INTEGER | The person it is not (person.id). |

## The face_who table

Your Name Faces answers that name someone: the face and the person. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `face_id` | INTEGER | The face (face.id). |
| `person_uuid` | – | Who it is (person.uuid or ai_person.uuid). |

## The faceprint_vector table

Apple's face print for each face, decoded: a 128-number vector, for telling people apart. Faces Apple saw only from behind have none.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `face_id` | INTEGER | The face this print is for (face.id). | – |
| `kind` | TEXT | face, or animal for a pet. The two are different spaces: compare a print only with prints of the same kind. | – |
| `dims` | INTEGER | The vector's length: 128. | – |
| `vector` | BLOB | 128 float32 numbers, little-endian, L2-normalized. The same person scores a cosine of about 0.8, different people about 0.6. | 128 floats |

## The landmark table

Apple's areas of interest placed on the map from the photos tagged with them: one row per name and place, with a center and a radius.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The row's number. |
| `name` | TEXT | The area of interest's name, as Apple gives it; two places of one name are two rows. |
| `place_type` | INTEGER | Apple's place type code: 8, area of interest. |
| `latitude` | REAL | The median latitude of its photos. |
| `longitude` | REAL | The median longitude of its photos. |
| `radius_m` | REAL | How far its photos spread from the center, in meters: the 90th percentile, capped by Apple's area, at least 50. |
| `area_m2` | REAL | Apple's area for it, in square meters. |
| `photos` | INTEGER | Located photos tagged with it. |
| `country_code` | TEXT | The country most of its photos are in. |
| `city` | TEXT | The city most of its photos are in. |
| `source` | TEXT | Where it comes from: apple, Apple's reverse geocode. |

## The me_person table

The person who is you: the one chosen in Settings ▸ People, else the one Apple Photos marks as you. A temporary view.

| Column | Meaning |
|---|---|
| `person_uuid` | Your person (person.uuid or ai_person.uuid). |

## The measure_stats table

How each of Apple's measures is spread over the library, worked out when Protos reads the library, so the sidebar can draw each histogram at once.

| Column | Type | Meaning |
|---|---|---|
| `measure` | TEXT | The measure: a photo column name. |
| `low` | REAL | The lowest value. |
| `high` | REAL | The highest value. |
| `n` | INTEGER | How many photos have a value; empty while photos are left out. |
| `p10` | REAL | The threshold for the bottom tenth, stepping over ties. |
| `p90` | REAL | The threshold for the top tenth, stepping over ties. |
| `histogram` | TEXT | 24 comma-separated bucket counts from low to high; empty while photos are left out. |

## The meta table

Facts about this database: when Protos read the library, which one, on which macOS, its schema version and row counts.

| Column | Type | Meaning |
|---|---|---|
| `key` | TEXT | The fact's name, such as built_at, schema_version, source_library, source_library_id (Apple Photos' own id for the library, which a copy keeps) or count_photos. |
| `value` | TEXT | The fact, as text. |

## The people_all table

Every person: Apple Photos' people, then the ones you made in Name Faces. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The person's number; face.person_id points here. |
| `uuid` | TEXT | Apple Photos' own identifier for the person. |
| `name` | – | The full name, where you gave one. |
| `display_name` | TEXT | The name Apple Photos shows. |
| `type` | INTEGER | Whether this person is a favorite or hidden in People (ZTYPE): -1 hidden; 0 neither; 1 favorite. Decoded from your library; Apple documents none of these codes. Join value_code for the words. |
| `face_count` | INTEGER | How many faces Apple Photos gives this person. |
| `detection_type` | INTEGER | What Apple Photos found here: a person, a dog or a cat (ZDETECTIONTYPE): 1 a person; 3 a dog; 4 a cat. Decoded from your library; Apple documents none of these codes. Join value_code for the words. |

## The people_own table

The people you made in Name Faces. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `uuid` | TEXT | The person's id (ai_person.uuid). |
| `name` | – | The name you gave. |

## The people_photos table

Apple Photos' people, as person lists them. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The person's number; face.person_id points here. |
| `uuid` | TEXT | Apple Photos' own identifier for the person. |
| `name` | TEXT | The full name, where you gave one. |
| `display_name` | TEXT | The name Apple Photos shows. |
| `type` | INTEGER | Whether this person is a favorite or hidden in People (ZTYPE): -1 hidden; 0 neither; 1 favorite. Decoded from your library; Apple documents none of these codes. Join value_code for the words. |
| `face_count` | INTEGER | How many faces Apple Photos gives this person. |
| `detection_type` | INTEGER | What Apple Photos found here: a person, a dog or a cat (ZDETECTIONTYPE): 1 a person; 3 a dog; 4 a cat. Decoded from your library; Apple documents none of these codes. Join value_code for the words. |

## The person table

Every person Apple Photos knows, named or not.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER | The person's number; face.person_id points here. |
| `uuid` | TEXT | Apple Photos' own identifier for the person. |
| `name` | TEXT | The full name, where you gave one. |
| `display_name` | TEXT | The name Apple Photos shows. |
| `type` | INTEGER | Whether this person is a favorite or hidden in People (ZTYPE): -1 hidden; 0 neither; 1 favorite. Decoded from your library; Apple documents none of these codes. Join value_code for the words. |
| `verified_type` | INTEGER | Whether Apple Photos found this person or you confirmed them (ZVERIFIEDTYPE): -2 merged into another person; 0 found by Apple Photos, not confirmed; 1 confirmed by you: named or hidden; 2 not decoded; Apple documents none of these codes. Decoded from your library; Apple documents none of these codes. Join value_code for the words. |
| `detection_type` | INTEGER | What Apple Photos found here: a person, a dog or a cat (ZDETECTIONTYPE): 1 a person; 3 a dog; 4 a cat. Decoded from your library; Apple documents none of these codes. Join value_code for the words. |
| `face_count` | INTEGER | How many faces Apple Photos gives this person. |
| `key_face` | INTEGER | The face Apple Photos shows for the person (face.id). |
| `manual_order` | INTEGER | A favorite's place in Apple Photos' People. |
| `merge_target_id` | INTEGER | The person this one was merged into (person.id); NULL when none. |
| `merge_confidence` | REAL | Apple Photos' confidence in a merge it suggests, 0 when none. |
| `me_confidence` | REAL | Apple Photos' confidence that this person is you: 1 for the one it marks, else 0. |

### The codes of person.detection_type

| Code | Words | Certainty |
|---|---|---|
| 1 | person | decoded |
| 3 | dog | decoded |
| 4 | cat | decoded |

### The codes of person.type

| Code | Words | Certainty |
|---|---|---|
| -1 | hidden | decoded |
| 0 | neither | decoded |
| 1 | favorite | decoded |

### The codes of person.verified_type

| Code | Words | Certainty |
|---|---|---|
| -2 | merged into another person | decoded |
| 0 | found by Photos | decoded |
| 1 | confirmed by you | decoded |
| 2 | code 2 | unknown |

## The person_pair table

Pairs of people Apple Photos relates: a merge it suggests but you have not confirmed, or one ruled out.

| Column | Type | Meaning |
|---|---|---|
| `person_id` | INTEGER | One person (person.id), the lower number of the two. |
| `other_id` | INTEGER | The other person (person.id). |
| `kind` | TEXT | candidate: Apple Photos suggests they are the same person, unconfirmed. invalid: ruled out. |

## The photo_album table

Which photos are in each of Apple Photos' albums. Smart Albums have no rows: Apple Photos keeps only their rules.

| Column | Type | Meaning |
|---|---|---|
| `album_id` | INTEGER | The album (album.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `position` | INTEGER | The photo's place in the album, as Apple Photos orders it. |

## The photo_contributor table

Who added each Shared Library photo: one row per photo per contributor; a photo may list two.

| Column | Type | Meaning |
|---|---|---|
| `contributor_id` | INTEGER | Who added it (contributor.id). |
| `photo_uuid` | TEXT | The photo (photo.uuid). |

## The photo_duplicate table

Each photo Duplicates lists, one row each, with its group: how alike the copies look, how much of their metadata is the same, and what the whole group shares. Hidden and deleted copies are in no score or count. A temporary view, worked out as it is read; each pair's bits and cosine are in ai_duplicate_pair.

| Column | Type | Meaning |
|---|---|---|
| `group_id` | – | The group's number, ai_duplicate_group's at the near tier; at 100 % each picture has its own. Made anew with the groups, so never save it. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `copies` | – | How many copies the group shows, this one included. |
| `image_likeness` | – | How alike it and its nearest copy look, 0 to 100. 100 means that every pixel is the same, 99 equal fingerprints; 90 and up the same picture saved again, 70 and up the same picture edited, below that the same scene. |
| `group_image_likeness` | – | image_likeness of the two least alike copies of the group; 69 also stands for 69 or less. |
| `metadata_likeness` | – | Of the 15 facts named here that it or its nearest copy has, the share that are exactly the same, 0 to 100, rounded down, so 100 means every one; NULL when neither has any. The facts: date, camera, lens, ISO, aperture, shutter speed, focal length, place, altitude, title, caption, keywords, rating, favorite and albums. |
| `group_metadata_likeness` | – | metadata_likeness of the two copies of the group that share the least. |
| `metadata_missing` | – | How many of those 15 facts only one of it and its nearest copy has. |
| `metadata_conflicts` | – | How many of those 15 facts both have, but not the same. |
| `same_date` | – | 1 when every copy was taken at the same second, 0 when they differ or some have no date, NULL when none has. |
| `same_camera` | – | The same for the camera model. |
| `same_place` | – | The same for the place, to about 11 m. |
| `same_size` | – | The same for the width and height in pixels. |
| `same_format` | – | The same for the file format. |
| `same_live` | – | 1 when all of the copies are Live Photos or none is, 0 when they are mixed. |
| `status` | – | Where Duplicates has the group: remaining, skipped or done. |

## The photo_fts table

A full-text index over each photo's search words (from term), Apple's caption and spoken words. Search it with MATCH fts_cjk('…'), which finds Chinese and Japanese words inside longer ones.

| Column | Meaning |
|---|---|
| `terms` | Apple's search words for the photo, then its caption and spoken words. |
| `uuid` | The photo (photo.uuid). |

## The photo_keyword table

The keywords each photo has in Photos, one row each.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo (photo.uuid). |
| `keyword` | TEXT | One keyword, as Apple Photos spells it; compared without case. |

## The photo_person table

Who is in each photo: one row per photo per person, every visible human face counted, your Name Faces answers over Apple Photos', pets left out. A photo whose faces are in no one has one row with person_uuid NULL. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo (photo.uuid). |
| `person_uuid` | – | The person (person.uuid, or one you made in Name Faces); NULL for a face in no one. |
| `name` | – | The person's name as shown; NULL when unnamed. |
| `is_me` | – | 1 for the person who is you, else 0. Set in Settings ▸ People ▸ Me, else the one Apple Photos marks. |

## The photo_pixels table

Whether each photo's original has been read for the pixel comparison of Duplicates, and its digests while they hold. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `state` | – | ok while the digests hold, unchecked when none was made yet or the photo changed since, else why it can't be compared. |
| `medium` | – | still, live or video. A Live Photo is compared with its video, and a video by its file alone. |
| `bytes` | – | The original's size, in bytes. |
| `reason` | TEXT | With ok and no pixel digest, why. |
| `decoder` | TEXT | The macOS build that decoded the picture. |
| `file` | – | SHA-256 of the whole file. |
| `pixels` | – | SHA-256 of the picture; NULL when only the whole file can be compared. |
| `video` | – | SHA-256 of a Live Photo's whole video file. |
| `picture` | – | Equal for two photos that are the same picture, pixel for pixel, and the same video, byte for byte; NULL while that isn't known. |
| `number` | – | The same as a number, from which a group's own is made where only equal pictures are asked for. |

## The photo_score table

Each AI Studio sidebar run's score by the name the Filter Builder gives it, 0 to 100, with its step, years or unit beside it: a column or a few per run, so its columns differ from library to library. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |

## The photo_shape table

Each photo's shape from width ÷ height, Panorama (2.00 and up) to Vertical Panorama (under 0.50). A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `uuid` | TEXT | The photo (photo.uuid). |
| `aspect_ratio` | – | Width ÷ height, as in photo. |
| `shape` | – | Its shape from width ÷ height: Panorama, Landscape, Square, Portrait or Vertical Panorama. |

## The photo_text table

OCR: the text read off each photo, one row per photo.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `text` | TEXT | The text, one line of the photo per line. |
| `language` | TEXT | The language Apple detected, such as en-US. |
| `source` | TEXT | Who read it: apple. |

## The photo_text_line table

Each line of photo_text with where it sits on the photo: four corners, one row per line.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `line` | INTEGER | Which line of photo_text.text, from 0, split on line breaks. |
| `block` | INTEGER | The block Apple read the line in, from 0; lines in one block belong together. |
| `text` | TEXT | The line's text, as in photo_text. |
| `x1` | REAL | Top-left corner across, 0 to 1 of the photo as shown, from the left. |
| `y1` | REAL | Top-left corner down, 0 to 1 from the top. |
| `x2` | REAL | Top-right corner across. |
| `y2` | REAL | Top-right corner down. |
| `x3` | REAL | Bottom-right corner across. |
| `y3` | REAL | Bottom-right corner down. |
| `x4` | REAL | Bottom-left corner across. |
| `y4` | REAL | Bottom-left corner down. |
| `source` | TEXT | Who read it: apple. |

## The photo_trip table

Which photos are in each of Apple Photos' trips, trashed and hidden ones too, as with albums.

| Column | Type | Meaning |
|---|---|---|
| `trip_id` | INTEGER | The trip (trip.id). |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `extended` | INTEGER | 1 when the photo is in Apple's shorter pick of the trip's photos. |

## The photo_view table

One row per photo with friendly columns: the view the command-line tool's --where, --directory-sql, --filename-sql and --keyword-sql options read. Lists are one text, joined by commas. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `uuid` | TEXT | The photo's id in Photos. |
| `original_name` | – | The file's name when imported, with its extension (IMG_1234.HEIC). |
| `original_stem` | – | original_name without its extension (IMG_1234). |
| `created` | – | When it was taken, local time: 2024-01-01 12:00:00. |
| `created_utc` | – | When it was taken, UTC. |
| `tz_offset` | – | Its time zone's offset from UTC, in seconds. |
| `year` | – | Year taken, four digits: 2024. |
| `month` | – | Month taken, two digits: 03. |
| `month_name` | – | Month taken, in words: March. |
| `day` | – | Day of the month taken, two digits: 14. |
| `date` | – | The day taken: 2024-01-01. |
| `time` | – | The time taken: 15.42.07 (dots, safe in a file name). |
| `added` | – | When it was added to Photos, UTC. |
| `kind` | – | photo or video. |
| `title` | – | Its title in Photos. |
| `description` | – | Its caption in Photos. |
| `keywords` | – | Its keywords in Photos. |
| `persons` | – | Named people on it, largest face first. |
| `albums` | – | The Photos albums it is in. |
| `album` | TEXT | The first of albums, by name; empty when in none. |
| `own_albums` | – | Your albums in Protos that hold it. |
| `ai_albums` | – | The AI Albums it is in, as stored. |
| `labels` | – | Apple's scene labels for it (beach, dog, sunset). |
| `rating` | – | Your rating in Protos: 1 to 5 stars, 0 none, -1 marked for deletion. |
| `favorite` | – | 1 when a favorite in Photos. |
| `hidden` | – | 1 when hidden in Photos. |
| `place_country` | TEXT | Country, from Photos' place. |
| `place_state` | TEXT | State or region. |
| `place_city` | TEXT | City or town. |
| `place` | TEXT | The most precise place name Photos has. |
| `latitude` | – | Latitude, or NULL. |
| `longitude` | – | Longitude, or NULL. |
| `camera` | – | Camera make and model. |
| `lens` | – | Lens model. |
| `width` | – | Width in pixels. |
| `height` | – | Height in pixels. |
| `file_size` | – | The original's size in bytes. |
| `duration` | – | A video's length in seconds. |
| `edited` | – | 1 when edited in Photos. |
| `edited_at` | – | When it was last edited in Photos, UTC, or NULL. |
| `aesthetics` | REAL | Apple's aesthetic score, 0 to 100. |
| `curation` | REAL | Apple's curation score, 0 to 100. |
| `iconic` | REAL | Apple's iconic score, 0 to 100; −1 or −2 when it gave none. |
| `in_library` | – | 1 for a photo the library shows: not trashed, hidden or only in an iCloud link. |
| `live` | – | 1 for a Live Photo. |
| `portrait` | – | 1 for a Portrait-mode photo. |
| `panorama` | – | 1 for a panorama. |
| `screenshot` | – | 1 for a screenshot. |
| `screen_recording` | – | 1 for a screen recording. |
| `slow_mo` | – | 1 for a slow-motion video. |
| `time_lapse` | – | 1 for a time-lapse video. |
| `selfie` | – | 1 for a photo from the front camera. |
| `hdr` | – | 1 when the camera recorded HDR. |
| `burst` | – | 1 for a photo in a burst. |
| `raw` | – | 1 for a RAW+JPEG pair. |
| `local` | – | 1 when the original is on this Mac, 0 when only in iCloud. |
| `file_type` | – | The original's file type (public.heic, com.sony.arw-raw-image). |

## The place table

Apple's offline place hierarchy for each photo, smallest area first: street, area of interest, city, municipality, region, country.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `ordinal` | INTEGER | The level, from 0 for the smallest area upwards. |
| `name` | TEXT | The place's name. |
| `place_type` | INTEGER | Apple's place type code. Known: 7 sea, ocean or fjord; 8 area of interest; 9 lake; 11 island; 12 street; 14 postcode. Others are stored raw. |
| `area` | REAL | The place's area, as Apple gives it. |

## The recipe_answer table

Each recipe's latest answer per photo or face and field, from ordinary runs only. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `recipe` | TEXT | The recipe's key (ai_model.key). |
| `recipe_name` | TEXT | The recipe's name as shown. |
| `item_kind` | – | photo or face. |
| `item_id` | TEXT | The photo's uuid, or the face's id as text. |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `field` | – | A Describe recipe's field; empty for a score or a class. |
| `value` | – | The answer: a score (0 to 100), a class or a text. |
| `confidence` | – | How sure the run was, 0 to 1; NULL where it gives none. |
| `version_id` | – | The run that gave it (ai_version.id). |

## The sceneprint table

Apple's scene fingerprint for each photo: a 768-number vector, for finding similar photos.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `dims` | INTEGER | The vector's length: 768. | – |
| `vector` | BLOB | 768 float32 numbers, little-endian, L2-normalized. | 768 floats |

## The score table

Not used in this version of Protos; model scores are in ai_score.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `name` | TEXT | What was scored. |
| `value` | REAL | The score. |

## The term table

Search words Apple's index holds for each photo, with the lexicon category that says what kind of word it is.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `term` | TEXT | The word. |
| `category` | INTEGER | Apple's lexicon category: 4120 OCR words, 4000 scene labels, 1xxx and 2xxx places and people. A word in two categories is two rows. |

## The trip table

Apple Photos' own trips and short trips, the days Apple groups into one; read from Apple Photos, never written to it.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `id` | INTEGER | Apple Photos' own number for the trip (Z_PK); it changes when Apple Photos works its trips out again. | – |
| `uuid` | TEXT | Apple Photos' identifier for the trip (ZUUID), which a trip subject names, since id changes. | – |
| `kind` | TEXT | trip, or short for Apple's shorter trips (ZTYPE 2). | – |
| `title` | TEXT | Apple's date line for the trip. | – |
| `subtitle` | TEXT | Its places, as Apple writes them. | – |
| `start_at` | TEXT | When the trip starts, in UTC. | – |
| `end_at` | TEXT | When it ends, in UTC. | – |
| `start_tz` | INTEGER | The time zone where the trip starts, as an offset from UTC. | s |
| `end_tz` | INTEGER | The time zone where the trip ends, as an offset from UTC. | s |
| `key_photo` | TEXT | Apple's key photo for the trip (photo.uuid); set on about half. | – |
| `promotion` | REAL | Apple Photos' promotion score for the trip (ZPROMOTIONSCORE); Apple documents none of it. | – |
| `visibility` | INTEGER | Apple Photos' visibility state for the trip (ZVISIBILITYSTATE), not decoded: large recent trips have 1 too, so it is not read as hidden. | – |
| `photos` | INTEGER | How many photos it holds (photo_trip). | – |

## The value_code table

The words for Apple's coded columns, one row per code: join it on the table, the column and the code. The app makes it from what it decoded each time it opens the library; Apple documents none of these codes.

| Column | Type | Meaning |
|---|---|---|
| `table_name` | TEXT | The table the coded column is in: face, person or photo. |
| `column_name` | TEXT | The coded column, such as pose or eyes_state. |
| `code` | INTEGER | The number the column holds. |
| `label` | TEXT | What the code means, in the words Info shows; "code N" where it is not decoded. |
| `certainty` | TEXT | How sure the meaning is: decoded, likely (one outside source agrees), group (codes not told apart), guess or unknown. |
