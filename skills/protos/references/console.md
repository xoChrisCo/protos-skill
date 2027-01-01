# Console

> Read the live log of what Protos does, filter it by level, source or text, and save it to a file.

Applies to Protos 1.0.

The Console is a live log of what Protos does: tasks started, finished and failed, opening a library and updating it from Apple Photos, model downloads, every Data Studio statement and more. It is a window of its own. For the tasks themselves, see [Background Tasks](background-tasks.md).

*Picture: The Console window: the app's log lines with their time, area and level, and a field to search them.*

## <a id="read-the-console"></a>Open the Console

Choose **Window ▸ Console** (⌥⌘9). When the status bar shows **n errors**, errors in the Console that you have not seen, click it to open the Console at its errors.

The table has the columns Type, Time, Source, Message and Changed By. Changed By marks lines that changed data. To expand a line, select it and press →; to collapse it, press ←. ⌘C copies the selected lines.

## Narrow the lines

The toolbar has these controls:

| Control | What it does |
|---|---|
| Level: **Errors**, **Warnings**, **Info** or **Debug** | Each level also shows the levels before it, so Debug shows everything. |
| **Source** | All Sources, Import, Photos, Tasks, Models, Worker, SQL, Scripting or App. |
| **Search Console** | Matches a message or a source. |
| **Pause** | Stops new lines from scrolling in. The log keeps recording, and **Resume** shows the lines that arrived. |

## See what to do about an error

Select one error, or a warning Protos has advice for. A strip under the lines says what to do, with a button such as **Try Again** or **Show in Models**. When there is no known fix, **Create Diagnostic Report…** opens a report for support. You can read it before you save or email it.

## Save or clear the log

**Export Log…** in the toolbar or the File menu (⇧⌘E) saves the shown lines as a text file, with your home folder written as ~. Unlike a diagnostic report, the file can hold names, file names and the queries you ran, so read it before you send it. **Clear** empties the Console window; the lines stay in the saved log.

## Choose the level the Console opens with

Protos always records every level. **Settings ▸ Advanced ▸ Console Level** sets which level the Console shows when the app opens. The default is Info. See [Settings](settings.md#advanced).

## Related pages

- [Background Tasks](background-tasks.md) lists the tasks the Console logs.
- [Keyboard Shortcuts](shortcuts.md) lists ⌥⌘9.
