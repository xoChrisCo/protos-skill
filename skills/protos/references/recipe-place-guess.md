# Place Guess

> Place Guess suggests a place for photos that have none, and sends its likeliest guesses to Data Quality ▸ No Location ▸ Suggested Places.

Applies to Protos 1.0.

Place Guess suggests a place for photos that have none. It uses photos taken around the same time, photos that look alike, and the albums a photo is in, and it gives each guess a confidence. It is a built-in recipe under **Unlocks App Features** in **AI Studio ▸ Recipes**. No vision model is asked, and nothing leaves your Mac. Its suggestions appear in **Data Quality ▸ No Location ▸ Suggested Places**, where you approve or decline them. See [Locations](locations.md#suggested-places).

*Picture: The Place Guess recipe's page in AI Studio: what it does, how far it has run on the library, and what it unlocks.*

## Use Place Guess

### Run Place Guess

Place Guess reads the embeddings from **Embed Photos**, so run **Embed Photos** in **AI Studio ▸ Recipes** first. See [Inputs and output](#inputs-and-output).

1. Open **AI Studio ▸ Recipes** and select **Place Guess**.
2. Choose **Run ▸ Run…**. The dialog asks for the photos and shows the model; you choose its size in the **Model** row on the recipe's page. It has no prompt or settings.
3. Click **Run**.

The recipe runs on photos that have no location. **Ask ▸ Only New** skips photos Place Guess has already looked at. A run keeps the embedding size (So400m or Base) it started with. If neither So400m nor Base embeddings exist, the run says so and asks you to embed first.

### Approve or decline the guesses

Open **Data Quality ▸ No Location ▸ Suggested Places**. Suggested Places lists guesses from 80 % at first; you can move the Confidence range. Each photo's chip shows the place's name and how sure the guess is, such as "Paris 92 %". Its tooltip says Very likely (90 % or more), Likely (70 to 90 %) or Possible. See [Suggested Places](locations.md#suggested-places).

- To give the photo the place, click **Approve** or press Y.
- To refuse it, click **Decline** or press N.

### Update the suggestions from your answers

After you approve and decline a batch, click **Update Suggestions** in the bar, or choose **Run ▸ Update Suggestions from N Answers**, where N is your count of new answers. Protos then looks again at photos related to your answers, such as those taken the same day or near a place you declined, and may suggest another place. Once you have given 20 answers in all, it also works out again how sure each suggestion is. Nothing changes while you answer. Your answers stay on your Mac and never change [Protos's weights](glossary.md#protos-terms), the trained part that ships with Protos. While Update from Apple Photos runs, the menu item and the button are dimmed. See [Update suggestions after you answer](data-quality.md#update-suggestions-after-you-answer).

## How Place Guess works

### How Place Guess decides

The recipe's page has a **How It Answers** section with six stages, and counts from the last run. In short, Place Guess sets aside photos that have no place to find, collects candidate places, scores them, and keeps the best one with its confidence. The six stages are:

1. **Photo**: photos without a place.
2. **Embedding**: the embeddings Protos made for each photo, to tell what looks alike.
3. **Place Check**: documents, screens and art have no place. Protos compares each embedding with words for them, and sets those photos aside as **No Place**.
4. **Candidate Places**: the places of photos taken within 48 hours, of the photos that look most alike, and of photos in the same albums and imports.
5. **Ranker**: Protos's weights score each candidate on 39 signals, such as how near in time, how alike, how many photos were taken there, and the album's and import's share. Protos made the weights by hiding known places and guessing them back.
6. **Place**: the best candidate is kept. Suggested Places lists guesses from 80 % at first.

Scans of old prints have no rule of their own. A scan's date is used like any photo's, so a scan dated the day you scanned it gets places from photos taken around then. A date in the file name is one of the signals.

### Inputs and output

Place Guess reads photos without a place (the [query](shipped-queries.md) **Photos Without a Place**), leaving out videos, screenshots and photos you received or saved. It uses the embeddings from **Embed Photos**: So400m, the size made for Search, or Base when your photos are embedded with Base only. Base is about as accurate, but it reaches 90 % for slightly fewer photos, so you get fewer suggestions. The **Model** row on the recipe's page lets you choose the size. Photos that are not embedded are skipped. See [Embed and Match](embeddings.md).

Place Guess also reads your photos that have a place: when they were taken, how they look, their camera, time zone, albums, import and the date in their file name.

It writes one class for each photo and run, with how likely it is: Place Found, or No Place for a document, a screen or art. A photo with no candidate place gets none. **Data Quality ▸ No Location ▸ Suggested Places** lists the guesses, each with its reason. A suggestion appears for about a quarter of the photos without a place. You can read the guesses in Data Studio. See [Database Schema](reference-schema.md).

### How well Place Guess does

When Protos hid the places of photos that already had one and guessed them back, Place Guess put 97 % back within 1 km, and 51 % when no other photo was taken within 3 days. On 120 photos without a place, checked by hand, 82 % of the judged guesses at 90 % or more were the right place. Your own library can score differently.

Place Guess learned from a large library of placed photos. Protos's weights ship with Protos; the photos never do.
