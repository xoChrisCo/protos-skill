# Settings

> What each of the 15 Settings panes does, from General to Advanced, with the choices it offers and links to their defaults.

Applies to Protos 1.0.

Settings holds the app's preferences: defaults, limits, and the keys for outside services. To open it, choose **Protos ▸ Settings…** (⌘,). The window has a list of panes on the left, with a search field above it (⌥⌘F). Each pane starts with one sentence on what it is for, ending in **Learn More…**, which opens that pane's section on this page.

*Picture: The Settings window on its Grid & Thumbnails pane, with the panes listed in its sidebar.*

Some settings are saved with the library and the rest are kept for the app on this Mac; see [Advanced](#advanced). For most settings and their defaults, see [Settings Options](reference-settings.md). Recipes run in the main window, not in Settings.

## General

The General pane shows your purchase, and sets which library opens, where a copy of your Protos data goes, the Global Filter, formats, keywords and whether each window reopens as you left it. It has these eight blocks, in order:

*Picture: The General pane of Settings, its Notices row: the switch that says each time the app opens when Apple Photos has newer photos than Protos imported.* General holds the library, the license and the notices the app shows.

| Block | What it does |
|---|---|
| **Purchase** | Shows whether your Mac is unlocked. While it is not, **Unlock Protos…** opens the unlock window. See [Buying Protos](license.md). |
| **Library** | Shows the Photos library in use, with its location, a **System Photo Library** badge and a **Show in Finder** button. To read another library, choose **File ▸ Open Apple Photos Library…**. Its **Copy of Data** row sets where Protos keeps a copy of your data; see [Back Up and Move Your Protos Data](backup.md). See [Library rows](#library-rows). |
| **Global Filter** | Hides photos from the whole app, for example everything before 1995, once you have bought Protos. To set it, type a condition such as `year > 1994`, or `photo.sensitive_step < 7` for an AI Album's score, and click **Apply**; the library then reopens. See [Scores in a condition](filters.md#scores-in-a-condition). See [Hide photos from the whole app](filters.md#hide-photos-from-the-whole-app-with-the-global-filter). |
| **Privacy** | Has **Locked Rows**, **Use Apple Maps** (off at first; maps and place search then use Apple) and **Hide in Analytics** (which sensitive photos Analytics doesn't show, from **4 Underwear and up** at first). With **Locked Rows** on, Protos asks for Touch ID or your password before it opens the Library rows of **Hidden in Protos**, Identity Documents and Sensitive Photos. It locks those rows, not the photos everywhere; see [Locked Rows](privacy.md#locked-rows). |
| **Formats** | Sets **Measurement System** (System, Metric or Imperial), **First Day of Week** and **Time Format** (System, 12-Hour or 24-Hour). System follows Language & Region in System Settings. |
| **Answers** | Has **Sounds**: one sound when you approve or choose, and another when you decline. |
| **Write Changes** | Has **Keywords**: with **Also write Assign Tags as keywords** on, each tag you give in **Assign Tags** from then on also goes to Apple Photos as a keyword when you write changes. See [Assign Tags as keywords](write-back-reference.md#assign-tags-as-keywords). |
| **Windows** | Has **Last View**: **Continue where you left off** reopens each window as you left it. **Clear Saved State…** returns the app to how it looks the first time you open it, and keeps your saved queries, scores and settings. |

### Library rows

| Row | What it does |
|---|---|
| **Library to Open** | Chooses **Last Library Used** or **Ask Each Time**. If you hold ⌥ while Protos opens, it always asks. |
| **Imported Metadata** | Shows the metadata's size and when it was last updated. |
| **Database** | Shows the library's database, the `.protos` file that Protos keeps for this library, with **Show in Finder**. |
| **Notices** | Tells you when Apple Photos has changed since the last update. Protos checks each time the app opens. |

## Library Sidebar

The Library Sidebar pane sets the order of the sections in the Library sidebar. All Photos and Rating stay first; Section Order moves the rest.

*Picture: The Library Sidebar pane of Settings: Section Order, a draggable list of the sidebar's sections, each with a Hide When Empty checkbox* Library Sidebar sets the order of the sections in the Library sidebar and which of them hide when empty.

1. Open **Settings ▸ Library Sidebar**.
2. To move a section, drag it, or select it and press ⌥⌘↑ or ⌥⌘↓.
3. To leave a section out of the sidebar while it has no rows, select its **Hide When Empty** checkbox.

**Reset Section Order** puts the sections back in the order Protos ships with.

## <a id="grid"></a>Grid & Thumbnails

The Grid & Thumbnails pane sets how a new grid starts. The grid remembers its zoom as a view setting, not in this pane.

| Setting | What it does |
|---|---|
| **Default Size** | The tile size that **View ▸ Default Size** (⌘0) returns to. Choose 24, 44, 90, 140, 200 or 300 pt. |
| **Thumbnails** | **Whole Photos** or **Square Crops**. The same choice as **View ▸ Aspect Ratio Grid**. |
| **Sort By** | The sort a view starts with and that **Reset Sort** returns to, with its direction. A shuffle has no direction. |

Defaults: [Settings Options](reference-settings.md#options-in-grid--thumbnails).

## Search

The Search pane sets the Library's search field.

*Picture: The Search pane of Settings: the Delay before the search field searches, and Keep Search History with its Stored count and a Clear Search History button* Search sets how soon the search field searches and how long searches are kept.

| Setting | What it does |
|---|---|
| **Delay** | How long the grid waits after you stop typing before it searches again, from 0 to 1 000 ms. At 0 the grid searches on every keystroke, which is slow on a large library. |
| **Keep Search History** | How long searches stay on your Mac. **Clear Search History…** removes every search and search album of the library in the front window. Other libraries keep theirs. |

Defaults: [Settings Options](reference-settings.md#options-in-search).

To see what you search for, open **Analytics ▸ Usage**. See [Usage](analytics-cards.md#usage).

## Places

The Places pane holds two settings, then every place in one outline: the names Apple Photos uses, with your own places inside them. See [Places and the Map](places.md#rename-group-and-merge-place-names).

*Picture: The Places pane of Settings: Look Up Addresses with Apple Maps, New Place Radius, the Home location with Set Location, and a filterable list of named places* Places sets how Protos names places, how far a new place reaches and where Home is.

| Setting | What it does |
|---|---|
| **Look Up Addresses with Apple Maps** | Names suggested places in **No Location** and **Wrong Location**, and a map you lock in the **No Location** bar when you gave it no name and none of your places is inside it. It also shows the town of each of your own places in this pane. Protos sends Apple their coordinates (for a map, its center), never photos. The names in **Places to Name** come from Apple Photos. Off until you turn it on, and dimmed until **Use Apple Maps** is on in **Settings ▸ General**. |
| **New Place Radius** | How far from its pin a new place of yours reaches. Each place can change its own radius later. |

## People

The People pane lists the people you named in Apple Photos or in Protos, with the dates they were born and died. The top of the pane lists the three places that use these life dates, each with a mark that shows whether it is on. A dimmed link's tooltip names the date it still needs.

*Picture: The People pane of Settings: Albums in Apple Photos, the Me choice, and a table of people with Name in Photos, Display Name, Album and Born columns* People sets how people appear in Protos and in Apple Photos, and holds their display names and birth dates.

| Feature | Needs | Where it is |
|---|---|---|
| Life Dates in Data Quality | Born or Died | **Library ▸ Data Quality ▸ Wrong Date ▸ Life Dates** |
| Estimated Age | Born, and a run of Estimated Age | **Analytics ▸ Person ▸ Estimated Age** |
| Age on the Person page | Born | **Analytics ▸ Person**: age and Growing Up |

To set a person's dates, see [Set a person's birth and death dates](people.md#set-a-persons-birth-and-death-dates). Life dates are kept in Protos, not in Apple Photos.

You can also change the name Protos shows for a person. Resetting display names brings back the names from Apple Photos.

**Albums in Apple Photos** keeps an album for each named person. Its **Album** column keeps or drops one person's album. An album you turn off is deleted from Apple Photos the next time you write changes, and its photos stay. See [People and Faces](people.md#write-person-albums-to-apple-photos).

**Me** chooses which person is you, so an AI Helper reads "me" in a question such as "photos of only me" as that person. **Me** is dimmed until you have named people in Apple Photos.

## Queries

The Queries pane sets the query history of Data Studio.

*Picture: The Queries pane of Settings: the History switch for Data Studio, Keep, how many entries to hold, and a Stored count with a Clear History button* Queries sets whether Data Studio keeps a history of the statements you run, and how many it keeps.

| Setting | What it does |
|---|---|
| **History** | Keeps every statement you run, with its error and timing. |
| **Keep** | How many entries to keep: 50, 100, 250, 500, 1 000, 5 000 or All Entries. The oldest entries go first, and failed queries count the same as others. |
| **Stored** | Shows how many entries exist. **Clear History…** deletes them and keeps your saved queries. |

Defaults: [Settings Options](reference-settings.md#options-in-queries).

## Analytics

The Analytics pane sets what the charts leave out and which countries count as visited.

*Picture: The Analytics pane of Settings: Leave Out Groups of at Most a number of photos, Exported Images appearance, and Leave Out Common Words with a list of languages* Analytics sets which small groups and common words the charts leave out, and how exported cards look.

| Setting | What it does |
|---|---|
| **Leave Out Groups of at Most** | Hides the smallest groups from charts, such as a country in one year, a city or a camera. In a small set of photos the limit is lower, at most 1 photo in 100. 0 keeps everything. |
| **Common Words** | Leaves words such as "the" out of the word views. Select **Leave Out Common Words**, then select the languages whose lists apply. Each row shows how many words its list holds, and its info button shows them. The **Your Words** row holds the words you added. |
| **Countries Visited Override** | Marks a country as Visited or Not Visited, whatever the photos say. The Places map and its country count follow it; the photos are not changed. For a country marked Visited you can also enter a first visit, a year or a month such as 2014 or 2014-06, which puts the country on the **Where** map's years and Play. |

Defaults: [Settings Options](reference-settings.md#options-in-analytics).

**Edit Words…** opens the **Your Words** sheet. There you can filter the list, type a word and click **Add Word**, or select words and click **Remove Words**. To remove every word you added, click **Reset to Default**. A word you add is lowercased. You can also right-click a word in Analytics to leave it out.

## Models

The Models pane sets where model files are kept and which model the AI Helpers use. The model server is in [Integrations](#integrations). To download models and see what your Mac can run, go to **AI Studio ▸ Models**; see [Models](models.md).

*Picture: The Models pane of Settings below the models folder: Backups, and the AI Helpers that write SQL and filters from your words.* Models sets where model weights live and which model the AI Helpers use.

| Setting | What it does |
|---|---|
| **Weights** | Shows the models folder, with **Show in Finder**, and whether it is in your backups. |
| **AI Helpers** | Sets the model that writes SQL queries, filters and Global Filter conditions from a description, and how often a failed answer is tried again. See [AI Helpers](ai-helpers.md). |
| **Downloaded Models** | Lists every model with files on disk: its name, kind, status, load policy and size. The status reads **Checking…** while Protos checks a model on this Mac, **Check Failed** if it did not pass, and **Not Checked** before the check has run. To check a model again, verify its files, download it again or delete it, select the model and open the **⋯** menu. |

Defaults: [Settings Options](reference-settings.md#options-in-models).

## Processing

The Processing pane lets Protos read your photos while your Mac is idle, and new photos after an update. The work runs only while Protos is open and shows in Background Tasks. Idle work stops while you use your Mac; reading new photos can go on. Nothing downloads automatically.

*Picture: The Processing pane of Settings: the models that embed new photos and faces, the Run When Idle switch, and each recipe's Run When Idle and Run on Import switches* Processing sets which models embed new photos and which recipes run on import and while your Mac is idle.

| Block | What it does |
|---|---|
| **Embed New Photos and Faces** | Lists the embedding models. Each selected model reads new photos and faces, so the recipes that use it can answer. A line says "Needed by" a recipe that is on while its model is not selected. See [Embed and Match](embeddings.md). |
| **Recipes** | Has a **Run When Idle** switch for all recipes, then lists the recipes, each with **Fast**, **Medium** or **Slow** (under a tenth of a second a photo, about a second, or longer) and two switches. |

| Switch | What it does |
|---|---|
| **Run When Idle** | Reads the older photos in the recipe's Recommended Library Filter (the photos its Run dialog starts with) while your Mac is idle, in turns of about 30 minutes. |
| **Run on Import** | Reads the photos that are new since the last update. With **Prepare** on **When the Mac is idle and on power** (the default), most recipes wait until your Mac is idle. With **While you use Protos**, they start at once. With only Run When Idle on, new photos wait for the next idle time. |

The recipes that read embeddings start with both switches on, including the face recipes Estimated Age, Odd Moments and Outfits. The other recipes start with both off, except Fingerprints and Photo File Info, which start with **Run on Import** on. **Restore Defaults** puts every switch back to that. A warning under a recipe says why it cannot run yet, with a button that fixes it, such as **Embed With** or **Show in AI Studio**. When **Prepare** in [Background Tasks](#background-tasks) is **Only when you ask**, nothing runs automatically. The same switches are in [the Recipes table](recipes.md#the-recipes-table).

## Benchmark

The Benchmark pane times your Mac on your photos, so that time estimates fit your Mac.

*Picture: The Benchmark pane of Settings: Scale Estimates By, choosing Your Benchmark or an estimate, and a Benchmark block with Tests, Duration and a Run Benchmark button* Benchmark times your Mac on your photos so that the time estimates in Protos fit it.

| Setting | What it does |
|---|---|
| **Scale Estimates By** | Chooses between **Your Benchmark** and **Estimated**. Each shows how many times longer your Mac takes than the reference Mac that the built-in timings come from. |
| **Benchmark** | Shows what the benchmark tests (**Tests**), about how long it takes (**Duration**) and the last result. |

To run the benchmark, click **Run Benchmark**, or **Run Again**. If other tasks are running, the button reads **Add to Queue**, and nothing else starts while the benchmark runs. For timings you can trust, plug your Mac in and close other apps first. The button is dimmed when no SigLIP 2 model is downloaded, in Low Power Mode or when your Mac is too warm. With no library open, the pane asks you to open one first. See [Time the embedding steps](model-speed.md#time-the-embedding-steps).

## Background Tasks

The Background Tasks pane sets when Protos prepares pages automatically and how the task queue behaves. See [Background Tasks](background-tasks.md).

*Picture: The Background Tasks pane of Settings: Prepare, with While you use Protos, When the Mac is idle and on power and Only when you ask, and a Queue block with Run at once and Retry* Background Tasks sets when Protos prepares counts and pages by itself, and how its task queue runs.

| Setting | What it does |
|---|---|
| **Prepare** | When Protos prepares pages and fixes ahead, so a click does not have to wait. Choose **While you use Protos**, **When the Mac is idle and on power** (the default) or **Only when you ask**. Protos must be open for automatic work to run. |
| **Run at once** | How many tasks run together, from 1 to 4. Tasks split the Mac's CPU cores between them, so more at once rarely finishes sooner. |
| **Retry** | If a model's answer can't be read, Protos asks again, from Off to 5 times. |
| **Stop waiting** | If a model says nothing for 15 or 30 seconds, or 1, 2 or 5 minutes (or Never), Protos restarts it, and the photo it was on counts as failed. A background model that has been silent for half the limit first gets normal priority, because a busy Mac can starve background work, and its silence is counted again from that point. Only a model still silent after that is restarted. Loading a model doesn't count. |
| **Resume** | What tasks that a crash interrupted do when the app opens: On resumes them, Ask offers to, Off leaves them waiting. If a recipe that asks a model was running when you quit, its run always carries on when you open Protos again. So does an enrichment you started, unless it runs on all photos again. An export, an import or an update from Apple Photos stops when you quit, so start it again. |
| **Keep Awake** | Stops the Mac sleeping when idle while a task runs. The display still sleeps. |

Defaults: [Settings Options](reference-settings.md#options-in-background-tasks).

## Integrations

The Integrations pane lists the outside services Protos reaches and the keys they need. Keys stay in your keychain, and out of exports and settings files. No service receives photos except a model server you connect. See [Privacy and Your Data](privacy.md).

*Picture: The Integrations pane of Settings: under Services, Apple Maps and Hugging Face, each with what it is sent* Integrations lists the outside services Protos uses and what each receives.

| Row | What it does |
|---|---|
| **Services** | Apple Maps and Hugging Face, each with what it is for and what it receives. For when Protos contacts each, see [What uses the network](privacy.md#what-uses-the-network). |
| **Model Server** | Connects Ollama, LM Studio or another model server, so recipes can run on models you already have. To connect, type its address and click **Connect**. To forget it, click **Disconnect**. A server on another computer needs **Allow a server on another computer**. See [Use a model you already have in Ollama or LM Studio](models.md#use-a-model-you-already-have-in-ollama-or-lm-studio) and [What a model server receives](models.md#what-a-model-server-receives). |
| **Location History** | Shows the Google Maps Timeline export you imported, with its span and points. **Remove Location History…** deletes the points from your Mac. See [Import your Google location history](places.md#import-your-google-location-history). |

## Caches

The Caches pane sets how much memory and disk Protos may use to keep work it has done. Larger caches make scrolling and Analytics faster.

*Picture: The Caches pane of Settings: Recommended for This Mac with Maximize Performance and Balanced and a Use button each, and a Memory block for thumbnails, Analytics and the database* Caches sets how much memory and disk Protos keeps for thumbnails and Analytics.

**Recommended for This Mac** names your Mac's chip, memory and free disk, and offers two cards:

| Card | What it sets |
|---|---|
| **Maximize Performance** | A quarter of your Mac's memory for the memory caches together. |
| **Balanced** | About half as much, leaving more room for other apps. No cache goes below the smallest size Protos allows. |

To use a card's sizes, click its **Use**. The card that matches your current sizes shows **In Use**.

| Setting | What it does |
|---|---|
| **Memory** | Limits Thumbnails, Analytics and the Database cache. Together they may use up to half of your Mac's memory, and macOS can take it back when memory runs short. |
| **Disk** | Limits saved Thumbnails and saved Analytics results, up to the free space on the disk less a margin kept free. |
| **Thumbnail Activity** | Counts the thumbnails shown since Protos opened, and where each came from: memory, disk, or decoded. If many are decoded, a larger memory cache helps. |

Each limit is a pop-up of sizes, with the **Default**, **Recommended** and **Balanced** sizes marked.

## Advanced

The Advanced pane holds the settings file and the Console level.

*Picture: The Advanced pane of Settings, its Console section: the Console Level, the least serious lines the Console shows when the app opens.* Advanced holds the Console's level and the settings file.

| Setting | What it does |
|---|---|
| **Console Level** | The level the Console shows when the app opens. Protos always records every level. |
| **Settings File** | Shows where the settings file is, with **Show in Finder**. |

Defaults: [Settings Options](reference-settings.md#options-in-advanced).

Each library keeps its own settings inside its .protos package, such as the Global Filter, sort, history, Analytics and recipe switches, so opening a library brings them with it. Others, such as formats, caches, models, the model server and Background Tasks, are kept once for the app on this Mac.

### Export, import or reset settings

Use **Export Settings…** and **Import Settings…** only to copy settings to another library or to keep a copy.

To export, click **Export Settings…**. Protos writes the settings in its settings files to one JSON file. Not included are **Use Apple Maps**, **Locked Rows**, **Hide in Analytics**, **Look Up Addresses with Apple Maps**, **New Place Radius**, **Exported Images**, **Me**, **Albums in Apple Photos**, **Thumbnails**, **Library to Open**, and the models and **Copy of Data** folders.

To import:

1. Click **Import Settings…** and choose the file. The **Import Settings** sheet lists each change, with its value now and **After Import**. To see every setting, choose **All Settings** in **Show**.
2. Deselect any change you do not want. A value that is not valid for its setting cannot be selected.
3. Click **Import**. Protos applies the selected rows.

**Reset All Settings…** puts every setting back to its default. It keeps the current file as a backup (settings.backup.json), and keeps your keywords, saved queries and saved window state.

## Related pages

- [Settings Options](reference-settings.md) lists setting keys and their defaults.
- [Getting Started](getting-started.md) covers choosing a library.
- [Menu Commands and Shortcuts](reference-commands.md) lists every command.
