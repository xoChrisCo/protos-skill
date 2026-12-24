# Database Schema: the face table

> The columns of the face table in Protos's library.db.

Applies to Protos 1.0.

This page lists the columns of the `face` table in Protos's database, with each column's type and meaning, and the codes of its coded columns. The table is read from Apple Photos and made again by every update. The other tables are on the [Database Schema](reference-schema.md) page.

## The face table

Every face Apple Photos found, tiny background faces and pets (detection_type) included. Each has its pose, eyes, smile, quality and Apple's face print; photo.face_count counts only people's faces big enough.

| Column | Type | Meaning | Range |
|---|---|---|---|
| `id` | INTEGER | The face's number. | – |
| `photos_id` | TEXT | Apple Photos' own identifier for the face. | – |
| `photo_uuid` | TEXT | The photo this row is about (photo.uuid). | – |
| `person_id` | INTEGER | The person the face belongs to (person.id); NULL when none. | – |
| `quality` | REAL | Apple's face quality (ZQUALITY): −1 where Apple has not measured it, else 0 to about 0.9. | −1 (not measured), else 0 to about 0.9 |
| `quality_measure` | REAL | Apple's face quality measure (ZQUALITYMEASURE): a whole number, 0 to about 750. | 0 to about 750 |
| `size` | REAL | The face's size (ZSIZE), 0 to 1. | 0 to 1 |
| `center_x` | REAL | The face's center across the image (ZCENTERX), about 0 to 1. | about 0 to 1 |
| `center_y` | REAL | The face's center in the other direction (ZCENTERY), about 0 to 1. | about 0 to 1 |
| `roll` | REAL | The head's tilt (ZROLL), in radians, −π to π. | radians |
| `yaw` | REAL | The head's turn (ZPOSEYAW). | – |
| `blur` | REAL | Apple's blur score for the face, 0 to 1. | 0 to 1 |
| `eyes_state` | REAL | Whether Apple Photos saw this face's eyes open or shut (ZEYESSTATE): 0 not analyzed; 1 eyes shut; 2 eyes open. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `left_eye_closed` | REAL | 1 if the left eye is shut. | – |
| `right_eye_closed` | REAL | 1 if the right eye is shut. | – |
| `has_smile` | REAL | 1 if the face is smiling. | – |
| `smile_type` | REAL | Kind of smile Apple Photos saw on this face (ZSMILETYPE): 0 not analyzed; 1 not decoded; Apple documents none of these codes; 2 not decoded; Apple documents none of these codes. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `expression` | REAL | Facial expression Apple Photos saw on this face (ZFACEEXPRESSIONTYPE): 0 not analyzed; 1 not decoded; Apple documents none of these codes; 2 not decoded; Apple documents none of these codes; 3 not decoded; Apple documents none of these codes; 4 not decoded; Apple documents none of these codes; 5 not decoded; Apple documents none of these codes; 6 not decoded; Apple documents none of these codes. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `age_type` | REAL | Apple Photos' age group for this face, from baby to older adult (ZAGETYPE): 0 not analyzed; 1 baby; 2 child; 3 young adult; 4 older adult; 5 adult. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `gender_type` | REAL | Whether Apple Photos takes this face for a man or a woman (ZGENDERTYPE): 0 not analyzed; 1 man; 2 woman. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `glasses` | REAL | Whether Apple Photos saw glasses or sunglasses on this face (ZGLASSESTYPE): 0 not analyzed; 1 glasses; 2 sunglasses; 3 no glasses. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `facial_hair` | REAL | Beard, mustache or stubble Apple Photos saw on this face (ZFACIALHAIRTYPE): 0 not analyzed; 1 none; likely, not confirmed; 2 beard or mustache; likely, not confirmed; 3 goatee; likely, not confirmed; 4 not decoded; Apple documents none of these codes; 5 stubble; likely, not confirmed. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `headgear` | REAL | Hat or other headwear Apple Photos saw on this face (ZHEADGEARTYPE): 0 not analyzed; 1 not decoded; Apple documents none of these codes; 2 not decoded; Apple documents none of these codes; 3 not decoded; Apple documents none of these codes; 4 not decoded; Apple documents none of these codes; 5 none; likely, not confirmed. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `gaze` | REAL | Whether this face looks at the camera (ZGAZETYPE): 0 not analyzed; 1 looking at the camera; 2 looking away; 2, 3, 4, 5 not told apart; 3 looking away; 2, 3, 4, 5 not told apart; 4 looking away; 2, 3, 4, 5 not told apart; 5 looking away; 2, 3, 4, 5 not told apart. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `pose` | REAL | Which way the head is turned (ZPOSETYPE): 0 not analyzed; 1 facing the camera; 2 in profile, head turned about 57° to one side; 3 three-quarter view, about 26° to one side; 4 in profile, head turned about 57° to the other side; 5 three-quarter view, about 26° to the other side. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `hidden` | REAL | 1 if the face is hidden in Photos. | – |
| `in_trash` | REAL | 1 if the face is in the trash. | – |
| `manual` | REAL | 1 if the face was added by hand. | – |
| `training_type` | REAL | Whether Apple Photos keeps this face as an example of the person (ZTRAININGTYPE): 0 ordinary face; 1 kept to recognize the person; 1, 2, 3, 5 not told apart; 2 kept to recognize the person; 1, 2, 3, 5 not told apart; 3 kept to recognize the person; 1, 2, 3, 5 not told apart; 5 kept to recognize the person; 1, 2, 3, 5 not told apart. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `detection_type` | REAL | What Apple Photos found here: a person, a dog or a cat (ZDETECTIONTYPE): 1 a person; 3 a dog; 4 a cat. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `name_source` | REAL | Where the name on this face came from (ZNAMESOURCE): 0 none recorded; 1 not decoded; Apple documents none of these codes; 2 not decoded; Apple documents none of these codes; 3 not decoded; Apple documents none of these codes; 5 not decoded; Apple documents none of these codes; 6 not decoded; Apple documents none of these codes. Decoded from your library; Apple documents none of these codes. Join value_code for the words. | – |
| `source_width` | REAL | The width of the image the face was found in, in pixels. | px |
| `source_height` | REAL | The height of the image the face was found in, in pixels. | px |
| `body_center_x` | REAL | The center of the body Apple found under the face, across the image (ZBODYCENTERX), 0 to 1; 0 when none. | 0 to 1 |
| `body_center_y` | REAL | The body's center in the other direction (ZBODYCENTERY), 0 to 1, up from the bottom like center_y. | 0 to 1 |
| `body_width` | REAL | The body's width (ZBODYWIDTH), as a share of the image's width; 0 when none. | 0 to 1 |
| `body_height` | REAL | The body's height (ZBODYHEIGHT), as a share of the image's height; 0 when none. | 0 to 1 |
| `faceprint_version` | INTEGER | The version of Apple's face print. | – |
| `faceprint` | BLOB | Apple's face print, as stored by Photos. | – |

### The codes of face.age_type

| Code | Words | Certainty |
|---|---|---|
| 0 | not analyzed | decoded |
| 1 | baby | decoded |
| 2 | child | decoded |
| 3 | young adult | decoded |
| 4 | older adult | decoded |
| 5 | adult | decoded |

### The codes of face.detection_type

| Code | Words | Certainty |
|---|---|---|
| 1 | person | decoded |
| 3 | dog | decoded |
| 4 | cat | decoded |

### The codes of face.expression

| Code | Words | Certainty |
|---|---|---|
| 0 | not analyzed | decoded |
| 1 | code 1 | unknown |
| 2 | code 2 | unknown |
| 3 | code 3 | unknown |
| 4 | code 4 | unknown |
| 5 | code 5 | unknown |
| 6 | code 6 | unknown |

### The codes of face.eyes_state

| Code | Words | Certainty |
|---|---|---|
| 0 | not analyzed | decoded |
| 1 | shut | decoded |
| 2 | open | decoded |

### The codes of face.facial_hair

| Code | Words | Certainty |
|---|---|---|
| 0 | not analyzed | decoded |
| 1 | none | likely |
| 2 | beard or mustache | likely |
| 3 | goatee | likely |
| 4 | code 4 | unknown |
| 5 | stubble | likely |

### The codes of face.gaze

| Code | Words | Certainty |
|---|---|---|
| 0 | not analyzed | decoded |
| 1 | at the camera | decoded |
| 2 | away | group |
| 3 | away | group |
| 4 | away | group |
| 5 | away | group |

### The codes of face.gender_type

| Code | Words | Certainty |
|---|---|---|
| 0 | not analyzed | decoded |
| 1 | man | decoded |
| 2 | woman | decoded |

### The codes of face.glasses

| Code | Words | Certainty |
|---|---|---|
| 0 | not analyzed | decoded |
| 1 | glasses | decoded |
| 2 | sunglasses | decoded |
| 3 | no glasses | decoded |

### The codes of face.headgear

| Code | Words | Certainty |
|---|---|---|
| 0 | not analyzed | decoded |
| 1 | code 1 | unknown |
| 2 | code 2 | unknown |
| 3 | code 3 | unknown |
| 4 | code 4 | unknown |
| 5 | none | likely |

### The codes of face.name_source

| Code | Words | Certainty |
|---|---|---|
| 0 | none recorded | decoded |
| 1 | code 1 | unknown |
| 2 | code 2 | unknown |
| 3 | code 3 | unknown |
| 5 | code 5 | unknown |
| 6 | code 6 | unknown |

### The codes of face.pose

| Code | Words | Certainty |
|---|---|---|
| 0 | not analyzed | decoded |
| 1 | facing the camera | decoded |
| 2 | in profile | decoded |
| 3 | three-quarter view | decoded |
| 4 | in profile | decoded |
| 5 | three-quarter view | decoded |

### The codes of face.smile_type

| Code | Words | Certainty |
|---|---|---|
| 0 | not analyzed | decoded |
| 1 | code 1 | unknown |
| 2 | code 2 | unknown |

### The codes of face.training_type

| Code | Words | Certainty |
|---|---|---|
| 0 | ordinary face | decoded |
| 1 | example of the person | group |
| 2 | example of the person | group |
| 3 | example of the person | group |
| 5 | example of the person | group |
