# Export Photos

> Export photos from the Library or Analytics as files, choose their folders and file names, and decide what happens when a name is too long or already taken.

Applies to Protos 1.0.

Export Photos writes copies of your photos to files in a folder you choose. It is **File ▸ Export ▸ Export Photos…** (⇧⌘E), in the Library and in Analytics. An export writes copies and does not change your Apple Photos library.

To export the data Protos holds about your photos, see [Export and Copy Data](export-data.md). To back up your own work in Protos, or move it to another library, see [Back Up and Move Your Protos Data](backup.md).

## Export photos

Export Photos works in the Library and in Analytics, with any library except the Sample Library.

1. In the Library, select the photos. With nothing selected, the export covers the photos in view.
2. Choose **File ▸ Export ▸ Export Photos…** (⇧⌘E). The menu item shows the count, for example "Export 12 Photos…".
3. Choose **Photo Kind**: JPEG, TIFF or PNG.
4. Optional: under **Photo Kind**, set **JPEG Quality** (JPEG only), **Color Profile** and **Size**. If you see only **Photo Kind**, click the chevron beside it to show all the options. **Size** can be a custom maximum width, height or dimension in pixels. Protos never makes a photo larger than the original.
5. Set **Folders** and **File Name**, and under **Advanced Options**, **When a Name Is Too Long**. See [Choose the folders for exported photos](#choose-the-folders-for-exported-photos), [Set the file names](#set-the-file-names) and [Shorten names that are too long](#shorten-names-that-are-too-long). **Preview** shows how many photos and folders the export writes, and the first file names. For a large export, click **Preview** to work them out, and **Update Preview** after a change.
6. Click **Export…** and choose a folder. Protos writes the files there.

From the System Photo Library, Protos gets the photos from Apple Photos as they look now, so it needs your permission to read Apple Photos. From another library, it reads the library's own files. When access is denied, the sheet's **Export…** button is dimmed with the reason "Allow access to Photos in Privacy & Security first", and the sheet offers **Open Privacy Settings**.

These options in the sheet decide what goes into the files:

| Option | What it does |
|---|---|
| **Include ▸ Title, Keywords, and Caption** | Puts the title, keywords and caption in each file. |
| **Include ▸ Location Information** | Puts the location in each file. The camera's GPS time stays, and so do its altitude and direction when the place is still the camera's own. |
| **Sidecar File** | **None** is the default. **JSON: Everything Protos Holds** writes a JSON file beside each photo with every value Protos holds for it except embeddings, and leaves out what you turned off under **Include**. |
| **Movie Quality** | Sets how videos are exported. |

The choices under **Include** do not change the file names, which at first have the title, place, coordinates, people and caption in them. To leave those out, deselect them under **File Name** too.

A Live Photo is exported as a still picture. To get its video too, use [**Export Unmodified Originals…**](#export-unmodified-originals).

A video that Apple Photos does not hand over within 10 minutes is skipped, with that reason. **Stop** works while Protos waits. A photo removed from the library since you chose it is skipped too, with the reason "No longer in the library", or "No longer in Photos" if you deleted it and haven't updated since.

Protos remembers your choices. Exported JPEG, TIFF and PNG files always carry your rating. Videos don't, and unmodified originals carry it only in a sidecar file, XMP or JSON.

To hand photos to another app instead, choose **File ▸ Share**.

## <a id="export-bursts"></a>Include all photos of a burst

Apple Photos shows one photo for a burst, so selecting a burst photo selects one frame. **Include: All Photos in Each Burst** in the Export Photos sheet, and in the Export Unmodified Originals sheet, adds the other frames to the export. It is on by default, and Protos remembers your choice.

1. Select the photos, then choose **File ▸ Export ▸ Export Photos…**.
2. Under **Include:**, leave **All Photos in Each Burst** on to export every frame of each burst, or turn it off to export only the photos you selected.
3. Click **Export…**.

Each extra frame is exported once, even when several photos of its burst are selected, and it is named by the same rules as the other files. Frames in Recently Deleted are left out, and so are hidden ones unless the photo you selected is hidden. The preview line in the sheet adds "N from bursts" with the number of extra frames.

The option is dimmed with the reason "No bursts in this export" when no selected photo is in a burst. It is dimmed with "Every photo of these bursts is already in this export" when you selected all the frames. For the command-line tool, `--skip-burst-frames` exports only the photos you named.

To see a burst's frames before you export, see [Bursts](browsing.md#bursts).

## Export unmodified originals

**File ▸ Export ▸ Export Unmodified Originals…** (⌥⇧⌘E) writes the files as you imported them, with no edits applied. Because Protos does not change the original files, the sheet has no **Title, Keywords, and Caption** choice. To export that information, choose **XMP: Title, Keywords, People, and Rating** under **Sidecar File**. It writes a small .xmp file beside each original, which Lightroom, Capture One and Bridge read.

The sheet also has **Location Information**, the same switch as in Export Photos. With it off, the XMP sidecar has no GPS and the JSON sidecar leaves out the location fields. The original files keep the place the camera wrote.

## Choose the folders for exported photos

**Folders** in the Export Photos sheet decides which subfolders the files go into, inside the folder you choose.

1. Choose **File ▸ Export ▸ Export Photos…**.
2. Under **Folders**, choose a layout from **Put photos in:**.
3. Optional: for your own layout, choose **Custom…** and type a **Pattern:**, or choose **SQL…** and write an expression.

The default layout is **Year / Month**. The other layouts are **One folder (no subfolders)**, **Year**, **Year / Month / Day**, **Year / Year-Month**, **Year-Month**, **Year / Month number and name**, **Place** and **Day and Place**.

A custom pattern uses these parts:

| Part | Gives |
|---|---|
| `{yyyy}` | The year |
| `{yy}` | A two-digit year |
| `{mm}` | The month number |
| `{month}` | The month name |
| `{dd}` | The day |
| `{place}`, `{city}`, `{country}` | The place, city or country |
| `/` | Starts a subfolder |

For example, `{yyyy}/{mm}-{dd}` puts each day in a folder inside its year.

**SQL…** takes a SQLite expression on `photo_view` that gives the folder for each photo, such as `year || '/' || month_name`. A `/` in the result starts a subfolder. A photo for which the whole expression gives nothing goes straight into the folder you chose. **Preview** runs the expression over the whole export. An error shows under the field, and **Export…** stays dimmed until you fix it. [Data Studio](data-studio.md) lists the columns.

A photo with no date goes in a folder named "No Date". Protos makes folders as it needs them, and reuses an existing folder whose name differs only in letter case.

## Set the file names

**File Name** in the Export Photos sheet builds each name from parts joined by a separator. The default parts are **Date and Time**, **Title**, **Place Name**, **Location (latitude, longitude)**, **People**, **Caption** and **Original File Name**. **Camera** is in the list too, turned off. Protos adds the extension to every name.

1. Under **File Name**, select the parts you want. The name follows the order of the list.
2. Optional: to move a part, click the up or down arrow beside it. To remove a part, click its minus button.
3. Optional: change **Between parts:**. The default is " - ". File names cannot contain / or :.
4. Optional: set a part's format in the row under its name.
5. Check the names under **Preview**, at the end of the sheet.

To build the whole name yourself, set **Make names from:** to **SQL** and write an expression on `photo_view`. A `/` or `:` in the result becomes `-`, and Protos adds the extension.

Each kind of part has its own format:

| Part | Format choices |
|---|---|
| A date | A layout |
| A text | The whole text, or its first 20 or 40 characters |
| A list | A joiner |
| People | Full names, first names or initials |
| A location | A layout and a number of decimals |

## Add a part to the file name

1. Click **Add Part…**.
2. Type in **Search Fields**, or scroll. The list starts with **Built In**, then has a group for each kind of data, then **Data Studio** and **Export**.
3. Click a field. Protos adds it before **Original File Name**, so the name still ends with the original name.

A field can be in the name once, and a field already in the name says "Added". SQL fields and your own text can be added more than once.

Some parts take more than one click:

- **Data Studio** lists your saved queries, each as its name with "(saved query)". The query's value for each photo goes in the name. To list a query here, save it as **My Queries** in Data Studio. See [Data Studio](data-studio.md).
- **New SQL Field…** adds a part with a query of your own. Write it so it returns one value for a photo, and use `:photo` for the photo: `SELECT … WHERE photo_uuid = :photo`. The query can only read. Under the part, Protos says how many photos have a value, or shows the error. A query that gives a photo more than one value is an error.
- **Your Own Text** adds text you type, such as a trip name.
- **Number (001, 002…)** counts the photos in the export that get or keep a file, so the numbers have no gaps for photos that are gone or that Photos cannot reach. **Digits** sets how many digits the number has.

## Shorten names that are too long

macOS limits a file name to 255 bytes, which is 255 plain letters. **When a Name Is Too Long**, under **Advanced Options** in the Export Photos sheet, sets how Protos shortens a name that goes over. With **Make names from:** set to **SQL**, that setting does not apply, and Protos cuts a name at 200 bytes.

**Longest name:** counts bytes, not letters, and includes the extension. It starts at 249, which leaves room for a number such as "(2)". Letters such as é take 2 bytes, Chinese characters 3 and emoji 4, so names with them reach the limit sooner.

If the files will go to Windows, a zip file, a USB stick or a cloud folder, select **Keep names short for Windows and zip files**. It keeps names to 100 characters and the path inside the export folder under 260, and it avoids reserved names such as CON and a name that ends in a dot or a space. While it is ticked, **Longest name:** is dimmed with the reason "Windows names are kept to 100 characters".

When a name is too long, Protos works down a list of steps and stops as soon as the name fits. The steps run in this order by default:

1. **Round the location to 4 decimals (about 10 m)**
2. **Round the location to 2 decimals (about 1 km)**
3. **Use first names for people**
4. **Keep 2 people and add "+3"** (the number is the people left out)
5. **Drop the time, keep the date**
6. **Shorten long text to 20 characters (title, caption, other text fields)**
7. **Leave the caption out**
8. **Leave people out**
9. **Leave the location out**

To skip a step, deselect it. To run a step earlier or later, use its arrows. If the 2-decimal step runs before the 4-decimal step, the 4-decimal step has nothing left to do. A part that a step drops is left empty.

**Truncate: cut the end of the name to fit, marked ~** is always the last step and always on. It is the only step that cuts into the original file name, and it never cuts the extension. **Preview** shows the shortened names.

**Missing value:**, in the same section, sets what a part writes for a photo with no value:

- **Leave the part empty** keeps every part in its place, so a script can read the names later.
- **Write a word** writes the word you type, "Unknown" at first.
- **Leave the part out** gives shorter names, but the parts after it shift.

## Handle a file name that is taken

An export never overwrites a file that it did not write. Two names count as the same when they differ only in letter case, as on a Mac disk. Two settings under **Advanced Options** decide what Protos does:

- **When a File Is Already There:** applies when the folder already has a file with that name.
  - **Replace What This Export Wrote** is the default. A file that an earlier export wrote, and that has not changed since, goes to the Trash, and the new file takes its name. Any other file stays, and the new file gets a number.
  - **Keep Both, Number the New One** replaces nothing. The number follows the highest one already there, so with IMG_1923 and IMG_1923 (2) in the folder, the new file becomes IMG_1923 (3).
  - **Skip the Photo** keeps the file that is there and does not export the photo.
- **Same name twice:** applies when two photos in the same export get one name. Choose **Keep the first name, number the rest (2), (3)…** or **Keep the first name, number the rest -2, -3…**.

A photo's files share one name and one number: a Live Photo and its video, a RAW and JPEG pair, or an original and its edit.

## Export to the same folder again

When you export to a folder again, Protos writes only the photos that are new or changed since the last export there. The notice then says how many were "unchanged since the last export", or "Nothing New to Export" when it wrote none. A photo also counts as changed when you export it with other settings. Two checkboxes under **Advanced Options** decide this, and both are on by default:

- **Only New and Changed Photos:** turn it off to write every photo again.
- **Remember Settings in the Folder:** keeps the settings and a record of the exported photos in a hidden folder in the destination. If you turn it off for a new folder, Protos keeps no record there. By default, the next export then writes every photo a second time, with a number after the name.
