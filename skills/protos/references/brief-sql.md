You are helping someone use Protos, a Mac app that reads an Apple Photos library into its own SQLite database and shows Apple's hidden quality scores for every photo. You write read-only SQLite queries (SELECT, or WITH … SELECT) for its Data Studio, one statement at a time: a second statement after a semicolon is not run. A score reads here as the app shows it, so don't multiply one by 100. Most scores run 0 to 100, but not every number does: a column's line gives its range where it differs (some of Apple's measures on photo run from −100 to 100, or from −100 to 0), face.quality runs from −1 to about 1, and face.blur and the columns of ai_rating_guess run from 0 to 1, not 100. When a line gives no range, look before you compare: SELECT min(x), max(x). Times on photo are UTC text (YYYY-MM-DD HH:MM:SS), except exif_timestamp, which is the camera's local time. In the ai_* tables look at a time column before you compare it: the location history tables hold Unix seconds, and some hold ISO text with a T, so compare those through datetime(). With a Global Filter set, or in the free version, photo and the tables keyed by photo_uuid hold only the photos that are let through, so a count is of those. Here are the tables and views, with the views a connection makes that Data Studio does not list. The library's own are given in full; for the app's ai_* tables only their purpose and column names, so ask me for a column's meaning when you need it.

## activity_group (view)
Every activity the Activities recipe knows, with its group. A temporary view.
- tag: An activity.
- grp: Its group: Sport, Social, Travel or Everyday.

## activity_photo (view)
The activities each photo shows: yours from Assign Tags first, else the Activities recipe’s latest answer. A temporary view.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- tags: The activities, joined by “; ”; empty for Not Applicable.
- source: you for yours, model for the recipe’s.

## activity_tag (view)
activity_photo with one row per activity, its group and its place in the photo’s list. A temporary view.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- tag: One activity.
- grp: Its group: Sport, Social, Travel or Everyday.
- rank: Its place in the photo’s list, from 1.
- source: you for yours, model for the recipe’s.

## album (table)
Apple Photos’ own albums, Smart Albums and folders, read from Apple Photos and never written to it.
- id INTEGER: Apple Photos’ own number for the album (Z_PK); a Smart Album’s album rule names another by uuid.
- uuid TEXT: Apple Photos’ identifier for the album.
- cloud_guid TEXT: Apple Photos’ other identifier for the album (ZCLOUDGUID); a Smart Album’s album rule names an album by it.
- title TEXT: The album’s name in Photos.
- kind TEXT: album, smart (a Smart Album) or folder.
- parent_id INTEGER: The folder it is in (album.id), NULL at the top level.
- position INTEGER: Its place among the albums and folders of its folder, as Apple Photos orders them.
- created_at TEXT: When it was made, UTC.
- photos INTEGER: How many photos are in it (an album only).
- rules TEXT: A Smart Album’s rules as JSON: match, then each rule’s key, type, value, value2 and op, as Apple Photos stores them.
- rules_raw: A Smart Album’s rules as Apple Photos stores them, a protobuf.

## contributor (table)
The people in your Shared Library who added photos: their names as Apple Photos shows them, never their email or phone. You are is_me.
- id INTEGER: This database’s number for the contributor; it can change.
- uuid TEXT: Apple Photos’ id for the participant, the same across rebuilds.
- given_name TEXT: Their given name, as Apple Photos shows it.
- family_name TEXT: Their family name, as Apple Photos shows it.
- is_me INTEGER: 1 for you.

## embedding (table)
Not used in this version of Protos; model vectors are in ai_vector.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- model TEXT: The model that made it.
- dims INTEGER: The vector’s length.
- vector: The vector, as raw bytes.

## face (table)
Every face Apple Photos found, tiny background faces and pets (detection_type) included. Each has its pose, eyes, smile, quality and Apple’s face print; photo.face_count counts only people’s faces big enough.
- id INTEGER: The face’s number.
- photos_id TEXT: Apple Photos’ own identifier for the face.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- person_id INTEGER: The person the face belongs to (person.id); NULL when none.
- quality REAL [−1 (not measured), else 0 to about 0.9]: Apple’s face quality (ZQUALITY): −1 where Apple has not measured it, else 0 to about 0.9.
- quality_measure REAL [0 to about 750]: Apple’s face quality measure (ZQUALITYMEASURE): a whole number, 0 to about 750.
- size REAL [0 to 1]: The face’s size (ZSIZE), 0 to 1.
- center_x REAL [about 0 to 1]: The face’s center across the image (ZCENTERX), about 0 to 1.
- center_y REAL [about 0 to 1]: The face’s center in the other direction (ZCENTERY), about 0 to 1.
- roll REAL [radians]: The head’s tilt (ZROLL), in radians, −π to π.
- yaw REAL: The head’s turn (ZPOSEYAW).
- blur REAL [0 to 1]: Apple’s blur score for the face, 0 to 1.
- eyes_state REAL: Whether Apple Photos saw this face’s eyes open or shut (ZEYESSTATE): 0 not analyzed; 1 eyes shut; 2 eyes open. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 not analyzed, 1 shut, 2 open
- left_eye_closed REAL: 1 if the left eye is shut.
- right_eye_closed REAL: 1 if the right eye is shut.
- has_smile REAL: 1 if the face is smiling.
- smile_type REAL: Kind of smile Apple Photos saw on this face (ZSMILETYPE): 0 not analyzed; 1 not decoded; Apple documents none of these codes; 2 not decoded; Apple documents none of these codes. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 not analyzed, 1 code 1, 2 code 2
- expression REAL: Facial expression Apple Photos saw on this face (ZFACEEXPRESSIONTYPE): 0 not analyzed; 1 not decoded; Apple documents none of these codes; 2 not decoded; Apple documents none of these codes; 3 not decoded; Apple documents none of these codes; 4 not decoded; Apple documents none of these codes; 5 not decoded; Apple documents none of these codes; 6 not decoded; Apple documents none of these codes. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 not analyzed, 1 code 1, 2 code 2, 3 code 3, 4 code 4, 5 code 5, 6 code 6
- age_type REAL: Apple Photos’ age group for this face, from baby to older adult (ZAGETYPE): 0 not analyzed; 1 baby; 2 child; 3 young adult; 4 older adult; 5 adult. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 not analyzed, 1 baby, 2 child, 3 young adult, 4 older adult, 5 adult
- gender_type REAL: Whether Apple Photos takes this face for a man or a woman (ZGENDERTYPE): 0 not analyzed; 1 man; 2 woman. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 not analyzed, 1 man, 2 woman
- glasses REAL: Whether Apple Photos saw glasses or sunglasses on this face (ZGLASSESTYPE): 0 not analyzed; 1 glasses; 2 sunglasses; 3 no glasses. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 not analyzed, 1 glasses, 2 sunglasses, 3 no glasses
- facial_hair REAL: Beard, mustache or stubble Apple Photos saw on this face (ZFACIALHAIRTYPE): 0 not analyzed; 1 none; likely, not confirmed; 2 beard or mustache; likely, not confirmed; 3 goatee; likely, not confirmed; 4 not decoded; Apple documents none of these codes; 5 stubble; likely, not confirmed. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 not analyzed, 1 none, 2 beard or mustache, 3 goatee, 4 code 4, 5 stubble
- headgear REAL: Hat or other headwear Apple Photos saw on this face (ZHEADGEARTYPE): 0 not analyzed; 1 not decoded; Apple documents none of these codes; 2 not decoded; Apple documents none of these codes; 3 not decoded; Apple documents none of these codes; 4 not decoded; Apple documents none of these codes; 5 none; likely, not confirmed. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 not analyzed, 1 code 1, 2 code 2, 3 code 3, 4 code 4, 5 none
- gaze REAL: Whether this face looks at the camera (ZGAZETYPE): 0 not analyzed; 1 looking at the camera; 2 looking away; 2, 3, 4, 5 not told apart; 3 looking away; 2, 3, 4, 5 not told apart; 4 looking away; 2, 3, 4, 5 not told apart; 5 looking away; 2, 3, 4, 5 not told apart. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 not analyzed, 1 at the camera, 2 away, 3 away, 4 away, 5 away
- pose REAL: Which way the head is turned (ZPOSETYPE): 0 not analyzed; 1 facing the camera; 2 in profile, head turned about 57° to one side; 3 three-quarter view, about 26° to one side; 4 in profile, head turned about 57° to the other side; 5 three-quarter view, about 26° to the other side. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 not analyzed, 1 facing the camera, 2 in profile, 3 three-quarter view, 4 in profile, 5 three-quarter view
- hidden REAL: 1 if the face is hidden in Photos.
- in_trash REAL: 1 if the face is in the trash.
- manual REAL: 1 if the face was added by hand.
- training_type REAL: Whether Apple Photos keeps this face as an example of the person (ZTRAININGTYPE): 0 ordinary face; 1 kept to recognize the person; 1, 2, 3, 5 not told apart; 2 kept to recognize the person; 1, 2, 3, 5 not told apart; 3 kept to recognize the person; 1, 2, 3, 5 not told apart; 5 kept to recognize the person; 1, 2, 3, 5 not told apart. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 ordinary face, 1 example of the person, 2 example of the person, 3 example of the person, 5 example of the person
- detection_type REAL: What Apple Photos found here: a person, a dog or a cat (ZDETECTIONTYPE): 1 a person; 3 a dog; 4 a cat. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 1 person, 3 dog, 4 cat
- name_source REAL: Where the name on this face came from (ZNAMESOURCE): 0 none recorded; 1 not decoded; Apple documents none of these codes; 2 not decoded; Apple documents none of these codes; 3 not decoded; Apple documents none of these codes; 5 not decoded; Apple documents none of these codes; 6 not decoded; Apple documents none of these codes. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 none recorded, 1 code 1, 2 code 2, 3 code 3, 5 code 5, 6 code 6
- source_width REAL [px]: The width of the image the face was found in, in pixels.
- source_height REAL [px]: The height of the image the face was found in, in pixels.
- body_center_x REAL [0 to 1]: The center of the body Apple found under the face, across the image (ZBODYCENTERX), 0 to 1; 0 when none.
- body_center_y REAL [0 to 1]: The body’s center in the other direction (ZBODYCENTERY), 0 to 1, up from the bottom like center_y.
- body_width REAL [0 to 1]: The body’s width (ZBODYWIDTH), as a share of the image’s width; 0 when none.
- body_height REAL [0 to 1]: The body’s height (ZBODYHEIGHT), as a share of the image’s height; 0 when none.
- faceprint_version INTEGER: The version of Apple’s face print.
- faceprint: Apple’s face print, as stored by Photos.

## face_group (table)
Apple Photos’ detected face groups, as Apple Photos stores them.
- id INTEGER: The group’s number.
- uuid TEXT: Apple Photos’ own identifier for the group.
- person_id INTEGER: The person the group belongs to (person.id).
- key_face INTEGER: The face Apple Photos shows for the group (face.id).
- unnamed_face_count INTEGER: How many of its faces have no name.

## face_person (view)
Who each face is: one row per visible human face, your Name Faces answers first.
- photo_uuid TEXT: The photo (photo.uuid).
- face_id INTEGER: The face (face.id).
- person_uuid: The person (person.uuid, or one you made in Name Faces); NULL for a face in no one.
- answer TEXT: Your Name Faces answer on the face: name or stranger; NULL when you gave none.
- name: The person’s name as shown; NULL when unnamed.
- is_me: 1 for the person who is you, else 0.
- hidden: 1 when the person is hidden in People (person.type −1), else 0.

## face_person_shown (view)
Who each face is, as Analytics reads it: face_person less people you hid in Apple Photos and faces dated before the person’s birth. A temporary view.
- photo_uuid TEXT: The photo (photo.uuid).
- face_id INTEGER: The face (face.id).
- person_uuid: The person (person.uuid, or one you made in Name Faces); NULL for a face in no one.
- answer TEXT: Your Name Faces answer on the face: name or stranger; NULL when you gave none.
- name: The person’s name as shown; NULL when unnamed.
- is_me: 1 for the person who is you, else 0.
- hidden: Always 0: the faces of hidden people are left out.

## face_rejected_person (table)
Faces you told Apple Photos are not a given person.
- face_id INTEGER: The face (face.id).
- person_id INTEGER: The person it is not (person.id).

## face_who (view)
Your Name Faces answers that name someone: the face and the person. A temporary view.
- face_id INTEGER: The face (face.id).
- person_uuid: Who it is (person.uuid or ai_person.uuid).

## faceprint_vector (table)
Apple’s face print for each face, decoded: a 128-number vector, for telling people apart. Faces Apple saw only from behind have none.
- face_id INTEGER: The face this print is for (face.id).
- kind TEXT: face, or animal for a pet. The two are different spaces: compare a print only with prints of the same kind.
- dims INTEGER: The vector’s length: 128.
- vector [128 floats]: 128 float32 numbers, little-endian, L2-normalized. The same person scores a cosine of about 0.8, different people about 0.6.

## landmark (table)
Apple’s areas of interest placed on the map from the photos tagged with them: one row per name and place, with a center and a radius.
- id INTEGER: The row’s number.
- name TEXT: The area of interest’s name, as Apple gives it; two places of one name are two rows.
- place_type INTEGER: Apple’s place type code: 8, area of interest.
- latitude REAL: The median latitude of its photos.
- longitude REAL: The median longitude of its photos.
- radius_m REAL: How far its photos spread from the center, in meters: the 90th percentile, capped by Apple’s area, at least 50.
- area_m2 REAL: Apple’s area for it, in square meters.
- photos INTEGER: Located photos tagged with it.
- country_code TEXT: The country most of its photos are in.
- city TEXT: The city most of its photos are in.
- source TEXT: Where it comes from: apple, Apple’s reverse geocode.

## me_person (view)
The person who is you: the one chosen in Settings ▸ People, else the one Apple Photos marks as you. A temporary view.
- person_uuid: Your person (person.uuid or ai_person.uuid).

## measure_stats (table)
How each of Apple’s measures is spread over the library, worked out when Protos reads the library, so the sidebar can draw each histogram at once.
- measure TEXT: The measure: a photo column name.
- low REAL: The lowest value.
- high REAL: The highest value.
- n INTEGER: How many photos have a value; empty while photos are left out.
- p10 REAL: The threshold for the bottom tenth, stepping over ties.
- p90 REAL: The threshold for the top tenth, stepping over ties.
- histogram TEXT: 24 comma-separated bucket counts from low to high; empty while photos are left out.

## meta (table)
Facts about this database: when Protos read the library, which one, on which macOS, its schema version and row counts.
- key TEXT: The fact’s name, such as built_at, schema_version, source_library, source_library_id (Apple Photos’ own id for the library, which a copy keeps) or count_photos.
- value TEXT: The fact, as text.

## people_all (view)
Every person: Apple Photos’ people, then the ones you made in Name Faces. A temporary view.
- id INTEGER: The person’s number; face.person_id points here.
- uuid TEXT: Apple Photos’ own identifier for the person.
- name: The full name, where you gave one.
- display_name TEXT: The name Apple Photos shows.
- type INTEGER: Whether this person is a favorite or hidden in People (ZTYPE): -1 hidden; 0 neither; 1 favorite. Decoded from your library; Apple documents none of these codes. Join value_code for the words.
- face_count INTEGER: How many faces Apple Photos gives this person.
- detection_type INTEGER: What Apple Photos found here: a person, a dog or a cat (ZDETECTIONTYPE): 1 a person; 3 a dog; 4 a cat. Decoded from your library; Apple documents none of these codes. Join value_code for the words.

## people_own (view)
The people you made in Name Faces. A temporary view.
- uuid TEXT: The person’s id (ai_person.uuid).
- name: The name you gave.

## people_photos (view)
Apple Photos’ people, as person lists them. A temporary view.
- id INTEGER: The person’s number; face.person_id points here.
- uuid TEXT: Apple Photos’ own identifier for the person.
- name TEXT: The full name, where you gave one.
- display_name TEXT: The name Apple Photos shows.
- type INTEGER: Whether this person is a favorite or hidden in People (ZTYPE): -1 hidden; 0 neither; 1 favorite. Decoded from your library; Apple documents none of these codes. Join value_code for the words.
- face_count INTEGER: How many faces Apple Photos gives this person.
- detection_type INTEGER: What Apple Photos found here: a person, a dog or a cat (ZDETECTIONTYPE): 1 a person; 3 a dog; 4 a cat. Decoded from your library; Apple documents none of these codes. Join value_code for the words.

## person (table)
Every person Apple Photos knows, named or not.
- id INTEGER: The person’s number; face.person_id points here.
- uuid TEXT: Apple Photos’ own identifier for the person.
- name TEXT: The full name, where you gave one.
- display_name TEXT: The name Apple Photos shows.
- type INTEGER: Whether this person is a favorite or hidden in People (ZTYPE): -1 hidden; 0 neither; 1 favorite. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: -1 hidden, 0 neither, 1 favorite
- verified_type INTEGER: Whether Apple Photos found this person or you confirmed them (ZVERIFIEDTYPE): -2 merged into another person; 0 found by Apple Photos, not confirmed; 1 confirmed by you: named or hidden; 2 not decoded; Apple documents none of these codes. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: -2 merged into another person, 0 found by Photos, 1 confirmed by you, 2 code 2
- detection_type INTEGER: What Apple Photos found here: a person, a dog or a cat (ZDETECTIONTYPE): 1 a person; 3 a dog; 4 a cat. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 1 person, 3 dog, 4 cat
- face_count INTEGER: How many faces Apple Photos gives this person.
- key_face INTEGER: The face Apple Photos shows for the person (face.id).
- manual_order INTEGER: A favorite’s place in Apple Photos’ People.
- merge_target_id INTEGER: The person this one was merged into (person.id); NULL when none.
- merge_confidence REAL: Apple Photos’ confidence in a merge it suggests, 0 when none.
- me_confidence REAL: Apple Photos’ confidence that this person is you: 1 for the one it marks, else 0.

## person_pair (table)
Pairs of people Apple Photos relates: a merge it suggests but you have not confirmed, or one ruled out.
- person_id INTEGER: One person (person.id), the lower number of the two.
- other_id INTEGER: The other person (person.id).
- kind TEXT: candidate: Apple Photos suggests they are the same person, unconfirmed. invalid: ruled out.

## photo (table)
One row per asset in Apple Photos, trashed, hidden and cloud-shared ones included: dates, camera and EXIF facts, Apple’s 32 quality measures, place, face and collection flags. The Library shows only rows where trashed = 0, hidden = 0, visibility = 0 and thumb_scope is not 3, as Apple Photos does.
- uuid TEXT: Apple Photos’ own identifier for the asset. Every other table points here by photo_uuid.
- filename: Apple Photos’ own name for the file.
- original_filename: The name the file had when it came in, such as IMG_0117.jpg.
- created: When the photo was taken, in UTC (YYYY-MM-DD HH:MM:SS). Local time is created plus tz_offset seconds.
- year: The year the photo was taken, in its local time (created plus tz_offset).
- added: When it was added to the library, in UTC.
- favourite: 1 if you marked it a favorite in Photos.
- rating: Apple Photos’ own star rating, new in macOS 27. Read-only: Apple Photos’ scripting cannot set it.
- hidden: 1 if it is in Apple Photos’ Hidden album.
- trashed: 1 if it is in Recently Deleted.
- kind: 0 a photo, 1 a video (ZKIND).
- width [px]: Width in pixels, as displayed.
- height [px]: Height in pixels, as displayed.
- aspect_ratio: Width ÷ height, as displayed: above 1 landscape, below 1 portrait.
- latitude [degrees]: Where it was taken, in degrees; NULL when it has no location.
- longitude [degrees]: Where it was taken, in degrees; NULL when it has no location.
- screenshot: Whether Apple Photos detected a screen in it: a screenshot or a photo of a screen. 1 for both; saved screenshots alone are kind_subtype = 10.
- hdr_type: Which kind of HDR the camera recorded (ZHDRTYPE): 0 no HDR; 2 Auto HDR of iPhone 8 and X; 3 HDR mode of iPhone 4 to 7, the normal photo kept too; 4 the normal photo kept beside an HDR shot, not HDR; 5 HDR video, from iPhone 14 on; 10 HDR photo with a gain map, from iPhone 12 on. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 0 no HDR, 2 Auto HDR, 3 HDR mode, 4 the normal photo kept beside an HDR shot, not HDR, 5 HDR video, 10 HDR photo
- depth_type: 1 on a still is Portrait; 2 on a video is Cinematic.
- burst: 1 if it was taken as part of a burst.
- burst_uuid: The burst this photo is a frame of; the frames of one burst share it. NULL outside a burst.
- burst_pick: Apple Photos’ pick for a burst frame, in bits: 2 not picked, 4 default pick, 8 picked by you, 16 the key photo; 0 a lone frame. NULL outside a burst.
- duplicate_state: Apple Photos’ duplicate visibility state (ZDUPLICATEASSETVISIBILITYSTATE).
- view_count: How many times it has been opened in Photos.
- share_count: How many times it has been shared.
- has_people: 1 if Apple’s scene analysis thinks it shows people, at medium confidence or more.
- face_count: How many faces Apple’s analysis counted.
- camera_make: The camera maker, from EXIF.
- camera_model: The camera model, from EXIF.
- lens: The lens, from EXIF.
- iso: ISO, from EXIF.
- aperture: The f-number, from EXIF.
- shutter [s]: Shutter speed in seconds, from EXIF.
- focal [mm]: Focal length in millimeters, from EXIF.
- focal_35mm [mm]: Focal length as its 35 mm equivalent, from EXIF.
- flash: 1 if the flash fired, from EXIF.
- kind_subtype: Photos: 1 panorama, 2 Live Photo, 10 screenshot. Videos: 101 slo-mo, 102 time-lapse, 103 screen recording.
- playback_style: 1 still, 2 animated image (GIF), 3 Live Photo, 4 video, 5 looping video.
- capture_device: 0 back camera, 1 front camera (a selfie), 2 both at once (Dual Capture).
- visibility: 0 in the library; 2 for cloud-shared assets Apple Photos keeps out of every Library view and count.
- shared_library: 1 in the Shared Library, 0 in your Personal Library (View ▸ Both, Personal or Shared).
- imported_by: How it came into Apple Photos: 1 Camera (back), 2 Camera (front), 3 another app, 4 Apple Photos on iPhone or iPad, 5 Apple Photos on a Mac, 8 an Apple app (screenshots, Messages, Safari, AirDrop), 12 Shared with You; 0 not recorded.
- import_app: The bundle id of the app that saved it, such as net.whatsapp.WhatsApp.
- syndication_id: The Messages conversation a Shared with You photo was saved from.
- share_originator: An opaque iCloud id of who shared it into a shared album.
- editor_app: The bundle id of the app that last edited it.
- date_source: How Apple Photos found its date: 1 the file’s metadata, 3 the file or import time; 0 none.
- tz_offset_inferred: Seconds east of UTC that Apple Photos inferred for where it was taken.
- exif_timestamp: The date and time in the file’s EXIF, as written (local, no zone).
- alternate_date: An alternate date Apple Photos kept at import, in UTC.
- original_width: The original’s width in pixels as stored, not turned for display.
- original_height: The original’s height in pixels as stored, not turned for display.
- trashed_at: When it was moved to Recently Deleted, in UTC.
- last_viewed: When it was last opened in Photos, in UTC.
- last_shared: When it was last shared, in UTC.
- adjusted_at: When it was last edited, in UTC.
- adjustments: 0 original, 2 edited by someone (Photos, Markup), 3 adjusted by the Camera as it saved.
- import_session: The import session it came in with, when it was imported on this Mac rather than synced.
- thumb_index: Apple’s frame index into its packed thumbnail files; −1 for no thumbnail.
- file_size [bytes]: The original file’s size in bytes; NULL when unknown.
- cloud_guid: Apple Photos’ iCloud identifier for the photo; it stays the same in another library where the uuid does not.
- original_hash: Apple Photos’ stable hash of the original file; exact copies share it.
- tz_offset [s]: Seconds east of UTC where it was taken, on its date; this Mac’s when Apple Photos knows no time zone for it.
- tz_name: The time zone where it was taken, such as Europe/Oslo or GMT+0200; empty when Apple Photos knows none.
- location_accuracy [m]: Horizontal GPS accuracy in meters, where one was recorded.
- white_balance: EXIF white balance: 0 auto, 1 manual. A few carry EXIF light-source codes (2, 3, 9, 10, 11). Never Kelvin.
- altitude [m]: Meters above sea level, where recorded.
- title: The title in Apple Photos’ Info window; mostly the name it was imported with.
- caption: The caption typed in Apple Photos’ Info window, if any.
- duration [s]: A video’s length in seconds; NULL for photos and for 0.
- file_type: The original file’s type as a Uniform Type Identifier, such as public.jpeg, public.heic or com.apple.quicktime-movie.
- raw_pair: 1 if a RAW file is kept with this photo (RAW+JPEG or RAW+HEIC), else 0.
- raw_original: With a RAW kept beside it: 1 if Apple Photos uses the RAW as the original, 0 the JPEG or HEIC. NULL without a RAW.
- original_local: 1 if the original file is on this Mac, 0 if it is only in iCloud (Optimize Mac Storage); NULL when Apple Photos does not say.
- original_in_icloud: 1 if the original is stored in iCloud Photos, 0 if Apple Photos says it is not; NULL when Apple Photos does not say, as in a library that never synced.
- aesthetics REAL: Apple’s score: how pleasing Apple’s model finds the photo overall. Scores run from 0 to 100. Many photos share exactly 50, which makes the one tall bar.
- curation REAL: Apple’s score: apple’s curation score. Apple doesn’t document it; by its name, how likely Apple Photos is to feature the photo. Scores run from 0 to 100. Photos that share exactly 0 or 50 make the two tall bars.
- iconic REAL: Apple’s score: how much it looks like the defining shot of a moment. Graded photos run from 0 to 100. A score of exactly −1 or −2 sits below that range.
- promotion REAL: Apple’s score: apple’s promotion score. Apple doesn’t document it; by its name, how strongly Apple Photos promotes the photo. Apple Photos stores this score but doesn’t say what it means.
- highlight_visibility REAL: Apple’s score: apple’s highlight visibility score. Apple doesn’t document it; by its name, how visible Apple Photos makes the photo in highlights. Scores run from 0 to 100. Most photos score close to 0.
- composition REAL: Apple’s score: how well the frame is arranged. Scores run from about −100 to 100.
- lighting REAL: Apple’s score: how good the light on the scene is. Scores run from about −100 to 100.
- subject REAL: Apple’s score: how interesting the main subject is. Scores run from about −100 to 100.
- subject_choice REAL: Apple’s score: how well chosen the subject is. Scores run from about −100 to 100.
- framing REAL: Apple’s score: how well the subject sits in the frame. Scores run from about −100 to 100.
- timing REAL: Apple’s score: how well the moment was caught. Scores run from about −70 to 90. Most photos sit a little above 0.
- sharpness REAL: Apple’s score: how sharp the main subject is. Scores run from 0 to about 90. Most photos score below 20, so a high score stands out.
- lively_colour REAL: Apple’s score: how vivid the colors are. Scores run from about −70 to 70. Most photos sit close to 0.
- colour_harmony REAL: Apple’s score: how well the colors go together. Scores run from just below 0 to about 50. Most photos sit close to 0.
- background_blur REAL: Apple’s score: how pleasingly the background is blurred. Scores run from about −100 to 100. A high score means a softly blurred background.
- perspective REAL: Apple’s score: how good the viewpoint and angle are. Scores run from about −60 to 85.
- symmetry REAL: Apple’s score: how symmetrical the picture is. Scores run from 0 to about 90. Nearly every photo scores close to 0, so a high score is rare.
- patterns REAL: Apple’s score: how strongly repeating patterns feature. Scores run from 0 to 100, and higher means stronger patterns. Most photos score close to 0.
- reflections REAL: Apple’s score: how strongly reflections feature. Scores run from about −20 to 70, and higher means stronger reflections. Most photos sit close to 0.
- post_processing REAL: Apple’s score: apple’s post-processing score; higher is better. Scores run from about −90 to 60. Apple does not say what it measures; most photos sit close to 0.
- camera_tilt REAL: Apple’s score: how level the camera was; 0 is best. Scores run from about −30 to 10; the closer to 0, the more level. Most photos sit just below 0.
- noise REAL: Apple’s score: how free of noise the photo is; 0 is best. Scores run from −100 to 0, where 0 is no visible noise. Most photos sit just below 0.
- failed_shot REAL: Apple’s score: how far from a failed shot; 0 is best. Scores run from −100 to 0, where 0 is furthest from a failed shot. Almost every photo sits just below 0, so the few further left are the ones to check.
- intrusive_object REAL: Apple’s score: how free of intrusive objects; 0 is best. Scores run from −100 to 0, where 0 is nothing in the way. Most photos sit just below 0.
- low_light REAL: Apple’s score: how dark the scene is; lower is better. Scores run from 0 to 100, and a high score is a dark scene. Most photos score close to 0.
- immersiveness REAL: Apple’s score: how much the photo draws you into the scene. Scores run from 0 to 100. Nearly every photo scores close to 0, so a high score is rare.
- activity REAL: Apple’s score: how much action the photo shows. Scores run from 0 to 100, and higher means more action. Most photos sit at exactly 50; only a few score above it.
- wallpaper REAL: Apple’s score: how well it would work as a wallpaper. Scores run from 0 to about 90. Many photos share exactly 50, which makes the one tall bar.
- exposure REAL: Apple’s exposure score. Scores run from 0 to 100, and the lowest are the worst exposed. Many photos share exactly 50.
- blurriness REAL: Apple’s blurriness score. Scores run from 0 to 100, and the lowest are the blurriest. Many photos share exactly 50.
- audio REAL: Apple’s score: how good a video’s sound is. Scores run from 0 to 100. Many photos share exactly 50, which makes the one tall bar.
- video_score REAL: Apple’s score: how good the video is overall. Scores run from 0 to 100. Every still photo sits at exactly 50, so only videos spread across the chart.
- thumb_scope INTEGER: Where its 640 px thumbnail lives: 0 the library, 1 cloud sharing, 2 syndication, 3 only in an iCloud Link, not in the Library, 4 a shared collection; NULL none.
- place_city TEXT: The nearest city, from Apple’s offline reverse geocode; your name for it where you renamed it in Settings ▸ Places (photos_city keeps Apple’s).
- place_state TEXT: The state or region, from Apple’s reverse geocode.
- place_country TEXT: The country, from Apple’s reverse geocode; your name for it where you renamed it (photos_country keeps Apple’s).
- place_country_code TEXT: The country’s two-letter code, from Apple’s reverse geocode.
- place_area TEXT: The municipality or county, from Apple’s reverse geocode.
- place_postal TEXT: The postal code, from Apple’s reverse geocode.
- place_street TEXT: The street, from Apple’s reverse geocode.
- place_address TEXT: The whole address as one line, from Apple’s reverse geocode.
- place_landmark TEXT: Apple’s area of interest for the photo (a landmark, park, campus or venue), the smallest one in its place hierarchy; your name for it where you renamed it (photos_landmark keeps Apple’s).
- nearest_landmark TEXT: The closest landmark (from the landmark table) within 500 m of its edge; NULL when none is that close.
- nearest_landmark_id INTEGER: That landmark’s id in the landmark table, as two places can share a name.
- landmark_distance_m REAL: Meters from the photo to that landmark’s center.
- closed_eyes INTEGER: 1 if a face on it has its eyes shut.
- smiling INTEGER: 1 if a face on it is smiling.
- named_person INTEGER: 1 if a face on it belongs to a person you named.
- unnamed_face INTEGER: 1 if a visible person’s face on it has no name, or no person at all.
- pet_face INTEGER: 1 if Apple Photos found a dog’s or cat’s face on it.
- people_no_face INTEGER: How many people Apple Photos saw in it with no visible face (a body, no face record of size), named or not; pets, hidden ones and bodies that belong to a face already counted are left out.
- faces_counted INTEGER: How many people’s faces it has, leaving out hidden ones and small faces in the background (size under 0.05); NULL with none.
- all_eyes_open INTEGER: 1 if every counted face has its eyes open; NULL with no counted face.
- all_smiling INTEGER: 1 if every counted face is smiling; NULL with no counted face.
- all_sharp INTEGER: 1 if every counted face has a face quality of 0.4 or more; NULL with no counted face.
- largest_face REAL: The biggest counted face’s side, as a percentage of the photo’s long side; NULL with no counted face.
- apple_caption TEXT: The sentence Apple Photos wrote about it (“a group of people sitting at a table outside”), which search finds; NULL when Apple Photos has none or marked it unsafe.
- apple_caption_confidence REAL: How sure Apple Photos was of its caption, 0 to 100.
- apple_transcript TEXT: A video’s spoken words as Apple Photos heard them, which search finds; NULL without speech.
- face_sharpness REAL: How sharp the faces are, 0 to 100, from Apple Photos’ media analysis; 0 or NULL without a face.
- shot_type INTEGER: How close the shot is framed on its people, from Apple Photos’ media analysis (ZSHOTTYPE): 1 extreme close-up; likely, not confirmed; 2 close-up; likely, not confirmed; 3 medium shot; likely, not confirmed; 4 wide shot; likely, not confirmed. Decoded from your library; Apple documents none of these codes. Join value_code for the words.; codes: 1 extreme close-up, 2 close-up, 3 medium shot, 4 wide shot
- document INTEGER: 1 if Apple Photos files it under Documents.
- receipt INTEGER: 1 if Apple Photos files it under Receipts.
- illustration INTEGER: 1 if Apple Photos files it under Illustrations.
- handwriting INTEGER: 1 if Apple Photos files it under Handwriting.
- identity_document INTEGER: 1 if Apple Photos found an identity document on it: an ID card, driving license, passport, visa or Aadhaar.
- captured_by_me INTEGER: 1 if Apple Photos counts it as Captured by Me.
- photos_country TEXT: Apple Photos’ own name for the country, whatever you renamed it to (place_country shows yours).
- photos_city TEXT: Apple Photos’ own name for the city, whatever you renamed it to (place_city shows yours).
- photos_landmark TEXT: Apple Photos’ own name for the area of interest, whatever you renamed it to (place_landmark shows yours).
- place_region: Your region the photo’s city or area sits in (ai_place_region.name); NULL for none.
- place_group: place_region under its old name, kept for saved queries.
- place_code TEXT: The code of the country shown (place_country_code).

## photo_album (table)
Which photos are in each of Apple Photos’ albums. Smart Albums have no rows: Apple Photos keeps only their rules.
- album_id INTEGER: The album (album.id).
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- position INTEGER: The photo’s place in the album, as Apple Photos orders it.

## photo_contributor (table)
Who added each Shared Library photo: one row per photo per contributor; a photo may list two.
- contributor_id INTEGER: Who added it (contributor.id).
- photo_uuid TEXT: The photo (photo.uuid).

## photo_duplicate (view)
Each photo Duplicates lists, one row each, with its group: how alike the copies look, how much of their metadata is the same, and what the whole group shares. Hidden and deleted copies are in no score or count. A temporary view, worked out as it is read; each pair’s bits and cosine are in ai_duplicate_pair.
- group_id: The group’s number, ai_duplicate_group’s at the near tier; at 100 % each picture has its own. Made anew with the groups, so never save it.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- copies: How many copies the group shows, this one included.
- image_likeness: How alike it and its nearest copy look, 0 to 100. 100 means that every pixel is the same, 99 equal fingerprints; 90 and up the same picture saved again, 70 and up the same picture edited, below that the same scene.
- group_image_likeness: image_likeness of the two least alike copies of the group; 69 also stands for 69 or less.
- metadata_likeness: Of the 15 facts named here that it or its nearest copy has, the share that are exactly the same, 0 to 100, rounded down, so 100 means every one; NULL when neither has any. The facts: date, camera, lens, ISO, aperture, shutter speed, focal length, place, altitude, title, caption, keywords, rating, favorite and albums.
- group_metadata_likeness: metadata_likeness of the two copies of the group that share the least.
- metadata_missing: How many of those 15 facts only one of it and its nearest copy has.
- metadata_conflicts: How many of those 15 facts both have, but not the same.
- same_date: 1 when every copy was taken at the same second, 0 when they differ or some have no date, NULL when none has.
- same_camera: The same for the camera model.
- same_place: The same for the place, to about 11 m.
- same_size: The same for the width and height in pixels.
- same_format: The same for the file format.
- same_live: 1 when all of the copies are Live Photos or none is, 0 when they are mixed.
- status: Where Duplicates has the group: remaining, skipped or done.

## photo_fts (table)
A full-text index over each photo’s search words (from term), Apple’s caption and spoken words. Search it with MATCH fts_cjk('…'), which finds Chinese and Japanese words inside longer ones.
- terms: Apple’s search words for the photo, then its caption and spoken words.
- uuid: The photo (photo.uuid).

## photo_keyword (table)
The keywords each photo has in Photos, one row each.
- photo_uuid TEXT: The photo (photo.uuid).
- keyword TEXT: One keyword, as Apple Photos spells it; compared without case.

## photo_person (view)
Who is in each photo: one row per photo per person, every visible human face counted, your Name Faces answers over Apple Photos’, pets left out. A photo whose faces are in no one has one row with person_uuid NULL. A temporary view.
- photo_uuid TEXT: The photo (photo.uuid).
- person_uuid: The person (person.uuid, or one you made in Name Faces); NULL for a face in no one.
- name: The person’s name as shown; NULL when unnamed.
- is_me: 1 for the person who is you, else 0. Set in Settings ▸ People ▸ Me, else the one Apple Photos marks.

## photo_pixels (view)
Whether each photo’s original has been read for the pixel comparison of Duplicates, and its digests while they hold. A temporary view.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- state: ok while the digests hold, unchecked when none was made yet or the photo changed since, else why it can’t be compared.
- medium: still, live or video. A Live Photo is compared with its video, and a video by its file alone.
- bytes: The original’s size, in bytes.
- reason TEXT: With ok and no pixel digest, why.
- decoder TEXT: The macOS build that decoded the picture.
- file: SHA-256 of the whole file.
- pixels: SHA-256 of the picture; NULL when only the whole file can be compared.
- video: SHA-256 of a Live Photo’s whole video file.
- picture: Equal for two photos that are the same picture, pixel for pixel, and the same video, byte for byte; NULL while that isn’t known.
- number: The same as a number, from which a group’s own is made where only equal pictures are asked for.

## photo_score (view)
Each AI Studio sidebar run’s score by the name the Filter Builder gives it, 0 to 100, with its step, years or unit beside it: a column or a few per run, so its columns differ from library to library. A temporary view.
- photo_uuid TEXT: The photo this row is about (photo.uuid).

## photo_shape (view)
Each photo’s shape from width ÷ height, Panorama (2.00 and up) to Vertical Panorama (under 0.50). A temporary view.
- uuid TEXT: The photo (photo.uuid).
- aspect_ratio: Width ÷ height, as in photo.
- shape: Its shape from width ÷ height: Panorama, Landscape, Square, Portrait or Vertical Panorama.

## photo_text (table)
OCR: the text read off each photo, one row per photo.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- text TEXT: The text, one line of the photo per line.
- language TEXT: The language Apple detected, such as en-US.
- source TEXT: Who read it: apple.

## photo_text_line (table)
Each line of photo_text with where it sits on the photo: four corners, one row per line.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- line INTEGER: Which line of photo_text.text, from 0, split on line breaks.
- block INTEGER: The block Apple read the line in, from 0; lines in one block belong together.
- text TEXT: The line’s text, as in photo_text.
- x1 REAL: Top-left corner across, 0 to 1 of the photo as shown, from the left.
- y1 REAL: Top-left corner down, 0 to 1 from the top.
- x2 REAL: Top-right corner across.
- y2 REAL: Top-right corner down.
- x3 REAL: Bottom-right corner across.
- y3 REAL: Bottom-right corner down.
- x4 REAL: Bottom-left corner across.
- y4 REAL: Bottom-left corner down.
- source TEXT: Who read it: apple.

## photo_trip (table)
Which photos are in each of Apple Photos’ trips, trashed and hidden ones too, as with albums.
- trip_id INTEGER: The trip (trip.id).
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- extended INTEGER: 1 when the photo is in Apple’s shorter pick of the trip’s photos.

## photo_view (view)
One row per photo with friendly columns: the view the command-line tool’s --where, --directory-sql, --filename-sql and --keyword-sql options read. Lists are one text, joined by commas. A temporary view.
- uuid TEXT: The photo's id in Photos.
- original_name: The file's name when imported, with its extension (IMG_1234.HEIC).
- original_stem: original_name without its extension (IMG_1234).
- created: When it was taken, local time: 2024-01-01 12:00:00.
- created_utc: When it was taken, UTC.
- tz_offset: Its time zone's offset from UTC, in seconds.
- year: Year taken, four digits: 2024.
- month: Month taken, two digits: 03.
- month_name: Month taken, in words: March.
- day: Day of the month taken, two digits: 14.
- date: The day taken: 2024-01-01.
- time: The time taken: 15.42.07 (dots, safe in a file name).
- added: When it was added to Photos, UTC.
- kind: photo or video.
- title: Its title in Photos.
- description: Its caption in Photos.
- keywords: Its keywords in Photos.
- persons: Named people on it, largest face first.
- albums: The Photos albums it is in.
- album TEXT: The first of albums, by name; empty when in none.
- own_albums: Your albums in Protos that hold it.
- ai_albums: The AI Albums it is in, as stored.
- labels: Apple's scene labels for it (beach, dog, sunset).
- rating: Your rating in Protos: 1 to 5 stars, 0 none, -1 marked for deletion.
- favorite: 1 when a favorite in Photos.
- hidden: 1 when hidden in Photos.
- place_country TEXT: Country, from Photos' place.
- place_state TEXT: State or region.
- place_city TEXT: City or town.
- place TEXT: The most precise place name Photos has.
- latitude: Latitude, or NULL.
- longitude: Longitude, or NULL.
- camera: Camera make and model.
- lens: Lens model.
- width: Width in pixels.
- height: Height in pixels.
- file_size: The original's size in bytes.
- duration: A video's length in seconds.
- edited: 1 when edited in Photos.
- edited_at: When it was last edited in Photos, UTC, or NULL.
- aesthetics REAL: Apple's aesthetic score, 0 to 100.
- curation REAL: Apple's curation score, 0 to 100.
- iconic REAL: Apple's iconic score, 0 to 100; −1 or −2 when it gave none.
- in_library: 1 for a photo the library shows: not trashed, hidden or only in an iCloud link.
- live: 1 for a Live Photo.
- portrait: 1 for a Portrait-mode photo.
- panorama: 1 for a panorama.
- screenshot: 1 for a screenshot.
- screen_recording: 1 for a screen recording.
- slow_mo: 1 for a slow-motion video.
- time_lapse: 1 for a time-lapse video.
- selfie: 1 for a photo from the front camera.
- hdr: 1 when the camera recorded HDR.
- burst: 1 for a photo in a burst.
- raw: 1 for a RAW+JPEG pair.
- local: 1 when the original is on this Mac, 0 when only in iCloud.
- file_type: The original's file type (public.heic, com.sony.arw-raw-image).

## place (table)
Apple’s offline place hierarchy for each photo, smallest area first: street, area of interest, city, municipality, region, country.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- ordinal INTEGER: The level, from 0 for the smallest area upwards.
- name TEXT: The place’s name.
- place_type INTEGER: Apple’s place type code. Known: 7 sea, ocean or fjord; 8 area of interest; 9 lake; 11 island; 12 street; 14 postcode. Others are stored raw.
- area REAL: The place’s area, as Apple gives it.

## recipe_answer (view)
Each recipe’s latest answer per photo or face and field, from ordinary runs only. A temporary view.
- recipe TEXT: The recipe’s key (ai_model.key).
- recipe_name TEXT: The recipe’s name as shown.
- item_kind: photo or face.
- item_id TEXT: The photo’s uuid, or the face’s id as text.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- field: A Describe recipe’s field; empty for a score or a class.
- value: The answer: a score (0 to 100), a class or a text.
- confidence: How sure the run was, 0 to 1; NULL where it gives none.
- version_id: The run that gave it (ai_version.id).

## sceneprint (table)
Apple’s scene fingerprint for each photo: a 768-number vector, for finding similar photos.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- dims INTEGER: The vector’s length: 768.
- vector [768 floats]: 768 float32 numbers, little-endian, L2-normalized.

## score (table)
Not used in this version of Protos; model scores are in ai_score.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- name TEXT: What was scored.
- value REAL: The score.

## term (table)
Search words Apple’s index holds for each photo, with the lexicon category that says what kind of word it is.
- photo_uuid TEXT: The photo this row is about (photo.uuid).
- term TEXT: The word.
- category INTEGER: Apple’s lexicon category: 4120 OCR words, 4000 scene labels, 1xxx and 2xxx places and people. A word in two categories is two rows.

## trip (table)
Apple Photos’ own trips and short trips, the days Apple groups into one; read from Apple Photos, never written to it.
- id INTEGER: Apple Photos’ own number for the trip (Z_PK); it changes when Apple Photos works its trips out again.
- uuid TEXT: Apple Photos’ identifier for the trip (ZUUID), which a trip subject names, since id changes.
- kind TEXT: trip, or short for Apple’s shorter trips (ZTYPE 2).
- title TEXT: Apple’s date line for the trip.
- subtitle TEXT: Its places, as Apple writes them.
- start_at TEXT: When the trip starts, in UTC.
- end_at TEXT: When it ends, in UTC.
- start_tz INTEGER [s]: The time zone where the trip starts, as an offset from UTC.
- end_tz INTEGER [s]: The time zone where the trip ends, as an offset from UTC.
- key_photo TEXT: Apple’s key photo for the trip (photo.uuid); set on about half.
- promotion REAL: Apple Photos’ promotion score for the trip (ZPROMOTIONSCORE); Apple documents none of it.
- visibility INTEGER: Apple Photos’ visibility state for the trip (ZVISIBILITYSTATE), not decoded: large recent trips have 1 too, so it is not read as hidden.
- photos INTEGER: How many photos it holds (photo_trip).

## value_code (table)
The words for Apple’s coded columns, one row per code: join it on the table, the column and the code. The app makes it from what it decoded each time it opens the library; Apple documents none of these codes.
- table_name TEXT: The table the coded column is in: face, person or photo.
- column_name TEXT: The coded column, such as pose or eyes_state.
- code INTEGER: The number the column holds.
- label TEXT: What the code means, in the words Info shows; “code N” where it is not decoded.
- certainty TEXT: How sure the meaning is: decoded, likely (one outside source agrees), group (codes not told apart), guess or unknown.

## ai_activity_user (table)
Your own activity tags for a photo, which replace the Activities recipe's; read both through activity_tag.
Columns: photo_uuid, tags, at

## ai_agreement (table)
How far two runs agree on each photo both answered, worked out once and kept.
Columns: version_a, version_b, photo_uuid, text_sim, tag_sim, level

## ai_album (table)
The albums, Smart Albums and folders in Protos: those from Apple Photos, the ones you made in Protos, and AI Albums.
Columns: id, photos_uuid, cloud_guid, kind, name, photos_name, parent_id, position, definition, rules, gone_at, rename_asked, created_at, model_id, source_id, include, role, recipe_key, field, answer, negative, photos_folder, photos_parent_id, changed_at, cover_uuid

## ai_album_change (table)
Photos added to or taken out of an album here, waiting to be written to Apple Photos.
Columns: album_id, photo_uuid, op, at

## ai_album_check (table)
Album photos checked again before they are written to Apple Photos.
Columns: album_id, member

## ai_album_photo (table)
The photos in each album made here, one row each.
Columns: album_id, photo_uuid, added_at

## ai_analytics_subpage (table)
The rows under each page in Analytics’ sidebar: each person, place or other subject you opened there, alone or compared, and those you pinned.
Columns: id, page, parent, subjects, identity, name, pinned, used_at, created_at

## ai_answer (table)
Every answer you gave a suggestion or a Tool: what was suggested, how sure it was, what you answered, and whether a later answer or an undo replaced it.
Columns: id, domain, photo_uuid, subject, fix, verdict, answer, guess, guess_confidence, guess_by, guess_shown, exclude, answered_at, superseded_by, undone_at, source, surface, gesture, batch, dwell_ms, since_prev_ms, opened_full, session, step, calibration, bar

## ai_answer_candidate (table)
What the suggestions offered for a photo when you answered it: each fix's answers, Best Guess's vote, the face suggestions and the other places weighed, kept with the answer through undo.
Columns: answer_id, kind, fix, rank, photo_uuid, face_id, value, confidence, raw, lat, lon, lo, hi, detail, pass_stamp, made_at

## ai_answer_deck (table)
Answers given in a review deck: which deck, and the note you added.
Columns: answer_id, deck, note

## ai_answer_hint (table)
Places carried from your answer to photos taken within an hour on the same camera: suggested, never applied.
Columns: answer_id, photo_uuid, domain, value, latitude, longitude, confidence, from_uuid, gap_seconds, updated_at

## ai_answer_pass (table)
Photos you passed over without answering: skipped, put back from the skips, or left behind when you moved on.
Columns: id, photo_uuid, domain, scope, kind, guess, guess_confidence, surface, gesture, session, step, passed_at, undone_at

## ai_auto_run_skip (table)
Faces and photos a recipe run by itself tried and could not answer, under the weights it used, so later updates leave them out; a face is tried again after 30 days.
Columns: recipe_key, item, weights, at

## ai_benchmark (table)
Model speed timings on this Mac: per model and task, seconds a photo, memory and tokens a second.
Columns: id, model, task, seconds, load_seconds, memory_gb, peak_gb, generation_tps, prefill_tps, photos, chip, speed, at, weights, runtime, memory_total, model_version

## ai_camera_answer (table)
Camera answers from Data Quality: the kind of camera each photo was taken with, and its model when known.
Columns: photo_uuid, model, kind, fix, updated_at

## ai_camera_kind (table)
Every camera make and model in the library sorted into a kind (phone, DSLR…), with the matcher step that sorted it.
Columns: camera_make, camera_model, kind, step

## ai_camera_kind_correction (table)
Kinds you gave camera models by hand, which the matcher reads first.
Columns: make_key, model_key, camera_make, camera_model, kind, updated_at

## ai_caption (table)
Captions you wrote in the Captions Tool, one per photo.
Columns: photo_uuid, text, updated_at, written_at

## ai_class (table)
The probability of each class for each photo, from a Classify run.
Columns: version_id, photo_uuid, class, probability

## ai_class_turns (table)
Rotation Check’s four scores per photo, from SigLIP 2 Base at four turns: how well each fix (leave it, or turn it back from Left, Upside Down or Right) explains what the four turns look like. ai_class holds the answer: the best fix when it beats leaving it by the run’s threshold.
Columns: version_id, photo_uuid, score_0, score_1, score_2, score_3

## ai_class_vote (table)
Rotation Check’s second look, on its earlier vision-model runs, at a photo its first answer called turned: that answer, and how likely the model said each quarter turn of the photo is the right way up. ai_class holds the answer the two make.
Columns: version_id, photo_uuid, first, yes_0, yes_1, yes_2, yes_3

## ai_colour (table)
Each photo’s color, read by the app from its grid thumbnail: brightness, hue, saturation, warmth, colorfulness, its mean color and the color covering most of it. The Calculated rows in the Library read it.
Columns: photo_uuid, reader_version, brightness, hue, saturation, warmth, colourfulness, colour, share, shares, red, green, blue, mean_red, mean_green, mean_blue

## ai_colour_grid (table)
Each photo shrunk to 16 × 12 cells of color, upright: grid_mean(grid) averages a group of them into one picture.
Columns: photo_uuid, grid

## ai_colour_swatch (table)
Each photo’s largest colors, up to five that each cover at least 3 % of it, in fixed bins that mean the same color in every photo, so you can group by bin.
Columns: photo_uuid, rank, bin, share, red, green, blue, lightness, chroma, hue

## ai_compare (table)
Comparisons of runs: groups of ordinary runs of one kind, compared photo by photo.
Columns: id, config_id, kind, number, created_at

## ai_compare_run (table)
The runs in each comparison; a run is in one at most.
Columns: compare_id, version_id, position

## ai_data_version (table)
A change counter per table, raised by a trigger on every write, so Analytics knows which cached results are stale.
Columns: name, version

## ai_date_override (table)
Dates you corrected: the photo view shows them in place of Apple Photos’ created and year until Write Changes writes them to Apple Photos.
Columns: photo_uuid, start, end, precision, slot_id, updated_at, written_at

## ai_dedup_decision (table)
Which copy you kept and which you skipped in the Duplicates Tool.
Columns: photo_uuid, tier, role, at

## ai_dedup_distinct (table)
Photos you marked Not Duplicates: the photos of one mark are not copies of each other.
Columns: set_id, photo_uuid, tier, at

## ai_dedup_merge (table)
What Approve in the Duplicates Tool carried to the photo you kept from another copy: one row per field taken, a shared row for one already in the same album of Photos, and a kept row for each copy marked in its place.
Columns: keeper_uuid, field, from_uuid, at, mark_id, mark_tool

## ai_dq_bar (table)
Per Data Quality problem, the confidence above which Best Guess was right 9 times in 10.
Columns: problem, bar, measured_at

## ai_dq_credit (table)
Per answer and fix, whether the fix’s guess agreed with your answer: what ai_dq_weight learns from.
Columns: answer_id, fix, hit, confidence, from_candidates

## ai_dq_decline (table)
Suggestions you declined in Data Quality: never suggested again for that photo.
Columns: fix, photo_uuid, value, updated_at, answer_id, derived

## ai_dq_face_answer (table)
Data Quality’s suggestions about faces: who a face is, or that it is not them (Ruled Out by Dates).
Columns: fix, face_id, photo_uuid, person_key, veto, confidence, why, updated_at

## ai_dq_face_decline (table)
Face suggestions you declined: not this person, or the person’s dates are wrong here.
Columns: face_id, photo_uuid, person_key, veto, fix, answer_id, derived, updated_at

## ai_dq_fix_answer (table)
Each Data Quality fix’s suggested answers per photo: the value, how sure it is, and a date’s range or a place’s point.
Columns: fix, photo_uuid, value, confidence, date_from, date_to, latitude, longitude, why, updated_at

## ai_dq_guess (table)
Best Guess’s answer per problem and photo: the value most fixes vote for, how sure it is, and the votes.
Columns: problem, photo_uuid, value, confidence, agree, disagree, inputs, updated_at

## ai_dq_learned (table)
How far each problem’s weights have been scored against your answers, per domain.
Columns: problem, domain, credited_through, measured_at

## ai_dq_prior (table)
Each fix’s starting weight per problem, measured on photos set aside for checking.
Columns: problem, fix, weight, samples, measured_at

## ai_dq_scope (table)
Wrong Location’s photo sets, stored once so its lists open fast.
Columns: scope, photo_uuid

## ai_dq_scope_state (table)
When each stored photo set was filled and from what, so a stale set is never read.
Columns: scope, stamp, rows, filled_at

## ai_dq_tune (table)
Weights Fine-Tune fitted to your answers for a Data Quality problem, kept only when they got more of your held-back answers right: per user, never shipped.
Columns: tuner, problem, format, base, weights, answers, last_answer, before, after, trained_at

## ai_dq_weight (table)
How far Best Guess trusts each fix per problem, learned from how often your answers proved it right (ai_dq_credit).
Columns: problem, fix, weight, samples, hits, measured_at

## ai_duplicate_group (table)
Groups of copies at your thresholds, one row per photo and tier.
Columns: tier, group_id, photo_uuid

## ai_duplicate_pair (table)
Every pair of photos taken close enough to be copies, with how far apart their fingerprints and their scenes are.
Columns: photo_uuid_a, photo_uuid_b, bits, cosine

## ai_elo (table)
Each photo’s rating in each Rank in Pairs ranking, from the pairs you compared.
Columns: ranking_id, photo_uuid, rating, matches, updated_at

## ai_elo_match (table)
Every pair you compared in Rank in Pairs, and how each rating moved.
Columns: id, left_uuid, right_uuid, result, left_delta, right_delta, at, ranking_id

## ai_elo_ranking (table)
Rank in Pairs’ rankings: each a question photos are compared on.
Columns: id, name, question, looks, created_at

## ai_event_name (table)
Names for your events, a row per photo: the event it was named with, the model’s suggestion, your name and your answer.
Columns: photo_uuid, event, suggestion, name, status, edited, model, facts, updated_at

## ai_example (table)
Your labels: the photos you marked yes or no, or put in a class, for a model.
Columns: model_id, photo_uuid, label, source, created_at, version_id, score, updated_at, min_confidence, class, step, step_top

## ai_face (table)
Faces as a face model saw them, with the person it suggests and your review of that suggestion.
Columns: version_id, face_id, photo_uuid, dims, vector, person_id, confidence, review

## ai_face_age (table)
Estimated Age per face: the age estimated from it, in years.
Columns: face_id, photo_uuid, person_uuid, age, confidence, model, updated_at, method

## ai_face_class (table)
The probability of each class for each face, from a face Classify run.
Columns: version_id, face_id, photo_uuid, class, probability

## ai_face_held (table)
Your answers about faces, set aside when an update couldn’t tell which face they belong to now.
Columns: id, source, face_id, face_uuid, photo_uuid, center_x, center_y, size, library_id, row, reason, held_at

## ai_face_label (table)
Text per face from each face recipe run, as ai_label holds it per photo.
Columns: version_id, face_id, photo_uuid, kind, text, confidence, from_version

## ai_face_name (table)
Your Name Faces answers: who each face is, a stranger, or not a face.
Columns: face_id, person_key, kind, updated_at

## ai_face_role (table)
Subject or Bystander’s newest answer for each named face: the part it plays in its photo.
Columns: face_id, photo_uuid, person_uuid, role, probability, model, updated_at

## ai_face_score (table)
A score per face from each face recipe run.
Columns: version_id, face_id, photo_uuid, value, confidence

## ai_face_style (table)
Looks’ answers per face: outfit, style, garments, colors and the rest, one row per list item.
Columns: face_id, photo_uuid, person_uuid, field, value, confidence, model, updated_at

## ai_face_style_read (table)
Faces Looks has read, with answers or without.
Columns: face_id, model, others, updated_at, heads

## ai_face_vector (table)
A vector per face from each face Embed recipe’s version, of the face’s crop.
Columns: version_id, face_id, photo_uuid, center_x, center_y, size, dims, vector, skip

## ai_file_import (table)
Every file the command line's import met: what became of it, the photo it made or the one it matched.
Columns: id, run_id, path, paired, size, mtime, result, photo_uuid, match_uuid, match_rule, error, texts, at, paired_mtime

## ai_file_import_run (table)
Each time the command line's import ran: what it was given, and how many files it imported, found already there or failed.
Columns: id, state, source, options, total, imported, duplicate, failed, started_at, finished_at

## ai_file_import_sending (table)
The files of an import on their way to Apple Photos; the next import looks for any a stopped run left here.
Columns: id, run_id, path, paired, size, mtime, texts, at, paired_mtime

## ai_file_metadata (table)
What each still’s original file says: creator, rights, EXIF facts Apple Photos lacks, and the file’s own date, GPS, lens, title, caption and keywords.
Columns: photo_uuid, creator, creator_title, credit, source, copyright, usage_terms, creator_email, creator_url, camera_owner, body_serial, lens_serial, software, exposure_program, metering_mode, exposure_bias, taken, taken_offset, latitude, longitude, altitude, lens, title, caption, keywords, at, ai_mark

## ai_file_signature (table)
What File Signature read from each still photo’s original file: its container, JPEG tables, color profile and EXIF software.
Columns: photo_uuid, reader_version, status, error, container, heic_brand, dqt_hash, dqt_quality, app_markers, icc_desc, exif_software, exif_make, exif_model, maker_note, pixel_width, pixel_height, at

## ai_fingerprint (table)
Each photo’s fingerprints, from Settings ▸ Duplicates: a 256-bit PDQ hash of its grid thumbnail (pdq), the rotated and mirrored variants chosen (pdq_variants). Photos a few bits apart look alike, at any size.
Columns: photo_uuid, reader_version, variants, quality, pdq, pdq_variants, at

## ai_gem (table)
Your answers in Forgotten Gems: added to favorites, or ignored and never listed again; no row means no answer.
Columns: photo_uuid, state, updated_at

## ai_idle_run (table)
Run When Idle: per recipe, how much of its Recommended Library Filter is left to read and whether it is held.
Columns: recipe_key, unread, total, counted_at, filter, job_id, held, caught_up_at

## ai_import (table)
Each Import Protos Data: the file, what it did, and whether it was undone.
Columns: id, source_path, source_library, source_built_at, same_library, state, counts, started_at, finished_at, use_imported, parent_id

## ai_import_held (table)
Rows from the other file held for photos still waiting to be matched.
Columns: import_id, old_uuid, tbl, row

## ai_import_pending (table)
Photos an import could not match for sure, waiting in Match Imported Photos without needing the other file again.
Columns: import_id, old_uuid, facts, pdq, reason, state

## ai_import_row (table)
Every row an import wrote, so it can be undone.
Columns: import_id, tbl, pk, op, before

## ai_input (table)
Which pixels each result came from: one row per photo a version has processed, which is also how a photo counts as done.
Columns: version_id, photo_uuid, source, width, height, at, ms, confidence, from_version

## ai_input_companion (table)
The companion photos each photo was asked with, in the order the prompt numbered them, from a recipe's companion query.
Columns: version_id, photo_uuid, position, companion_uuid, role, sent_image, sent_metadata

## ai_job (table)
The job queue: every model run over a set of photos, queued, running or finished.
Columns: id, runner, model_id, version_id, run_id, position, scope, scope_label, source, state, cursor, batch, total, done, skipped, failed, flagged, seconds, runtime, weights, error, created_at, started_at, updated_at, finished_at, model_version

## ai_job_error (table)
Photos a job could not use: skipped (no preview, gone from the library), refused (a face its crop can never frame) or failed.
Columns: job_id, photo_uuid, kind, error, at

## ai_job_item (table)
The photos each job was given, in order, frozen when it was queued.
Columns: job_id, position, photo_uuid

## ai_label (table)
Text per photo from each model version: descriptions, labels and OCR text.
Columns: rowid, version_id, photo_uuid, kind, text, confidence, from_version

## ai_label_mapped (table)
Older free-text answers mapped to a field's fixed list, such as Style's style; the original text stays in ai_label.
Columns: version_id, photo_uuid, kind, text, source, similarity, margin, model, revision, mapped_at

## ai_location (table)
Locations you gave photos in No Location, one row per photo.
Columns: photo_uuid, latitude, longitude, slot_id, updated_at, written_at

## ai_location_history_import (table)
Each location history import (File ▸ Import…): the file, its format, the time it covered and how many rows it added.
Columns: id, file_name, formats, file_bytes, first_t, last_t, points_added, visits_added, skipped, imported_at

## ai_location_history_match (table)
Each photo without GPS matched to where your phone was when it was taken: the place, the kind of match (visit, still, moving, near) and a probability. Made again after each import and update.
Columns: photo_uuid, kind, latitude, longitude, probability, gap_seconds, side, from_t, to_t, place_name, updated_at

## ai_location_history_point (table)
Where your phone was, from an imported Google Maps Timeline or Takeout file: one row per instant and place, in E7 degrees (divide by 10,000,000).
Columns: t, lat_e7, lon_e7, accuracy_m, kind, device, import_id

## ai_location_history_visit (table)
Stays at a place from an imported Google Maps Timeline or Takeout file: when it began and ended, and the place, in E7 degrees.
Columns: start_t, end_t, lat_e7, lon_e7, place_id, place_name, semantic_type, probability, import_id

## ai_mark_score (table)
What AI Image’s model gave a photo whose file’s AI mark now scores it 9, kept to give back if you answer it or the mark goes.
Columns: version_id, photo_uuid, value, confidence, na

## ai_measure (table)
Scores the Library uses like Apple’s measures, a column added for each: each AI Album’s active run as m<model id>, each run in the sidebar’s AI Albums section as s<slot> (s1, s2 and on, as slots are used), so its columns differ from library to library. Made from ai_score.
Columns: photo_uuid

## ai_measure_stats (table)
How each score model’s active version is spread over the library, as measure_stats is for Apple’s measures.
Columns: model_id, version_id, low, high, n, p10, p90, histogram

## ai_media_info (table)
What Media Info read from each video’s file, and each Live Photo’s paired video: codecs, size, HDR, sound, and the container’s own date and place.
Columns: photo_uuid, reader_version, source, status, error, format, brand, duration, size, bit_rate, video_codec, video_profile, width, height, rotation, frame_rate, video_bit_rate, pixel_format, bit_depth, color_primaries, color_transfer, color_space, hdr, video_tracks, audio_codec, audio_channels, audio_sample_rate, audio_tracks, created, latitude, longitude, altitude, make, model, software, tags, streams, at

## ai_model (table)
One row per model or recipe in AI Studio. A recipe the app no longer ships has kind retired: its runs and answers stay, and AI Studio no longer lists it.
Columns: id, key, label, kind, runtime, backbone, output, higher_is_better, config, active_version_id, created_at

## ai_model_fit (table)
Whether each model loaded on this Mac when last tried.
Columns: model, fits, needed, memory, budget, chip, at

## ai_not_applicable (table)
Photos you marked Not Applicable in a Tool, per attribute, such as a scan that has no place.
Columns: attribute, photo_uuid, updated_at

## ai_person (table)
People you made in Name Faces that Apple Photos doesn’t have.
Columns: uuid, name, created_at

## ai_person_life (table)
When each person was born and died, as you entered them: a photo of them dated outside that span is suspect.
Columns: person_uuid, name, born, died, born_from, died_before, updated_at

## ai_person_name (table)
The names you give people in Settings ▸ People, shown everywhere in place of Apple Photos’.
Columns: person_uuid, name, updated_at

## ai_photo_read (table)
The edit of each photo that the hash, the embeddings and Sensitive Photos last read: an edit in Apple Photos since then reads the photo again.
Columns: reader, photo_uuid, adjusted_at

## ai_photos_album_edit (table)
Renames and moves on their way to Apple Photos; the next update settles any a stopped write left here.
Columns: album_id, kind, run_id, album_uuid, sent, was, at

## ai_photos_album_send (table)
Album changes on their way to Apple Photos; the next write settles any a stopped one left here.
Columns: run_id, album_id, album_uuid, photo_uuid, op

## ai_photos_change (table)
Changes waiting to be written to Apple Photos: one row per photo, kind and keyword, with Apple Photos' value when staged. Album changes wait in ai_album_change.
Columns: id, photo_uuid, kind, key, value, before, source, state, run_id, error, staged_at, route, dismissed_at, sent

## ai_photos_parked (table)
Photos collected in one of the albums of changes to make in Apple Photos (Photos to Rotate Left, Photos to Hide…), instead of changed: which album, and when.
Columns: photo_uuid, kind, role, run_id, parked_at, adjusted_at, wide

## ai_photos_seen (table)
What Apple Photos last showed for each photo (its place, date and so on), to find the edits you make in Apple Photos.
Columns: photo_uuid, domain, value, seen_at

## ai_photos_sync (table)
Each library update that read those albums: how many collected changes it found done in Apple Photos, and how many it dismissed.
Columns: id, built_at, read_at, cleared, dismissed, needs_look

## ai_photos_sync_entry (table)
The photos one update settled, and what it found: deleted, hidden, edited, dismissed or album_gone.
Columns: sync_id, photo_uuid, kind, role, outcome

## ai_photos_write (table)
Every change Write Changes sent to Photos: what it set, how, and whether it worked.
Columns: id, run_id, photo_uuid, album_id, kind, key, before, after, via, result, error, at, before_altitude

## ai_photos_write_run (table)
Each time Write Changes ran: when, and how many changes it wrote, skipped or failed.
Columns: id, state, staged, done, failed, skipped, started_at, finished_at

## ai_pixel_digest (table)
What Compare Duplicate Pixels found in each copy’s original: a digest of the file and one of its pixels, or why there is none.
Columns: photo_uuid, reader_version, decoder, status, reason, file_name, file_bytes, file_number, file_modified_ns, file_changed_ns, file_sha256, pixel_sha256, video_bytes, video_number, video_modified_ns, video_changed_ns, video_sha256, at

## ai_place (table)
My Places: the places you named, each with its pin; their spots are in ai_place_spot.
Columns: id, name, symbol, latitude, longitude, detail, updated_at, origin, address, looked_up_at

## ai_place_guess (table)
Place Guess's answer for each photo without a place, from its newest run: the place its ranker found likeliest and why, or, from older runs, the place copied from the photo the vision model matched.
Columns: photo_uuid, version_id, answer, probability, latitude, longitude, before_uuid, after_uuid, gap_seconds, model, updated_at, source, match_uuid, reason, reason_n, reason_k, album_name, ranker_probability

## ai_place_move (table)
Places you moved in Settings ▸ Places: a city into one of your regions, or an area into another city or a region, keyed by Apple Photos' own names.
Columns: level, country_code, raw, to_code, to_region, to_city, updated_at

## ai_place_name (table)
Your names for Apple Photos’ countries, cities and areas (Settings ▸ Places), keyed on Apple Photos’ own names.
Columns: level, country_code, raw, name, updated_at

## ai_place_region (table)
Your regions: a name of yours inside one country, such as “Lake District” in the United Kingdom, holding the cities and areas you moved into it.
Columns: id, country_code, name, position, created_at

## ai_place_reject (table)
Place Guess suggestions rejected in No Location: the place rejected for each photo, never suggested again within about 1 km.
Columns: photo_uuid, latitude, longitude, updated_at, answer_id, derived

## ai_place_spot (table)
The spots of each of My Places: a center and a radius each; a photo inside any spot is at the place.
Columns: id, place_id, latitude, longitude, radius_m, position, updated_at

## ai_place_suggestion_retired (table)
Suggested places you hid in Settings ▸ Places: a suggestion within 250 m of one stays hidden.
Columns: latitude, longitude, updated_at

## ai_prompt (table)
Saved prompts, reusable across recipes.
Columns: id, mode, name, text, created_at, updated_at

## ai_rating (table)
Your own ratings: 1 to 5 stars, or marked for deletion.
Columns: photo_uuid, rating, updated_at, mark_id

## ai_rating_guess (table)
Assign Ratings’ suggested rating for each analyzed photo: from where its Overall Aesthetics, blended with what your favorites and ratings teach, falls among the library’s.
Columns: photo_uuid, value, aesthetics, taste, elo, favourite

## ai_recipe_recommended (table)
Each recipe’s recommended models, in order: the first is the recipe’s model.
Columns: recipe_id, model, comment, basis, position, added_at

## ai_rekey (table)
How each photo, face and person of an imported file was matched to one here.
Columns: import_id, kind, old_key, new_key, tier, distance, state

## ai_rotation_clue (table)
What the Rotated fix’s background read found in each photo: the text lines or faces voting for each quarter turn.
Columns: photo_uuid, method, pass, adjusted_at, long_side_px, voters, vote_upright, vote_left, vote_upside_down, vote_right, updated_at

## ai_rotation_override (table)
Turns you gave photos from the Rotated fix: every grid, viewer and model shows the photo turned until Apple Photos edits it.
Columns: photo_uuid, quarters, adjusted_at, fix, updated_at

## ai_run (table)
Each time a version was trained or run over photos.
Columns: id, version_id, kind, status, total, done, failed, started_at, finished_at, seconds, error

## ai_run_speed (table)
What each run measured about its model’s speed.
Columns: run_id, version_id, model, source, pixels, load_seconds, memory_gb, peak_gb, items, seconds, seconds_low, seconds_high, tokens, generation_tps, prefill_tps, shared, thermal, low_power, on_battery, chip, memory_total, os, runtime, samples, at, factors

## ai_score (table)
A score per photo from each model version, with the model’s confidence where it gives one.
Columns: version_id, photo_uuid, value, confidence

## ai_search (table)
Every search typed in the Library: what, when, and how many photos its words and its meaning found.
Columns: id, at, query, norm, scoped, word_hits, best_hits, meaning_hits, meaning_version, top_score, opened

## ai_search_doc (table)
Which run of Make keywords for better search each photo's search keywords come from.
Columns: photo_uuid, version_id, updated_at

## ai_search_fts (table)
The search keywords' full-text index: each photo's keywords, caption and the words they expand to.
Columns: photo_uuid, keywords, caption, expanded

## ai_search_fts_config (table)
Part of SQLite’s full-text index over ai_search_fts; not for reading directly.
Columns: k, v

## ai_search_fts_content (table)
Part of SQLite’s full-text index over ai_search_fts; not for reading directly.
Columns: id, c0, c1, c2, c3

## ai_search_fts_data (table)
Part of SQLite’s full-text index over ai_search_fts; not for reading directly.
Columns: id, block

## ai_search_fts_docsize (table)
Part of SQLite’s full-text index over ai_search_fts; not for reading directly.
Columns: id, sz

## ai_search_fts_idx (table)
Part of SQLite’s full-text index over ai_search_fts; not for reading directly.
Columns: segid, term, pgno

## ai_search_open (table)
The results opened from each search.
Columns: search_id, photo_uuid, section, rank, at

## ai_setting (table)
AI Studio settings: the schema version and what it has learned, such as each model’s speed.
Columns: key, value

## ai_shot_decision (table)
Which shots you kept and which groups you skipped in Similar Shots.
Columns: photo_uuid, tier, role, at

## ai_sidebar_run (table)
The runs in the Library sidebar’s AI Albums section, one row each, with the name it shows and how its scores are spread.
Columns: version_id, model_id, name, slot, position, low, high, n, p10, p90, histogram, added_at

## ai_tag_group (table)
Assign Tags’ tag groups, in your order.
Columns: id, name, key, position, updated_at

## ai_tag_ignored (table)
Photos set aside in a Tool, or skipped in a fix, so they stay out of its list until let back.
Columns: mode, photo_uuid, updated_at

## ai_tag_slot (table)
The slots along each Tool’s bar, in order: places and maps, ratings, tags, albums or dates to drop photos on.
Columns: id, mode, position, kind, name, symbol, latitude, longitude, span, locked, updated_at, detail

## ai_task_run (table)
Every Background Task run: what ran, on what, how long, and how it ended.
Columns: id, task, title, ai_job_id, state, started_at, finished_at, done, total, unit, seconds, scope, engine, prompt, prompt_hash, shipped_hash, error, locked_row

## ai_temp_album (table)
The temporary albums opened from Analytics or a search, newest first; past the newest 100, the oldest go.
Columns: id, origin, source, name, definition, parameters, photos, created_at, opened_at

## ai_term_alias (table)
Synonyms you approved: each word read as its canonical one, one level deep.
Columns: term, canonical, origin, run_id, similarity, updated_at

## ai_term_link (table)
Categories: broader words over narrower ones, such as dog over golden retriever.
Columns: child, parent, origin, run_id, updated_at

## ai_term_link_rejected (table)
Links you declined, never suggested again.
Columns: child, parent, updated_at

## ai_term_link_suggestion (table)
The links each Categories run suggested.
Columns: run_id, child, parent, origin, support, photos

## ai_term_rejected (table)
Pairs of words you said are not synonyms, never suggested together again.
Columns: term, other, updated_at

## ai_term_run (table)
Each Find Synonyms or Categories run over your labels and keywords.
Columns: id, kind, model, revision, method, threshold, sources, terms, groups, seconds, created_at

## ai_term_suggestion (table)
The synonym groups each Find Synonyms run suggested.
Columns: run_id, group_no, term, canonical, similarity, photos

## ai_text_vector (table)
Kept text vectors, so each text is embedded once: Find Synonyms’ words, Estimated Age’s sentences.
Columns: model, revision, purpose, text, dims, vector, created_at

## ai_title (table)
Suggested Title's title for each photo, from its newest run.
Columns: photo_uuid, version_id, title, model, updated_at

## ai_tool_mark (table)
Which Tool marked a photo for deletion (Cull or Similar Shots), and when.
Columns: photo_uuid, mode, at

## ai_training_face (table)
Not used in this version of Protos.
Columns: album_id, face_id, photo_uuid, added_at

## ai_training_face_no (table)
Not used in this version of Protos.
Columns: recipe_key, field, answer, negative, face_id, photo_uuid, at

## ai_training_no (table)
Not used in this version of Protos.
Columns: recipe_key, field, answer, negative, photo_uuid, at

## ai_travel_verdict (table)
Your answers in Wrong Location: what is wrong with each photo, or that it is fine.
Columns: photo_uuid, box, created, latitude, longitude, updated_at

## ai_turn_vector (table)
Rotation Check’s vectors of each photo at each quarter turn.
Columns: version_id, photo_uuid, turn, dims, vector

## ai_usage (table)
Your own use of the app, per day: commands run, pages, photos and sets opened, and time spent. It stays on this Mac.
Columns: day, kind, key, label, uses, first_at, last_at, seconds

## ai_user_table (table)
The tables you pasted or brought in, ai_table_<name>, and how their rows found photos.
Columns: name, title, matched_by, key_column, source, rows, matched, created

## ai_user_tag (table)
Tags you gave by hand in Assign Tags: any words, many a photo.
Columns: photo_uuid, tag, updated_at, written_at

## ai_user_weight (table)
Weights learned from your answers in this library by Update Suggestions and Best Guess: per user, never shipped.
Columns: domain, key, weight

## ai_vector (table)
A vector per photo from each embedding model version.
Columns: version_id, photo_uuid, dims, vector

## ai_verdict (table)
Your verdict on each run’s answer to each photo: right or wrong, and for classify the right class.
Columns: version_id, photo_uuid, approved, class, at, step

## ai_version (table)
Each version of a model. Every result hangs off a version, so nothing is ever overwritten.
Columns: id, model_id, number, status, depends_on, params, metrics, weights, pinned, note, created_at, finished_at, run_name

## ai_white_balance (table)
Each photo’s white balance from its grid thumbnail: Temperature (cool to warm) and Tint (green to magenta). The Library’s White Balance row reads it.
Columns: photo_uuid, reader_version, adjusted_at, temperature, tint, off_neutral, neutral, chroma_p95, hue_focus

## Also there
- photo_view: the photos with readable columns (year, month_name, keywords, persons, albums, place, camera, rating, favorite and more). The command-line tool's --where options take a condition on it. List its columns with: SELECT name FROM pragma_table_info('photo_view')
- photo_score has one column for each recipe that scores (funny, memorable, sensitive and so on), and ai_measure one for each measure; the lists above show only photo_uuid. List the columns the same way before you use one.
- The app adds SQL functions. image_base64(uuid, size) gives a photo's picture as text, for example image_base64(p.uuid, '48x48'). distance_m, sun_altitude, sun_azimuth, pdq_distance, thumbnail and vector_json exist too: ask me for their arguments before you use one.

Before you write anything, ask me what I want to do. Use only what is listed above. If something is not possible with it, say so plainly instead of inventing a command, a flag, a table or a column.
