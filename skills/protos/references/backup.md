# Back Up and Move Your Protos Data

> Export your Protos data to a file, keep automatic copies of it, restore or import it into another library or database, and match imported photos.

Applies to Protos 1.0.

This page shows how to keep the work you do in Protos safe, and how to take it to another library, another database or a new Mac. Much of that work has no place in Apple Photos: people's names and birth dates, answers, your places and scores. Protos keeps a copy of it in a file, and you can export the file yourself and import it elsewhere. Some changes, such as ratings, captions and keywords, can also be written to Apple Photos; see [Write Changes to Apple Photos](write-back.md).

The commands are **File ▸ Export ▸ Export Protos Data…**, **Settings ▸ General ▸ Copy of Data** and **File ▸ Import ▸ Protos Data or Database…**. An import changes only Protos's own data, not your Apple Photos library. For how Protos keeps each library in a database, see [Libraries and Databases](sessions.md).

## Export your Protos data to a file

1. Choose **File ▸ Export ▸ Export Protos Data…**. A sheet lists what can go in: settings, your keyword vocabulary, saved queries, Analytics panels, recipes, albums made in Protos, and photo data by kind.
2. Select what you want. **Select All** selects everything.
3. Click **Export…**.
4. Choose where to save the file, and click **Export**. Protos writes the file there.

To bring the file into another library, or into Protos on a second Mac, see [Import Protos data into this library](#import-protos-data-into-this-library).

## Back up your Protos data

Protos makes a backup by itself: a copy of your Protos data outside your Photos library, so you can restore it if you start a new database for the library. It leaves out Training Sets, Evals and their results, past searches, imported location history, Fine-Tune's weights and the list in **Changes Written to Apple Photos**. So after a restore you can't undo an earlier write. The copy is set in **Settings ▸ General ▸ Copy of Data**.

**Keep a copy of Protos data in** is on at first. The copies stay on your Mac, in a Protos folder in Documents. In the Mac App Store version, that is the Documents folder inside Protos's own container, not the one you see in Finder; the **Copy of Data** row shows the path. To keep new copies somewhere else instead, such as iCloud Drive or an external drive:

1. Open **Settings ▸ General ▸ Copy of Data**.
2. Click **Choose…** and pick a folder on the other drive or in iCloud Drive.

Protos copies nothing off your Mac unless you choose a folder on another drive or in iCloud Drive. To make a copy at once, click **Copy Now**. The line below it says when the last copy was made.

Protos makes a copy after each **Write Changes to Apple Photos**, once a day while anything changed, and when you quit if the last copy is over an hour old. Each copy is a file named for the library and the date. It holds everything that **Export Protos Data…** can save, and also your changes not yet written to Apple Photos. Those come back only into the same library, not selected in **Write Changes**, so nothing is written until you select it. Protos keeps the last seven copies of each library.

### Restore from a copy

When you open a library that has none of your data yet and a copy of it is in the folder, Protos offers to restore it.

1. Open the library.
2. When Protos asks "Restore Protos data from" and the copy's date, click **Restore**. The **Import Protos Data** sheet opens with that copy.
3. Choose what to bring in the sheet, and click **Import**. See [Import Protos data into this library](#import-protos-data-into-this-library).

**Not Now** leaves the library as it is. To restore later, choose **File ▸ Import ▸ Protos Data or Database…** and pick a copy from the folder.

## <a id="import-data"></a>Import Protos data into this library

**File ▸ Import ▸ Protos Data or Database…** brings your own Protos data into the open database. Use it when you set up a new Mac, Photos library or database and want to keep your ratings, tags and albums. It reads a file made with **Export Protos Data…**, or another Protos database, from this library or another one. You can also choose **File ▸ Import ▸ From File…** (⇧⌘I) and pick the same file: that command sends every file to the right place by its type, a table or a Google location history included (see [Places and the Map](places.md)).

The same photo can have another ID in another library. The import therefore finds each photo again, by its identity or by its file, date, size and name. You review what it found before anything is imported.

### What an import brings

An import brings your answers and what they refer to: ratings, tags, captions, dates, locations, face names, album membership, model results, and the places, albums, tag groups and people behind them. It does not bring Protos's own working data, such as jobs and logs. Settings come only as items in the **Items** section.

An import from another library leaves out its People albums, person albums and To Do albums, because Protos keeps its own. It leaves out AI Albums that learned from your photos too.

The photo data is imported all at once or not at all: if you cancel or an error happens, it stays as it was. The items in the **Items** section are added first, and they stay. Other tasks wait until the import ends.

### Import the data

1. Choose **File ▸ Import ▸ Protos Data or Database…**.
2. Pick the file and click **Review**. The **Import Protos Data** sheet opens. Its first lines read "From" and the file's name, and "Into" and the open library.
3. In the **Items** section, deselect any item you do not want. The section shows only when the file holds items, such as settings and saved queries.
4. In the **Photos** section, wait for the count of matches. The section shows only when the file holds photo data.
5. In the **Data** section, select the kinds of data to bring: **Ratings and Marks**; **Tags, Captions and Names**; **Albums**; **Model Results and Reviews**; **Measured Data**. A kind with no matches is not listed.
6. Next to **When both have a value**, choose **Keep This Library's** or **Use the Imported**. Tags and albums are combined either way, and measured data only fills gaps.
7. Click **Import**. It is available once matching is done and something is selected.

The import runs as a background task named "Importing Data from" and the file's name. When it ends, Protos says "Imported Data for N Photos". **Edit ▸ Undo Import Protos Data** takes the photo data back; the items stay.

The import stops at step 2 when you choose the database that is already open ("This Is the Database Already Open"), and when a newer version of Protos made the file.

### Settings, saved queries and other items

Each item in the **Items** section has a checkbox and a mark:

| Mark | Meaning |
|---|---|
| **New** | The item is not in this library yet. |
| **Already Here** | The item is already here, so there is nothing to import. |
| **Changes** | A setting that would replace yours. |

When an item's name is already in use, a pop-up on its row offers **Keep Both**, **Replace** or **Skip**. A setting has no pop-up: if you select it, it replaces yours. **When a name is already used** sets the choice for every row.

### How photos are matched

Protos tries four ways to match each photo, in this order: **Same Photo**, **iCloud Identity**, **Original File**, then **Date, Size and Name**.

Photos that could not be matched are counted under **Match by Hand** and **Not in This Library**. **Save List…** saves the **Not in This Library** list as CSV. Photos under **Match by Hand** wait for you in **Data Quality ▸ Match Imported Photos**; see [Match imported photos to your library](#match-imported-photos-to-your-library).

## Match imported photos to your library

**Data Quality ▸ Match Imported Photos** in the Library sidebar lists imported photos that Protos could not match for sure to a photo already here. When more than one photo fits, those candidates wait in this row for you to choose. The row shows only while imported photos wait to be matched, or while it is open. For the ways a photo can match, see [How photos are matched](#how-photos-are-matched).

1. Select **Match Imported Photos**. The line above the photos says which photo you are on, for example "Photo 1 of 12 · 3 candidates".
2. Look at the imported photo and its candidates. Each candidate says how it matched: iCloud Identity, Original File, Date, Size and Name, or Looks Alike.
3. Click the candidate that is the same photo, or press its number key, 1 to 9.
4. Click **Match**, or press Return. That photo gets the data the import held, such as a rating, tags, a caption and albums.

If none of the candidates is right, click **None of These**, or press 0. To come back to the photo later, click **Skip**, or press S.

**Copy to All** gives the imported data to every candidate. It is offered when none of them was found by looks alone. In the bar's ⋯ menu, **Leave All Unmatched** leaves every remaining photo unmatched, **Save List…** saves a list of the photos you answered **None of These** or left unmatched, and **Unskip All** brings skipped photos back.

When nothing is left, the grid shows "Nothing Left to Match".

## Match your data when photos get new IDs

An update from Apple Photos can give your photos new IDs. Your Protos data then no longer points at the right photos, and a notice reads Photos in "Name" Have New IDs, where Name is your library's name.

1. Click **Match…** in the notice. The **Import Protos Data** sheet opens, and it reads "From" and the library's name "before the update".
2. Choose what to bring in the sheet, and click **Import**. See [Import Protos data into this library](#import-protos-data-into-this-library).

To discard that data instead of matching it, click **Delete Previous Import…** in the sheet. Protos deletes the data it kept from before the update, and you cannot match it later. See [Updating from Apple Photos](updating.md).
