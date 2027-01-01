# Data Studio

> Data Studio runs SQL against your library's database: write and save queries, use the ones that ship, send results to the Library or Analytics, edit your own tables and import a table.

Applies to Protos 1.0.

Data Studio runs SQL queries on your library's database, for questions the Library's filters cannot express, such as "the sharpest photo of each year". To open it, choose **Go ▸ Data Studio** or press ⌘4. The first time, or if you left it there, it opens on its **Database** page, with **Write SQL**, **Start With** and **Recent**; see [See what takes space and clean up](database.md#see-what-takes-space-and-clean-up). You write the question in SQL, the language for asking a database, or have an AI Helper write it for you. The answer comes back as a table, and you can open its photos in the Library or turn it into a chart in Analytics.

*Picture: Data Studio with a short SQL query in the editor, counting photos by year, and its rows in the table under it.*

Queries only read. They cannot change your Protos data or your Apple Photos library. The one place you can edit values is your own tables; see [Edit values in your own tables](#edit-values-in-your-own-tables).

## Write and run a query

If the **Database** page shows, click **New Empty Query** or press ⌘N to open the editor. A new query starts empty.

1. Type SQL in the editor. To complete a name, press Esc. Completion knows the tables and columns, and a column also matches by its sidebar label, so "blurry" offers `blurriness`.
2. Press ⌘↩ or choose **Query ▸ Run**. Protos runs the selected text, or the statement under the cursor when nothing is selected.
3. Read the result in the grid. The status bar shows the number of rows and how long the query took.

To cancel a query that runs too long, press ⌘. or choose **Query ▸ Stop**.

When a query fails, Protos shows the database's error message. Other commands while you write:

- To comment out the selected lines, choose **Query ▸ Toggle Comment** (⌘/).
- To start another query, choose **File ▸ New ▸ Query** (⌘N).

The grid shows the first 2 000 rows of a result. A column named `thumbnail`, or `thumbnail(p.uuid)`, shows each photo's thumbnail.

## Include hidden photos

A query leaves out photos you hid in Apple Photos or in Protos. To read them too, select **Include Hidden Photos** above the result, or choose **Query ▸ Include Hidden Photos**. Protos may ask for Touch ID or your password, then runs the query again. A query that reads the table `ai_user_tag` turns it on by itself.

It turns off when you quit, and when hidden photos lock again. A result that has them is then covered until you turn it back on.

## Fix a query that fails with "now called"

Some `ai_*` columns were renamed, for example `a` and `b` in `ai_duplicate_pair` are `photo_uuid_a` and `photo_uuid_b`. Protos updates your saved queries, saved filters and Analytics cards by itself.

A query you type that still uses an old name fails with an error that says "now called" and gives the current name. Change the name in the query and run it again. [Database Schema](reference-schema.md) lists the current names.

## Write SQL from a description

1. Choose **Query ▸ Write SQL from a Description…** (⇧⌘L), or click the purple wand in the corner of the editor.
2. Describe the photos you want, such as "Sharpest photo of each year".
3. Press Return. An AI Helper writes the SQL into the editor.
4. Read the SQL, then run it. The AI Helper never runs a query for you.

If the SQL gives an error, the AI Helper tries again, up to the number of times set in [Settings ▸ Models](settings.md#models). To put your earlier text back, choose **Undo Write SQL**.

To ask a chat assistant outside Protos instead, use the wand's **⋯** menu: **Copy Context for AI** copies what the assistant needs to know, and **Paste Answer from AI** pastes its SQL back into the editor.

To build a whole query by clicking instead of typing, choose **Query ▸ Build Query…** (⌥⌘E). It opens the Filter Builder.

## Save a query

1. Choose **File ▸ Save Query** (⌘S) and give the query a name and a description.
2. Find the query under **My Queries** in the sidebar. Click it to open it.

To save a copy under a new name, choose **File ▸ Save as New Query…** (⇧⌘S). To manage a saved query, use **File ▸ Rename Query…**, **File ▸ Duplicate Query** and **Edit ▸ Delete Query…**. If you open another query while this one has unsaved changes, Protos asks you to save first.

## Show a result in the Library or Analytics

When a query lists photos, choose **Query ▸ Show in Library**. The Library opens with those photos as the set. Until a query that lists photos has run, the item is dimmed with the reason "Run a query that lists photos first".

To open one photo from the grid, right-click its selected thumbnail and choose **Open Photo** or **Show in Library**.

To keep a query within reach, do one of these:

- To put a saved query that lists photos in the Library sidebar, choose **Query ▸ Add to Library Sidebar**.
- To make an Analytics card from the result, choose **Query ▸ Add to Analytics…**. See [Analytics](analytics.md).

## Browse the tables and columns

The **Schema** list in the sidebar shows the tables with their columns. To put a table or column name in the editor, drag it there or double-click it.

*Picture: Data Studio's schema browser on the photo table: each column with its type, what it holds and the range of its values.*

To see what a table holds, select it. The table shows in place of the results, and the switch in the header, **Columns | Rows**, picks the view. Your choice stays when you select another table.

- **Columns** lists the table's columns. Each has its **Type**, a **Description** and, where it has one, a **Range** such as px, s or 0 to 1. Five example rows follow. To read one column's description on its own, select the column. A column whose meaning is not known shows "No description yet" instead of a guess.
- **Rows** shows the table's first 100 rows, read only. You can resize columns and select and copy cells, but you cannot sort or edit them. **Show Rows**, in the **Query** menu or the table's context menu, selects the table and opens this view.

To see more than 100 rows, or to change the query behind them, click **Open as Query**. It is in the header, in the **Query** menu and in the table's context menu, and it opens a new query that holds the SQL for those rows and runs it.

The tables named `ai_*` hold what Protos computes and what you add. The other tables are copied from Apple Photos at each update and are read only. The `photo` table has a column for each of Apple's scores. The scores that AI Albums and recipes compute are columns of `ai_measure`, one per AI Album and per run in the sidebar, so a query joins `ai_measure` on `photo_uuid`; the `photo.sensitive` form works only in a filter condition and the AI Helpers, not in a raw query. Some of Apple's columns hold numbers that stand for words; to show the words, see [Show words for Apple's code numbers](#show-words-for-apples-code-numbers). [The Database](database.md) explains the tables, and [Database Schema](reference-schema.md) lists most of them.

## Show words for Apple's code numbers

Apple stores some facts as numbers that stand for words. In the `face` table, for example, `age_type` is 2 for a child. The `value_code` table holds the words for 18 such coded columns in the `face`, `person` and `photo` tables, such as `face.pose`, `face.eyes_state`, `person.type` and `photo.hdr_type`. Protos builds `value_code` each time it opens the library, so it is not stored in the library's database.

`value_code` has five columns: `table_name`, `column_name`, `code`, `label` and `certainty`. To show the words next to the numbers:

1. In Data Studio's **Schema** list, select a coded column. Its description lists its numbers.
2. Write a query that joins `value_code` on the table name, the column name and the number. For example:

   ```sql
   SELECT face.pose, c.label, c.certainty
   FROM face
   JOIN value_code c ON c.table_name = 'face' AND c.column_name = 'pose' AND c.code = face.pose
   LIMIT 20;
   ```

3. Choose **Query ▸ Run**. Each row shows the number and its words.

To keep the rows of codes that have no entry in `value_code`, use `LEFT JOIN`. To see every code, run `SELECT * FROM value_code`.

`certainty` says how sure the words are. It is one of `decoded`, `likely`, `group`, `guess` or `unknown`. `likely` means one outside source agrees. `group` means Protos cannot tell several codes apart. Apple documents none of these codes. Where Protos has not decoded a number, its label reads "code N", with N the number.

**Help ▸ Copy Context for AI** and the Write SQL prompt in Data Studio both teach an AI assistant this join.

## SQL functions for pictures

`image_base64(uuid, size)` gives a photo's picture as text (base64), for a script or a web page. The grid shows the column as pictures, and Copy and Export write the text. The size argument takes one of these forms:

| size | gives |
|---|---|
| `'48'` | 48 pixels wide |
| `'x48'` | 48 pixels high |
| `'48x48'` | fits inside 48 × 48 |

The picture keeps its shape, and Protos never makes it larger than the copy it has. A third argument picks the format: `'jpeg'` (the default), `'png'`, or `'uri'` for a `data:image/jpeg;base64,…` link. A photo with no picture on your Mac gives NULL.

The following query shows 20 photos as 48 × 48 pictures with their file names:

```sql
SELECT image_base64(p.uuid, '48x48') AS Thumbnail, p.filename
  FROM photo p
 LIMIT 20;
```

## <a id="see-what-is-in-a-column-column-profile"></a>See what is in a column

A column profile sums up the values in one column of one table: what types are stored, how many values are empty, the range, and the most common values. The profile reads the whole column, so it answers questions the five example rows cannot.

1. Find the column. In a table's Columns view, point at the column's row or select it, and an ⓘ appears at the row. In the **Schema** list in the sidebar, select the column's row to see its ⓘ.
2. Click the ⓘ, or press ⌘I. A popover shows the column's profile.

You can also choose **Show Profile** from the column's context menu, or **View ▸ Show Column Profile**. For a selected sidebar row, **Help ▸ About "column name"** opens the same popover. In the Rows view, select a cell and press ⌘I to profile its column. To close the popover, press Esc or choose **View ▸ Hide Column Profile**.

The popover has these parts:

| Part | What it shows |
|---|---|
| **Type** | The declared type, the kinds of value actually stored with their counts, and whether the column is a primary key, refers to another table or has indexes. |
| **Values** | The number of rows, how many are NULL and how many are distinct, each with its percent. |
| **Numbers**, **Sizes**, **Dates** or **Text**, by what the column holds | For numbers and sizes: minimum, maximum, mean, median, standard deviation, quartiles, zeros and negatives. For dates: the earliest and latest date. For text: the shortest, longest and mean length. A column of numbers, sizes or dates with more than 20 distinct values also shows a small area chart of how its values spread. |
| **Top values** | The five most common values, with their counts and shares. |

The figures fill in one part at a time, with a small spinner where a part is still being read. Most figures are exact. For a column of more than 1 000 000 values, the median and quartiles come from a sample spread evenly through the table, and are marked ≈.

Two buttons sit at the foot of the popover. **Copy Profile** copies the figures as plain text. **Query This Column** opens and runs a new query that lists the column's values with how often each occurs, most common first.

## Use the queries that ship with Protos

Besides **My Queries**, the sidebar has four groups of queries that come with Protos: **Examples**, **Library Sidebar**, **Analytics** and **Recipes**. To read, run, copy or change one, or to try a sidebar template with your own value, see [Shipped Queries](shipped-queries.md).

## Edit values in your own tables

You can change values in the `ai_*` tables, which hold what Protos computes and what you add. Protos writes nothing until you save.

1. Run a query that selects the columns you want to change, together with the table's key.
2. Click **Edit** at the end of the grid's strip, or choose **Query ▸ Edit Results**.
3. Double-click a cell, or press Return, and type. Return saves the cell's value and moves down.
4. Click **Save** (⌘S). Your changes are written to the table. To drop them instead, click **Discard**.

Some cells are locked: a value the query computes, a value from Apple Photos' read-only copy, or a value in a table that Protos keeps itself. A locked cell gives its reason. **Edit Results** is dimmed when no column in the result can be edited.

In Edit mode you can paste a block from a spreadsheet, cut and delete values, and drag the fill handle on a selected range to continue a series. Edit mode cannot add or delete rows. Undo (⌘Z) steps back through your edits. After a save, it puts all the old values back at once, as edits you have not saved. Click **Save** to write them. You can undo a save only until you run or open a query, or leave Edit mode.

## Import a spreadsheet as a table

**Import Table** brings a spreadsheet's rows into Data Studio as a table you can query next to your photos.

1. Choose **File ▸ Import ▸ Table (.csv, .tsv, .txt)…** and pick a `.csv`, `.tsv` or `.txt` file. You can also drop the file on the Data Studio sidebar, or take a table you copied with **File ▸ Import ▸ Table from Clipboard…**.
2. Set the table's name. Protos puts `ai_table_` in front of it, and the sheet shows the name SQL uses.
3. Check the **Separator**. If the first row holds the column names, select **First row is column names**.
4. In **Match Photos By**, choose a column. Protos matches a column of photo IDs or of file names to your photos, and shows how many rows match one photo, several photos or none.
5. Click **Create Table**. The table appears in the **Schema** list.

The new table has an `id`, then a `uuid` column with the matched photo, then your columns. Rows that match no photo are kept, with no `uuid`.

To remove a table you made, select it in the **Schema** list and choose **Edit ▸ Delete Table…**. Undo brings the table back. Tables you import travel with **File ▸ Export ▸ Export Protos Data…** and **File ▸ Import ▸ Protos Data or Database…**.

## See your query history

**Query ▸ Show History** lists the newest statements you ran, each with its error and timing. The number of entries Protos keeps is set in [Settings ▸ Queries](settings.md#queries).

## Related pages

- [Shipped Queries](shipped-queries.md) lists the queries that come with Protos.
- [The Database](database.md) explains the tables, and the SQL functions for pictures.
- [Menu Commands and Shortcuts](reference-commands.md) lists every Query command.
- [Command-Line Commands](reference-cli.md) shows how to run SQL from a shell with `protos sql`.

**Context for an AI assistant**: [brief-sql.md](brief-sql.md)
