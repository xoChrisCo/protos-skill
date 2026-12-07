# Embed and Match

> How Protos turns each photo into an embedding once, then answers many questions from it: search, scores, rotation, age and more.

Applies to Protos 1.0.

Embed and Match prepares your photos once, so that search, scores and other features answer quickly afterwards. You run it from the embedding recipes in **AI Studio ▸ Recipes**. Run it when you want search by meaning, such as "dog on a beach". On a large library it can take hours, and it runs in the background. The results stay on your Mac, and no photo is uploaded.

## What an embedding is

An embedding is a long list of numbers that Protos works out for a photo. It describes what the photo shows. Photos of similar things get similar numbers: two beach photos are close to each other, and a birthday cake is far from both.

Protos can work out the same kind of numbers for a word or a phrase and compare them with your photos. The closest photos are the best match. That is how search finds "dog on a beach" when no photo has that keyword. A recipe uses the numbers too. From a few examples, it learns which numbers go with each answer, then sorts photos into kinds or scores them.

The work has two parts. Embedding looks at every photo. It can take a long time on a large library, but it happens once for each photo. Answering a question only compares numbers. It takes seconds, and you can ask as many questions as you like.

## <a id="the-five-embedding-recipes-embeddings"></a>The five embedding recipes

**AI Studio ▸ Recipes** has an **Embeddings** section with five recipes. Each looks at a different part of your photos, and its page lists the features that use its results under **Used By**. Start with Embed Photos. Run the others only when you want the features they serve.

| Recipe | Looks at | Used By |
|---|---|---|
| Embed Photos | The whole photo | Search by meaning, Sensitive Photos, Place Guess, Similar Photos |
| Embed Rotated Photos | The photo turned a quarter, half and three-quarter turn | Rotation Check, which says which way is up |
| Embed Faces | Each face, with a little room around the head | Estimated Age, a child check for Sensitive Photos, and the expression scores |
| Embed Head and Shoulders | Each face with the shoulders | Odd Moments, and Hair, an optional feature you select under **Used By** |
| Embed Full Body | The whole person | Outfits: garment, dressed up, color, accessories, hair |

Some Data Quality fixes also read Embed Photos: From Chat Apps, Screenshots, Graphics and Memes, Camera Look, and the Landmarks clue inside Best Guess under No Location. Same Event, a fix in Unnamed Faces, also reads Embed Full Body.

A recipe's row says whether it is **Running**, **Runs on import**, **Runs when idle** or **Off**, and how many results its features have written. Some features answer like an older recipe of the same name that asks a model: Estimated Age, Odd Moments, Outfits (Hair), Rotation Check and Place Guess. Protos keeps the two sets of answers apart, so you can compare them. Under **Used By**, such a feature's row names the older recipe. For Odd Moments it reads "Answered 1 200 faces; compared with Odd Moments once both have run", and afterwards, for example, "Agrees with Odd Moments on 84 % of 1 200 faces". **Show Odd Moments** opens the older recipe.

## Read an embedding recipe's page

To open a recipe's page, select it in **AI Studio ▸ Recipes**, for example **Embed Photos**. The page shows how many photos are embedded, which model sizes you use and which features read the results. It has these sections:

| Section | What it holds |
|---|---|
| **Overview** | The recipe's row, with its switches. See [Recipes](recipes.md#the-recipes-table). |
| **Train** | Training for features that need it. Shown only when a feature needs it. |
| **Runs** | The **Embedded** row and the runs. |
| **Model Sizes** | The SigLIP 2 sizes you embed with. |
| **Used By** | The features that read the embeddings. |
| **Details** | The disk the embeddings use. Closed until you open it. |

The one button in the page header is **Run All Steps**. It embeds what is missing, trains what is needed, then runs the selected features. While another task is running, the button reads **Add to Queue**. It is dimmed until you select a model size and a feature that writes results. Its tooltip gives the time the run takes.

## Embed your photos

1. Open the recipe's page in **AI Studio ▸ Recipes**, for example **Embed Photos**.
2. Under **Model Sizes**, select one or more sizes. Download sizes first in [Models](models.md).
3. Under **Runs**, read the **Embedded** row. It shows how many photos are embedded at every selected size, and how long the rest take.
4. Click **Embed the Rest**. While another task is running, the button reads **Add to Queue**. The photos are embedded in Background Tasks.

SigLIP 2 is the model that reads your photos. Smaller sizes are faster and use less disk. Larger sizes see finer detail but take longer. Each size shows its state: not downloaded, downloaded, or how many photos are left and how long they take. A size that is not available yet is dimmed and says why.

The line under the sizes says which sizes embed new photos automatically. **Processing Settings…** opens the setting that chooses them. A note under the sizes gives the reason for the recipe's default sizes. For example, on Embed Photos, Base and So400m are selected by default, because Place Guess reads So400m best.

## Choose which features read the embeddings

**Used By** lists the features that read the recipe's embeddings, each with a checkbox and the size it reads. **Run All Steps** runs the selected features after it embeds what is missing. A feature that writes nothing, such as search, is always on: it reads the embeddings when you use it, so there is nothing to run.

The size pop-up beside a feature lists every size and says whether each is recommended. Choosing a size selects it under **Model Sizes**.

## Train a feature for another model size

Most people can skip this section. Some features ship trained for one model size. To use another size, the feature must learn first. A **Train** section then appears above **Runs**, with a row for each feature and size. The new version learns from the shipped version's answers on up to 5 000 photos or faces, and a fifth of them are kept aside to check the result. Training happens once for each size.

1. Select the size under **Model Sizes**, and select the feature under **Used By**.
2. In **Train**, click **Train**. While another task is running, the button reads **Add to Queue**.
3. When training finishes, read the line under the row. It says how often the new version agrees with the shipped one on the photos kept aside. Below 70 %, a warning says the shipped version answers better for now.

The row says "Not trained" until the feature is trained, and "Trained" with a date afterwards, when the button reads **Train Again**. The button is dimmed when [Protos's weights](glossary.md#protos-terms), the trained part that ships with Protos, or the size are not downloaded. **Run All Steps** also trains what is missing.

## Choose the size search uses

A library uses one embedding size at a time. Search, Related by Meaning and AI Albums read the size in use. Numbers from different sizes cannot be compared, so Protos never mixes them.

1. Open **AI Studio ▸ Models** and select a SigLIP 2 size that has embedded every photo.
2. Click **Use for Search…**. While the library is embedded again, the card reads **Switching** with a percent. Then it reads **In Use**.

You cannot delete the size in use. See [Search](search.md) for what search does with the embeddings.

## Remove all embeddings

On the Embed Photos page, **Remove All Embeddings…**, under **Model Sizes**, deletes every stored photo embedding at every size. Search by meaning stops finding photos until Embed Photos runs again. The models stay downloaded. The button is dimmed while Embed Photos runs, or when no photo is embedded yet.
