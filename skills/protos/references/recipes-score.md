# Score Recipes That Ask a Vision Model

> What Memorable Photos, Funny and AI Image read, how they score a photo from 0 to 9, and what to keep in mind.

Applies to Protos 1.0.

Memorable Photos, Funny and AI Image are built-in Score recipes that rate each photo from 0 to 9 on named steps. They are in **AI Studio ▸ Recipes**. Each one asks a vision model (a model that reads pictures) on your Mac, unless you connect a model server. See [Models](models.md). For Score recipes that work without a vision model, see [Sensitive Photos](recipe-explicit.md) and [Face Recipes, Old Prints and Rotation Check](recipes-embedding.md).

## How a Score recipe rates a photo

Each recipe reads the photo and writes one score for each photo and run. A vision model reads the photo with the recipe's question and its named steps, and gives one digit from 0 to 9, or N for Not Applicable. Protos also notes how likely each step was and blends them, so a photo between two steps gets a score between them, and photos sort in order. A Not Applicable photo gets no score.

You can show the score as 0 to 100, as a percent or as steps. See [How Recipe Scores Are Shown](recipe-display.md). To run a recipe, see [Run a recipe](recipes.md#run-a-recipe).

## Memorable Photos

Memorable Photos rates how memorable each photo is, from an everyday snapshot to one of your best. The model weighs the moment a photo holds, how the people in it look, and whether the photo is good enough to print and frame.

The named steps are 0 Everyday snapshot, nothing happening; 3 Pleasant memory; 6 Real emotion, or a photo you would share; and 9 A milestone, or a photo you would print and frame. Screenshots, documents and anything other than a photograph of a scene are Not Applicable.

Memorable Photos reflects the model's taste, so compare its top photos with your favorites before you rely on it. For closed eyes, use the **Closed Eyes** row in **Apple Photos Qualities**. See [Apple Photos Qualities](scores-and-colors.md#apple-photos-qualities).

## Funny

Funny rates how funny each photo is, from not at all to laugh out loud. The named steps are 0 Not at all, 2 A little odd or cute, 5 Clearly funny (a joke, a sign, a comic moment), 7 Very funny and 9 Laugh out loud.

## AI Image

AI Image rates how likely an image is to be generated or altered by AI rather than taken with a camera. The prompt lists the tell-tale signs: malformed hands, fingers or teeth, garbled text on signs, waxy skin, and impossible light and shadows.

The named steps are 0 Clearly a real camera photo, 3 Probably real, perhaps edited or filtered, 6 Probably AI-generated or with parts made by AI, and 9 Clearly AI-generated.

A high score is a good hint. A low score is no evidence either way, because a model judging by eye misses good AI images, which show none of these signs.

AI Image also checks each photo's original file once the enrichment [Photo File Info](enrichments.md) has read it. A photo scores 9 when its file says AI made or changed it: Content Credentials that say so, the IPTC field for AI images, a generator such as Image Playground, Firefly, DALL·E or Midjourney named as the file's software, Stable Diffusion's or ComfyUI's text in a PNG, or a generator's file name. Info then shows **Made With AI** or **Edited With AI**, with the tool and where the file says so, such as "Adobe Firefly · Content Credentials".
