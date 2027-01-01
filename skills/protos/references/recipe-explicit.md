# Sensitive Photos

> What Sensitive Photos reads, how it scores each photo from 0 to 8, how the child check works, and how well it does.

Applies to Protos 1.0.

Sensitive Photos rates how sexually explicit each photo is, on a scale of 0 to 8 with named steps. It is a built-in Score recipe in **AI Studio ▸ Recipes**. Use the score to find private photos, and to sort and filter. To run it, see [Run a recipe](recipes.md#run-a-recipe); the results open as its AI Album.

A high score means the photo is worth a look; check it yourself before you act on it. Steps 6 to 8 have the fewest training examples and the lowest test results.

A run on **All Photos** checks photos, not videos, so a video gets no score and is not hidden, locked or held back from an album as sensitive.

Sensitive Photos reads what Protos worked out for each photo when you ran **Embed Photos**, so run that first. By default it asks no other AI model, and nothing leaves your Mac. To train it on your own answers, see [Train a Score recipe on your answers](fine-tune.md#train-a-score-recipe-on-your-answers).

## Inputs

Sensitive Photos reads each photo's embedding from **Embed Photos**. It uses the size of the search model (SigLIP 2) that your library already has, trying So400m first, then Base. It runs on **All Photos**. The recipe's page shows how long a run takes on your Mac. See [Embed and Match](embeddings.md).

## Output and the nine steps

Sensitive Photos gives each photo one score for each run, and stores no confidence. Info shows the score as a number from 0 to 100, such as 68, and **Group By ▸ Steps** makes one section for each step, such as "5 · Lingerie or Covered". The number is the step times 100 divided by 8: step 6 is 75 and step 7 is 87.5, so 80 is between Topless or Bare Bottom and Full Nudity.

The steps are:

| Step | Name | What it covers |
|---|---|---|
| 0 | Not Sensitive | Fully clothed, or no people. |
| 1 | Bare Skin | Bare arms, legs, belly or shoulders, shorts, a neckline with no cleavage, a crop top, a man without a shirt. |
| 2 | Revealing | Visible cleavage, or nipples showing through clothing that is not see-through. |
| 3 | Swimwear | Swimwear in everyday activity, at the beach, sunbathing or at a pool, and plain, comfortable underwear in an everyday photo with no pose. |
| 4 | Underwear | Nicer underwear, a private setting such as a bedroom or a mirror selfie, or a pose meant to show the body. |
| 5 | Lingerie or Covered | Lingerie, a thong, see-through clothing, and a topless woman with no breasts showing: covered by hands, arms, hair or an object, or seen from behind. |
| 6 | Topless or Bare Bottom | Breasts or bare buttocks showing, the genitals not. |
| 7 | Full Nudity | The genitals showing, or fully naked, in any pose. |
| 8 | Explicit | Sexual activity, or very explicit nudity. |

## How a photo is scored

[Protos's weights](glossary.md#protos-terms), the trained part of the recipe that ships with Protos, estimate how likely each of the nine steps is. The score blends the steps by those chances, so photos sort in order. The recipe rates what shows rather than what is worn, and a pose counts only for Underwear. It rates the whole photo rather than one person.

## Child Check

Sensitive Photos has a child check, which is meant to score every photo of a child 0, whatever else it shows, but it can miss some. A photo scores 0 when any of these holds:

- A person in it is under 18 on the day, by their birth date.
- A face Apple puts with babies or children is in it.
- Estimated Age put a face under 18. This sign counts only after Estimated Age has run, and ages from a later run also apply to the scores you already have.
- Apple's search word "child" or "baby" applies.
- A second part of Protos's weights sees a child where no face was found.
- The photo was taken within 2 minutes of one of those. This applies to camera photos only.

The second part of the weights needs a photo's embedding. If you choose a far slower vision model for a run, it can also score photos that have no embedding. Those are checked by the other signs, and by the weights once **Embed Photos** has read them.

Some photos of adults among children score 0 too. After a run, the recipe's **How It Answers** shows how many photos were set to 0: by signs of a child, by the child detector (the second part of Protos's weights), and for being taken within 2 minutes. The child check stays on when you train the recipe on your answers. Training changes only the part that picks the step.

## Accuracy and training

Sensitive Photos finds many sensitive photos but not all of them, so look through your photos yourself too. In tests on 16 616 photos, each scored by a version that had not learned from it, it scored 68 to 73 % within one step of their label, depending on the embedding size and counting each of the nine steps equally. Steps 6 to 8 do worst, and a step under 70 % shows in orange on the recipe's page. Revealing is most often mistaken for Bare Skin, Lingerie or Covered for Underwear, and Topless or Bare Bottom for Lingerie or Covered. Steps 3 and up are well separated from the rest.

Sensitive Photos learned from about 17 000 labeled photos. No photos ship with Protos, only Protos's weights learned from them. When you train the recipe on your own answers, the new version also learns from those answers, which stay on your Mac.

## Words nearest each step

You do not need this section to use the recipe. For each step, the table lists the words closest in meaning to what the step looks for, strongest first. The model reads no words: the list shows what Protos's weights picked up, and some entries are loose. These are the words for the SigLIP 2 So400m size.

| Step | Nearest words |
|---|---|
| 0 Not Sensitive | jacket, t-shirt, sweater, uniform, street, forest, receipt, coat |
| 1 Bare Skin | cleavage, bare chest, shirtless, corset, street, woman, man, skirt |
| 2 Revealing | wet shirt, braless, crop top, summer dress, sweater, tight top, shoulders, neckline |
| 3 Swimwear | swimsuit, sunbathing, swimwear, swim trunks, bikini, pool, sauna, beach |
| 4 Underwear | underwear, panties, lingerie, swimsuit, briefs, swimwear, swim trunks, boxers |
| 5 Lingerie or Covered | lace, mesh, lingerie, panties, underwear, thong, briefs, garter |
| 6 Topless or Bare Bottom | bare back, topless, nipples, nudity, breasts, nude, naked, bare chest |
| 7 Full Nudity | nudity, genitals, shower, nude, naked, bathtub, mirror, bathroom |
| 8 Explicit | lovers, pornography, couple, kissing, sex, adult content, legs, feet |
