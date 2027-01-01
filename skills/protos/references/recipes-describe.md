# Describe Recipes That Ask a Vision Model

> What Kids' Art, Style, Read Text, Pets, Tickets & Passes, Suggested Title, Activities and the other Describe recipes give you, and what to watch for.

Applies to Protos 1.0.

A Describe recipe writes short text about each photo, or each face, in named fields such as a caption, labels or the text in the picture. The built-in Describe recipes are in **AI Studio ▸ Recipes**. Each one asks a vision model (a model that reads pictures) on your Mac, unless you connect a model server. See [Models](models.md).

## How a Describe recipe answers

The model fills in one field at a time, such as a caption or a year, and each field has its own instruction. You see the answers in Info and in the recipe's AI Album, and you can filter by its tags and captions. Search looks for your words only in the answers of **Suggested Title** and **Make keywords for better search**. With **Include Synonyms and Narrower Words** on, a broad word can also match a recipe's tags. A photo the recipe does not apply to is Not Applicable. To run a recipe, see [Run a recipe](recipes.md#run-a-recipe).

## Activities

Activities tags each photo with up to three of 121 activities (skiing, hiking, a wedding, cooking at home and so on), the main one first. The activities fall into four groups: Sport, Travel, Social and Everyday. A photo where no one is doing anything, such as a document, a receipt or a screen, gets no tag and is Not Applicable.

An activity with a vague name collects photos that fit no activity. The usual mistake is a close neighbor: a walk read as a park outing, or a family meal as eating out.

In a test on 80 photos tagged by hand, Activities found about two thirds of the tags.

### Correct a photo's activities

Info shows a photo's activities as chips. Three commands correct them. Find them in the Command Palette (⌘K):

- **Add Activities…** adds activities to the selected photos.
- **Remove Activity** removes one activity from them.
- **Revert Activities to Guess** goes back to the model's answer.

You can also change a photo's activities in Info. Your choice replaces the model's for that photo and stays after a new run and after an update from Apple Photos. You can filter by activity in the Filter Builder.

## <a id="kids-art-and-keepsakes"></a>Kids' Art

Kids' Art finds your children's drawings, paintings, crafts and school work, and writes out any writing on them. For each photo it says whether a child made it, and gives a kind, a caption and the child's writing as text. A photo a child did not make is Not Applicable, so the album shows only children's art.

It starts from photos Apple labeled as art, a drawing or handwriting (the [query](shipped-queries.md) **Drawings and Handwriting**). Of those, the model reads only the ones whose [embedding](embeddings.md) looks like children's art, and the ones **Embed Photos** has not read yet.

## Make keywords for better search

Make keywords for better search gives every photo 30 to 60 keywords and a one-line caption, so the search in the toolbar finds the photo by what is in it: the breed or the dish, the broader word above it, how many people, what they are doing, the kind of document.

Each keyword also adds its everyday synonyms and the broader words above it (golden retriever: dog, domestic animal, animal), so a search for "pet" or "food" finds the photo. Search uses what the run has finished so far, so results improve while it runs. See [Search](search.md).

The recipe is slow: it takes about 2 seconds a photo on an M5 Max, so a large library takes days. On a smaller chip it can take several times longer. It runs in the background. Keywords describe only what is visible, with no people's names and no guessed feelings.

In a test of 30 searches on 499 photos, word search and meaning search together found 236 of 297 relevant photos, and 258 with these keywords added.

## Pets

Pets describes the pets in your photos: species, breed, color, what they are doing and how many there are. For several animals, the model describes the main one and counts them all. It reads photos with an animal in them, going by Apple's labels (the query **Animal Photos**).

## Read Text

Read Text writes out all the text in a photo and keeps its structure: headings, lists and tables. Use it to copy a menu, a sign or a document. It reads photos Apple Photos found text in (the query **Photos with Text**). It also saves the same text without formatting marks.

Titles become `#` headings, bullets and numbered lists stay lists, and tables become tables.

## Style

Style describes the outfit of the main person in a photo: the outfit in a sentence, the style, garments, colors, patterns, materials, footwear, accessories, hair, brands, how dressed up the person is (0 to 9), the season, the era and what stands out. It asks nothing about the person's body or skin, or how good they look. [Outfits](recipes-embedding.md#outfits) reads the clothes of each named person.

### <a id="style-list"></a>Style list

The style is one of 17, each with a short look the model reads: Casual, Smart Casual, Business, Formal / Black Tie, Streetwear, Athleisure, Sporty, Outdoor, Bohemian, Vintage, Minimalist, Preppy, Alternative, Traditional / National, Uniform / Workwear, Swimwear and Loungewear. Runs before this list wrote the style in their own words; Protos maps each of those answers to the nearest entry, by the words it uses or else by meaning, and keeps the original text. So older photos show a list entry with no new run, and you can correct one in Review.

It reads photos Apple found people in (the query **Photos with People**). It takes a few seconds a photo on an M5 Max. On a smaller chip it can take several times longer. The model writes the outfit sentence first, because judgments such as palette and season come out better once the description is written.

### <a id="stereotype"></a>Stereotype

Style also names the look the outfit reads as, a person's usual look rather than an occasion, from a fixed list of 67, such as Finance Bro (a button-down under a quilted vest with a logo patch), Gorpcore Hiker, Hippie, 1990s Grunge or Professor / Academic. It's a playful guess, shown only when Protos is confident: a small classifier reads the photo's embedding from Embed Photos, and a look shows only when it's clearly ahead of the next one, so most photos get **None**. In testing, 9 of 10 looks it showed were right. National dress, a uniform or black tie is in the style instead (Traditional / National, Uniform / Workwear, Formal / Black Tie). The looks have an AI Album of their own, **Stereotype**, and Style's album opens grouped by style. You can answer Stereotype in Review, one look a photo; your answers are kept.

The photos the classifier learned from were labeled by clothes, accessories and setting alone. A photo where Protos sees a child gets **None**, but Protos can miss a child. The classifier never infers ethnicity, religion, body, age, gender or disability. A name describes a look, not the person: anyone in a quilted vest over a button-down can read as Finance Bro.

## Suggest Tags

Suggest Tags proposes tags for the photos you select, and you approve or decline them photo by photo.

1. Select photos.
2. Choose **Image ▸ Suggest Tags…**, or click the ⋯ button in the Library toolbar and choose it there. The Command Palette (⌘K) finds it too.
3. In the Run dialog, choose a model. The selected photos are the default scope.
4. Start the run.
5. Review the answers. To approve a photo's tags, press Y. To decline them, press N.

Protos keeps approved suggestions. You can filter by them and export them, but search does not look for your words in them. Approving them does not write them to Apple Photos.

### Limit tag suggestions to your keywords

With **Limit to My Keywords**, the model picks tags only from your own list, so one photo does not get "beach" and another "seaside". With an empty list, the model may suggest any word. A line in the Run dialog says which applies.

The list is on the Suggest Tags recipe's page in AI Studio. To open it from the Run dialog, click **Edit List…**, or **Add Keywords…** while the list is empty.

- Each entry has a keyword, a short description for the model, and words that also match it.
- To add an entry, click +, or paste lines. To import or export a list as text, use the ⋯ menu.
- **Start from Photos' Keywords** adds the keywords your photos already have in Apple Photos. **Edit ▸ Undo** takes them off again.
- Protos refuses a name that another entry already uses.
- **If the model suggests a word not on the list** decides whether review shows such a word, marked, or leaves it out.
- The line under the list says how many words the list adds to each request. A long list makes every photo slower.

## Suggested Title

Suggested Title suggests a short title for a photo, as a person would write it in an album, such as "Lena's birthday at the cabin". Protos asks the model for a title of three to eight words, without the file name or the camera. Titles are only suggestions. Nothing is written to Apple Photos.

The model gets the photo with its date, time zone, place, city, country and the names of the people in it, so it can use first names and the place where they help. It works best on a larger model.

## <a id="tickets-passes"></a>Tickets & Passes

Tickets & Passes reads ticket and pass screenshots: what they are for, the date, and from where to where. To find past ones and clear them out, run the query **Past Tickets and Passes** in [Data Studio](shipped-queries.md), then choose **Query ▸ Show in Library**.

It reads screenshots that Screenshot Kind called a Ticket or Pass, so run Screenshot Kind first. See [Screenshot Kind](recipes-classify.md#screenshot-kind). It also uses the date each screenshot was taken to fill in a year the ticket leaves out.

## <a id="in-sql"></a>Where the answers are stored

The answers can be read in [Data Studio](data-studio.md). Each recipe stores `ai_label` rows for each photo and run: one for each field, or one for each item of a list such as `garments`, and none for an empty field. `kind` is the field's key and `text` is its answer. A recipe about faces stores its rows in `ai_face_label`. `version_id` names the run in `ai_version`.

- **Kids' Art:** `made_by_child` (true or false), `kind` (drawing, painting, craft or school work), `transcription` (no row when there is no writing) and `caption`.
- **Style:** `outfit`, `style`, `garments`, `pieces`, `colours`, `palette`, `patterns`, `materials`, `footwear`, `accessories`, `extras`, `hair`, `brands`, `formality` (0 to 9), `season`, `era`, `impression`, `standout` and `stereotype`; `style` and `stereotype` are fixed lists.
- **Read Text:** the field is `markdown`. The plain text is saved beside it, with `kind` `ocr`. To compare it with Apple's own text recognition, run the query **Apple's Text**.
- **Pets:** `species`, `breed`, `colour`, `activity` and `count`.
- **Tickets & Passes:** `kind`, `name`, `event_date` (YYYY-MM-DD), `from` and `to`.
- **Suggested Title:** `title`.
- **Activities:** `ai_label` with `kind` `activity`, the tags in order. Your own tags go to `ai_activity_user`.
- **Make keywords for better search:** `ai_label` with `kind` `search_keyword` (one row for each keyword, most important first, with its confidence) and `search_caption` (one sentence). `ai_search_fts` is the search index of each photo's newest run, with synonyms and broader words from Open English WordNet. `ai_search_doc` records which run each photo's row came from.
