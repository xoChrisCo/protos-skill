# Export and Copy Data

> Export the data Protos holds about your photos as JSON, CSV or text, export a Data Studio result, and copy a photo's file name or metadata.

Applies to Protos 1.0.

Export and Copy Data writes the data Protos holds about your photos to a file, or copies it to the clipboard, for use in a spreadsheet or a script. The commands are **File ▸ Export ▸ Export Data…**, **Export…** in Data Studio, and **Copy Filename**, **Copy Metadata as JSON** and **Copy Metadata with Options…** in the Edit menu. To export the photos themselves, see [Export Photos](export.md).

*Picture: The Export sheet for twelve selected photos: the groups of fields to export with how many of each are ticked, the format menu and the Copy and Export buttons.*

## Export photo data as JSON, CSV or text

**File ▸ Export ▸ Export Data…** writes a file with one row for each photo, for use in a spreadsheet or a script. The menu item shows the count, as in "Export Data for 12 Photos…": the selection, or everything in view when nothing is selected.

1. Choose **File ▸ Export ▸ Export Data…**. A sheet titled **Export** opens with a tree of fields.
2. Select the fields you want. To narrow the tree, type in **Search Fields**. To select all of a group's fields, select the group.
3. Choose the photos: the selection, or everything in view.
4. In **Format**, choose **Flat JSON**, **Nested JSON**, **CSV**, **NumPy (.npy)** or **Text**. With **Nested JSON** or **Text**, you choose groups of data instead of single fields, and **NumPy (.npy)** writes only the embeddings you select.
5. Click **Export…** and choose where to save the file.

The field tree marks some fields:

- **Default** marks the fields Protos selects for the page you are on. On a score row, for example, that score is selected. **Reset to Defaults** goes back to them.
- A field that is always exported, such as the photo's ID, is selected and cannot be deselected.

The sheet also names selected fields that no photo in the export has a value for.

**Flat JSON** has one key for each field. **Nested JSON** groups values under headings such as people and location, in the same shape as **Edit ▸ Copy Metadata as JSON**.

Analytics has its own exports. See [Analytics](analytics.md#export-a-pages-data).

## Export the rows of a Data Studio result

Data Studio exports the table of results on screen, not photos. You can start the export three ways: **Export 50 Rows…** beside Edit above the results, **File ▸ Export ▸ Export 50 Rows…** (⇧⌘E) or **Export 50 Rows…** in a cell's right-click menu. The number is how many rows it would write.

1. Run the query.
2. Optional: select rows to export only those. With none selected, the export covers the rows the grid shows.
3. Click **Export 50 Rows…**. The picker lists the result's columns. All are selected, except those you deselected the last time. Each saved query remembers its own, and unsaved queries share one choice.
4. Deselect the columns you do not want.
5. Choose **JSON**, **CSV** or **SQL**, and click **Export…**.
6. Choose where to save the file.

SQL is a SQLite script that recreates the rows as a table. **Copy As ▸ SQL** in a cell's right-click menu copies the same script.

When the grid holds only the first rows of a long result, exporting everything runs the query again and writes all of it. **Export…** is dimmed while the query runs ("Wait for the query to finish"), while you have unsaved edits ("Save or discard your changes first"), and when there are no rows. See [Data Studio](data-studio.md).

## Copy a photo's file name or metadata

These commands in the Edit menu copy to the clipboard instead of a file:

- **Edit ▸ Copy Filename** (⌥⇧⌘C) copies the original file name, one line for each photo.
- **Edit ▸ Copy Metadata as JSON** copies everything Protos knows about the photo as nested JSON. Several photos copy as a list. Where Protos stores a number code, the copy shows its name instead, so a model's answer names the recipe and model it came from.
- **Edit ▸ Copy Metadata with Options…** opens the field sheet from Export in copy mode, titled **Copy**. Choose the fields, then click **Copy**.

Each command is also in a photo's right-click menu. You can copy up to 1 000 photos at once. For more, use **File ▸ Export ▸ Export Data…**.
