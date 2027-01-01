# Settings Options

> Every Protos setting with its key and default value.

Applies to Protos 1.0.

This page lists every option Protos keeps in settings.json, with its key and its default value. Open Settings with ⌘, to change one. The **get setting** AppleScript command reads a value by its key.

The explanation of each pane is on the [Settings](settings.md) page.

## Options in General

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| Last View | Reopens each window as you left it. | On or Off | `general.reopen` | `true` |
| Notices | Checked each time the app opens; File ▸ Update from Apple Photos brings the imported metadata up to date. | On or Off | `general.stale_notice` | `true` |
| Keywords | From when you turn it on, each tag you give or take away in Assign Tags is added to the changes you write to Apple Photos, as a keyword. | On or Off | `writeback.tags_as_keywords` | `false` |
| Measurement System | System follows Language & Region. | One of: System, Metric, Imperial | `general.measurement` | `system` |
| First Day of Week | System follows Language & Region. | System, or 1 to 7, where 1 is Sunday | `general.first_weekday` | `system` |
| Global Filter | The Global Filter: a condition that leaves the photos that do not match it out of the whole app. Set in Settings ▸ General. | One SQL condition without a semicolon, or empty for none | `queries.scope` | – |
| Time Format | Whether times show on a 12-hour or a 24-hour clock. | One of: System, 12-Hour, 24-Hour | `general.time_format` | `24` |
| Answer Sounds | One sound when you approve or choose, another when you decline. | On or Off | `answers.sounds` | `true` |

## Options in Library Sidebar

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| Section Order | The order of the sections in the Library sidebar; All Photos always comes first. | A list of section names, in order: Pinned, Added By, AI Albums, Albums, Apple Photos Qualities, Camera, Colors, Curation, Data Quality, Media Types, People, Places, Shape, Sources, Temporary Albums, Trips, Utilities | `sidebar.section_order` | `["Pinned","Added By","AI Albums","Albums","Apple Photos Qualities","Camera","Colors","Curation","Data Quality","Media Types","People","Places","Shape","Sources","Temporary Albums","Trips","Utilities"]` |

## Options set from View ▸ Sort By

These options are not in a Settings pane: you save and manage sorts with View ▸ Sort By ▸ Advanced Sort… and View ▸ Sort By ▸ Manage Saved Sorts….

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| Saved Sorts | Your saved sorts. Set when you save a sort in Advanced Sort, and changed in Manage Saved Sorts. | A list of saved sorts; empty to start with | `sort.saved` | `[]` |

## Options in Background Tasks

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| Run at once | How many tasks run together. | 1 to 4 tasks | `jobs.concurrency` | `1` |
| Retry | When a model's answer can't be parsed, ask again with slightly different sampling, up to this many times. | 0 to 5 times | `jobs.retries` | `2` |
| Stop waiting | If a model sends nothing for this long, it is restarted: the photo it was on counts as failed and the task moves on. Loading a model doesn't count. | 15, 30, 60, 120 or 300 seconds, or 0 for Never | `jobs.silence_limit` | `30` |
| Prepare | Precomputes Data Quality counts and suggestions, face fixes, Analytics pages and thumbnails, so they open instantly. | One of: While you use Protos, When the Mac is idle and on power, Only when you ask | `jobs.prepare_mode` | `idle` |
| Resume | What happens to tasks a crash interrupted when the app opens again: On resumes them, Ask offers to, Off leaves them waiting. Tasks running when you quit always carry on. | One of: On, Off, Ask | `jobs.auto_resume` | `ask` |
| Keep Awake | Stops the Mac sleeping when idle while a task runs. The display still sleeps, and choosing Sleep still works. | On or Off | `jobs.keep_awake` | `true` |

## Options in Models

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| AI Helpers Model | The model the AI Helpers use to write SQL, filters and Global Filter conditions. | Best Available, or the id of a downloaded model | `queries.ask_model` | `best-available` |
| AI Helpers Retry | How many times an AI Helper tries again when the model's answer can't be used. | 0 to 5 times | `helpers.retries` | `3` |
| Load Models | When each model is loaded into memory. Set for each model in AI Studio ▸ Models. | For each model: When Needed, Keep Loaded or With the App | `models.load` | `{}` |

## Options in Processing

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| Run When Idle | Off stops all recipe runs while your Mac is idle; each recipe's own switch keeps its setting. | On or Off | `processing.idle_runs` | `true` |

## Options set from AI Studio ▸ Recipes

These options are not in a Settings pane. Most are changed on an enrichment's or a recipe's page in AI Studio.

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| Rotated copies | Whether Fingerprints also finds copies of a photo that are rotated. Set on the Fingerprints page in AI Studio. | On or Off | `batch.fingerprint_rotations` | `true` |
| Mirrored copies | Whether Fingerprints also finds copies of a photo that are mirrored. Set on the Fingerprints page in AI Studio. | On or Off | `batch.fingerprint_mirrors` | `true` |
| Download missing videos from iCloud | Whether Video Media Info may download a video that is only in iCloud before it reads it. Set on the Video Media Info page in AI Studio. | On or Off | `batch.media_info_download_v2` | `true` |
| Words Not on the List | What happens to a word a model suggests that is not on your keyword list. Set under Limit to My Keywords on a recipe's page. | One of: Show it, marked; Leave it out | `keywords.outside` | `show` |
| Download photos with no camera from iCloud | Whether Photo File Info may download a photo with no camera that is only in iCloud before it reads it. Set on the Photo File Info page in AI Studio. | On or Off | `batch.file_signature_download` | `true` |
| Also download photos with a camera | Whether Photo File Info also downloads photos that have a camera. Set on the Photo File Info page in AI Studio. | On or Off | `batch.file_signature_download_all` | `false` |

## Options in Grid & Thumbnails

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| Default Size | The size View ▸ Default Size (⌘0) returns to. | One of: 24, 44, 90, 140, 200, 300 points | `grid.default_zoom` | `140` |
| Default Sort | The sort a view starts at and Reset Sort returns to. | One of: Date Taken, Score, Shuffled | `grid.default_sort` | `date` |
| Default Sort Order | Whether the sort a view starts with runs ascending or descending. Set with Sort By in Settings ▸ Grid & Thumbnails. | On (ascending) or Off (descending) | `grid.default_sort_ascending` | `true` |

## Options in Search

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| Delay | 0 searches on every keystroke, which is slow on a large library. | 0 to 1 000 milliseconds, in steps of 50 | `search.debounce_ms` | `150` |
| Keep Search History | Searches stay on your Mac. Analytics ▸ Usage shows what you search for. | One of: Forever, For a Year, For a Month, Never | `search.history_keep` | `forever` |

## Options in Analytics

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| Leave Out Groups of at Most | In a small set the limit is lower, at most 1 photo in 100. | 0 to 99 photos; 0 keeps every group | `analytics.min_photos` | `3` |
| Leave Out Common Words | Whether Analytics leaves common words such as "the" out of its word views. | On or Off | `analytics.stopwords` | `true` |
| Common Words Languages | The languages whose lists of common words Analytics leaves out of its word views. | A list of two-letter language codes; to start with, English and your Mac's preferred languages | `analytics.stopwords.languages` | `English and your Mac's preferred languages` |
| Your Common Words | The words you added to leave out of Analytics' word views. Changed in the Your Words sheet or by right-clicking a word in Analytics. | A list of words; empty to start with | `analytics.stopwords.mine` | `[]` |

## Options in Caches

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| Thumbnails | The most memory the thumbnail cache may use. Set in Settings ▸ Caches. | A number of bytes, at least 256 MB; to start with, scaled to your Mac's memory | `grid.thumbnail_memory` | `Scaled to this Mac's memory` |
| Analytics memory | The most memory the Analytics cache may use. Set in Settings ▸ Caches. | A number of bytes, at least 64 MB; to start with, scaled to your Mac's memory | `analytics.memory_cache` | `Scaled to this Mac's memory` |
| Database memory | The most memory each database connection may use for its cache. Set in Settings ▸ Caches. | A number of bytes, at least 64 MB; to start with, scaled to your Mac's memory | `advanced.sqlite_cache` | `Scaled to this Mac's memory` |
| Analytics disk | The most disk space saved Analytics results may use. Set in Settings ▸ Caches. | A number of bytes, at least 100 MB; to start with, scaled to your Mac's memory and free disk | `analytics.disk_cache` | `Scaled to this Mac's memory and free disk` |
| Thumbnails disk | The most disk space saved thumbnails may use. Set in Settings ▸ Caches. | A number of bytes, at least 100 MB; to start with, scaled to your Mac's memory and free disk | `grid.thumbnail_disk` | `Scaled to this Mac's memory and free disk` |

## Options in Queries

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| History | Every statement you run, with its error and timing. | On or Off | `queries.history` | `true` |
| Keep | The oldest entries are deleted first. Failed queries count the same as others. | 50, 100, 250, 500, 1 000 or 5 000 entries, or 0 for All Entries | `queries.history_keep` | `100` |

## Options in Advanced

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| Console Level | The level the Console shows when the app opens; Protos records every level whatever you choose. | One of: Errors, Warnings, Info, Debug | `advanced.console_level` | `info` |

## Options set from View ▸ Compare Details

These options are not in a Settings pane: the comparison you open with View ▸ Compare Details keeps them.

| Option | Meaning | Values | Key | Default |
|---|---|---|---|---|
| Differences Only | Whether Compare Details hides the rows where every photo has the same value. Set with Only Show Differences. | On or Off | `compare.differences_only` | `false` |
| Closed Compare Sections | The sections of Compare Details that you collapsed. | A list of section names; empty to start with | `compare.details_closed` | `[]` |
