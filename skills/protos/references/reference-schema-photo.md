# Database Schema: the photo table

> The columns of the photo table in Protos's library.db.

Applies to Protos 1.0.

This page lists the columns of the `photo` table in Protos's database, with each column's type and meaning, and the codes of its coded columns. The table is read from Apple Photos and made again by every update. Where you query it, your corrected dates and place names show in place of Apple Photos' (`ai_date_override`, `ai_place_name`). The other tables are on the [Database Schema](reference-schema.md) page.

## The photo table

One row per asset in Apple Photos, trashed, hidden and cloud-shared ones included: dates, camera and EXIF facts, Apple's 32 quality measures, place, face and collection flags. The Library shows only rows where trashed = 0, hidden = 0, visibility = 0 and thumb_scope is not 3, as Apple Photos does.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `uuid` | TEXT | Apple Photos' own identifier for the asset. Every other table points here by photo_uuid. | – |
| `filename` | – | Apple Photos' own name for the file. | – |
| `original_filename` | – | The name the file had when it came in, such as IMG_0117.jpg. | – |
| `created` | – | When the photo was taken, in UTC (YYYY-MM-DD HH:MM:SS). Local time is created plus tz_offset seconds. | – |
| `year` | – | The year the photo was taken, in its local time (created plus tz_offset). | – |
| `added` | – | When it was added to the library, in UTC. | – |
| `favourite` | – | 1 if you marked it a favorite in Photos. | – |
| `rating` | – | Apple Photos' own star rating, new in macOS 27. Read-only: Apple Photos' scripting cannot set it. | – |
| `hidden` | – | 1 if it is in Apple Photos' Hidden album. | – |
| `trashed` | – | 1 if it is in Recently Deleted. | – |
| `kind` | – | 0 a photo, 1 a video (ZKIND). | – |
| `width` | – | Width in pixels, as displayed. | px |
| `height` | – | Height in pixels, as displayed. | px |
| `aspect_ratio` | – | Width ÷ height, as displayed: above 1 landscape, below 1 portrait. | – |
| `latitude` | – | Where it was taken, in degrees; NULL when it has no location. | degrees |
| `longitude` | – | Where it was taken, in degrees; NULL when it has no location. | degrees |
| `screenshot` | – | Whether Apple Photos detected a screen in it: a screenshot or a photo of a screen. 1 for both; saved screenshots alone are kind_subtype = 10. | – |
| `hdr_type` | – | Which kind of HDR the camera recorded (ZHDRTYPE): 0 no HDR; 2 Auto HDR of iPhone 8 and X; 3 HDR mode of iPhone 4 to 7, the normal photo kept too; 4 the normal photo kept beside an HDR shot, not HDR; 5 HDR video, from iPhone 14 on; 10 HDR photo with a gain map, from iPhone 12 on. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `depth_type` | – | 1 on a still is Portrait; 2 on a video is Cinematic. | – |
| `burst` | – | 1 if it was taken as part of a burst. | – |
| `burst_uuid` | – | The burst this photo is a frame of; the frames of one burst share it. NULL outside a burst. | – |
| `burst_pick` | – | Apple Photos' pick for a burst frame, in bits: 2 not picked, 4 default pick, 8 picked by you, 16 the key photo; 0 a lone frame. NULL outside a burst. | – |
| `duplicate_state` | – | Apple Photos' duplicate visibility state (ZDUPLICATEASSETVISIBILITYSTATE). | – |
| `view_count` | – | How many times it has been opened in Photos. | – |
| `share_count` | – | How many times it has been shared. | – |
| `has_people` | – | 1 if Apple's scene analysis thinks it shows people, at medium confidence or more. | – |
| `face_count` | – | How many faces Apple's analysis counted. | – |
| `camera_make` | – | The camera maker, from EXIF. | – |
| `camera_model` | – | The camera model, from EXIF. | – |
| `lens` | – | The lens, from EXIF. | – |
| `iso` | – | ISO, from EXIF. | – |
| `aperture` | – | The f-number, from EXIF. | – |
| `shutter` | – | Shutter speed in seconds, from EXIF. | s |
| `focal` | – | Focal length in millimeters, from EXIF. | mm |
| `focal_35mm` | – | Focal length as its 35 mm equivalent, from EXIF. | mm |
| `flash` | – | 1 if the flash fired, from EXIF. | – |
| `kind_subtype` | – | Photos: 1 panorama, 2 Live Photo, 10 screenshot. Videos: 101 slo-mo, 102 time-lapse, 103 screen recording. | – |
| `playback_style` | – | 1 still, 2 animated image (GIF), 3 Live Photo, 4 video, 5 looping video. | – |
| `capture_device` | – | 0 back camera, 1 front camera (a selfie), 2 both at once (Dual Capture). | – |
| `visibility` | – | 0 in the library; 2 for cloud-shared assets Apple Photos keeps out of every Library view and count. | – |
| `shared_library` | – | 1 in the Shared Library, 0 in your Personal Library (View ▸ Both, Personal or Shared). | – |
| `imported_by` | – | How it came into Apple Photos: 1 Camera (back), 2 Camera (front), 3 another app, 4 Apple Photos on iPhone or iPad, 5 Apple Photos on a Mac, 8 an Apple app (screenshots, Messages, Safari, AirDrop), 12 Shared with You; 0 not recorded. | – |
| `import_app` | – | The bundle id of the app that saved it, such as net.whatsapp.WhatsApp. | – |
| `syndication_id` | – | The Messages conversation a Shared with You photo was saved from. | – |
| `share_originator` | – | An opaque iCloud id of who shared it into a shared album. | – |
| `editor_app` | – | The bundle id of the app that last edited it. | – |
| `date_source` | – | How Apple Photos found its date: 1 the file's metadata, 3 the file or import time; 0 none. | – |
| `tz_offset_inferred` | – | Seconds east of UTC that Apple Photos inferred for where it was taken. | – |
| `exif_timestamp` | – | The date and time in the file's EXIF, as written (local, no zone). | – |
| `alternate_date` | – | An alternate date Apple Photos kept at import, in UTC. | – |
| `original_width` | – | The original's width in pixels as stored, not turned for display. | – |
| `original_height` | – | The original's height in pixels as stored, not turned for display. | – |
| `trashed_at` | – | When it was moved to Recently Deleted, in UTC. | – |
| `last_viewed` | – | When it was last opened in Photos, in UTC. | – |
| `last_shared` | – | When it was last shared, in UTC. | – |
| `adjusted_at` | – | When it was last edited, in UTC. | – |
| `adjustments` | – | 0 original, 2 edited by someone (Photos, Markup), 3 adjusted by the Camera as it saved. | – |
| `import_session` | – | The import session it came in with, when it was imported on this Mac rather than synced. | – |
| `thumb_index` | – | Apple's frame index into its packed thumbnail files; −1 for no thumbnail. | – |
| `file_size` | – | The original file's size in bytes; NULL when unknown. | bytes |
| `cloud_guid` | – | Apple Photos' iCloud identifier for the photo; it stays the same in another library where the uuid does not. | – |
| `original_hash` | – | Apple Photos' stable hash of the original file; exact copies share it. | – |
| `tz_offset` | – | Seconds east of UTC where it was taken, on its date; this Mac's when Apple Photos knows no time zone for it. | s |
| `tz_name` | – | The time zone where it was taken, such as Europe/Oslo or GMT+0200; empty when Apple Photos knows none. | – |
| `location_accuracy` | – | Horizontal GPS accuracy in meters, where one was recorded. | m |
| `white_balance` | – | EXIF white balance: 0 auto, 1 manual. A few carry EXIF light-source codes (2, 3, 9, 10, 11). Never Kelvin. | – |
| `altitude` | – | Meters above sea level, where recorded. | m |
| `title` | – | The title in Apple Photos' Info window; mostly the name it was imported with. | – |
| `caption` | – | The caption typed in Apple Photos' Info window, if any. | – |
| `duration` | – | A video's length in seconds; NULL for photos and for 0. | s |
| `file_type` | – | The original file's type as a Uniform Type Identifier, such as public.jpeg, public.heic or com.apple.quicktime-movie. | – |
| `raw_pair` | – | 1 if a RAW file is kept with this photo (RAW+JPEG or RAW+HEIC), else 0. | – |
| `raw_original` | – | With a RAW kept beside it: 1 if Apple Photos uses the RAW as the original, 0 the JPEG or HEIC. NULL without a RAW. | – |
| `original_local` | – | 1 if the original file is on this Mac, 0 if it is only in iCloud (Optimize Mac Storage); NULL when Apple Photos does not say. | – |
| `original_in_icloud` | – | 1 if the original is stored in iCloud Photos, 0 if Apple Photos says it is not; NULL when Apple Photos does not say, as in a library that never synced. | – |
| `aesthetics` | REAL | Apple's score: how pleasing Apple's model finds the photo overall. Scores run from 0 to 100. Many photos share exactly 50, which makes the one tall bar. | – |
| `curation` | REAL | Apple's score: apple's curation score. Apple doesn't document it; by its name, how likely Apple Photos is to feature the photo. Scores run from 0 to 100. Photos that share exactly 0 or 50 make the two tall bars. | – |
| `iconic` | REAL | Apple's score: how much it looks like the defining shot of a moment. Graded photos run from 0 to 100. A score of exactly −1 or −2 sits below that range. | – |
| `promotion` | REAL | Apple's score: apple's promotion score. Apple doesn't document it; by its name, how strongly Apple Photos promotes the photo. Apple Photos stores this score but doesn't say what it means. | – |
| `highlight_visibility` | REAL | Apple's score: apple's highlight visibility score. Apple doesn't document it; by its name, how visible Apple Photos makes the photo in highlights. Scores run from 0 to 100. Most photos score close to 0. | – |
| `composition` | REAL | Apple's score: how well the frame is arranged. Scores run from about −100 to 100. | – |
| `lighting` | REAL | Apple's score: how good the light on the scene is. Scores run from about −100 to 100. | – |
| `subject` | REAL | Apple's score: how interesting the main subject is. Scores run from about −100 to 100. | – |
| `subject_choice` | REAL | Apple's score: how well chosen the subject is. Scores run from about −100 to 100. | – |
| `framing` | REAL | Apple's score: how well the subject sits in the frame. Scores run from about −100 to 100. | – |
| `timing` | REAL | Apple's score: how well the moment was caught. Scores run from about −70 to 90. Most photos sit a little above 0. | – |
| `sharpness` | REAL | Apple's score: how sharp the main subject is. Scores run from 0 to about 90. Most photos score below 20, so a high score stands out. | – |
| `lively_colour` | REAL | Apple's score: how vivid the colors are. Scores run from about −70 to 70. Most photos sit close to 0. | – |
| `colour_harmony` | REAL | Apple's score: how well the colors go together. Scores run from just below 0 to about 50. Most photos sit close to 0. | – |
| `background_blur` | REAL | Apple's score: how pleasingly the background is blurred. Scores run from about −100 to 100. A high score means a softly blurred background. | – |
| `perspective` | REAL | Apple's score: how good the viewpoint and angle are. Scores run from about −60 to 85. | – |
| `symmetry` | REAL | Apple's score: how symmetrical the picture is. Scores run from 0 to about 90. Nearly every photo scores close to 0, so a high score is rare. | – |
| `patterns` | REAL | Apple's score: how strongly repeating patterns feature. Scores run from 0 to 100, and higher means stronger patterns. Most photos score close to 0. | – |
| `reflections` | REAL | Apple's score: how strongly reflections feature. Scores run from about −20 to 70, and higher means stronger reflections. Most photos sit close to 0. | – |
| `post_processing` | REAL | Apple's score: apple's post-processing score; higher is better. Scores run from about −90 to 60. Apple does not say what it measures; most photos sit close to 0. | – |
| `camera_tilt` | REAL | Apple's score: how level the camera was; 0 is best. Scores run from about −30 to 10; the closer to 0, the more level. Most photos sit just below 0. | – |
| `noise` | REAL | Apple's score: how free of noise the photo is; 0 is best. Scores run from −100 to 0, where 0 is no visible noise. Most photos sit just below 0. | – |
| `failed_shot` | REAL | Apple's score: how far from a failed shot; 0 is best. Scores run from −100 to 0, where 0 is furthest from a failed shot. Almost every photo sits just below 0, so the few further left are the ones to check. | – |
| `intrusive_object` | REAL | Apple's score: how free of intrusive objects; 0 is best. Scores run from −100 to 0, where 0 is nothing in the way. Most photos sit just below 0. | – |
| `low_light` | REAL | Apple's score: how dark the scene is; lower is better. Scores run from 0 to 100, and a high score is a dark scene. Most photos score close to 0. | – |
| `immersiveness` | REAL | Apple's score: how much the photo draws you into the scene. Scores run from 0 to 100. Nearly every photo scores close to 0, so a high score is rare. | – |
| `activity` | REAL | Apple's score: how much action the photo shows. Scores run from 0 to 100, and higher means more action. Most photos sit at exactly 50; only a few score above it. | – |
| `wallpaper` | REAL | Apple's score: how well it would work as a wallpaper. Scores run from 0 to about 90. Many photos share exactly 50, which makes the one tall bar. | – |
| `exposure` | REAL | Apple's exposure score. Scores run from 0 to 100, and the lowest are the worst exposed. Many photos share exactly 50. | – |
| `blurriness` | REAL | Apple's blurriness score. Scores run from 0 to 100, and the lowest are the blurriest. Many photos share exactly 50. | – |
| `audio` | REAL | Apple's score: how good a video's sound is. Scores run from 0 to 100. Many photos share exactly 50, which makes the one tall bar. | – |
| `video_score` | REAL | Apple's score: how good the video is overall. Scores run from 0 to 100. Every still photo sits at exactly 50, so only videos spread across the chart. | – |
| `thumb_scope` | INTEGER | Where its 640 px thumbnail lives: 0 the library, 1 cloud sharing, 2 syndication, 3 only in an iCloud Link, not in the Library, 4 a shared collection; NULL none. | – |
| `place_city` | TEXT | The nearest city, from Apple's offline reverse geocode; your name for it where you renamed it in Settings ▸ Places (photos_city keeps Apple's). | – |
| `place_state` | TEXT | The state or region, from Apple's reverse geocode. | – |
| `place_country` | TEXT | The country, from Apple's reverse geocode; your name for it where you renamed it (photos_country keeps Apple's). | – |
| `place_country_code` | TEXT | The country's two-letter code, from Apple's reverse geocode. | – |
| `place_area` | TEXT | The municipality or county, from Apple's reverse geocode. | – |
| `place_postal` | TEXT | The postal code, from Apple's reverse geocode. | – |
| `place_street` | TEXT | The street, from Apple's reverse geocode. | – |
| `place_address` | TEXT | The whole address as one line, from Apple's reverse geocode. | – |
| `place_landmark` | TEXT | Apple's area of interest for the photo (a landmark, park, campus or venue), the smallest one in its place hierarchy; your name for it where you renamed it (photos_landmark keeps Apple's). | – |
| `nearest_landmark` | TEXT | The closest landmark (from the landmark table) within 500 m of its edge; NULL when none is that close. | – |
| `nearest_landmark_id` | INTEGER | That landmark's id in the landmark table, as two places can share a name. | – |
| `landmark_distance_m` | REAL | Meters from the photo to that landmark's center. | – |
| `closed_eyes` | INTEGER | 1 if a face on it has its eyes shut. | – |
| `smiling` | INTEGER | 1 if a face on it is smiling. | – |
| `named_person` | INTEGER | 1 if a face on it belongs to a person you named. | – |
| `unnamed_face` | INTEGER | 1 if a visible person's face on it has no name, or no person at all. | – |
| `pet_face` | INTEGER | 1 if Apple Photos found a dog's or cat's face on it. | – |
| `people_no_face` | INTEGER | How many people Apple Photos saw in it with no visible face (a body, no face record of size), named or not; pets, hidden ones and bodies that belong to a face already counted are left out. | – |
| `faces_counted` | INTEGER | How many people's faces it has, leaving out hidden ones and small faces in the background (size under 0.05); NULL with none. | – |
| `all_eyes_open` | INTEGER | 1 if every counted face has its eyes open; NULL with no counted face. | – |
| `all_smiling` | INTEGER | 1 if every counted face is smiling; NULL with no counted face. | – |
| `all_sharp` | INTEGER | 1 if every counted face has a face quality of 0.4 or more; NULL with no counted face. | – |
| `largest_face` | REAL | The biggest counted face's side, as a percentage of the photo's long side; NULL with no counted face. | – |
| `apple_caption` | TEXT | The sentence Apple Photos wrote about it ("a group of people sitting at a table outside"), which search finds; NULL when Apple Photos has none or marked it unsafe. | – |
| `apple_caption_confidence` | REAL | How sure Apple Photos was of its caption, 0 to 100. | – |
| `apple_transcript` | TEXT | A video's spoken words as Apple Photos heard them, which search finds; NULL without speech. | – |
| `face_sharpness` | REAL | How sharp the faces are, 0 to 100, from Apple Photos' media analysis; 0 or NULL without a face. | – |
| `shot_type` | INTEGER | How close the shot is framed on its people, from Apple Photos' media analysis (ZSHOTTYPE): 1 extreme close-up; likely, not confirmed; 2 close-up; likely, not confirmed; 3 medium shot; likely, not confirmed; 4 wide shot; likely, not confirmed. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `document` | INTEGER | 1 if Apple Photos files it under Documents. | – |
| `receipt` | INTEGER | 1 if Apple Photos files it under Receipts. | – |
| `illustration` | INTEGER | 1 if Apple Photos files it under Illustrations. | – |
| `handwriting` | INTEGER | 1 if Apple Photos files it under Handwriting. | – |
| `identity_document` | INTEGER | 1 if Apple Photos found an identity document on it: an ID card, driving license, passport, visa or Aadhaar. | – |
| `captured_by_me` | INTEGER | 1 if Apple Photos counts it as Captured by Me. | – |
| `photos_country` | TEXT | Apple Photos' own name for the country, whatever you renamed it to (place_country shows yours). | – |
| `photos_city` | TEXT | Apple Photos' own name for the city, whatever you renamed it to (place_city shows yours). | – |
| `photos_landmark` | TEXT | Apple Photos' own name for the area of interest, whatever you renamed it to (place_landmark shows yours). | – |
| `place_region` | – | Your region the photo's city or area sits in (ai_place_region.name); NULL for none. | – |
| `place_group` | – | place_region under its old name, kept for saved queries. | – |
| `place_code` | TEXT | The code of the country shown (place_country_code). | – |

### The codes of photo.hdr_type

| Code | Words | Certainty |
|---|---|---|
| 0 | no HDR | decoded |
| 2 | Auto HDR | decoded |
| 3 | HDR mode | decoded |
| 4 | the normal photo kept beside an HDR shot, not HDR | decoded |
| 5 | HDR video | decoded |
| 10 | HDR photo | decoded |

### The codes of photo.shot_type

| Code | Words | Certainty |
|---|---|---|
| 1 | extreme close-up | likely |
| 2 | close-up | likely |
| 3 | medium shot | likely |
| 4 | wide shot | likely |
