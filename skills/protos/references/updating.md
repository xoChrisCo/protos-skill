# Updating from Apple Photos

> Bring new, removed and edited photos from Apple Photos into Protos with File ▸ Update from Apple Photos.

Applies to Protos 1.0.

Updating from Apple Photos reads your Photos library again and refreshes the metadata Protos imported from it. The command is **File ▸ Update from Apple Photos**. Run it after you add, delete or edit photos in Apple Photos.

Protos does not follow Apple Photos as you work. Until you update, Protos shows the library as it was at the last import.

## Update when Protos tells you to

Protos notices when Apple Photos has changed since your last update. When it has, a notice appears at the top of the window: **Apple Photos Database Has Been Updated**.

The notice says what changed, for example "59 photos added · 2 removed · 3 edited since 5 October at 15:55". It shows the date of the last update first, and the counts replace it after a few seconds.

- A photo moved to Recently Deleted counts as removed.
- A photo you edited in Apple Photos counts as edited.
- If only other details changed, the notice says "No photos added, removed or edited".

To run the update, click **Update** in the notice.

## Update from the File menu

Choose **File ▸ Update from Apple Photos**. The command has no keyboard shortcut.

The window shows the step running now, the steps done and the time left, as in the first import. The update runs as a task, so you can also follow it in Background Tasks (⌘9). When it finishes, the grid, the Analytics charts and the lists show the new state of your library.

An update replaces only the metadata that came from Apple Photos. Everything Protos computed and everything you did in Protos stays, including model results and the albums you made in Protos.

An update changes nothing in your Photos library. Protos changes the library only when you write changes back with **File ▸ Write Changes to Apple Photos…**. See [Write Changes to Apple Photos](write-back.md).

## Cancel an update

Click **Cancel** while the update runs. If the update has run for more than 30 seconds, Protos first asks "Stop Importing?", with **Keep Importing** and **Stop Importing**. If you stop, the metadata from before the update stays.

## When an update cannot run

### Update from Apple Photos is dimmed

The command is dimmed in two cases:

- **An update is already running.** Wait for it to finish.
- **The library can't be found.** The library may be on a drive that is not connected. Connect the drive, or locate the library.

### The library's drive is not connected

If the library's drive is not connected, Protos still opens from the imported metadata. It shows a notice that ends in "Is Not Connected" after the library's name, with the date of the import. The notice goes away when the drive is back.

### The update stops and says to try again

An update cannot run while another part of Protos is using the imported metadata. If that lasts 30 seconds, the update stops and tells you to try again in a minute. To try again, choose **File ▸ Update from Apple Photos**.

## Related pages

- [Getting Started](getting-started.md) covers the first import.
- [Libraries and Databases](sessions.md) explains the database where Protos keeps the imported metadata.
