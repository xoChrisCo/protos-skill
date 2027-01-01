# Command-Line Tool

> Run Protos from Terminal or a script with the protos command-line tool.

Applies to Protos 1.0.

`protos` is Protos's command-line tool. It runs the app's commands from Terminal or from a script, for example to find and select photos, run read-only SQL, export photos, write changes to Apple Photos or start recipe runs. It works on the front library window of the running app, and starts Protos if it is not running. It never changes your Apple Photos library unless you run `protos write` or `protos import`, and both ask first.

This page shows one example for each group of commands. Every command, with all its options, is on [Command-Line Commands](reference-cli.md).

## Get started

### Install the tool

The tool is a free download of its own. It works with Protos from the Mac App Store and talks to the app through Apple Events.

Install the tool with [Homebrew](https://brew.sh), which puts it on your PATH:

```sh
brew install xochrisco/protos/protos
```

Then run `protos --help` for the list of commands, or `man protos` for the manual.

### Before you run a command

The tool works through Protos: the app reads your Photos library and runs each command. Protos must be on your Mac and must have opened a library once. Until it has opened one, only `protos help`, `protos version` and `protos about` work.

Until Protos is unlocked, each command starts with a short notice on standard error: commands work on the free version's sample of 1,000 photos, and **Protos ▸ Unlock Protos…** unlocks the whole library. It never reaches standard output, so pipes and `-o json` stay clean, and `-q` hides it.

The first command makes macOS ask whether your terminal may control Protos, and the tool says so on standard error while it waits. Allow it. To change the answer later, open **System Settings ▸ Privacy & Security ▸ Automation**.

### When a command stops for setup

When a command lacks something, such as a model or stored results, it stops and prints the cause, `Run:` with the exact commands, and `Or in Protos:` with the place in the app:

```text
✗ protos: Outfits is not ready to run: Download SigLIP 2 Base first.
  Run:           1. protos models download <model id>
                 2. protos jobs start default.outfits --now
  Or in Protos:  AI Studio ▸ Recipes ▸ Outfits ▸ Run
```

Run the commands it gives, then run your command again. Only the app can make the first AI Album, choose a models folder and add an enrichment's key; for the last two, the block names the place in Protos.

### Limits with Protos from the Mac App Store

These stop with exit code 69:

- `--library`: macOS lets that copy open only libraries you choose in its window. Choose **File ▸ Open Apple Photos Library…**, then run the command without `--library`.
- `import`: import in Apple Photos with **File ▸ Import…** instead.
- `export --prune`: run it without `--prune`, and the old files stay where they are.

`export` into a folder you have never chosen in the app stops with exit code 78. Export a photo there once from the app, with **Remember Settings in the Folder** off under **Advanced Options**, then run the command again.

### Write a command

Every command starts with `protos`, then the command's words, then its options:

- `protos count`, `protos sql "SELECT …"`, `protos jobs start RECIPE`: the tool's own commands.
- `protos MENU ACTION [VALUE]`: a menu item, named by its action's words, such as `protos view zoom-in` or `protos image rating 4`. Standard items, such as **Undo**, **Paste** and **Select All**, have no command. The words don't always match the menu: **Go ▸ Next Photo** is `protos image next-photo`. It does what choosing the menu item does. See [Menu Actions on the Command Line](reference-cli-menu-actions.md).

`protos help COMMAND` explains one command, and `protos help COMMAND TOPIC` one of its topics, such as `protos help sql tables`.

Without `--library PATH`, a command uses the front window's library. `protos libraries` lists the libraries Protos knows and which are open.

## Work with the front window

`protos status` describes the app and the front window, `protos count` gives the number of photos the window shows, and `protos ids` prints their IDs. Menu actions such as rating work on the selected photos, so you filter, then select:

```sh
protos filter --measure aesthetics --at-least 80 --from-year 2020
protos ids | head -20 | protos select -
protos image rating 4
```

A lone `-` reads photo IDs from standard input, so you can chain commands with pipes.

A menu action runs only when its menu item is available in the front window. When it is not, the tool gives the reason the menu item gives. `protos actions --enabled` lists what you can use now.

## Find photos and read data

### Find photos

`protos query` prints the photos that match. `export` and `edit` take most of the same selectors, so you can try a selection before you use it:

```sh
protos query --keyword beach --from-date 2024-06-01 --to-date 2024-06-30 --count
```

`--like "TEXT"` finds photos by what they show, as search by meaning does in the app, and `--like-photo UUID` finds photos that look like one photo. The photos must be embedded first; the tool says how if they are not.

`protos info`, `albums`, `keywords`, `persons`, `places` and `labels` describe and list the library. `protos rows` and `protos problems` reach the sidebar's rows and Data Quality. These listings and `query` count the whole library, within the Global Filter, whatever the front window shows.

### Run SQL and read Analytics

`protos sql` runs one read-only statement on the library's database, as Data Studio does. The tables are listed in [Database Schema](reference-schema.md).

```sh
protos sql "SELECT uuid, aesthetics FROM photo ORDER BY aesthetics DESC LIMIT 5" -o csv
```

`protos analytics PAGE CARD` prints the rows an Analytics card shows, for the whole library, or for what the Filter Bar shows with `--window`. `protos ascii` draws the selected photos in the terminal as ASCII art (`--colored` tints it), and `protos pixelart` draws them in full color. On a terminal, `protos sql` puts a small color thumbnail before each row whose first column is a photo's uuid.

## Change your Apple Photos library

Most commands only read, or change what Protos stores. Only `protos write` and `protos import` change the Apple Photos library, and Protos asks in its own window before either one does anything, whoever sent the command.

### Change photos and write them to Apple Photos

`protos edit` makes changes for the chosen photos that wait to be written, as the menus do. `protos write` sends them:

```sh
protos edit --keyword beach --year 2024 --add-keyword summer
protos write --dry-run
protos write
```

`--dry-run` prints each kind of change with how many it would write. Hides and deletions are written only when `protos write --only` names them, or when `--from-album` names the album that collects them. While [Locked Rows](privacy.md#locked-rows) keeps hidden photos locked, `protos write` leaves out every change to them, hiding included; write those in the app. In a script, pass `--yes` with `--expected N`, where `N` is the sum of the `to_write` column that `--dry-run` prints; Protos still asks once in its window, so someone must be at the Mac. See [Write Changes to Apple Photos](write-back.md).

### Import into Apple Photos

`protos import PATH…` imports files, or folders and everything under them, into Apple Photos. It skips files that Apple Photos already has, and asks in Protos's window first:

```sh
protos import ~/Desktop/Trip --album "Trip" --dry-run
```

## Export and move data

### Export photos

`protos export DIR` writes the photos into a folder, as they look now, edits included, the way **File ▸ Export ▸ Export Photos…** does. Add `--original` for the unmodified originals. Run it again, and it writes only what is new or changed:

```sh
protos export ~/Export --year 2024 --dry-run
```

See [Export Photos](export.md) for the same function in the app.

### Compare and sync two libraries

`protos compare [A] B` compares the databases of two libraries and changes nothing. `protos sync A.protos` brings library A's Protos data into the front window's library; it prints the plan until you add `--yes`. Protos then asks in its own window, and stops if nobody answers within 5 minutes. It changes what Protos stores, not Apple Photos:

```sh
protos sync ~/Pictures/Protos/Laptop.protos
```

## Work with AI Studio and Data Studio

| Command | What it does |
|---|---|
| `protos recipes`, `models`, `ai-albums`, `jobs` | List what AI Studio has. |
| `protos jobs start RECIPE --now` | Queues a recipe run. Without `--now`, it opens the Run dialog. |
| `protos models download ID` | Downloads a model. |
| `protos queries run NAME` | Runs a saved query from Data Studio. |
| `protos tables import FILE` | Makes a table from a file. With Protos from the Mac App Store, the file must be in your Pictures folder. |

## Use protos in scripts

### Choose the output format

Output is a table by default. Add `-o json` or `-o csv` for another format, and `--to PATH` to write a file. Data goes to standard output, and notices, progress and errors to standard error, so pipes get clean data. `-q` keeps only errors and the outcome.

### Read the exit code

The tool ends with one of these codes, so a script can check what happened:

| Code | Meaning |
|---|---|
| 0 | The command worked. |
| 1 | The command failed. The message says why and what to do. |
| 2 | The tool did not understand the command or its options. |
| 3 | `protos edit` has sent a change that is still being saved. Don't run it again; `protos changes` lists the change once it is saved. |
| 69 | The tool could not reach the app, or this copy of the app can't do what you asked. |
| 77 | A macOS permission is missing, or the app waits for an answer on screen. |
| 78 | Something must be set up first; the message gives the commands and the place in the app. |
| 130 | You stopped it with Control-C. |

### Have an AI assistant write commands

`protos --llm` prints a brief to paste into an AI chat: the goal, the rules, every command and examples. Add `--with-samples` to include values from your library, such as its years; names, places, captions, file names and IDs are never included. Read a script before you run it.

AppleScript can run the same commands; see [Scripting and Automation](automation.md).

## In the app

Almost every menu item of Protos is also a command (`protos MENU ACTION`). Each of the tool's own commands, and where to do the same in the app:

| Command | In the app |
|---|---|
| `protos status` | The front window: its title, tab and photo count |
| `protos actions` | The menu bar |
| `protos choices` | A menu item's submenu |
| `protos count` | The photo count in the front window |
| `protos ascii` | Only on the command line: it draws photos in a terminal; the app shows them itself. |
| `protos pixelart` | Only on the command line: it draws photos in a terminal; the app shows them itself. |
| `protos filter` | Filter ▸ Filter Builder… |
| `protos ids` | Only on the command line: photo ids are for scripts; the app shows the photos themselves. |
| `protos select` | Clicking photos in the grid, and Edit ▸ Select All |
| `protos sql` | Go ▸ Data Studio |
| `protos queries` | Data Studio's sidebar, Queries |
| `protos queries run` | Query ▸ Run |
| `protos queries save` | File ▸ Save Query |
| `protos tables` | Query ▸ Show Database |
| `protos tables import` | File ▸ Import ▸ Table (.csv, .tsv, .txt)… |
| `protos tables drop` | Edit ▸ Delete Table… |
| `protos compare` | Only on the command line: the app opens one library at a time; comparing two is the command line's. |
| `protos sync` | File ▸ Import ▸ Protos Data or Database… |
| `protos analytics` | Go ▸ Analytics |
| `protos export` | File ▸ Export ▸ Export Photos… |
| `protos export-data` | File ▸ Export ▸ Export Protos Data… |
| `protos import` | Only on the command line: in the app, photos go in through Apple Photos' own File ▸ Import. |
| `protos albums` | The sidebar's Albums and AI Albums |
| `protos keywords` | A photo's keywords in Info |
| `protos labels` | Search, which matches these labels |
| `protos persons` | The sidebar's People |
| `protos people` | The sidebar's People |
| `protos places` | The sidebar's Places |
| `protos dump` | Data Studio, and File ▸ Export ▸ Export… |
| `protos info` | View ▸ Show Info |
| `protos libraries` | File ▸ Open Recent |
| `protos query` | The Library sidebar and the Filter bar |
| `protos rows` | The Library sidebar |
| `protos problems` | The sidebar's Data Quality |
| `protos edit` | Info, Image ▸ Location and Image ▸ Adjust Date |
| `protos changes` | File ▸ Write Changes to Apple Photos… |
| `protos write` | File ▸ Write Changes to Apple Photos… |
| `protos fixes` | The sidebar's Data Quality |
| `protos answer` | A fix's Approve and Decline in Data Quality |
| `protos show` | File ▸ Show in All Photos |
| `protos about` | Protos ▸ About Protos |
| `protos version` | Protos ▸ About Protos |
| `protos docs` | Help ▸ Protos Help |
| `protos tutorial` | Only on the command line: it teaches the tool; the app's own start is Help ▸ Getting Started. |
| `protos recipes` | Go ▸ AI Studio |
| `protos jobs` | Window ▸ Background Tasks |
| `protos jobs show` | Window ▸ Background Tasks |
| `protos jobs start` | Run ▸ Run… |
| `protos enrich` | Image ▸ Enrich All Photos |
| `protos enrich status` | Window ▸ Background Tasks |
| `protos file update-status` | Window ▸ Background Tasks |
| `protos jobs pause` | Run ▸ Pause Task |
| `protos jobs resume` | Run ▸ Resume Paused Tasks |
| `protos jobs cancel` | Background Tasks: a run's Cancel button |
| `protos jobs watch` | Window ▸ Background Tasks |
| `protos models` | Go ▸ AI Studio |
| `protos models download` | AI Studio ▸ Models: a model's Download button |
| `protos models status` | Window ▸ Background Tasks |
| `protos models remove` | AI Studio ▸ Models: a model's Remove button |
| `protos models runtime install` | AI Studio ▸ Models: a model's Try Again button, after a check that failed or was canceled |
| `protos models runtime status` | Window ▸ Background Tasks |
| `protos ai-albums` | The Library sidebar, AI Albums |
| `protos ai-albums train` | File ▸ Train AI Album Again |
| `protos settings` | Protos ▸ Settings… |
| `protos settings get` | Protos ▸ Settings… |
| `protos settings set` | Protos ▸ Settings… |
| `protos settings reset` | Protos ▸ Settings… |
| `protos help` | Help ▸ Protos Help |

## Every command

Every command, with its options and examples, is on [Command-Line Commands](reference-cli.md). The menu items as commands are on [Menu Actions on the Command Line](reference-cli-menu-actions.md).

**Context for an AI assistant**: [brief-cli.md](brief-cli.md)
