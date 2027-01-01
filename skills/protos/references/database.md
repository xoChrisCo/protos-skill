# The Database

> Protos keeps the metadata it copies from Apple Photos and everything it computes in one SQLite file, library.db. What is in it, what is read only, and how to look at it and clean it up.

Applies to Protos 1.0.

library.db is the SQLite file where Protos keeps everything it knows about your photos. It sits inside the library's database, the file that **File ▸ Open Protos Database…** opens, and you read it in [Data Studio](data-studio.md) (**Go ▸ Data Studio**). library.db holds the metadata copied from your Photos library, what Protos computes and what you add to your photos. Your saved queries, Analytics cards and most settings are in other files in the same database.

## <a id="what-is-in-the-database"></a>What is in library.db

library.db has two kinds of tables:

- **Apple's tables** are copied from Apple Photos at each update: photos, their quality scores, faces, places and albums. The `photo` table has one column for each score. Protos only reads these tables, and an update from Apple Photos replaces them. See [Updating from Apple Photos](updating.md).
- **The `ai_*` tables**, whose names start with `ai_`, hold what Protos computes and what you add. They hold recipe runs and their answers, embeddings, ratings, tags, captions, the answers you gave to Data Quality suggestions, and the tables you imported. An update from Apple Photos keeps them.

An embedding is a list of numbers that lets Protos search and match photos by meaning. The [Glossary](glossary.md) defines it and the other terms.

Queries only read. You can change values by hand only in columns of your own `ai_*` tables, with **Query ▸ Edit Results**; see [Edit values in your own tables](data-studio.md#edit-values-in-your-own-tables). Apple's tables stay locked, and so do the `ai_*` tables that Protos keeps for itself, such as job state and caches.

## <a id="look-at-the-database"></a>Look at library.db

1. Choose **Go ▸ Data Studio** (⌘4).
2. Open the **Schema** list in the sidebar to see the tables and their columns.
3. Press ⌘N to start a new query. Type one, for example `SELECT uuid, aesthetics FROM photo ORDER BY aesthetics DESC LIMIT 20;`, and press ⌘↩ to run it. The grid shows the result.

To read what a table or a column holds, select it in the **Schema** list. [Database Schema](reference-schema.md) also lists most tables and their columns, with types and meanings.

## See the library and database at a glance

Choose **File ▸ Library Info** to open a small window about the front library. It has four parts:

| Part | What it shows |
|---|---|
| **Photos Library** | Where the library is, with **Show in Finder**; how much room it takes on your Mac; and how many photos and videos it holds. **Show in Finder** is dimmed when the disk that holds the library is not connected. When something narrows the count, a line reads "Shown in Protos: N of M" and names what narrows it: the Personal Library or Shared Library choice, and the Global Filter (**Settings ▸ General ▸ Global Filter**). |
| **Apple Photos Metadata** | When the metadata was last updated from Apple Photos, or "Not imported yet", and **Update from Apple Photos**, which reads Apple Photos' changes in. The metadata is what Apple Photos knows about your photos, without the photos themselves. Protos keeps your data when it updates. |
| **Protos Database** | The file and its size, with **Show in Finder**, and **Start Over**, which moves this library's Protos data to the Trash and builds a new database. Until you empty the Trash, you can move the old database out of it and open it. |
| **Your Data** | What you have added, such as answers and albums, and the space it takes. **Show in Data Studio** opens the **Database** page, where you can clear old runs. See [See what takes space and clean up](#see-what-takes-space-and-clean-up). |

## See what takes space and clean up

The **Database** row is the first row in Data Studio's sidebar, and Data Studio opens on its page the first time, or if you left it there. To open it, choose **Query ▸ Show Database**, or click **Show in Data Studio** in **File ▸ Library Info**. The page has these parts, from the top:

- The intro card gives the size of library.db, its table and row counts, and when it was last updated. The file line under it shows the path, the journal mode and **Show in Finder**. See [The two extra files beside library.db](#the-two-extra-files-beside-librarydb).
- **Write SQL** takes a question and writes the query for you. **Start With** offers six example queries. **Recent** and **My Queries** list your last runs and your saved queries. See [Data Studio](data-studio.md).
- **Tables** shows, as a bar, how much space each area takes, such as Recipes, Embeddings or Apple's tables. To show only one area's tables, click its segment. The **Area**, **Owner** and order menus and **Filter Tables** narrow the list. The list shows 12 tables; to see the rest, click **Show All**. To see a table's columns in the Schema, click the table. Right-click it for **Show Columns**, **Show Rows**, **Open as Query** and **Copy Name**.
- **Maintenance** is one card with three rows: **Old Recipe Runs**, **Orphaned Rows** and **Unused Space**. A button with nothing to do is dimmed; point at it to see why.

### Delete old recipe runs

The **Old Recipe Runs** row shows how many earlier runs of your recipes are still stored, and the space they take. When you run a recipe again, the older results stay. Protos keeps the newest 10 runs of each recipe, and older ones that are in use or in a comparison.

1. Click **Delete Old Runs…**.
2. Deselect any recipe whose old runs you want to keep.
3. Click the Delete button, which says how many runs it removes. The old runs are deleted.

The newest run of each recipe stays, and so does any run you are still using: active, pinned, compared, under review or unfinished. The answers of the deleted runs leave library.db, but the labels you gave stay. You cannot undo the deletion.

### Remove rows of photos that are gone

The **Orphaned Rows** row counts leftover data for photos that are no longer in the metadata copied from Apple Photos, because they were deleted in Photos or got new IDs.

1. To see which tables hold the rows, point at the count.
2. If the data can still be linked to the same photos under their new IDs, click **Match…**. Otherwise, click **Remove Orphaned Rows…**.
3. Confirm. You cannot undo the removal.

### Give unused space back to the disk

The **Unused Space** row shows how much of library.db is free. Deleting rows leaves empty space inside the file. To give that space back to the disk, click **Compact Database**. Compacting can take several minutes, and other tasks wait while it runs.

## <a id="show-words-for-apples-code-numbers"></a><a id="sql-functions-for-pictures"></a><a id="fix-a-query-that-fails-with-now-called"></a>Queries on library.db

How to write queries on library.db is in [Data Studio](data-studio.md): [Show words for Apple's code numbers](data-studio.md#show-words-for-apples-code-numbers), [SQL functions for pictures](data-studio.md#sql-functions-for-pictures) and [Fix a query that fails with "now called"](data-studio.md#fix-a-query-that-fails-with-now-called).

## The two extra files beside library.db

Next to library.db you find two more files, library.db-wal and library.db-shm. They are normal, and Protos needs them. You do not need to do anything about them. To copy or back up the database, choose **File ▸ Show Database in Finder**, quit Protos, then copy the whole `.protos` file that Finder shows.

The files come from the way SQLite writes changes, which the file line on Data Studio's **Database** page shows as **Write-Ahead Log (WAL)**. To read a one-line explanation, point at it. In this mode, SQLite writes each change to library.db-wal first and later merges it into library.db by itself. Because of this, the Library can keep reading photos while AI Studio writes results. Changes still in library.db-wal are not in library.db yet.

The size on the **Database** page adds library.db and library.db-wal. It does not count library.db-shm, which is small.

## Related pages

- [Database Schema](reference-schema.md) lists most tables and their columns, with the `ai_*` tables on four further pages linked from it.
- [Libraries and Databases](sessions.md) explains the `.protos` database that holds library.db, and how to open and switch databases.
- [Privacy and Your Data](privacy.md) says what stays on your Mac.
