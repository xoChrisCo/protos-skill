# Scripting and Automation

> Control Protos from AppleScript or a shell with the protos command-line tool, and copy context for an AI assistant that writes the scripts.

Applies to Protos 1.0.

Scripting repeats a task without clicking, such as exporting your sharpest photos of a year. You can script Protos with AppleScript or with the `protos` command-line tool. Both work on the front library window of the running app. Like the menus, they change only what Protos stores. Only two commands of the `protos` tool change your Apple Photos library, `protos write` and `protos import`, and each asks first; see [Command-Line Tool](cli.md).

Three pages list the commands. [Command-Line Tool](cli.md) is the guide to the `protos` tool. [Command-Line Commands](reference-cli.md) lists every command of the tool. [AppleScript Commands](reference-scripting.md) has the AppleScript dictionary.

## Control Protos with AppleScript

Protos has an AppleScript dictionary called the Protos Suite. To read it, open Script Editor, choose **File ▸ Open Dictionary…** and pick Protos. It has five commands:

| Command | What it does |
|---|---|
| `count photos` | Returns how many photos the front window shows. |
| `apply filter` | Clears the window's filters and applies the search, years or score range you give. Returns the new count. |
| `get setting` | Returns the value of a setting you have changed, by its key. A setting you never changed gives an error. |
| `export` | Writes the window's photos to a file, as **File ▸ Export ▸ Export Data…** does, without showing the export dialog. |
| `run command line` | Runs one command of the command-line tool and returns its output. |

To try it, count the beach photos of five years:

1. Open Script Editor and make a new script.
2. Paste the following script:

   ```applescript
   tell application "Protos"
   	apply filter search "beach" from year 2020 to year 2024
   	count photos
   end tell
   ```

3. Run it. Protos shows the filtered photos, and the script returns how many there are.

The first time, macOS asks whether the app that runs the script may control Protos. Allow it.

To take back `apply filter`, choose **Edit ▸ Undo**; it undoes the filter in one step. On a large library, `export` can take longer than AppleScript waits, so wrap it in a `with timeout` block. For the parameters of each command, see [AppleScript Commands](reference-scripting.md#applescript-commands).

## Control Protos from Terminal



The command-line tool is a program named `protos`, a free download of its own. To install it, run `brew install xochrisco/protos/protos`, which puts it on your PATH; see [Install the tool](cli.md#install-the-tool).

The tool starts Protos if it is not running, and waits up to two minutes for its window to load. To try it:

1. Open Terminal.
2. Run `protos count`. The tool prints how many photos the front window shows.
3. Run `protos filter --measure aesthetics --at-least 80 --from-year 2020`. The window shows only those photos.
4. Run `protos ids | head -20 | protos select -`. The first 20 of those photos are selected.

The tool can count, filter, read and select photos, run SQL that only reads, export, list and start recipe runs, and read and change settings. A script in Python or another language can run it too, and read its answers as JSON with `-o json`. `protos help` lists every command. For output formats, exit codes and every command and option, see [Command-Line Tool](cli.md).

## Let an AI assistant write the script

In Terminal, `protos help --llm` prints a brief of the tool for an AI assistant: its rules, exit codes and commands. Paste it into an AI chat, then describe what you want, such as "list the ten sharpest photos of 2023". The assistant can answer with a shell script that uses `protos`. Read the script before you run it.

**Help ▸ Copy Context for AI** copies what the assistant needs to know to write SQL for your library, which you run in Data Studio.

*Picture: Terminal showing the start of protos help --llm: a brief for an AI assistant with the tool's rules, exit codes and the list of its commands.*

The purple wand beside some text fields has its own **Copy Context for AI** in its **⋯** menu. It copies a prompt for that field, such as SQL in Data Studio or a filter, and **Paste Answer from AI** puts the reply into the field without running it. See [Data Studio](data-studio.md#write-sql-from-a-description).

## Related pages

- [Command-Line Tool](cli.md) explains the `protos` tool.
- [Command-Line Commands](reference-cli.md) lists every command of the tool.
- [AppleScript Commands](reference-scripting.md) lists every AppleScript command and option.
- [Menu Commands and Shortcuts](reference-commands.md) gives the name each command goes by in scripts and in the `protos actions` command.
- [Command Palette](command-palette.md) runs any command by name.
