# Updating from Apple Photos

> Bring new, removed and edited photos from Apple Photos into Protos with File ▸ Update from Apple Photos.

Applies to Protos 1.0.

Updating from Apple Photos reads your Photos library again and refreshes the metadata Protos imported from it. The command is **File ▸ Update from Apple Photos**. Run it after you add, delete or edit photos in Apple Photos.

Protos does not follow Apple Photos as you work. Until you update, new photos are missing in Protos, which shows the library as it was at the last import. If photos are still missing after an update, choose **File ▸ Library Info**. Its line **Shown in Protos** says how many photos show when the Global Filter or your choice of Personal or Shared Library leaves some out.

## Update when Protos tells you to

When it opens a library, Protos checks whether Apple Photos has changed since your last update. If it has, a notice appears at the top of the window: **Apple Photos Database Has Been Updated**. You can turn the notice off in **Settings ▸ General ▸ Notices**.

The notice says what changed, for example "10 photos added · 2 removed · 3 edited since 1 October at 12:00". It shows the date of the last update first, and the counts replace it after a few seconds.

- A photo moved to Recently Deleted counts as removed.
- A photo you edited in Apple Photos counts as edited.
- If only other details changed, the notice says "No photos added, removed or edited".

To run the update, click **Update** in the notice.

## Update from the File menu

Choose **File ▸ Update from Apple Photos**. The command has no keyboard shortcut.

A notice shows the step running now, such as "People and Faces · step 3 of 8 · 42 %". The update runs as a task, and Background Tasks (⌘9) shows the list of steps and the time left. When it finishes, the grid, the Analytics charts and the lists show the new state of your library.

An update replaces only the metadata that came from Apple Photos. Everything Protos computed and everything you did in Protos stays, including model results and the albums you made in Protos. There are three exceptions:

- An album you added to Apple Photos and then deleted there goes from Protos too, unless a change to it still waits to be written.
- While [**Also write Assign Tags as keywords**](write-back-reference.md#assign-tags-as-keywords) is on, a tag that Protos wrote as a keyword goes when you have taken the keyword away in Apple Photos.
- When Apple Photos has found a face anew or dropped it, Protos matches your answers about that face again. A notice says if a name you gave is set aside until the face is found.

An update changes nothing in your Photos library. Protos changes the library only when you write changes back with **File ▸ Write Changes to Apple Photos…**. See [Write Changes to Apple Photos](write-back.md). The [command-line tool](cli.md)'s `import` command also adds files to Apple Photos.

## Cancel an update

Click **Cancel** while the update runs. If the update has run for more than 30 seconds, Protos first asks "Stop Importing?", with **Keep Importing** and **Stop Importing**. If you stop, the metadata from before the update stays.

## When an update cannot run

### Update from Apple Photos is dimmed

The command is dimmed in three cases:

- **An update is already running.** Wait for it to finish.
- **The library can't be found.** The library may be on a drive that is not connected. Connect the drive. If you moved the library, click **Locate…** in the notice that says it can't be found.
- **The Sample Library is open.** It is never updated.

### The library's drive is not connected

If the library's drive is not connected, Protos still opens from the imported metadata. It shows a notice that ends in "Is Not Connected" after the library's name, with the date of the import. The notice goes away when the drive is back. If the drive that holds the database is disconnected, see [If a database's drive is disconnected](sessions.md#if-a-databases-drive-is-disconnected).

### <a id="the-update-stops-and-says-to-try-again"></a>The update waits or fails

While another part of Protos is using the imported metadata, the update waits and says so; **Cancel** ends the wait. If the update fails because another program has the imported metadata open, close that program and choose **File ▸ Update from Apple Photos** again.

## Related pages

- [Getting Started](getting-started.md) covers the first import.
- [Libraries and Databases](sessions.md) explains the database where Protos keeps the imported metadata.
