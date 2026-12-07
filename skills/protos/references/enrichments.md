# Enrichments

> The built-in enrichments that add fingerprints, video details and a camera guess to your photos, and what each reads or sends.

Applies to Protos 1.0.

An enrichment is a fixed step that adds facts to your photos for other parts of the app to read: a page, a card, a Library or Data Quality row, the Info panel or search. You run an enrichment the way you run a recipe, but it has no question or settings to change. Enrichments are in **AI Studio ▸ Recipes**, listed with the recipes. While an enrichment runs, Background Tasks shows it as a task.

*Picture: An enrichment's page in AI Studio, Photo File Info: what it reads from each photo, how far it has run, and where its results show.*

## The built-in enrichments

The table lists what each built-in enrichment adds, what it reads, and where its results are used. On its page, AI Studio marks each one "No prompt: a built-in pass". None of them uploads a photo.

| Enrichment | Run button | What it adds | What it reads | Used by |
|---|---|---|---|---|
| Fingerprints | Fingerprint Photos | Fingerprints that find copies of a photo, even resized, recompressed, rotated or mirrored | Thumbnails on your Mac | [Duplicates](duplicates.md), Larger Copy in [Clutter](clutter.md#low-resolution), Copy of Yours in [Received Photos](received-photos.md) |
| Video Media Info | Read Video Media Info | Duration, codecs, frame rate, HDR and audio of videos and Live Photo videos | The video files on your Mac | The Videos page in Analytics, the Filter Builder and exports |
| Photo File Info | Read Photo File Info | A guess of the camera for photos with none | The start of each still photo's file, on your Mac | No Camera; see [Cameras](cameras.md) |

Run Fingerprints before Duplicates, because Duplicates uses its fingerprints. Fingerprints has two switches, **Rotated copies** and **Mirrored copies**. AI Studio lists the other enrichments with the recipes. An enrichment's page lists what it unlocks. The embedding recipes, such as Embed Photos, are not enrichments: they have their own **Embeddings** section. See [Embed and Match](embeddings.md).

## Run an enrichment

An enrichment's page shows **Processed**, the number of photos or videos covered, and a status line with when it last finished and what is left.

1. Open **AI Studio ▸ Recipes** and select the enrichment.
2. Click the enrichment's run button, for example **Fingerprint Photos**. The **Run** sheet opens, with the enrichment's name in its title.
3. Under **Photos**, choose **All Photos**, **Shown in Library** or **Selected Photos**. **Shown in Library** names what the Library shows; see [Run a recipe on the photos a filter finds](recipes.md#run-a-recipe-on-the-photos-a-filter-finds).
4. Under **Run On**, choose **Remaining Photos**, which have no stored result, or **All Photos**, which runs on every photo again and replaces the stored results.
5. Optional: under **Order**, choose the order the photos are processed in: **Random**, **Newest First** or **Oldest First**.
6. Click **Run**, or **Add to Queue** while other tasks are running. The enrichment starts, or waits its turn in Background Tasks.

The sheet also lists what the enrichment unlocks, the settings of its model if it has one, and an estimate of the time. For a face enrichment, the choices read **Faces in …**, and add **One Person**.

While the enrichment runs, a spinner shows beside the title. **Show Task** opens the task in Background Tasks (⌘9). An enrichment that cannot run has its run button dimmed, and the button's tooltip gives the reason.

## Remove an enrichment's data

Remove deletes what the enrichment stored in Protos. It never touches your photos or Apple Photos.

1. Select the enrichment in **AI Studio ▸ Recipes**.
2. Choose **Remove** in its **⋯** menu.
3. Confirm.

## See how a run went

Each enrichment's page in **AI Studio ▸ Recipes** has a **Runs** section with a **Last Run** row. The row shows the date the task last finished, or "Never". To open the **Task Info** sheet for the task, click **Run Details…** on that row. The sheet's heading reads "Last run" and a date, or "Run of" and a date for an earlier run. With no run yet, the sheet says to run the task first.

The sheet shows:

| Part | What it shows |
|---|---|
| **Run** | When the run started, its state and results, with **Show in Library** to see its photos. |
| **Speed and Estimate** | Photos a second, and how long the whole library would take at that pace. |
| **Model** or **Engine** | What did the work. |
| **Prompt** | The question sent to the model, for a task that sends one. A tag reads **Shipped** when the run used the prompt the app ships with, or **Edited** when it used one you changed. |
| **Past Runs** | A table with Date, Photos, Speed, Duration, Model, Prompt and Result. To see a run, select its row. Right-click a row for **Show Photos in Library** or **Copy Prompt**. |

To close the sheet, click **Done**.

## Read a video's codec and frame rate

Apple Photos does not tell Protos how a video was encoded (its codec), how many frames per second it has, or its bit rate. The **Video Media Info** enrichment reads these from the video files, including the short videos inside Live Photos. Run it to find videos by frame rate or size. The results appear on the Videos page of Analytics, in the Filter Builder and in exports.

A video that is only in iCloud has no file on your Mac to read; see [Let an enrichment download originals from iCloud](#let-an-enrichment-download-originals-from-icloud).

## Let an enrichment download originals from iCloud

Two enrichments read a photo's original file, and by default only the files on your Mac. A switch lets each of them first download an original that is only in iCloud:

- **Video Media Info** has **Download missing videos from iCloud**. Protos shows the total size and asks before it downloads.
- **Photo File Info** has **Download photos with no camera from iCloud** and **Also download photos with a camera**.

If many of your originals are only in iCloud, turn the switches on. When a switch is off, the enrichment reads only the originals already on your Mac. Apple Photos keeps the originals it downloads, and frees the space when your Mac runs short.
