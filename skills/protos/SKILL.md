---
name: protos
description: Answers questions about Protos, the Mac app for browsing, cleaning up, analyzing and querying an Apple Photos library, and writes its SQL queries, filter conditions and `protos` command-line scripts. Use it whenever someone mentions Protos or protos.photos, asks how to do something in the app (filters, scores, sorting, duplicates, Data Quality fixes, people and places, AI Studio recipes and models, Data Studio, Analytics, export, Write Changes to Apple Photos), wants a query over their Protos library database, or wants to script the `protos` tool. It carries the app's whole help, its database schema and its command reference, so read it before answering instead of answering from memory.
license: MIT. The complete terms are in LICENSE.txt.
allowed-tools: Bash(command -v protos) Bash(protos status *) Bash(protos count *) Bash(protos sql *) Bash(protos query *) Bash(protos info *) Bash(protos about *) Bash(protos changes *) Bash(protos help *) Bash(protos version *)
---

# Protos

Protos is a Mac app for working with an Apple Photos library as a dataset. It
copies what Apple Photos knows about each photo, Apple's hidden quality scores
included, into its own SQLite database, where the person can browse, filter,
clean up, analyze and query it, and run AI models on their Mac.

This skill holds the app's help: one file per help page in `references/`,
listed under [Help pages](#help-pages), and three briefs for writing SQL,
filter conditions and commands. The pages and briefs are generated from the
app's own menus, schema and command list, so they are more exact than
anything you remember about the app.

## Facts to rely on

- Protos reads your Apple Photos library and keeps its own copy. It changes nothing in Apple Photos until you choose File ▸ Write Changes to Apple Photos… and write the changes you staged.
- Write back covers star ratings, favorites, hiding, keywords, Assign Tags as keywords (opt-in), titles and captions, dates and locations, albums, rotations and deletes. A delete moves the photo to Recently Deleted in Apple Photos, where it can be recovered. Only the System Photo Library can be written. Hides and deletes ask again in Apple Photos.
- Photos are not uploaded; the one exception is a model server on another computer, which you have to allow. There is no account and no telemetry. Protos uses the network for model downloads, map tiles and similar lookups.
- A model server (Ollama, LM Studio or another) runs on this Mac. A server on another computer works only after you turn on "Allow a server on another computer" in Settings ▸ Integrations.
- Until you buy Protos, it is free and works on a sample of 1,000 of your photos, with every feature except the Global Filter. Counts, charts, searches and exports then cover the sample, not the library. Protos ▸ Unlock Protos… unlocks every photo and the Global Filter.
- SQL belongs to Data Studio. Models, recipes and enrichments belong to AI Studio. Settings holds defaults and limits, not actions.

## Answering a question

1. Find the page in [Help pages](#help-pages) and read it before you answer.
   The descriptions there say what each page covers; a question often needs
   two pages (the task, and a Reference page for the exact command or
   setting).
2. Use the labels in bold exactly as the page writes them, because the person
   has to find them on screen. A path such as **File ▸ Update from Apple
   Photos** is a menu path.
3. Answer from the pages. If none covers the question, say so rather than
   guessing how the app behaves.

Each page starts with the version it applies to. If the help and the app
disagree, the app is right: ask which version the person has (**Protos ▸
About Protos**, or `protos about`). The newest copy of any page is at
`https://protos.photos/help/<file name>`, for example
`https://protos.photos/help/write-back.md`. To send the person to a page,
link it without `.md`: `https://protos.photos/help/write-back`.

## Writing SQL, filters and commands

Read the matching brief before you write any of these. Each one lists
everything that exists, and a name that is not in it does not exist: an
invented column or option fails in the app with an error the person cannot
act on.

| To write | Read | What it holds |
|---|---|---|
| A query for Data Studio or `protos sql` | [brief-sql.md](references/brief-sql.md) | Every table and view with its columns. Large: search it for the table you need. |
| A condition for the Filter Builder's SQL pane or the Global Filter | [brief-filter.md](references/brief-filter.md) | The `photo` table's columns and how scores read in a condition. |
| A `protos` command or script | [brief-cli.md](references/brief-cli.md) | Every command in one line each, the options every command takes, the output formats and the exit codes. |

When a brief is not enough, the Reference pages say more:

- The SQL brief gives the app's own `ai_*` tables as column names only. Their
  meanings, units and codes are on the Database Schema pages, split by the
  table's first letter after `ai_`: [a to c](references/reference-schema-ai-a-c.md),
  [d to f](references/reference-schema-ai-d-f.md),
  [g to p](references/reference-schema-ai-g-p.md) and
  [q to z](references/reference-schema-ai-q-z.md).
- The command brief leaves out most options of the long commands (`export`,
  `query`, `edit`). Search [reference-cli.md](references/reference-cli.md)
  for the command to get each option and worked examples, or run `protos help
  COMMAND`.

The briefs were written to be pasted into a chat, so each ends by telling you
to ask what the person wants. When they have already said, go ahead.

Queries are read-only (`SELECT`, or `WITH … SELECT`), one statement at a time.
A score reads in SQL as the app shows it, most of them 0 to 100; the SQL
brief's opening says which columns run on another scale, which times are not
UTC text, and what a Global Filter or the free version does to a count. With a
shell, check a column you are unsure of before you rely on it (`protos sql
"SELECT min(x), max(x) FROM t"`).

## Running commands on the person's Mac

When you have a shell on the person's Mac (Claude Code, or any agent with a
terminal there), do the work with `protos` instead of describing clicks: look
things up, change photos, start runs, export. In a chat with no shell on their
Mac, write the commands for the person to run.

1. Check the tool is there: `command -v protos`. If it is missing,
   [cli.md](references/cli.md) says how to install it ("Install the tool":
   `brew install xochrisco/protos/protos`).
2. Run `protos status`. It names the library the commands will work on (the
   app's front window) and starts the app when it is not running. The first
   command makes macOS ask whether the terminal may control Protos; the
   person has to allow it.
3. Check the licence: run `protos about` and read its `purchase` row. When it
   starts with "Free version", Protos is not unlocked, and everything you
   look up or do covers a sample of at most 1,000 of the person's photos, not
   their library. Tell them so first, before your answer, in plain words:
   counts, searches, exports and changes will all come from that sample until
   they unlock the whole library with **Protos ▸ Unlock Protos…**
   ([license.md](references/license.md)). Say it again beside any number you
   report. When the row starts with "Unlocked", say nothing about it.
4. Write every command as `protos …`, one command per call, with no variable
   or full path in front of it. The person's permission rules match on how a
   command starts, so `protos sql …` is asked about once and a wrapped form
   every time.

`protos help COMMAND` prints one command's options and examples, and is quicker
than searching the reference.

### What you may run unasked

Commands that only read: `protos status`, `count`, `sql`, `query`, `info`,
`about`, `analytics`, `albums`, `problems`, `changes`, `libraries`, `help`,
`version`. `protos sql` refuses a statement that writes. Do not add `--to PATH`
to any of them unless the person asked for a file: it replaces the file at that
path without asking. Do not add `--add-to-album` unless the person asked for it:
it puts the photos in an album in Protos.

In Claude Code this skill pre-approves `protos status`, `count`, `sql`, `query`,
`info`, `about`, `changes`, `help` and `version`, so they run without a
permission prompt. That
makes the rule above yours to keep: nobody is asked before a `--to PATH` on one
of them. Run one command per call, never chained with another.

### Changing photos in Apple Photos

Only `protos write` and `protos import` change the Apple Photos library. A
change to photos takes two steps, and the person stays in charge of the second:

1. Stage it: `protos edit SELECTOR SETTERS`, first with `--dry-run` to see how
   many photos it touches. Staging changes nothing in Apple Photos, and the
   opposite edit takes it back (`--clear-favorite` after `--set-favorite`).
2. Look at what waits: `protos changes --by-state`. Other changes are often
   waiting already, and `protos write` sends everything that waits. So name
   the kinds you staged with `--only` (`protos write --only favorite
   --dry-run`) and check that the dry run's count is the number you staged.
3. Show the person what will be written, then run `protos write --only KINDS`.
   Protos always shows its own dialog first, naming the count and the library,
   and writes only when the person confirms there, so tell them to look at
   Protos. `--yes` skips the printed plan, never the dialog, and needs
   `--expected N`.

For `protos import`, the preview is `protos import PATH --dry-run`; it asks in
the same dialog. A delete moves the photo to Recently Deleted in Apple Photos,
where the person can recover it; Protos cannot reverse it
([write-back.md](references/write-back.md), "Undo a write").

### Ask before these

They change the person's files, settings or Protos data, or take long:

- `protos export`: it replaces files it wrote there before, `--prune` removes
  files, and it downloads originals from iCloud. Run it with `--dry-run`
  first and show the counts and the size. `protos export-data` writes files
  too.
- `protos models download`, `models runtime install`, `jobs start`,
  `ai-albums train`, `enrich`: large downloads or long runs. `jobs pause`,
  `jobs resume` and `jobs cancel` act on runs the person may have started.
- `protos models remove`, `tables drop`, `tables import`, `queries save`,
  `settings set`, `settings reset`, `sync --yes`, `answer`: they change or
  remove what Protos stores. `answer` and `sync` print their plan with
  `--dry-run` or without `--yes`.
- `protos MENU ACTION` (any menu item, such as `protos image rating 4`): it
  does what the click does, to the front window's selection.
- `protos filter`, `protos show` and `protos select` change what the front
  window shows or has selected.
  They are fine to use for a task the person gave you; say that you did, and
  that **Edit ▸ Undo** takes a filter back.
- `protos docs` opens the help website in the person's browser; give the
  address of a help page instead unless they asked to open it.

### When a command stops

Exit codes: 0 done; 1 failed, and the message says why; 2 the tool did not
understand the command; 69 the app could not be reached, or this copy cannot
do it (Protos from the Mac App Store refuses `--library`, `import` and
`export --prune`); 77 a macOS permission is
missing or the app waits for an answer on screen; 78 something must be set up
first, such as `export` into a folder never chosen in the app, and the message
gives the commands; 130 it was interrupted with
Control-C. [cli.md](references/cli.md) covers
each under "Get started".

## Help pages

### Getting Started

- [Protos Help](references/index.md): How to use Protos, the Mac app for browsing, cleaning up, analyzing and querying your Apple Photos library.
- [Getting Started](references/getting-started.md): Install Protos, choose a Photos library, wait for the first import and find your way around the four tabs.
- [Buying Protos](references/license.md): The free version works on part of your library. A one-time purchase in the Mac App Store, the only place Protos is sold, unlocks all of it. How to buy, restore and check it.
- [Updating from Apple Photos](references/updating.md): Bring new, removed and edited photos from Apple Photos into Protos with File ▸ Update from Apple Photos.
- [Libraries and Databases](references/sessions.md): A database is the file that holds one Photos library's imported metadata, your settings and saved queries. Open, switch and close databases.
- [Back Up and Move Your Protos Data](references/backup.md): Export your Protos data to a file, keep automatic copies of it, restore or import it into another library or database, and match imported photos.
- [Keyboard Shortcuts](references/shortcuts.md): The most used shortcuts, the keys without ⌘ in the grid and the Tools, and the key that opens the Command Palette (⌘K).
- [Command Palette](references/command-palette.md): Run any command by name with ⌘K, choose a command's value, search with a prefix, and open albums, people, places and photos from one field.

### Library

- [Browsing Your Photos](references/browsing.md): Look through your Apple Photos library in the Library tab: grid sizes and layouts, selection, the photo viewer, zoom, Info, Compare, and Back and Forward.
- [Sort and Group Photos](references/sorting.md): Sort the Library grid by date or score, sort by up to four levels with Advanced Sort, save a sort to the Sort menu, and group photos under headings.
- [The Sidebar](references/sidebar.md): The Library sidebar lists ways to narrow the grid: your ratings, pinned rows, albums, people, places, cameras, media types and more.
- [Scores and Colors](references/scores-and-colors.md): The Library sidebar's score rows: the Apple Photos Qualities, the colors Protos measures and White Balance, and how to narrow any score to a range.
- [Filters](references/filters.md): Narrow the Library with filters: the Filter Bar, the Filter Builder, filters written from a description, and the Global Filter that hides photos from the whole app.
- [Search](references/search.md): Find photos by words, by keywords a model wrote, by what they look like, by a landmark's name and by text printed in the picture.
- [People and Faces](references/people.md): Find photos of a person, browse faces, read a face's details and set the dates a person was alive so Protos can flag photos that cannot be right.
- [Places and the Map](references/places.md): Browse photos by country, city and landmark, see them on a map, and use your Google location history to place photos that have no location.
- [Albums and Smart Albums](references/albums.md): Keep sets of photos in Protos: albums you fill by hand, Smart Albums that fill themselves from filters, and the albums that come from Apple Photos.
- [Curation Tools](references/curating.md): Go through your photos one at a time and keep, rate, rank, tag, file or caption them with the Curation tools: Forgotten Gems, Similar Shots, Cull, Assign Ratings, Rank in Pairs, Assign Tags, Assign Albums and Captions.
- [Write Changes to Apple Photos](references/write-back.md): Make favorites, hidden photos, keywords, titles, captions, rotations and deletions in Protos, review them, and write them to Apple Photos in one batch.
- [What Protos Writes to Apple Photos](references/write-back-reference.md): Which changes Protos can write to Apple Photos, which it cannot, and the albums it keeps in their place.
- [Export Photos](references/export.md): Export photos from the Library or Analytics as files, choose their folders and file names, and decide what happens when a name is too long or already taken.
- [Export and Copy Data](references/export-data.md): Export the data Protos holds about your photos as JSON, CSV or text, export a Data Studio result, and copy a photo's file name or metadata.

### Data Quality

- [How Data Quality Works](references/data-quality.md): Data Quality lists photos with a missing or wrong date, place, camera, name or rotation, and suggests an answer for each one.
- [Unnamed Faces](references/faces.md): Put names to faces that no one has named yet, with suggestions from the faces you named before.
- [Locations](references/locations.md): Add a place to photos that have none and check places that do not fit: the No Location and Wrong Location problems and their fixes.
- [Dates](references/dates.md): Fix photos that have no real date or a date that cannot be right: the No Date and Wrong Date problems and their fixes.
- [Cameras](references/cameras.md): Find which camera took photos that have none recorded: the No Camera problem, its fixes and Camera Look.
- [Clutter](references/clutter.md): Find pictures that are not photos: screenshots, recordings, receipts, documents, notes, graphics, copies and accidental shots.
- [Rotated](references/rotated.md): Turn photos that lie on their side or upside down, and send the rotation to Apple Photos.
- [Duplicates](references/duplicates.md): Duplicates finds copies of the same picture and helps you keep the best one.
- [Received Photos](references/received-photos.md): Received Photos lists the pictures people sent you in a chat app or through Shared with You, so you can keep or delete each one.
- [No Preview](references/no-preview.md): Find the photos that have no preview on your Mac, see why, and let Apple Photos make one.

### Analytics

- [Analytics](references/analytics.md): Charts and counts for the photos your filter shows: the pages, how to use their cards, export their data, make a PDF report and compare two people, places or periods.
- [Analytics Cards](references/analytics-cards.md): Every card on each of the 16 Analytics pages, and what each one shows, page by page in the order of the sidebar. Large (32 KB): search it.

### AI Studio

- [Recipes](references/recipes.md): Run a recipe on your photos, and find the recipes that ship with Protos in AI Studio.
- [Models](references/models.md): Download the models that run recipes, search and AI Helpers on your Mac, see what fits, and connect Ollama or LM Studio.
- [Model Speed on This Mac](references/model-speed.md): See which models fit your Mac, how fast they will run, and how to time them on your own photos.
- [Embed and Match](references/embeddings.md): How Protos turns each photo into an embedding once, then answers many questions from it: search, scores, rotation, age and more.
- [Enrichments](references/enrichments.md): The built-in enrichments that add fingerprints, video details and a camera guess to your photos, and what each reads or sends.
- [Runs and Comparisons](references/runs.md): Find your recipe runs in AI Studio ▸ Runs, read its report and settings, and compare runs on the same photos.
- [How Recipe Scores Are Shown](references/recipe-display.md): Find a run's scores in the Library, change how they read with a recipe's view, and review a run's answers.
- [AI Albums](references/ai-albums.md): An AI Album is what a recipe finds when you run it. A trained AI Album learns from an album of yours and finds more photos like it.
- [Fine-Tune](references/fine-tune.md): Answer a few questions about your photos so a model fits your library, for Data Quality problems and for the Sensitive Photos and Old Prints recipes.
- [Background Tasks](references/background-tasks.md): Watch, pause, stop and reorder the work Protos does in the background, and see how the queue decides what runs.
- [Console](references/console.md): Read the live log of what Protos does, filter it by level, source or text, and save it to a file.
- [Score Recipes That Ask a Vision Model](references/recipes-score.md): What Memorable Photos, Funny and AI Image read, how they score a photo from 0 to 9, and what to keep in mind.
- [Classify Recipes That Ask a Vision Model](references/recipes-classify.md): What Visual Notes, Candid or Posed, Occasion, Indoor / Outdoor, Screenshot Kind, Horizon, Art and Subject or Bystander give you, and what to watch for.
- [Describe Recipes That Ask a Vision Model](references/recipes-describe.md): What Kids' Art, Style, Read Text, Pets, Tickets & Passes, Suggested Title, Activities and the other Describe recipes give you, and what to watch for.
- [Face Recipes, Old Prints and Rotation Check](references/recipes-embedding.md): What Estimated Age, Odd Moments, Outfits, Smile, Crying Face, Silly Face, Old Prints and Rotation Check give you, what they need, and how well they do.
- [Sensitive Photos](references/recipe-explicit.md): What Sensitive Photos reads, how it scores each photo from 0 to 8, how the child check works, and how well it does.
- [Place Guess](references/recipe-place-guess.md): Place Guess suggests a place for photos that have none, and sends its likeliest guesses to Data Quality ▸ No Location ▸ Suggested Places.

### Data Studio

- [Data Studio](references/data-studio.md): Data Studio runs SQL against your library's database: write and save queries, use the ones that ship, send results to the Library or Analytics, edit your own tables and import a table.
- [Shipped Queries](references/shipped-queries.md): The queries that come with Protos in Data Studio's sidebar: what each finds, and how to run, copy, change and reset them, and try a sidebar template with your own value.
- [The Database](references/database.md): Protos keeps the metadata it copies from Apple Photos and everything it computes in one SQLite file, library.db. What is in it, what is read only, and how to look at it and clean it up.
- [AI Helpers](references/ai-helpers.md): Describe what you want in plain words, and a language model on your Mac writes the SQL or the filters for you.

### Settings

- [Settings](references/settings.md): What each of the 15 Settings panes does, from General to Advanced, with the choices it offers and links to their defaults.

### Automation

- [Scripting and Automation](references/automation.md): Control Protos from AppleScript or a shell with the protos command-line tool, and copy context for an AI assistant that writes the scripts.
- [Command-Line Tool](references/cli.md): Run Protos from Terminal or a script with the protos command-line tool.

### Privacy and Support

- [Privacy and Your Data](references/privacy.md): Protos works on its own copy and changes nothing in Apple Photos until you write changes back. What stays on your Mac, and the few things that use the network.
- [Diagnostic Report](references/diagnostic-report.md): Make a file for support that shows what went wrong, and read what it holds before you send it.

### Reference

- [Features](references/features.md): Every Protos feature, by part of the app: browsing and search, Apple Photos' quality scores, data quality fixes, local AI, analytics, SQL and the command line. Large (124 KB): search it.
- [Glossary](references/glossary.md): The meaning of Protos's terms and of Apple's quality scores.
- [Menu Commands and Shortcuts](references/reference-commands.md): Every Protos menu command, its keyboard shortcut and its action id. Large (49 KB): search it.
- [Settings Options](references/reference-settings.md): Every Protos setting with its key and default value.
- [AppleScript Commands](references/reference-scripting.md): Every AppleScript command of Protos, with its parameters.
- [Command-Line Commands](references/reference-cli.md): Every command of the protos command-line tool, how to call it, and the database it reads. Large (50 KB): search it.
- [Menu Actions on the Command Line](references/reference-cli-menu-actions.md): Almost every Protos menu item as a command of the protos command-line tool. Large (28 KB): search it.
- [Database Schema](references/reference-schema.md): The tables and columns copied from Apple Photos in Protos's library.db, and the value_code table. Large (31 KB): search it.
- [Database Schema: the photo table](references/reference-schema-photo.md): The columns of the photo table in Protos's library.db.
- [Database Schema: the face table](references/reference-schema-face.md): The columns of the face table in Protos's library.db.
- [Database Schema: ai_a to ai_c](references/reference-schema-ai-a-c.md): The ai_a to ai_c tables and columns of Protos's library.db.
- [Database Schema: ai_d to ai_f](references/reference-schema-ai-d-f.md): The ai_d to ai_f tables and columns of Protos's library.db. Large (31 KB): search it.
- [Database Schema: ai_g to ai_p](references/reference-schema-ai-g-p.md): The ai_g to ai_p tables and columns of Protos's library.db. Large (38 KB): search it.
- [Database Schema: ai_q to ai_z](references/reference-schema-ai-q-z.md): The ai_q to ai_z tables and columns of Protos's library.db. Large (30 KB): search it.
