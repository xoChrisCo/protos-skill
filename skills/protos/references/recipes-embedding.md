# Face Recipes, Old Prints and Rotation Check

> What Estimated Age, Odd Moments, Outfits, Smile, Crying Face, Silly Face, Old Prints and Rotation Check give you, what they need, and how well they do.

Applies to Protos 1.0.

Estimated Age, Odd Moments, Outfits, Smile, Crying Face, Silly Face, Old Prints and Rotation Check are built-in recipes that read faces, spot old prints or check rotation. They are in **AI Studio ▸ Recipes**. They ask no AI model a question, and nothing leaves your Mac. To run one, see [Run a recipe](recipes.md#run-a-recipe).

Old Prints reads the embeddings from **Embed Photos**, so run that first. Smile, Crying Face and Silly Face are scored by the **Embed Faces** run itself, and Rotation Check prepares its own photos when you run it. Estimated Age, Odd Moments and Outfits make their own embeddings during the run and need the model downloaded. See [Embed and Match](embeddings.md). Several of these recipes also use a small trained model that ships with Protos; this help calls it [Protos's weights](glossary.md#protos-terms). Protos includes the trained model but none of the photos it learned from.

[Sensitive Photos](recipe-explicit.md) and [Place Guess](recipe-place-guess.md) work the same way and have their own pages.

## Estimated Age

Estimated Age estimates an age from each face and compares it with the person's real age on the day the photo was taken.

| Fact | Detail |
|---|---|
| Where you see it | **Analytics ▸ Person ▸ Estimated Age**, and the `estimated_age` tag on each photo in a query |
| Needs | The SigLIP 2 Base model downloaded (EmbeddingGemma 2 or So400m also work), and a birth date for each person, set in **Settings ▸ People** |
| Reads | Each named person's face, cropped at twice the face's size from the Apple Photos preview |
| Accuracy | In a test on 6 000 faces of 20 people, the gap between estimated and real age varied by about 5 years for the same person. It found 82 % of the faces under 18. It reads about 70 000 faces in about 4 minutes on an M5 Max. On a smaller chip it can take several times longer. |

The difference between the two is the gap that Analytics charts. Protos compares the crop with descriptions such as "a face of a 30 year old person" for every age from 0 to 100. The estimate is the average of those ages, weighted by how well each fits, and is shown in whole years. The real age comes from the birth date and the date taken, so you do not answer anything. Read a person's trend rather than one photo, because make-up, light or a filter can shift one estimate by years.

## Odd Moments

Odd Moments finds the photos where a person was caught in an unusual moment: mid-movement, at an unusual angle or in a strange shadow.

| Fact | Detail |
|---|---|
| Where you see it | **Analytics ▸ Person ▸ Odd Moments**, which shows each person's most unusual few |
| Needs | The SigLIP 2 So400m or Base model downloaded, and a birth date for each person (**Settings ▸ People**). It reads people who were 3 or older that day and whose face fills at least 5 % of the photo's longer side. |
| Reads | Each person's head and shoulders, cropped from the Apple Photos preview, with the SigLIP 2 So400m model, or the smaller SigLIP 2 Base when So400m is not downloaded. A run keeps the size it started on. |
| Accuracy | On people it never learned from, about half of each person's four highest-scoring faces were judged Odd or Very Odd by a person. |

The steps are 0 Ordinary, 1 Slightly Odd, 2 Odd and 3 Very Odd, shown for example as "2.4 · Odd". Protos's weights estimate how likely each step is. The score is the average of the steps weighted by those chances, so it can fall between two steps. A photo's score is the score of its highest-scoring face.

Odd Moments looks for an unusual moment, not a poor photo, so blurred, dark and badly exposed faces score low on purpose. Smaller faces are left out, because too little of them shows.

## Outfits

Outfits reads what each named person wears and how their hair is: the main garment, how dressed up they are, the style, colors, hair, accessories such as a hat or glasses, and whether a logo shows.

| Fact | Detail |
|---|---|
| Where you see it | **Analytics ▸ Person**, which shows what a person wears and how it changes over the years |
| Needs | The SigLIP 2 Base or EmbeddingGemma 2 model downloaded, and a birth date for each person (**Settings ▸ People**). It reads the face of every person aged 3 or older, alone or with others, if the face fills at least 4 % of the photo's longer side and has room for the body below it. |
| Reads | The upper body around the face, cropped from the Apple Photos preview |
| Accuracy | On faces it was not trained on, it named the main garment right 75 % of the time for a person alone and 66 % with others. It reads about 440 faces a second on an M5 Max. A smaller chip can be several times slower. |

A face whose clothes cannot be seen is Not Applicable. Babies and toddlers are left out, because their clothes say little.

On your Mac, Protos compares the crop with descriptions: whether the clothes can be seen, 19 garments, four levels of dress, and each color, hair color and accessory. Hair is none when the descriptions for a bald head beat every hair color and no hat, cap or helmet shows. Protos's weights sharpen the main garment, how dressed up the person is, the style, hair length and the logo. A uniform or workwear counts as work clothes, so it is not on the dressed-up scale.

Outfits most often mistakes Smart, one of the four levels of dress, for casual. Trousers and skirts are not among the 19 garments, because the crop rarely shows legs and feet.

## Smile

Smile scores how big the smile is on each face, shown for example as "3.2 · Big Grin".

| Fact | Detail |
|---|---|
| Where you see it | **Library ▸ People ▸ Smile** and **Info ▸ AI Model Scores** |
| Needs | **Embed Faces**, and a birth date for each person, which you set in **Settings ▸ People**. Faces under 4.5 % of the photo's longer side are skipped, because they are too small to read an expression. |
| Reads | Each face's embedding from **Embed Faces** (SigLIP 2 on the tight face crop) |
| Accuracy | On 39 faces answered by hand, Smile scored 85 % within one step of the answer. |

Smile is one of the three Expressions recipes, with Crying Face and Silly Face. The steps are:

| Step | Name | What it looks like |
|---|---|---|
| 0 | Not Smiling | No smile |
| 1 | Slight Smile | Lips closed |
| 2 | Smile | Showing teeth |
| 3 | Big Grin | Cheeks raised, eyes narrowed |
| 4 | Laughing | Mouth open |

Protos's weights estimate how likely each step is. The score is the average of the steps weighted by those chances, so it can fall between two steps. A smile that shows teeth can score a step too high, as a grin. A photo's score is the score of its biggest smile.

## Crying Face

Crying Face scores how likely each face shows crying, from 0 to 100 %.

| Fact | Detail |
|---|---|
| Where you see it | **Library ▸ People ▸ Crying Face** and **Info ▸ AI Model Scores** |
| Needs | **Embed Faces**, and a birth date for each person, which you set in **Settings ▸ People**. Faces under 4.5 % of the photo's longer side are skipped. |
| Reads | Each face's embedding from **Embed Faces** |
| Accuracy | In a test on 204 faces answered by hand, 5 of its top 10 faces were crying. |

Crying Face is one of the three Expressions recipes. Protos's weights say yes or no, and the score is the chance of yes. A photo's score is the score of its highest-scoring face. Crying faces are rare in most libraries, so read the top of the list rather than the score of one face.

## Silly Face

Silly Face scores how likely each face is a face pulled on purpose, from 0 to 100 %: a tongue out, crossed eyes, a pout for the camera.

| Fact | Detail |
|---|---|
| Where you see it | **Library ▸ People ▸ Silly Face** and **Info ▸ AI Model Scores** |
| Needs | **Embed Faces**, and a birth date for each person, which you set in **Settings ▸ People**. Faces under 4.5 % of the photo's longer side are skipped. |
| Reads | Each face's embedding from **Embed Faces** |
| Accuracy | In a test on 204 faces answered by hand, all of its top 10 faces were silly faces. |

Silly Face is one of the three Expressions recipes. Protos's weights say yes or no, and the score is the chance of yes. A photo's score is the score of its highest-scoring face. The scores shift a little between a thumbnail and the full photo, but the order holds.

## Old Prints

Old Prints scores how clearly each photo is an old one, from 0 to 9 in tenths: 0 A Modern Photo, 3 Some Look of Film or Age, 6 Probably an Old Print or a Scan, 9 Clearly an Old Print. Sort by it to find the prints you scanned or photographed, so you can date them or tidy them.

| Fact | Detail |
|---|---|
| Where you see it | **Library ▸ AI Albums ▸ Old Prints** once it has run, and in filters and sorts by its score |
| Needs | **Embed Photos** |
| Reads | Each photo's embedding from **Embed Photos**, made with SigLIP 2 Base. It reads every photo, about a second for every 1 000. |
| Accuracy | On a test library of 10 127 photos, old photos (from a photo scanner, or dated before 2000) scored above modern ones (a phone or camera, 2005 or later) in 99.3 % of pairs. 99.3 % of the modern photos scored 3 or less, and 77 % of the old ones 6 or more. |

Scans and phone shots of prints score highest, and so do faded color, sepia, black-and-white film prints, white borders and paper texture. A new photo made black and white with an edit or a filter scores low. Protos's weights here are made from words, not from labeled photos: phrases for old prints, such as "a scanned old photograph" and "an old photo with a white border", against phrases for modern photos, such as "a sharp smartphone photo" and "a modern black and white portrait".

Before December 2026, Old Prints asked a vision model whether a photo was a print and guessed its year. Those answers are kept in the database.

## Rotation Check

Rotation Check finds photos stored the wrong way round: turned left, right or upside down.

| Fact | Detail |
|---|---|
| Where you see it | **Library ▸ Data Quality ▸ Rotated**, where you approve the turn. See [Rotated](rotated.md). |
| Needs | **Embed Rotated Photos**. Its Run dialog prepares the photos it has not seen yet, then checks them. See [Run Rotation Check](recipes.md#run-rotation-check). |
| Reads | Each thumbnail, turned four ways, with SigLIP 2 Base |
| Accuracy | In a test on 20 000 photos, with the flagged ones checked by hand, 94 % of the photos it flagged were clearly turned, 3 % had no right way up (food shot from above) and 3 % were wrong. It flags about 3 photos in every 1 000. |

Its answer for each photo is No, Left, Right or Upside Down. It never answers Not Applicable.

A small scorer rates how upright each turn looks. A photo is flagged only when another turn looks clearly more upright than the photo as stored. Rotation Check learns this scorer on your Mac in its first run, from up to 5 000 of your own photos, each turned four ways, so the right answer is known. The run needs at least 100 photos. Later runs reuse what it learned.

## Where the answers are stored

The answers can be read in [Data Studio](data-studio.md):

| Recipe | Table | What a row holds |
|---|---|---|
| Estimated Age | `ai_face_age` | One row per face, with `age` in years, with decimals, `model` and `method` |
| Odd Moments | `ai_face_score` | One value per face and run, from 0 to 100: the step times 100 divided by 3, so step 2.4 is stored as 80. `ai_score` holds the photo's highest-scoring face. |
| Outfits | `ai_face_label`, `ai_face_style`, `ai_face_style_read` | `ai_face_label` per run, `ai_face_style` per face (its fields are in the next table), and in `ai_face_style_read` which weights read each face. New weights read every face again. |
| Smile | `ai_face_score` | One value per face and run, from 0 to 100: the step times 100 divided by 4. `ai_score` holds the photo's biggest smile. |
| Crying Face | `ai_face_score` | One value per face and run: the chance the face shows crying, from 0 to 100. `ai_score` holds the photo's highest-scoring face. |
| Silly Face | `ai_face_score` | One value per face and run: the chance of a silly face, from 0 to 100. `ai_score` holds the photo's highest-scoring face. |
| Old Prints | `ai_score` | One value per photo and run, from 0 to 100: the step times 100 divided by 9. |
| Rotation Check | `ai_class`, `ai_class_turns` | One class for each photo in `ai_class`. Its four scores are kept in `ai_class_turns`, so you can change in SQL how sure Rotation Check must be before it flags a photo. |

No confidence is stored for Odd Moments, Smile, Crying Face or Silly Face. The query **Body in Frame** lists the faces Outfits reads.

The fields of `ai_face_style` are:

| Field | What it holds |
|---|---|
| `pieces` | The main garment, one of 19, folk dress among them |
| `formality` | How dressed up, 0 to 9 in tenths, or `uniform` or `workwear` |
| `style` | The style |
| `colour`, `second_colour` | The main and second color |
| `hair_colour`, `hair_length` | The hair; each is `none` for a bald head |
| `extras` | One row for each accessory seen |
| `logo` | Whether a logo shows |
