# Recipes

> Run a recipe on your photos, and find the recipes that ship with Protos in AI Studio.

Applies to Protos 1.0.

A recipe asks an AI model the same question about each photo, such as "how memorable is this?", and keeps the answers so you can use them in the Library. Recipes are in **AI Studio ▸ Recipes**. The recipes are built in; you do not write your own. Protos keeps the answers, never Apple Photos. Recipes run on models on your Mac; if you connect a model server, the recipes you run on its models send photos to that server. See [Models](models.md).

*Picture: AI Studio's Recipes table: each recipe with the model it runs on and how far it has run on the library.*

## Recipe kinds

A recipe that asks a question has one of three kinds, which says what the model does with each photo:

| Kind | What the model does with each photo |
|---|---|
| Score | Rates each photo on the recipe's own scale of steps, from 0 up, for example how memorable it is; each recipe's page lists the steps. The rating becomes a score you can sort and filter by. |
| Classify | Puts the photo in one of the recipe's classes, for example Indoors or Outdoors, with how likely each class is. |
| Describe | Writes about the photo in the recipe's fields, for example a caption, labels, a landmark or the text in it. |

Built-in examples are Memorable Photos (Score), Candid or Posed (Classify) and Read Text (Describe). See [Built-in recipes](#built-in-recipes).

## Find a recipe

To open the recipes, choose **Go ▸ AI Studio** (⌘3). The sidebar is a tree: **Recipes** opens into sections, and each section opens into its recipes.

- **Embeddings** holds the embedding recipes, which prepare your photos for search and for recipes such as Rotation Check. See [Embed and Match](embeddings.md).
- **My Recipes** holds the AI Albums you trained from an album of examples. See [AI Albums](ai-albums.md).
- **Unlocks App Features** holds built-in recipes whose answers feed a page, a Library row, Info or search. It also holds enrichments that ask no question, such as Fingerprints. See [Enrichments](enrichments.md).
- **Adds Data** holds built-in recipes whose answers you use only in filters, Export and SQL.

A section with no recipes is left out. **Recipes** and each section show a count, and a section stays open or closed as you left it.

## Run a recipe

1. Open a recipe's page in **AI Studio ▸ Recipes**. See [Find a recipe](#find-a-recipe).
2. Choose **Run ▸ Run…**, or click **Run…** in the recipe's header. The Run dialog opens.
3. To choose another **Model**, open **Options**. If no model is chosen, or the chosen one is not the recommended one, **Model** shows above **Options** instead. The pop-up menu lists **Recommended for This Recipe** first, then the models by group. **Manage Models…** opens the model settings, and a model that is not downloaded shows a download row.
4. Choose the **Photos**: **Recipe's Photos**, **All Photos**, **Selected Photos**, an **Album**, or a **Library Filter**. For an album or a filter, the count shows on the one you choose.
5. Under **Options**, choose **Ask**. **Only New** skips photos already answered with the same settings and question, by any model. **All Again** asks every photo again.
6. Optional: under **Options**, type a **Run Name**.
7. Click **Run**. The run starts as a task in **Window ▸ Background Tasks** (⌘9).

When another task is running, the button reads **Add to Queue**. Your run still goes to the top and starts at once. If no more tasks can run at the same time, one of the running tasks goes back to waiting. When the answers already exist and nothing needs asking, the button reads **Copy Answers**, which reuses them for this run.

After the run starts:

- Its results go into the recipe's AI Album. A recipe has one album: a later run on only some photos leaves it as it is, and a run on one photo makes none. See [How Recipe Scores Are Shown](recipe-display.md).
- It is listed in **AI Studio ▸ Runs**, with its report and settings. See [Runs and Comparisons](runs.md).
- **Run ▸ Pause Queue** and **Run ▸ Stop All Tasks…** act on the whole task queue, not only this run. See [Background Tasks](background-tasks.md).

### Run a recipe on selected photos

1. Select the photos in the Library.
2. Right-click one of them and choose **Run AI Recipe**, or choose **Run ▸ Run AI Recipe**.
3. Choose the recipe. The Run dialog opens with **Selected Photos** chosen, even for one photo.

### Run a recipe from its row

In the Recipes table, right-click a row and choose **Run** followed by the recipe's name. The run starts at once with the Run dialog's defaults. It appears in Background Tasks, and the row's **Read** bar fills as photos are read.

- When the run needs something first, such as a model to download or a choice about photos in iCloud, the item ends in "…" and opens the Run dialog instead.
- To open the Run dialog anyway, hold Option.

The Run menu has **Run** with the recipe's name, **Run…** and **Open Recipe** for the selected row. An embedding recipe runs from its page (**Run All Steps**), and a trained AI Album trains rather than runs, so their rows have no **Run**. Smile, Crying Face and Silly Face have none either: a run of **Embed Faces** scores them.

### Run a recipe on the photos a filter finds

In the Run dialog:

1. Choose **Library Filter** under **Photos**. A **Filter** button appears under the choices. It names the current source with a count. For the Library's photos it reads **Shown in Library:** and the row the Library shows, then **· filtered** when other filters narrow it and **· search** while a search does. With no row open, it reads only **Shown in Library**.
2. Click the **Filter** button. A list with a **Search Filters** field opens.
3. Choose **Shown in Library**, a sidebar row or a saved query. Each shows how many photos it holds.

When the source is a score row, a line under the button says whether the run uses every score ("Uses the whole range") or only the range set on that row in the sidebar ("Uses the sidebar's range", followed by its lowest and highest value). When a source returns faces, its tooltip says so, and the model reads only those faces.

### Run a recipe from Data Quality or Analytics

Several pages offer **Run** on a recipe they need, such as an empty Data Quality fix or a card in Analytics. They open the same Run dialog. To go to the recipe's page instead, click **Show in AI Studio**.

### Run Rotation Check

Choosing **Run** on the Rotation Check recipe opens its own sheet, **Run Rotation Check**, instead of the Run dialog. Rotation Check first prepares the photos, then checks them for rotation.

1. Optional: type a **Run Name**.
2. Under **Photos**, choose **All Photos**, **Selected Photos**, an **Album** or a **Library Filter**.
3. Under **Check**, choose **Only Unchecked** or **All Again**.
4. Click **Run**.

**Run** is dimmed when every photo is already checked, while Protos counts the photos, or when the embedding model needs a download in **AI Studio ▸ Models**. The steps are explained in [Rotated](rotated.md#rotation) and [Rotation Check](recipes-embedding.md#rotation-check).

## The Recipes table

To see a table of recipes, click **Recipes** or one section. The page reads "Reading your recipes…" until the whole list is there. To sort the table, click a column heading. The columns that matter most are **Recipe**, **Read**, **Time** and **State**.

The table starts with six columns: **Recipe**, **Section**, **Read**, **Time**, **AI Album** and **State**. To show or hide the others, Control-click a column heading, or choose **View ▸ Columns**. **Recipe** always shows.

*Picture: The Speed column of AI Studio's Recipes table: Fast, Medium or Slow for each recipe as measured on this Mac, or Not measured before its first run.*

| Column | What it shows |
|---|---|
| Recipe, Section | The recipe's name and its section |
| Kind, Model, Model Kind | The recipe's kind, and the model it runs on |
| Speed | **Fast**, **Medium** or **Slow** on this Mac: under a tenth of a second a photo or face, about a second, or more. Point at it for the time each takes. The same label shows beside the recipe's name on its page and in the Run dialog. |
| Read | A bar and the percent of the photos it applies to that the recipe has read |
| Photos | The same as counts, for example "8 120 of 12 400 photos" |
| Time | How long the rest takes |
| Last Run | When the recipe last ran, or "Never" |
| Run When Idle | A switch. When it is on, the recipe works through your older photos while your Mac is on power and you are not using it. Recipes take turns of about 30 minutes, and those with **Run on Import** on go first. |
| Run on Import | A switch. When it is on, the recipe reads the photos that are new since the last update. By default, most recipes wait until your Mac is idle and on power; change that with **Prepare** in **Settings ▸ Background Tasks**. Some recipes start with it on, such as Estimated Age, Old Prints and Fingerprints. |
| AI Album | The recipe's album. To open the album in the Library, click it. |
| Accuracy | How often the recipe's answers match yours: the share you approved when you reviewed a run |
| Reliability | For a trained AI Album: how well it ranks the photos you put in the album above those you left out, on photos it never trained on. It reads Reliable, Fairly reliable or Not reliable yet. |
| State | For example Running, Waiting, Not run, Partial, Up to date or Can't run. Off means both switches are off. |

Above the table:

- **Kind** limits the rows to one kind.
- **In AI Albums Only** shows only the recipes that have an AI Album.
- **Search Recipes** (⌘F) filters by name, kind, section, AI Album or model.

A cell shows "N/A" where the column cannot apply to the recipe, for example **Reliability** on a recipe that is not a trained AI Album. Where a value could exist but does not yet, the cell says what is missing, such as "Counting…", "Not run yet", "Not reviewed", "Not trained yet" or "Not measured". Enrichments such as Fingerprints and Video Media Info are in the same table.

## Open a recipe's page

To open a recipe's page, click the recipe in the sidebar, double-click its row, or select it and press Return. The page fills the window. How much it has read is at the top, and **Overview** has the two switches, the model and the AI Album. Under **Details**, a recipe that asks a model has **Full Prompt**, the text the model reads for each photo; to open it, click its title or its arrow.

## Built-in recipes

Protos ships with 34 recipes. A recipe's page has a **?** button, which opens the help for that recipe: what it reads and writes, how it works, and how well it does. The help is on these pages:

| Recipes | Help page |
|---|---|
| Sensitive Photos | [Sensitive Photos](recipe-explicit.md) |
| Place Guess | [Place Guess](recipe-place-guess.md) |
| Memorable Photos, Funny, AI Image | [Score Recipes That Ask a Vision Model](recipes-score.md) |
| Visual Notes, Candid or Posed, Occasion, Indoor / Outdoor, Screenshot Kind, Horizon, Art, Subject or Bystander | [Classify Recipes That Ask a Vision Model](recipes-classify.md) |
| Kids' Art, Style, Read Text, Pets, Tickets & Passes, Suggested Title, Activities, Make keywords for better search | [Describe Recipes That Ask a Vision Model](recipes-describe.md) |
| Estimated Age, Odd Moments, Outfits, Smile, Crying Face, Silly Face, Old Prints, Rotation Check | [Face Recipes, Old Prints and Rotation Check](recipes-embedding.md) |
| Embed Photos, Embed Faces, Embed Head and Shoulders, Embed Full Body, Embed Rotated Photos | [Embed and Match](embeddings.md) |
