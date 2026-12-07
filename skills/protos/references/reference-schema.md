# Database Schema

> The tables and columns copied from Apple Photos in Protos's library.db, and the value_code table.

Applies to Protos 1.0.

This page lists the tables and columns of Protos's database, with each column's type and meaning. The database is a SQLite file named library.db, and you can query it in Data Studio.

The tables named `ai_*` hold what Protos computes and what you add. The other tables, listed on this page, are copied from Apple Photos and rebuilt by every update. Protos changes the Apple Photos library only when you write changes back with File ▸ Write Changes to Apple Photos….

## Where the photo and face tables are listed

- [The photo table](reference-schema-photo.md): its columns and codes have a page of their own.
- [The face table](reference-schema-face.md): its columns and codes have a page of their own.

## Where the ai tables are listed

The `ai_*` tables are split over 4 pages by the letter after `ai_`.

- [Tables a to c](reference-schema-ai-a-c.md): 25 tables, from `ai_activity_user` to `ai_compare_run`.
- [Tables d to f](reference-schema-ai-d-f.md): 41 tables, from `ai_data_version` to `ai_fingerprint`.
- [Tables g to p](reference-schema-ai-g-p.md): 44 tables, from `ai_gem` to `ai_prompt`.
- [Tables q to z](reference-schema-ai-q-z.md): 48 tables, from `ai_rating` to `ai_white_balance`.

## Apple's coded columns and the value_code table

Some columns copied from Apple Photos hold a number that stands for a word: `face.pose`, `face.eyes_state`, `photo.hdr_type` and others. The `value_code` table below holds the words, and each coded column's codes are listed under its table. [Database](database.md#show-words-for-apples-code-numbers) shows how to join it.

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
| `name` | – | The person's name as shown; NULL when unnamed. |
| `is_me` | – | 1 for the person who is you, else 0. |
| `hidden` | – | 1 when the person is hidden in People (person.type −1), else 0. |

## The face_rejected_person table

Faces you told Apple Photos are not a given person.

| Column | Type | Meaning |
|---|---|---|
| `face_id` | INTEGER | The face (face.id). |
| `person_id` | INTEGER | The person it is not (person.id). |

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

## The measure_stats table

How each of Apple's measures is spread over the library, worked out when Protos reads the library, so the sidebar can draw each histogram at once.

| Column | Type | Meaning |
|---|---|---|
| `measure` | TEXT | The measure: a photo column name. |
| `low` | REAL | The lowest value. |
| `high` | REAL | The highest value. |
| `n` | INTEGER | How many photos have a value. |
| `p10` | REAL | The threshold for the bottom tenth, stepping over ties. |
| `p90` | REAL | The threshold for the top tenth, stepping over ties. |
| `histogram` | TEXT | 24 comma-separated bucket counts from low to high. |

## The meta table

Facts about this database: when Protos read the library, which one, on which macOS, its schema version and row counts.

| Column | Type | Meaning |
|---|---|---|
| `key` | TEXT | The fact's name, such as built_at, schema_version, source_library, source_library_id (Apple Photos' own id for the library, which a copy keeps) or count_photos. |
| `value` | TEXT | The fact, as text. |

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

## The photo_fts table

A full-text index over each photo's search words (from term), Apple's caption and spoken words. Search it with MATCH.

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

## The photo_score table

Each AI Studio sidebar run's score by the name the Filter Builder gives it, 0 to 100, with its step, years or unit beside it. A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |

## The photo_shape table

Each photo's shape from width ÷ height, Panorama (2.00 and up) to Vertical Panorama (under 0.50). A temporary view.

| Column | Type | Meaning |
|---|---|---|
| `uuid` | TEXT | The photo (photo.uuid). |
| `aspect_ratio` | BLOB | Width ÷ height, as in photo. |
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

## The place table

Apple's offline place hierarchy for each photo, smallest area first: street, area of interest, city, municipality, region, country.

| Column | Type | Meaning |
|---|---|---|
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). |
| `ordinal` | INTEGER | The level, from 0 for the smallest area upwards. |
| `name` | TEXT | The place's name. |
| `place_type` | INTEGER | Apple's place type code. Known: 7 sea, ocean or fjord; 8 area of interest; 9 lake; 11 island; 12 street; 14 postcode. Others are stored raw. |
| `area` | REAL | The place's area, as Apple gives it. |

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
