# Libraries and Databases

> A database is the file that holds one Photos library's imported metadata, your settings and saved queries. Open, switch and close databases.

Applies to Protos 1.0.

A database is the file Protos keeps for one Photos library. It holds the library's imported metadata, your settings and your saved queries, and its name ends in `.protos`. The commands for databases are in the **File** menu: **Open Apple Photos Library…**, **Open Protos Database…**, **Close Database** and **Show Database in Finder**.

Each database holds one Photos library. Protos makes the database the first time you open a library, and names it after the library, so you never create one by hand. You never save a database either: Protos writes to it as you work, as Apple Photos does with its library.

## What a database holds

- The imported metadata of the Photos library, with everything Protos computed from it.
- Your settings for this library.
- Your saved queries.

Finder shows a database as one file, but it is a folder. Do not move anything out of it.

Your purchase, the downloaded models and the thumbnail caches are not in a database. Every database shares them.

## Open another Photos library

1. Choose **File ▸ Open Apple Photos Library…**.
2. Choose a `.photoslibrary` file.

If that library already has a database, Protos opens it. If it does not, Protos makes one and imports the library's metadata, as in [Getting Started](getting-started.md).

If the library has no database but Protos finds older data of yours for it, it asks "Use your existing Protos data for" and the library's name. Do one of these:

- To keep the data, click **Use Existing**. Protos works on a copy of the old data and leaves the old file as it was.
- To begin again, click **Start Fresh**.
- To open nothing, click **Cancel**.

While a task runs, **Open Apple Photos Library…** is dimmed. Wait for the task to finish, or stop it in Background Tasks.

You can also drop a `.photoslibrary` on the Protos icon in the Dock.

## Open a database

1. Choose **File ▸ Open Protos Database…** (⇧⌘O).
2. Choose a `.protos` file.

You can also double-click a `.protos` file in Finder.

## Reopen a recent database

**File ▸ Open Recent** lists the databases you opened lately, newest first. To empty the list, choose **Clear Menu**. The Protos icon in the Dock offers the same list.

## Work with several databases at once

Each database opens in its own instance of Protos. When you open a second database, Protos starts a second instance, with its own icon in the Dock. With **Open Apple Photos Library…**, the instance you were in then quits.

Each window's subtitle starts with the database's name, so you can tell instances apart.

On one Mac, a database can be open in only one place at a time. If you open one that another instance already has open, Protos says the database is already open. To bring that instance forward, click **Show It**. If you keep a database in a folder that syncs, such as iCloud Drive, don't have it open on two Macs at the same time. Protos can't tell that the other Mac has it open, and each Mac would change its own copy.

## Close a database

Choose **File ▸ Close Database** (⇧⌘W). Protos closes the database's windows. If another instance of Protos is running, this instance quits; the last instance keeps running.

While a task runs, **Close Database** is dimmed. Wait for the task to finish, or stop it in Background Tasks.

## If a database's drive is disconnected

If the drive that holds the open database goes away, Protos closes the database. A notice says that the database "Is Not Connected". Changes you make now are not saved until the database opens again, so don't quit.

Connect the drive again, and Protos opens the database and saves the changes. If it can't, the notice says why. If the drive is still connected, click **Reopen** in the notice.

Protos also closes an open database that you move or rename in Finder. Put it back where it was, and Protos opens it again.

## If a database is damaged

The **Choose a Photos Library** window says so when Protos opens. Choose the library anyway, then click **Make New Database**. The new database starts without your ratings, tags, names and other Protos data. The damaged one stays where it is. To bring your data back from a copy, see [Restore from a copy](backup.md#restore-from-a-copy).

## Find the database in Finder

Choose **File ▸ Show Database in Finder**. The command is also in the menu of the Protos icon in the Dock.

**Settings ▸ General** shows the library's name, its location and the size of the imported metadata, with the same Show in Finder button.

## Move settings and saved queries to another database

Most settings, and your saved queries, belong to one database. To bring them into another database, export them with **File ▸ Export ▸ Export Protos Data…** and import them there with **File ▸ Import ▸ Protos Data or Database…**. See [Export your Protos data to a file](backup.md#export-your-protos-data-to-a-file) and [Import Protos data into this library](backup.md#import-data).

## Related pages

- [Updating from Apple Photos](updating.md) refreshes the imported metadata in a database.
- [Getting Started](getting-started.md) covers choosing a library.
