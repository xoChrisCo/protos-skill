# Enrichments

> The built-in enrichments that add fingerprints, video details and a camera guess to your photos, and what each reads or sends.

Applies to Protos 1.0.

An enrichment is a fixed step that adds facts to your photos for other parts of the app to read: a page, a card, a Library or Data Quality row, the Info panel or search. You run an enrichment the way you run a recipe, but it asks no question. Enrichments are in **AI Studio ▸ Recipes**, listed with the recipes. While an enrichment runs, Background Tasks shows it as a task.

*Picture: An enrichment's page in AI Studio, Photo File Info: what it reads from each photo, how far it has run, and where its results show.*

## The built-in enrichments

The table lists what each built-in enrichment adds, what it reads, and where its results are used. On its page, AI Studio marks each one "No prompt: a built-in pass". None of them uploads a photo.

| Enrichment | What it adds | What it reads | Used by |
|---|---|---|---|
| Fingerprints | Fingerprints that find copies of a photo, even resized, recompressed, rotated or mirrored | Thumbnails on your Mac | [Duplicates](duplicates.md), Larger Copy in [Clutter](clutter.md#low-resolution), Copy of Yours in [Received Photos](received-photos.md) |
| Video Media Info | Duration, codecs, frame rate, HDR and audio of videos and Live Photo videos | Video files, including by default those it downloads from iCloud | The Videos page in Analytics, the Filter Builder and exports |
| Photo File Info | A guess of the camera for photos with none, and who made a photo, its copyright and its AI mark | The start of each still photo's file, including by default photos with no camera that it downloads from iCloud | No Camera; see [Cameras](cameras.md) |

Run Fingerprints before Duplicates, because Duplicates uses its fingerprints. Fingerprints has two switches, **Rotated copies** and **Mirrored copies**. AI Studio lists the other enrichments with the recipes. An enrichment's page lists what it unlocks. The embedding recipes, such as Embed Photos, are not enrichments: they have their own **Embeddings** section. See [Embed and Match](embeddings.md).

## Run an enrichment

An enrichment's page shows **Processed**, the number of photos or videos covered, and **Last Run**, when it last finished. The tooltip of **Run on the Rest…** says how many are left.

1. Open **AI Studio ▸ Recipes** and select the enrichment.
2. Click **Run…**. The **Run** sheet opens, with the enrichment's name in its title.
3. Under **Photos**, choose **All Photos**, **Shown in Library** or **Selected Photos**. **Shown in Library** names what the Library shows; see [Run a recipe on the photos a filter finds](recipes.md#run-a-recipe-on-the-photos-a-filter-finds).
4. Under **Run On**, choose **Remaining Photos**, which have no stored result, or **All Photos**, which runs on every photo again and replaces the stored results.
5. Optional: under **Order**, choose the order the photos are processed in: **Random**, **Newest First** or **Oldest First**.
6. Click **Run**, or **Add to Queue** while other tasks are running. The enrichment starts, or waits its turn in Background Tasks.

The sheet also lists what the enrichment unlocks, the iCloud download switches if it has any, and an estimate of the time.

While the enrichment runs, its task shows as a row under **Runs**. **View Running Tasks** opens it in Background Tasks (⌘9). When an enrichment cannot run, **Run** in the sheet is dimmed, and its tooltip gives the reason.

## Remove an enrichment's data

Remove deletes what the enrichment stored in Protos. It never touches your photos or Apple Photos.

1. Select the enrichment in **AI Studio ▸ Recipes**.
2. Click the button beside **Run…**: **Remove Fingerprints…**, **Remove Video Media Info…** or **Remove Photo File Info…**.
3. Confirm.

## See how a run went

Each enrichment's page in **AI Studio ▸ Recipes** has a **Runs** section with a **Last Run** row. The row shows the date the task last finished, or "Not run yet". To open a sheet with the details, click **Run Details…** on that row. The sheet's heading reads "Last run" and a date, or "Run of" and a date for an earlier run. With no run yet, the sheet says to run the task first.

The sheet shows:

| Part | What it shows |
|---|---|
| **Run** | When the run started, its state and results. |
| **Speed and Estimate** | Photos a second, and how long the whole library would take at that pace. |
| **Model** or **Engine** | What did the work. |
| **Past Runs** | A table with Date, Photos, Speed, Duration, Model, Prompt and Result. To see a run, select its row. |

To close the sheet, click **Done**.

## Read a video's codec and frame rate

Apple Photos does not tell Protos how a video was encoded (its codec), how many frames per second it has, or its bit rate. The **Video Media Info** enrichment reads these from the video files, including the short videos inside Live Photos. Run it to find videos by frame rate. The results appear on the Videos page of Analytics, in the Filter Builder and in exports.

A video that is only in iCloud has to be downloaded first; see [Let an enrichment download originals from iCloud](#let-an-enrichment-download-originals-from-icloud).

## Let an enrichment download originals from iCloud

Two enrichments read original files, and can first download one that is only in iCloud:

- **Video Media Info** has **Download missing videos from iCloud**, on by default. Protos shows the total size and asks before it downloads.
- **Photo File Info** has **Download photos with no camera from iCloud**, on by default, and **Also download photos with a camera**, off by default.

When a switch is off, the enrichment reads only the originals already on your Mac. With the switch off, choose **Remaining Photos** under **Run On**, or **Remaining Videos** for Video Media Info. If you run on all of them again, Protos replaces the earlier result of an original that is now only in iCloud with an empty one. Apple Photos keeps the originals it downloads, and frees the space when your Mac runs short.
