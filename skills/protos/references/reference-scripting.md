# AppleScript Commands

> Every AppleScript command of Protos, with its parameters.

Applies to Protos 1.0.

This page lists Protos's AppleScript commands, the app's scripting dictionary. They work on the front library window of the running app. The command-line tool has its own pages: [Command-Line Commands](reference-cli.md) and [Menu Actions on the Command Line](reference-cli-menu-actions.md).

## AppleScript commands

### The count photos AppleScript command

The number of photos the front window shows: the ones its current filter lets through.

Returns (integer): How many photos the current filter shows.

### The apply filter AppleScript command

Clear the front window's filters and apply these instead, as one step Edit ▸ Undo takes back. Waits until the grid shows the new set, then returns its count.

Returns (integer): How many photos the new filter shows.

| Parameter | Type | Optional | Meaning |
|---|---|---|---|
| search | text | yes | Search text, as typed in the search field. |
| from year | integer | yes | The first year to show. |
| to year | integer | yes | The last year to show. |
| measure | text | yes | A measure's key, for example "aesthetics": the sidebar row to choose. Its tooltip names the key. |
| at least | real | yes | The measure's lowest value to show, on its own scale. Needs a measure. |
| at most | real | yes | The measure's highest value to show, on its own scale. Needs a measure. |

### The get setting AppleScript command

A setting's value as it is in force: an environment override until the app quits, else what Settings saved. A setting never changed has no saved value and gives an error.

Returns (any): The value: text, a number, a boolean, a list or a record.

### The export AppleScript command

Write the front window's photos to a file, as File ▸ Export… does but with no sheet: the same fields, header and order. Waits until the file is written; its progress shows in the window. A large library can take longer than AppleScript waits by default, so wrap it in a with timeout block. Changes nothing but the file.

Returns (any): The file written, or the list of uuids.

| Parameter | Type | Optional | Meaning |
|---|---|---|---|
| to | file | yes | The file to write. Needed for JSON and CSV; its extension .csv chooses CSV when no format is given. |
| format | export format | yes | JSON (the default), CSV, or uuids for the list alone. |
| fields | – | yes | The field ids to write, for example {"aesthetics", "iconic"}; uuid is always written. Left out: the view's default, as the sheet opens with. An export's fields list names every id. |
| scope | export scope | yes | Left out: the selected photos if there are any, else every photo in view. |
| view | text | yes | Left out: what the front window shows. Or an AI Studio run, "run.<id>": its scored photos, with the model's suggestion fields as the default. |

### The run command line AppleScript command

Run one command of the command-line tool, as typed after its name, and return what it prints. The tool in the app's Helpers folder sends this; "help" lists the commands. write, import and sync change your Photos library or Protos's data, and Protos asks in its own dialog before each one, whoever sent it; --yes never skips that.

Returns (text): A JSON object: status (the exit status), out (standard output) and err (standard error).

| Parameter | Type | Optional | Meaning |
|---|---|---|---|
| in directory | text | yes | Where relative paths (--to) resolve: the shell's working directory. |
