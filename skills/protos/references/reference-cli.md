# Command-Line Commands

> Every command of the protos command-line tool, how to call it, and the database it reads.

Applies to Protos 1.0.

This page lists every command of the `protos` command-line tool, as the tool's own reference gives it. The [Command-Line Tool](cli.md) page shows how to install it and how to use it. Almost every menu item is a command too: see [Menu Actions on the Command Line](reference-cli-menu-actions.md).

`protos` runs Protos's functions from a shell or a script. It works on the front library window of the running app and starts the app when it is not running, waiting up to two minutes for its window to load. Everything it changes, it changes in Protos's own store (ratings, tags, albums, settings, the run queue), as the app's menus do. Only `protos write` (the staged changes) and `protos import` (new files) reach the Photos library, and each asks first.

## Calling it

- `protos COMMAND [ARGUMENTS] [OPTIONS]`. Options may come anywhere after the command: `--name value`, `--name=value`, or a flag such as `--now`.
- `-o table` (default, aligned for people), `-o json` (or `--json`), `-o csv`. A table with one column prints one bare value a line, for pipes.
- `--to PATH` writes the output to a file instead; with no `-o`, a `.json` or `.csv` extension chooses the format.
- A lone `-` argument is replaced by the lines of standard input: `protos ids | head -20 | protos select -`.
- Options every command takes: `-o table|json|csv` the output format; --json is -o json; `--to PATH` write the output to a file; `--library PATH` the library to use: a database package or a .photoslibrary; without it, the front window's, else the last one opened; `--color auto|always|never` color on a terminal (auto), always, or never; NO_COLOR turns it off; `--ascii` [ok]-style tags instead of symbols; `-q, --quiet` errors and the outcome line only; -qq (--silent): nothing but the exit code; `-v, --verbose` a line for each item too; -vv (--debug): internal timings; `--progress auto|always|never` live progress for long runs; --no-progress is never; `-h, --help` help for the command.
- Exit status: 0 the command worked; 1 it failed, and the message says why and what to do; 2 the tool did not understand the command or its options; 69 the app could not be reached, or this copy of it cannot do what was asked; 77 a permission of macOS's is missing, or the app waits for an answer on screen; 78 something must be set up first, and the message gives the commands and the place in the app; 130 it was interrupted with Control-C.
- JSON rows are objects keyed by column, in column order; a record (`status`, `jobs show`) is one object.

## Get started

### `protos status`

```sh
protos status
```

The app, the front window's library, what it shows and the queue.

Prints a record. Reads only.

```sh
protos status --json
```

### `protos about`

```sh
protos about
```

The app's name, version and purchase state, and where this tool is.

Prints a record. Reads only.

```sh
protos about
```

### `protos version`

```sh
protos version
```

The tool's version and the app's, one a line.

Prints a record. Reads only.

```sh
protos version
```

### `protos docs`

```sh
protos docs [TOPIC]
```

Open the help website in your browser, at a topic such as filters or albums, and print its address.

Prints the address. Opens the address in your default browser; nothing in Protos or Apple Photos changes.

```sh
protos docs
```

### `protos tutorial`

```sh
protos tutorial
```

A short walk through the first five things to try.

Prints text. Reads only.

```sh
protos tutorial
```

### `protos libraries`

```sh
protos libraries
```

The Apple Photos libraries Protos knows: the one open, the recent ones and the System Photo Library.

Prints rows. Reads only.

```sh
protos libraries
```

## Work with the front window

### `protos actions`

```sh
protos actions [MENU] [--enabled]
```

Every action in the registry: its id, its title now, whether it is available now, its checkmark, whether it takes a value and whether it writes. MENU keeps one menu's (view, image, …).

- `--enabled`: only the ones available now

Prints rows. Reads only.

```sh
protos actions view --enabled
```

### `protos choices`

```sh
protos choices ACTION
```

The values a value action takes now (a sort, a rating, an album), the checked one marked.

Prints rows. Reads only.

```sh
protos choices view.sort
```

### `protos count`

```sh
protos count
```

How many photos the front window's filter shows.

Prints a count. Reads only.

```sh
protos count
```

### `protos filter`

```sh
protos filter [--search TEXT] [--from-year N] [--to-year N] [--measure KEY [--at-least X] [--at-most Y]] [--clear]
```

Clear the front window's filters and apply these, as one step Edit ▸ Undo takes back; waits until the grid shows the new set. --clear alone clears them.

- `--search TEXT`: search text, as typed in the search field
- `--from-year N`: the first year to show
- `--to-year N`: the last year to show
- `--measure KEY`: a measure's key (a sidebar row's tooltip names it)
- `--at-least X`: the measure's lowest value, as the app shows it: a score from 0 to 100
- `--at-most Y`: the measure's highest value, as the app shows it: a score from 0 to 100
- `--clear`: clear the filters and set nothing

Prints a count. Changes what the front window shows.

```sh
protos filter --measure aesthetics --at-least 80 --from-year 2020
```

### `protos ids`

```sh
protos ids [--selected]
```

The uuids of the photos the front window shows, in the grid's order, one a line; --selected, the selected ones.

- `--selected`: only the selection

Prints uuids. Reads only.

```sh
protos ids | head
```

### `protos select`

```sh
protos select UUID… | - | --all | --none
```

Select these photos in the front window, for the actions that act on the selection (rate, tag, add to album). "-" reads the uuids from standard input. They must be among the photos shown. One Photo keeps one photo selected, so there it takes one photo only.

- `--all`: every photo shown
- `--none`: nothing

Prints a count. Changes what is selected in the front window.

```sh
protos ids | head -20 | protos select -
```

### `protos show`

```sh
protos show UUID | ALBUM [--in-photos]
```

Show a photo in the front window, selected and scrolled to, or open an album by its name as clicking it in the sidebar does. --in-photos shows the photo in Apple Photos too.

- `--in-photos`: show the photo in Apple Photos too, as File ▸ Show in Apple Photos does

Prints what it showed. Changes what the front window shows.

```sh
protos show "Summer 2024"
```

## Find photos and read data

### `protos sql`

```sh
protos sql STATEMENT [--limit N] [--thumbs N] [--include-hidden]
```

Run one read-only SQL statement on the front window's library database, as Data Studio does, and print every row. A second statement, a PRAGMA or one that writes is refused. On a terminal, when the first column holds photo uuids, each row starts with a small color thumbnail of its photo.

- `--limit N, -n N`: stop after N rows
- `--thumbs N`: thumbnails N lines tall in front of the rows, when the first column holds photo uuids; 0 for none. Never in JSON, CSV or a file
- `--include-hidden`: read photos hidden in Apple Photos or in Protos too; refused while rows are locked

Prints rows. Reads only.

```sh
protos sql "SELECT uuid, aesthetics FROM photo ORDER BY aesthetics DESC LIMIT 5"
```

### `protos query`

```sh
protos query [--where SQL] [OPTIONS]
```

The photos that match, from the whole library (within the Global Filter): export's selection, osxphotos' query flags and sidebar rows, printed as rows or counted.

- `--where SQL`: Only photos where this SQLite condition on photo_view holds: "year = '2024' AND rating >= 4".
- `--album NAME`: In this Photos album: one at the top by its name, one in folders by its path, Folder/Album (albums lists the paths). Repeat with commas: "Trip,Family".
- `--keyword WORD`: With this keyword in Photos (commas for any of several).
- `--person NAME`: With this named person on it (commas for any of several).
- `--from-date YYYY-MM-DD`: Taken on or after this day.
- `--to-date YYYY-MM-DD`: Taken on or before this day.
- `--year YYYY`: Taken in this year.
- `--rating N`: Rated N stars or more in Protos.
- `--favorite`: Only favorites.
- `--only-photos`: Only photos, no videos.
- `--only-movies`: Only videos.
- `--uuid IDS`: Only these photos, by id, separated by commas.
- `--include-hidden`: Hidden photos too.
- `--limit N`: At most N photos, the earliest first (closest first with --like).
- `--like TEXT`: Closest in meaning to these words, closest first, as search by meaning finds them (Embed Photos indexes them).
- `--like-photo UUID`: Closest in look to this photo, closest first, by its stored image embedding.
- `--top N`: With --like or --like-photo: the N closest photos.
- `--within X`: With --like or --like-photo: only photos at least this close, from 0 to 1 (higher is closer; --field score shows it; it depends on the model).
- `--selected`: Only the photos selected in Protos's front window.
- `--row KEY`: Only photos in this sidebar row, by its key (`protos rows` lists them); commas for all of several.
- `--field NAMES`: The photo_view columns to print, by commas.
- `--count`: Print only how many photos match.
- `--newest-first`: The newest photos first.
- `--add-to-album NAME`: Also add the photos to this album of yours in Protos (it must exist; uuid among the fields).
- `--title TEXT`: Title contains TEXT, any case.
- `--description TEXT`: Description contains TEXT, any case.
- `--place TEXT`: Place, city or country contains TEXT, any case.
- `--label LABEL`: Has this scene label from Apple Photos (`protos labels`).
- `--name PATTERN`: Original file name matches; * for any run of characters: "IMG_12*".
- `--added-after YYYY-MM-DD`: Added to the library on or after this day, in UTC (a time may follow: "2024-03-01 18:30").
- `--added-before YYYY-MM-DD`: Added to the library before this day, in UTC.
- `--added-in-last SPAN`: Added in the last 12h, 7d, 2w, 3m or 1y.
- `--min-size SIZE`: The original is at least SIZE: 800k, 20MB, 1.5GB.
- `--max-size SIZE`: The original is at most SIZE.
- `--not-favorite`: Not favorites.
- `--hidden`: Only hidden photos.
- `--not-hidden`: No hidden photos (with --include-hidden).
- `--edited`: Edited in Photos.
- `--not-edited`: Never edited in Photos.
- `--incloud`: The original is only in iCloud, not on this Mac.
- `--missing`: The same as --incloud: no original on this Mac.
- `--has-raw`: A RAW+JPEG pair.
- `--burst`: Part of a burst.
- `--live`: Live Photos.
- `--not-live`: No Live Photos.
- `--portrait`: Portrait mode.
- `--panorama`: Panoramas.
- `--screenshot`: Screenshots.
- `--screen-recording`: Screen recordings.
- `--slow-mo`: Slow-motion videos.
- `--time-lapse`: Time-lapse videos.
- `--selfie`: Taken with the front camera.
- `--hdr`: HDR photos.
- `--location`: With a location.
- `--no-location`: With no location.
- `--no-title`: With no title.
- `--no-description`: With no description.
- `--no-place`: With no place name.
- `--no-keyword`: With no keyword.

Prints rows, or a number with --count. Reads only.

```sh
protos query --year 2024 --favorite --count
```

### `protos ascii`

```sh
protos ascii [UUID… | - | --selected] [--width N] [--colored]
```

Print photos as ASCII art: characters from light to dark, drawn from their previews, never the originals. With no photo named, the selected ones, else the first one shown. "-" reads the uuids from standard input. A photo the app does not show, such as one the Global Filter leaves out, is refused. For the photo itself in color, use protos pixelart.

- `--selected`: only the selection
- `--width N`: how many columns wide
- `--colored`: each character in its part of the photo's color
- `--list`: the uuids it would draw, one a line, and no pictures

Prints the pictures as text. Reads only.

```sh
protos ids | head -3 | protos ascii -
```

### `protos analytics`

```sh
protos analytics [PAGE [CARD]] [--person P | --camera C | --lens L] | explore CARD
```

The Analytics tab as data, over the whole library (within the Global Filter): with no page, the pages; with a page, its cards; with a card, the rows it shows. Person, Camera and Lens are about one subject: with no --person, --camera or --lens they list the choices. explore CARD gives a card's Explore rows. -o json on a page gives every card whole, as File ▸ Export ▸ Export Page Data… writes it.

- `--window`: over the photos the front window's Filter Bar shows, as the tab does
- `--person P`: the person the Person page is about: Photos uuid or name
- `--camera C`: the camera the Camera page is about, by model
- `--lens L`: the lens the Lens page is about, by model

Prints rows. Reads only.

```sh
protos analytics
```

### `protos info`

```sh
protos info [UUID… | - | --selected]
```

One photo in full: its file, dates, place, people, albums, keywords, labels, rating and Apple's scores. Several photos print one row each. With no photo named, the library: its photos, videos, hidden and trashed, the size of the originals and when it was last updated.

- `--selected`: the front window's selected photos

Prints a record, or rows for several photos. Reads only.

```sh
protos info --selected
```

### `protos dump`

```sh
protos dump [--limit N]
```

Every photo the library shows (within the Global Filter), one row each, with photo_view's columns: the names export --where and sql read (`protos help export sql-naming`).

- `--limit N, -n N`: stop after N photos

Prints rows. Reads only.

```sh
protos dump -o csv --to ~/Desktop/photos.csv
```

### `protos rows`

```sh
protos rows [--section S]
```

The Library sidebar's rows, with the key --row takes and the section each is in.

- `--section S`: Only the sections whose name contains S, any case.

Prints rows. Reads only.

```sh
protos rows --section quality
```

### `protos problems`

```sh
protos problems [KEY] [OPTIONS]
```

Data Quality's problems, with how many photos have each (within the Global Filter). With a problem's key, those photos, as query prints them, with query's options.

- `--where SQL`: Only photos where this SQLite condition on photo_view holds: "year = '2024' AND rating >= 4".
- `--album NAME`: In this Photos album: one at the top by its name, one in folders by its path, Folder/Album (albums lists the paths). Repeat with commas: "Trip,Family".
- `--keyword WORD`: With this keyword in Photos (commas for any of several).
- `--person NAME`: With this named person on it (commas for any of several).
- `--from-date YYYY-MM-DD`: Taken on or after this day.
- `--to-date YYYY-MM-DD`: Taken on or before this day.
- `--year YYYY`: Taken in this year.
- `--rating N`: Rated N stars or more in Protos.
- `--favorite`: Only favorites.
- `--only-photos`: Only photos, no videos.
- `--only-movies`: Only videos.
- `--uuid IDS`: Only these photos, by id, separated by commas.
- `--include-hidden`: Hidden photos too.
- `--limit N`: At most N photos, the earliest first (closest first with --like).
- `--like TEXT`: Closest in meaning to these words, closest first, as search by meaning finds them (Embed Photos indexes them).
- `--like-photo UUID`: Closest in look to this photo, closest first, by its stored image embedding.
- `--top N`: With --like or --like-photo: the N closest photos.
- `--within X`: With --like or --like-photo: only photos at least this close, from 0 to 1 (higher is closer; --field score shows it; it depends on the model).
- `--selected`: Only the photos selected in Protos's front window.
- `--field NAMES`: The photo_view columns to print, by commas.
- `--count`: Print only how many photos match.
- `--newest-first`: The newest photos first.
- `--add-to-album NAME`: Also add the photos to this album of yours in Protos (it must exist; uuid among the fields).
- `--title TEXT`: Title contains TEXT, any case.
- `--description TEXT`: Description contains TEXT, any case.
- `--place TEXT`: Place, city or country contains TEXT, any case.
- `--label LABEL`: Has this scene label from Apple Photos (`protos labels`).
- `--name PATTERN`: Original file name matches; * for any run of characters: "IMG_12*".
- `--added-after YYYY-MM-DD`: Added to the library on or after this day, in UTC (a time may follow: "2024-03-01 18:30").
- `--added-before YYYY-MM-DD`: Added to the library before this day, in UTC.
- `--added-in-last SPAN`: Added in the last 12h, 7d, 2w, 3m or 1y.
- `--min-size SIZE`: The original is at least SIZE: 800k, 20MB, 1.5GB.
- `--max-size SIZE`: The original is at most SIZE.
- `--not-favorite`: Not favorites.
- `--hidden`: Only hidden photos.
- `--not-hidden`: No hidden photos (with --include-hidden).
- `--edited`: Edited in Photos.
- `--not-edited`: Never edited in Photos.
- `--incloud`: The original is only in iCloud, not on this Mac.
- `--missing`: The same as --incloud: no original on this Mac.
- `--has-raw`: A RAW+JPEG pair.
- `--burst`: Part of a burst.
- `--live`: Live Photos.
- `--not-live`: No Live Photos.
- `--portrait`: Portrait mode.
- `--panorama`: Panoramas.
- `--screenshot`: Screenshots.
- `--screen-recording`: Screen recordings.
- `--slow-mo`: Slow-motion videos.
- `--time-lapse`: Time-lapse videos.
- `--selfie`: Taken with the front camera.
- `--hdr`: HDR photos.
- `--location`: With a location.
- `--no-location`: With no location.
- `--no-title`: With no title.
- `--no-description`: With no description.
- `--no-place`: With no place name.
- `--no-keyword`: With no keyword.

Prints rows. Reads only.

```sh
protos problems
```

### `protos fixes`

```sh
protos fixes [PROBLEM]
```

Data Quality's fixes, with how many each has left to review (within the Global Filter) at its default Confidence range, as their rows count them. With a fix's id, what it would change, surest first: photos, a face fix's faces, or Camera Clock's runs.

- `--whole-range`: A fix's photos at every confidence, not only inside its default Confidence range.
- `--limit N, -n N`: Stop after N photos.

Prints rows. Reads only.

```sh
protos fixes
```

### `protos answer`

```sh
protos answer ID (--approve | --decline) [--uuid IDS | --face IDS | --run IDS | --selected | --all] [--min-confidence P] [--dry-run] [--yes --expected N]
```

Approve or decline a fix's suggestions, as its page's Approve and Decline do: one undo step, kept with your other answers, at most 5,000 photos. A face fix answers faces and Camera Clock whole runs. Without a choice, everything the fix lists to review inside its default Confidence range. Protos asks in its own dialog first, naming the count, whoever sent it.

- `--approve`: Approve the suggestions: the fix writes them as its page does.
- `--decline`: Decline them: they don't come back.
- `--uuid IDS`: Only these photos, by id, separated by commas; each must be one the fix lists to review.
- `--face IDS`: A face fix: only these faces, by id, separated by commas; each must be one the fix lists to review.
- `--run IDS`: Camera Clock: only these runs, by id, separated by commas; each answers every photo of its run.
- `--selected`: Only the photos selected in the front window; each must be one the fix lists to review. The answer clears the window's selection, as Approve All does.
- `--all`: Everything the fix lists to review inside its default Confidence range: the default list.
- `--min-confidence P`: Only suggestions at least P percent sure, 0 to 100: 70 means 70 %.
- `--dry-run`: Answer nothing: print what would be answered.
- `--yes`: Go straight to Protos's dialog without printing the list first; it never skips the dialog. Needs --expected.
- `--expected N`: With --yes: answer only if N photos, faces or runs are to be answered, as the dry run counts, else nothing.

Prints a line (with --dry-run, rows). Changes what Protos stores.

```sh
protos answer camera.none --approve --dry-run
```

### `protos albums`

```sh
protos albums
```

Every album: Apple Photos' and your own in Protos, with how many of the library's photos each holds (within the Global Filter) and its folder.

Prints rows. Reads only.

```sh
protos albums -o csv
```

### `protos keywords`

```sh
protos keywords
```

Every keyword, with how many photos have it (within the Global Filter).

Prints rows. Reads only.

```sh
protos keywords | head
```

### `protos labels`

```sh
protos labels
```

The scene labels Apple Photos gave the photos (beach, dog, sunset), with how many photos have each (within the Global Filter).

Prints rows. Reads only.

```sh
protos labels -o json
```

### `protos persons`

```sh
protos persons
```

The named people, with how many photos and faces each, and which one is you.

Prints rows. Reads only.

```sh
protos persons -o json
```

### `protos people`

```sh
protos people
```

The named people, with how many photos and faces each, and which one is you.

Prints rows. Reads only.

```sh
protos people -o json
```

### `protos places`

```sh
protos places
```

Every place the photos were taken: countries, states, cities, areas and landmarks, with how many photos each (within the Global Filter).

Prints rows. Reads only.

```sh
protos places -o csv
```

## Change your Photos library

### `protos edit`

```sh
protos edit [--where SQL] [SELECTOR] SETTERS
```

Stage changes to the chosen photos for Apple Photos: title, description, keywords, favorite, location and date, as the menus stage them. Nothing reaches Photos until `protos write`.

- `--where SQL`: Only photos where this SQLite condition on photo_view holds: "year = '2024' AND rating >= 4".
- `--album NAME`: In this Photos album: one at the top by its name, one in folders by its path, Folder/Album (albums lists the paths). Repeat with commas: "Trip,Family".
- `--keyword WORD`: With this keyword in Photos (commas for any of several).
- `--person NAME`: With this named person on it (commas for any of several).
- `--from-date YYYY-MM-DD`: Taken on or after this day.
- `--to-date YYYY-MM-DD`: Taken on or before this day.
- `--year YYYY`: Taken in this year.
- `--rating N`: Rated N stars or more in Protos.
- `--favorite`: Only favorites.
- `--only-photos`: Only photos, no videos.
- `--only-movies`: Only videos.
- `--uuid IDS`: Only these photos, by id, separated by commas.
- `--include-hidden`: Hidden photos too.
- `--limit N`: At most N photos, the earliest first (closest first with --like).
- `--like TEXT`: Closest in meaning to these words, closest first, as search by meaning finds them (Embed Photos indexes them).
- `--like-photo UUID`: Closest in look to this photo, closest first, by its stored image embedding.
- `--top N`: With --like or --like-photo: the N closest photos.
- `--within X`: With --like or --like-photo: only photos at least this close, from 0 to 1 (higher is closer; --field score shows it; it depends on the model).
- `--selected`: Only the photos selected in Protos's front window.
- `--set-title TEXT`: Give each photo this title; "" clears it.
- `--set-description TEXT`: Give each photo this description; "" clears it.
- `--add-keyword WORDS`: Add these keywords, separated by commas.
- `--remove-keyword WORDS`: Remove these keywords, separated by commas.
- `--set-favorite`: Make each photo a favorite.
- `--clear-favorite`: Make each photo not a favorite.
- `--set-location LAT,LON`: Put each photo at this point, as Assign Location on Map does.
- `--set-date DATE`: Give each photo this date: YYYY-MM-DD, or "YYYY-MM-DD HH:MM", as Assign Date does.
- `--shift-date SPAN`: Move each photo's date by a signed span: +2h, -30m, +1d, +2w, -1y in calendar units, seconds kept; a photo with no time keeps its date.
- `--add-to-album NAME`: Also add the photos to this album of yours in Protos (it must exist).
- `--dry-run`: Stage nothing: print each change and how many photos it would touch.
- `--row KEY`: Only photos in this sidebar row (`protos rows` lists the keys); commas for all of several.
- `--all`: Every photo the library shows; edit refuses to run with no selector otherwise.

Prints a line saying how many photos the changes were staged for. Changes what Protos stores: it stages changes that only `protos write` sends to Apple Photos.

```sh
protos edit --year 2019 --album Trip --add-keyword Norway
```

### `protos changes`

```sh
protos changes [--by-state | --state STATE [--kind KIND] [--count]]
```

Every change waiting in Changes to Write, as Write Changes' review lists it; or each kind by state, or one state's changes, collected in albums in Apple Photos included.

- `--by-state`: Each kind's changes by state: waiting, collecting, in_album, written, failed, dismissed, excluded.
- `--state STATE`: One state's changes: waiting, collecting, in-album, written, failed, dismissed or excluded.
- `--kind KIND`: With --state: one kind only.
- `--count`: With --state: print only how many.

Prints rows. Reads only.

```sh
protos changes -o csv
```

### `protos write`

```sh
protos write [--only KINDS] [--include-sensitive] [--to-album | --from-album ALBUM] [--dry-run] [--yes --expected N]
```

Write the staged changes to Apple Photos, as Write Changes does: only to the System Photo Library, with Photos' own prompts for hiding and deleting, which go only when --only names hidden or delete. Protos asks in its own dialog first, naming the count and the library, whoever sent it.

- `--only KINDS`: Only these kinds, by commas: title, caption, keyword, favorite, hidden, delete, date, location, rotate, rating, album_add… New albums and folders come with the changes that go in them and can't be named alone
- `--include-sensitive`: Put sensitive photos and identity documents in their albums too; left out, they wait.
- `--dry-run`: Write nothing: print each kind with how many changes would be written.
- `--yes`: Go straight to Protos's dialog without printing the plan first; it never skips the dialog. Needs --expected.
- `--expected N`: With --yes: write only if N changes are to be written (write --dry-run counts them), else nothing.
- `--to-album`: Collect the rotations, hides and deletes --only names in albums in the Protos folder in Apple Photos instead of changing the photos.
- `--from-album ALBUM`: Write what one of those albums holds to Apple Photos, and take the photos out of it: "Photos to Rotate Left", "Photos to Hide"…

Prints a line; the run goes on in Background Tasks. Changes the Apple Photos library: it writes the staged changes there, once Protos has asked in its own dialog.

```sh
protos write --dry-run
```

### `protos import`

```sh
protos import PATH… [OPTIONS]
```

Import photos and videos into Apple Photos: files, or folders and everything under them. An image and a movie of the same name go in as a Live Photo, RAW and JPEG as one photo. Protos asks in its own dialog first, naming the count and the library, whoever sent it.

- `--album NAME`: Also put the photos in this Photos album; it is made when Photos has none of that name.
- `--title-from stem|sidecar`: Give each photo a title: its file name without the extension, or the title (and description) in the sidecar beside it.
- `--keyword WORDS`: Give every photo these keywords, separated by commas.
- `--keywords-from sidecar|folder`: Also the keywords in the sidecar, or the name of the folder the file is in; both with sidecar,folder.
- `--skip-dups`: Leave out files already in Photos, which import does unless told otherwise: a photo of exactly the same size with the same name, or of the same size and kind of file taken within a second of it (for a RAW or TIFF, only one with the same name, size and camera date, or the same bytes, which alone count for one changed since an earlier import; a file that can't be compared goes in, and its note names the photo it may be a copy of), or a file imported before.
- `--import-dups`: Import files Photos already has too, as new photos.
- `--resume`: Leave out the files an earlier import already brought in, to go on where a stopped one ended.
- `--dry-run`: Import nothing: print each file with what would happen to it.
- `--report FILE`: Write every file's result to FILE, .csv or .json, outside the folders being imported.
- `--yes`: Go straight to Protos's dialog without printing the plan first; it never skips the dialog. Needs --expected.
- `--expected N`: With --yes: import only if N photos are to be imported (import --dry-run counts them), else nothing.

Prints a line; the run goes on in Background Tasks (with --dry-run, rows). Adds files to the Apple Photos library, once Protos has asked in its own dialog.

```sh
protos import ~/Pictures/Scans --dry-run
```

## Export and move data

### `protos export`

```sh
protos export DIR [--where SQL] [OPTIONS]
```

Export the photos themselves into DIR, as they look now (edits included) as Apple Photos does, or the originals with --original, with the folder's export record, so running it again writes only what is new or changed. With --to FILE and no folder, the data export: the front window's photos' values as JSON or CSV.

- `--selected`: Only the photos selected in Protos's front window (photo export: stored as their ids; data export: the selection).
- `--fields IDS`: Data export: field ids, by commas; uuid is always in
- `--all`: Data export: every photo in view
- `--view run.ID`: Data export: an AI Studio run's scored photos instead of the window's view
- `--where SQL`: Only photos where this SQLite condition on photo_view holds: "year = '2024' AND rating >= 4".
- `--album NAME`: In this Photos album: one at the top by its name, one in folders by its path, Folder/Album (albums lists the paths). Repeat with commas: "Trip,Family".
- `--keyword WORD`: With this keyword in Photos (commas for any of several).
- `--person NAME`: With this named person on it (commas for any of several).
- `--from-date YYYY-MM-DD`: Taken on or after this day.
- `--to-date YYYY-MM-DD`: Taken on or before this day.
- `--year YYYY`: Taken in this year.
- `--rating N`: Rated N stars or more in Protos.
- `--favorite`: Only favorites.
- `--only-photos`: Only photos, no videos.
- `--only-movies`: Only videos.
- `--uuid IDS`: Only these photos, by id, separated by commas.
- `--row KEY`: In this sidebar row, by key (`protos rows` lists them; commas for all of several). Stored as the key, so a repeat reads the row as it is then.
- `--include-hidden`: Hidden photos too.
- `--limit N`: At most N photos, the earliest first (closest first with --like).
- `--like TEXT`: Closest in meaning to these words, closest first, as search by meaning finds them (Embed Photos indexes them).
- `--like-photo UUID`: Closest in look to this photo, closest first, by its stored image embedding.
- `--top N`: With --like or --like-photo: the N closest photos.
- `--within X`: With --like or --like-photo: only photos at least this close, from 0 to 1 (higher is closer; --field score shows it; it depends on the model).
- `--original`: The unmodified original, byte for byte, as File ▸ Export ▸ Export Unmodified Originals… gives it.
- `--unmodified`: The same as --original.
- `--format jpeg|tiff|png`: The rendered photo's file type.
- `--size small|medium|large|full|PIXELS`: The rendered photo's size; PIXELS is its longer side.
- `--quality low|medium|high|maximum`: A rendered JPEG's quality.
- `--video sd|720p|1080p|4k`: A video's rendered size.
- `--current`: The default, the photo as it looks now: accepted for scripts written before it was.
- `--edited`: For osxphotos' scripts: the original, and an edited photo's edited version beside it as NAME_edited.EXT.
- `--skip-live`: Leave out a Live Photo's video.
- `--skip-raw`: Leave out the RAW of a RAW+JPEG pair.
- `--skip-burst-frames`: Only the chosen photos, without the other photos of their bursts.
- `--on-conflict replace-own|keep-both|skip`: When a changed photo's earlier file is there: replace-own moves a file this export wrote, unchanged since, to the Trash and writes the new one in its place, keeping any other file and numbering the new one; keep-both never replaces; skip leaves what is there and says so. Files Protos didn't write are never replaced.
- `--folders LAYOUT`: Subfolders by date: none, yyyy, yyyy/mm, yyyy/mm/dd, yyyy/yyyy-mm, yyyy-mm, place.
- `--export-by-date`: The same as --folders yyyy/mm/dd.
- `--directory-sql SQL`: A SQLite expression on photo_view giving each photo's folder; "/" makes subfolders: "year || '/' || month".
- `--filename-sql SQL`: A SQLite expression on photo_view giving each file's name, without its extension: "date || ' ' || original_stem".
- `--sidecar xmp|json|none`: A sidecar beside each photo: XMP with title, description, keywords, people and rating, or JSON with every value Protos holds.
- `--keyword-sql SQL`: Keywords to add, from a SQLite expression on photo_view; a list separated by commas: "labels".
- `--keyword-template SQL`: The same as --keyword-sql, for scripts written for osxphotos.
- `--person-keyword`: Add each named person as a keyword.
- `--album-keyword`: Add each Photos album it is in as a keyword.
- `--embed-metadata`: Also write the metadata into the exported copies: exiftool, when installed, for every kind, dates and places included; without it, ImageIO writes the words into JPEG, HEIC, TIFF and PNG. The originals in Photos are never touched.
- `--exiftool`: The same as --embed-metadata, for scripts written for osxphotos.
- `--touch-file`: Set each file's dates to when the photo was taken.
- `--add-sidecars`: Write the sidecars that photos exported before lack, as --sidecar asks, without exporting them again.
- `--update`: Accepted for scripts written for osxphotos: with an export record, every run already exports only what is new or changed.
- `--skip-existing`: The same as --update, for scripts written for osxphotos.
- `--dry-run`: Write nothing: print the counts, the size and the first folders and names it would make, and what --relayout or --prune would move or remove.
- `--first N`: How many paths --dry-run prints.
- `--show`: Print the folder's export record: its stored settings, what it holds, its last run's summary and what is pending; export nothing.
- `--runs`: With --show: list every saved run, newest first.
- `--summary FILE`: Also write the end summary to FILE (with --no-record, the only place it is saved).
- `--update-settings`: Store the options given in place of their stored values; the stored options not given stay.
- `--ignore-stored`: Use the options given once, leaving the export record as it is (and unread).
- `--no-record`: Keep no export record: a one-off export.
- `--relayout`: When the folder or name SQL changed, move the files already exported to the new layout instead of exporting them again.
- `--prune`: Remove the files this export record wrote for photos no longer chosen or no longer in the library. A hidden photo's files stay. Never other files.
- `--force-library`: Export into a folder whose record is from another library.
- `--report FILE`: Write a report of every photo, exported, unchanged or skipped and why: .csv or .json.
- `--retry N`: Try an iCloud download this many times more before skipping it.
- `--download-missing`: Download from iCloud what is not on this Mac. Always on; accepted for scripts written for osxphotos.

Prints files, and a summary. Writes files outside Protos; Apple Photos is never written.

```sh
protos export ~/Backup/Photos --folders yyyy/mm --report ~/Backup/export.csv
```

### `protos export-data`

```sh
protos export-data --to FILE --embeddings MODEL[,MODEL…] [--format npy|jsonl|csv] [selection…]
```

Stored embeddings of the chosen photos (by default every photo the library shows; the selection options are export's), as File ▸ Export ▸ Export Protos Data… writes them: NumPy arrays (one float32 [photos, dimension] array a model, FILE.uuids.txt in row order and FILE.json saying what each holds), JSON lines or CSV.

- `--to FILE`: where to write; with npy, the arrays, FILE.uuids.txt and FILE.json go beside it
- `--embeddings MODEL[,MODEL…]`: models by name or id, as Export Protos Data's Embeddings lists them; sceneprint is Apple's Scene Print
- `--format npy|jsonl|csv`: the file's form
- `--selected`: Only the photos selected in Protos's front window.
- `--where SQL`: Only photos where this SQLite condition on photo_view holds: "year = '2024' AND rating >= 4".
- `--album NAME`: In this Photos album: one at the top by its name, one in folders by its path, Folder/Album (albums lists the paths). Repeat with commas: "Trip,Family".
- `--keyword WORD`: With this keyword in Photos (commas for any of several).
- `--person NAME`: With this named person on it (commas for any of several).
- `--from-date YYYY-MM-DD`: Taken on or after this day.
- `--to-date YYYY-MM-DD`: Taken on or before this day.
- `--year YYYY`: Taken in this year.
- `--rating N`: Rated N stars or more in Protos.
- `--favorite`: Only favorites.
- `--only-photos`: Only photos, no videos.
- `--only-movies`: Only videos.
- `--uuid IDS`: Only these photos, by id, separated by commas.
- `--include-hidden`: Hidden photos too.
- `--limit N`: At most N photos, the earliest first.

Prints a file. Writes files outside Protos; Apple Photos is never written.

```sh
protos export-data --embeddings sceneprint --to ~/Desktop/scenes.npy
```

### `protos compare`

```sh
protos compare [A] B [--only-a | --only-b | --changed | --same] [--fields F,…] [--limit N]
```

Compare two libraries' databases, read-only: how many photos each has, which are in only one, and which differ in title, caption, favorite, hidden, date, place, keywords, albums or people. A and B are library files (name.protos) or their library.db; with B alone, A is the front window's library. Photos match by their original file's hash, else by file name and date. While hidden photos are locked in Protos, photos hidden in either are left out.

- `--only-a`: the photos only A has
- `--only-b`: the photos only B has
- `--changed`: for each photo both have that differs, a row per field: the value in A and in B
- `--same`: the photos both have alike
- `--fields F,…`: the fields to compare: title, caption, favourite, hidden, created, location, keywords, albums, people
- `--limit N, -n N`: stop after N rows

Prints a record, or rows. Reads only.

```sh
protos compare ~/Pictures/Protos/Home.protos ~/Pictures/Protos/Laptop.protos
```

### `protos sync`

```sh
protos sync A.protos [--yes] [--replace] [--kinds K,…] [--when-used CHOICE]
```

Bring library A's Protos data into the front window's library, as File ▸ Import ▸ Protos Data or Database… does with A chosen. Without --yes it prints the plan: photos matched (and how), photos to match by hand, photos not in this library, the photos with data of each kind, and the named items (saved queries, panels, recipes, settings, keywords) it would bring. With --yes it imports, as the sheet's Import button does. A is another session (name.protos), its library.db, or a file of exported data.

- `--yes`: import, after Protos asks in its own dialog; without it nothing changes
- `--replace`: when both libraries have a value, use A's
- `--kinds K,…`: the kinds of photo data to bring: marks, tags, albums, results, measured
- `--when-used CHOICE`: when an item's name is already used here: keep-both, replace or skip

Prints a record. Changes what Protos stores: it stages changes that only `protos write` sends to Apple Photos.

```sh
protos sync ~/Pictures/Protos/Laptop.protos
```

## Work with AI Studio and Data Studio

### `protos queries`

```sh
protos queries
```

Data Studio's saved queries: each one's id, name and description, whether it is built in or your own, and whether you edited a built-in one.

Prints rows. Reads only.

```sh
protos queries
```

### `protos queries run`

```sh
protos queries run NAME|ID [--limit N] [--include-hidden]
```

Run a saved query on the front window's library, read-only, as `sql` runs a statement, and print every row. NAME may be the start of one name; when it fits several, the tool lists their ids.

- `--limit N, -n N`: stop after N rows
- `--include-hidden`: read photos hidden in Apple Photos or in Protos too; refused while rows are locked

Prints rows. Reads only.

```sh
protos queries run 12 -o csv
```

### `protos queries save`

```sh
protos queries save NAME --sql STATEMENT [--description TEXT]
```

Save a query under NAME, or change your own query of that name; a built-in query keeps its SQL, so save under another name.

- `--sql STATEMENT`: the query's SQL
- `--description TEXT`: what it answers

Prints a record. Changes what Protos stores.

```sh
protos queries save "Sharp ones" --sql "SELECT uuid FROM photo WHERE sharpness > 80"
```

### `protos tables`

```sh
protos tables
```

The tables you made in Data Studio: each one's name, rows, columns and the file it came from.

Prints rows. Reads only.

```sh
protos tables
```

### `protos tables import`

```sh
protos tables import FILE [--name NAME]
```

A .csv, .tsv or .txt file becomes a table of your own, ai_table_NAME, as File ▸ Import ▸ Table (.csv, .tsv, .txt)… makes it, with no sheet: the same separator, header and column types, matched to photos by the first column of photo ids or file names.

- `--name NAME`: the table's name after ai_table_

Prints a record. Changes what Protos stores.

```sh
protos tables import ~/Desktop/birds.csv
```

### `protos tables drop`

```sh
protos tables drop NAME --yes
```

Delete a table you made, as Edit ▸ Delete Table… does. NAME is its name with or without ai_table_; without --yes nothing is deleted.

- `--yes`: delete it; without it the tool asks for it

Prints nothing. Changes what Protos stores.

```sh
protos tables drop birds --yes
```

### `protos jobs`

```sh
protos jobs
```

The Background Tasks queue: AI runs and their state.

Prints rows. Reads only.

```sh
protos jobs
```

### `protos jobs show`

```sh
protos jobs show ID
```

One run: its state, progress, rate and time left.

Prints a record. Reads only.

```sh
protos jobs show 42
```

### `protos jobs start`

```sh
protos jobs start RECIPE [--model MODEL] [--person UUID | --selected] [--now]
```

Open the Run dialog for a recipe (its key, from "recipes") in the front window, as Run Recipe… does. --now adds the run to the queue once the dialog has counted its photos, as clicking Run does.

- `--model MODEL`: the model to run it on
- `--person UUID`: a face recipe on this person's faces only, as their Person page's Run does
- `--selected`: on the front window's selected photos ("select" picks them)
- `--now`: add it to the queue without waiting for a click

Prints the run's id, with --now. Changes what Protos stores.

```sh
protos jobs start default.funny --now
```

### `protos jobs pause`

```sh
protos jobs pause ID
```

Pause a run.

Prints nothing. Changes what Protos stores.

```sh
protos jobs pause 42
```

### `protos jobs resume`

```sh
protos jobs resume ID
```

Resume a paused run.

Prints nothing. Changes what Protos stores.

```sh
protos jobs resume 42
```

### `protos jobs cancel`

```sh
protos jobs cancel ID
```

Cancel a run; the answers it has written stay.

Prints nothing. Changes what Protos stores.

```sh
protos jobs cancel 42
```

### `protos jobs watch`

```sh
protos jobs watch ID
```

Print a run's progress as it changes, until it ends. The exit status is 0 when it is done, 1 when it failed or was canceled.

Prints progress lines. Reads only.

```sh
protos jobs watch "$id"
```

### `protos enrich`

```sh
protos enrich ENRICHMENT [--all]
```

Run an enrichment (an id from "choices image.enrich", or meaning_index: Embed Photos) on the selected photos, as Image ▸ Enrich… then Run does.

- `--all`: Every photo, as Enrich All Photos does with nothing selected.

Prints progress, then a summary. Changes what Protos stores.

```sh
protos enrich fingerprints
```

### `protos enrich status`

```sh
protos enrich status ENRICHMENT
```

Where an enrichment the tool started stands, as one JSON object the tool's live view reads.

Prints a record. Reads only.

```sh
protos enrich status meaning_index -o json
```

### `protos recipes`

```sh
protos recipes
```

What a run can run: every recipe and built-in model, by key.

Prints rows. Reads only.

```sh
protos recipes
```

### `protos models`

```sh
protos models
```

Every model AI Studio offers: its id, name, kind, whether it is downloaded and its size.

Prints rows. Reads only.

```sh
protos models
```

### `protos models download`

```sh
protos models download ID
```

Download a model into the models folder, as its Download button does, and follow it to the end; a model on its way is followed, a ready one is left alone.

Prints progress, then a summary. Changes what Protos stores.

```sh
protos models download siglip2-base-256-coreml
```

### `protos models status`

```sh
protos models status ID
```

Where a model's download stands, as one JSON object the tool's live view reads.

Prints a record. Reads only.

```sh
protos models status siglip2-base-256-coreml -o json
```

### `protos models remove`

```sh
protos models remove ID --yes
```

Remove a downloaded model from the models folder; download it again to get it back. --yes is required.

- `--yes`: remove it; without, nothing happens

Prints a line. Changes what Protos stores.

```sh
protos models remove siglip2-base-256-coreml --yes
```

### `protos models runtime install`

```sh
protos models runtime install ID
```

Check a downloaded model on this Mac, as the app does by itself after a download, and follow the check to the end; a check on its way is followed, a model that passed is left alone.

Prints progress, then a summary. Changes what Protos stores.

```sh
protos models runtime install qwen3-vl-4b-4bit
```

### `protos models runtime status`

```sh
protos models runtime status ID
```

Where a model's runtime install stands, as one JSON object the tool's live view reads.

Prints a record. Reads only.

```sh
protos models runtime status qwen3-vl-4b-4bit -o json
```

### `protos ai-albums`

```sh
protos ai-albums
```

The AI Albums: id, name, photos, the album each learns from, and whether it is training.

Prints rows. Reads only.

```sh
protos ai-albums -o json
```

### `protos ai-albums train`

```sh
protos ai-albums train NAME|ID
```

Train an AI Album again on its answers, as File ▸ Train AI Album Again does; Background Tasks shows the run. Reviewing an AI Album stays in the app: you answer it by looking at photos.

Prints a line. Changes what Protos stores.

```sh
protos ai-albums train "Sunsets"
```

## Settings

### `protos settings`

```sh
protos settings
```

Every saved setting, by key. A setting never changed is not listed.

Prints rows. Reads only.

```sh
protos settings
```

### `protos settings get`

```sh
protos settings get KEY
```

A setting's value in force: an environment override until the app quits, else the saved one.

Prints a value. Reads only.

```sh
protos settings get jobs.concurrency
```

### `protos settings set`

```sh
protos settings set KEY VALUE
```

Save a setting, as Settings does. VALUE is read as JSON when it parses (3, true, ["a"]), else as text.

Prints nothing. Changes what Protos stores.

```sh
protos settings set jobs.concurrency 2
```

### `protos settings reset`

```sh
protos settings reset KEY
```

Back to the default: the key leaves settings.json.

Prints nothing. Changes what Protos stores.

```sh
protos settings reset jobs.concurrency
```

## Other commands

### `protos pixelart`

```sh
protos pixelart [UUID… | - | --selected] [--width N]
```

Print photos in the terminal in full color, from their previews, never the originals: chafa when it is on your PATH, else half blocks in 24-bit color, two pixels a character. The photos are chosen as for protos ascii.

- `--selected`: only the selection
- `--width N`: how many columns wide
- `--list`: the uuids it would draw, one a line, and no pictures
- `--preview`: each photo's uuid, width, rows and preview, as a base64 JPEG, for a renderer of your own

Prints the pictures as text. Reads only.

```sh
protos pixelart --selected
```

### `protos file update-status`

```sh
protos file update-status
```

Where the Update from Apple Photos the tool started stands, as one JSON object the tool's live view reads; `file update-from-photos` follows it to its end.

Prints a record. Reads only.

```sh
protos file update-status -o json
```

## The database

`protos sql` reads the library's snapshot: `photo` (one row per photo, Apple's quality scores as columns), `face`, `person`, `photo_person` (who is in each photo), `term` (search words), `photo_text` (text read off photos), `album` and `photo_album`, and the `ai_*` tables Protos writes. `protos sql "SELECT schema, name FROM pragma_table_list ORDER BY name"` lists them all and `protos sql "SELECT name, type FROM pragma_table_info('photo')"` one table's columns. `photo` holds trashed and hidden photos too: `trashed = 0 AND hidden = 0 AND visibility = 0 AND coalesce(thumb_scope, 0) <> 3` keeps to those the library shows.

## SQL functions for pictures

`protos sql` and Data Studio run SQLite with the app's own functions; these two give pictures:

- `thumbnail(uuid)`: the uuid unchanged, under a name Data Studio's grid draws as the photo and an export writes as a JPEG.
- `image_base64(uuid, size [, format])`: the photo's picture as base64 text, NULL when there is none. size is '48' (a width), 'x48' (a height) or '48x48' (a box the picture fits in); the aspect is kept and a picture is never made larger. format is 'jpeg' (the default), 'png' or 'uri' (a data:image/jpeg;base64,… string). Data Studio's grid draws the result as the picture. Example: `SELECT image_base64(p.uuid, '48x48') AS Thumbnail, p.uuid, p.filename FROM photo p LIMIT 20`

## Coded columns

Apple's coded columns (face.pose, face.glasses, face.eyes_state, person.type, photo.hdr_type and others) hold numbers. The temp table `value_code` (table_name, column_name, code, label, certainty) gives their words: `LEFT JOIN value_code v ON v.table_name = 'face' AND v.column_name = 'pose' AND v.code = f.pose`, then `v.label`.

## Examples

```sh
# The 20 best photos of 2023 by aesthetics, as CSV
protos sql "SELECT uuid, filename, aesthetics FROM photo WHERE year = 2023 AND trashed = 0 AND hidden = 0 AND visibility = 0 AND coalesce(thumb_scope, 0) <> 3 ORDER BY aesthetics DESC LIMIT 20" -o csv

# Show them in the app, select them and rate them four stars
protos filter --measure aesthetics --at-least 90 --from-year 2023 --to-year 2023
protos ids | head -20 | protos select -
protos image rating 4

# Run a recipe on its photos and follow it to the end
id=$(protos jobs start default.funny --now)
protos jobs watch "$id"
```

**Context for an AI assistant**: [brief-cli.md](brief-cli.md)
