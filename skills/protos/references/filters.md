# Filters

> Narrow the Library with filters: the Filter Bar, the Filter Builder, filters written from a description, and the Global Filter that hides photos from the whole app.

Applies to Protos 1.0.

A filter keeps the photos that match a condition. Filters stack, and each one narrows the result further. The filters in use show in the Filter Bar, under the toolbar of the **Library** and **Analytics** tabs. The Library, Analytics and exports use the same filters, except that Analytics ignores a saved query, a tool or a sidebar row you opened with a plain click, unless the row is an album in **Albums** or a trained AI Album.

## Use the Filter Bar

To show or hide the Filter Bar, choose **View ▸ Show Filter Bar** (⌥⌘P). On All Photos with no filter applied, the bar shows only **+ Filter** and the Write Filters from a Description button (a wand). Every filter in the bar narrows the result, and the color of its symbol shows where it comes from.

The bar has these parts:

| Part | What it does |
|---|---|
| First item | Names the set you are filtering: All Photos, an album, a saved query or a review. To filter another set with the same filters, choose it from the item's menu. |
| A filter | Shows its name, its value and a running count. To change it, click it; a score opens its histogram. To remove it, click its −. |
| + | Adds a filter. See [Add a filter](#add-a-filter). |
| Pencil | Opens the Filter Builder. It appears once a filter is applied. See [Combine filters in the Filter Builder](#combine-filters-in-the-filter-builder). |
| Clear Filters | Removes every filter and keeps the album or query you started from. In an album with no filter added, it shows All Photos instead. |

If a result is empty, the grid names the filter that emptied it and offers to remove that filter.

To make an open album hold what the Filter Bar shows, see [Make an album match the filters](albums.md#make-an-album-match-the-filters).

## Add a filter

Do one of these:

- Click + in the Filter Bar, or choose **Filter ▸ Search Filters and Fields…** (⌃⌘E), which also shows the bar if it is hidden.
- ⌘-click a row in the sidebar.
- Choose **Filter ▸ Add Filter**.
- Type in the toolbar search. Its suggestions include filters. To add one, choose it.

The list of filters and fields opens with **Recent** open and the other sections folded. Type to search, and press Return for the first match. What a choice in the list does depends on the row:

- A filter is added at once.
- A score opens its histogram; drag across it to set a range. See [Narrow a score to a range](scores-and-colors.md#narrow-a-score-to-a-range).
- A field opens the Filter Builder with a new line, ready for its value.
- A row with a checkmark is already a filter. To take that filter away, choose the row.

**Filter Builder…** at the foot of the list opens the Filter Builder.

A plain click on a sidebar row does not add a filter. It replaces all filters with that one row. **Edit ▸ Undo Replace Filters** brings the earlier filters back. To keep your filters when you click another row, turn on **Filter ▸ Lock Filters**.

## Combine filters in the Filter Builder

The Filter Builder is the full filter editor. To open it, choose **Filter ▸ Filter Builder…** (⌥⌘E), or click the pencil in the Filter Bar.

*Picture: The Filter Builder sheet in its Builder view: the set, the sort, and the rows of filters with how they combine.*

*Picture: The Filter Builder switched to SQL: the same filters written as the SQL condition Protos runs, which you can edit by hand.*

1. To add a line, click + at the bottom, then type in **Search Filters and Fields** to find a sidebar row or a field, such as a camera, a width, a score, a person or a keyword.
2. Choose how the line tests the field. The choices depend on the field: a number can be at least, at most or between; text can contain, begin with or be empty; a date can be before, after or in the last few weeks.
3. Choose All, Any or None at the top. The group then reads, for example, "Match All of these filters".
4. Optional: to make a group inside a group, select lines and choose **Group These** (⌥⌘G). **Ungroup** (⌥⇧⌘G) reverses it.
5. Click **Apply**. Nothing changes in the window until you do.

The sheet has two panes, **Builder** and **SQL**, and shows one at a time. To switch between them, press ⌃⌘1 or ⌃⌘2. The SQL pane shows the same filters as a SQL condition, such as `photo.face_count > 2`, and you can type a condition there too. An AI Album's score reads as `photo.` and its name, such as `photo.sensitive`; see [Scores in a condition](#scores-in-a-condition). Protos turns a condition you type back into lines where it can. Anything it cannot read stays as a "SQL Condition" line.

To see the filters in use as SQL, choose **Filter ▸ Show as SQL**.

The Filter Builder also has a Sort row. See [Sort by several levels](sorting.md#sort-by-several-levels).

## Write filters from a description

**Write Filters from a Description** turns a sentence into filters: you describe the photos you want, and a language model writes the filters.

*Picture: The popover for writing filters from a description: a field to describe the photos you want, whether to replace or add to the filters, Examples, and a menu with Copy Context for AI and Paste Answer from AI.*

1. Choose **Filter ▸ Write Filters from a Description…** (⇧⌘L), or click the wand button at the end of the Filter Bar. The Filter Builder has the same button.
2. Type what you want, for example "favorites that are not screenshots".
3. Choose a **Mode**: **Replace Filters**, **Add to Filters** (all must match) or **Add as Alternative** (any may match).
4. Choose a model.
5. Click **Write Filters**. The new filters appear in the bar.

To put back the filters you had, choose **⋯ ▸ Undo Write Filters**.

Protos checks that the filters work before it applies them. If they do not, Protos asks the model again, up to the Retry setting. See [AI Helpers](ai-helpers.md). If every try fails, the bar says so and offers **Try Again**. Read what the model wrote before you rely on it.

**Write Filters** is dimmed when no model is available or you have typed nothing. The model and the Retry setting are under AI Helpers in **Settings ▸ Models**. To use a chatbot of your own instead, choose **⋯ ▸ Copy Context for AI**, which copies a prompt, and then **Paste Answer from AI**, which reads the chatbot's reply back as filters.

While filters are locked, the Filter Bar's wand writes nothing, so turn off **Filter ▸ Lock Filters** first. In the Filter Builder, **Replace Filters** does replace locked filters when you click **Apply**.

## Filter by Apple's Search Terms

**Apple's Search Terms** is a field that filters on the words Apple Photos can find a photo by, such as what is in it, people, places and dates. Info lists a photo's words in its **Apple's Search Terms** section.

1. Click + in the Filter Bar, type "search terms", then choose **Apple's Search Terms**. The Filter Builder opens with a new line.
2. Choose terms from the value list. While Protos reads the terms, the list shows "Loading Terms…". The list shows every term and how many photos have it, commonest first.
3. Keep **includes any of**, or choose **includes all of**, **includes none of**, **has any** or **has none**.
4. Click **Apply**.

The field leaves out file names and the text that Apple Photos read in pictures. For that text, use the **Text in Photo** field. The list holds every term in your library. A word that is not in it finds nothing; search for it instead. See [Search](search.md).

## Show only your Personal or Shared Library

If your Photos library has a Shared Library, choose **Filter ▸ Both Libraries**, **Personal Library** or **Shared Library**. When there is no Shared Library, these items are dimmed.

## Scores in a condition

An AI Album's score reads as `photo.` followed by the album's name in the sidebar, or by its recipe's name. In the SQL pane and in the Global Filter, `photo.sensitive` is the score of Sensitive Photos.

- A recipe with steps, such as Sensitive Photos (steps 0 to 8), compares in steps. `photo.sensitive_step >= 7` keeps what the album shows at steps 7 and 8, because it uses the album's own edges.
- A plain score compares on 0 to 100: `photo.funny >= 80`.
- Every score reads in SQL as the app shows it. Most run from 0 to 100, and some of Apple's go below 0, such as Noise, from −100 to 0; see [Apple's quality scores](glossary.md#apples-quality-scores). A range that reads 80–100 on Overall Aesthetics is `photo.aesthetics >= 80` in SQL. Don't multiply a score by 100.

## Hide photos from the whole app with the Global Filter

The **Global Filter** leaves photos out of the whole app: the grid, albums, counts, maps, Analytics, exports and Data Studio. Changes you made to those photos are not written to Apple Photos until the filter lets the photos in again. Use it for a rule such as "only photos after 1994". An album, person or place whose photos are all left out says so, and **Show Global Filter in Settings** opens the filter.

*Picture: The Global Filter in Settings, General: the condition that hides photos from the whole app, and how many photos it keeps.*

In the free version the Global Filter is locked to a sample of 1 000 photos. **Settings ▸ General** reads "In the free version the Global Filter is locked to 1 000 photos; unlock Protos to use it." To use it, unlock Protos from **Settings ▸ General ▸ Purchase** or with **Unlock All Photos…** in the strip at the top of each tab. See [Buying Protos](license.md).

1. Open **Settings ▸ General** and find **Global Filter**.
2. Type a SQL condition after the grayed "SELECT * FROM photo WHERE", for example `year > 1994`, or `photo.sensitive_step < 7` for a score. To include every photo, leave the field empty.
3. Click **Apply**. The readout says "Included: N of M photos".

To have Protos write the condition, click the wand beside the **Condition** field (⇧⌘L), describe the photos to keep, click **Write SQL**, then click **Apply**. **Copy From** copies the filters in the Filter Bar, or a saved query, into the field. Later changes to those filters or that query do not change the Global Filter.

Some conditions behave differently:

- A condition on an AI recipe's score does not hide photos that have no value for it. A condition on an Apple score, such as `photo.aesthetics`, does.
- Protos refuses a condition that has a semicolon or a comment. The last good condition stays in force, and a red line says why.
- If a condition matches no photo, Protos asks "Leave out every photo?" before it applies it, because the Library, Analytics and Data Studio would be empty. To apply the condition anyway, click **Apply Anyway**.

While a Global Filter is on, a filter mark sits on All Photos in the sidebar and on the first item of the Filter Bar, when the bar has one. Its tooltip says how many photos are left out. To open the setting, click the mark.

**Context for an AI assistant**: [brief-filter.md](brief-filter.md)
