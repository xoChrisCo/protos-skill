# Sort and Group Photos

> Sort the Library grid by date or score, sort by up to four levels with Advanced Sort, save a sort to the Sort menu, and group photos under headings.

Applies to Protos 1.0.

The grid of the **Library** tab can be sorted by date, by a score or in several levels, and in some places grouped under headings. To choose an order, choose **View ▸ Sort By**, or use the Sort pull-down menu in the toolbar. For the grid's size and layout, see [Browsing Your Photos](browsing.md).

*Picture: The Filter Builder sheet, where Advanced Sort sets the order: a Sort row with Date and Oldest First, and the filters under it.*

## <a id="sort-the-grid"></a>Sort the grid

Choose **View ▸ Sort By**, or use the Sort pull-down menu in the toolbar. The orders are:

- **Oldest First** and **Newest First**.
- **Highest Score First** and **Lowest Score First**, which sort by one score. The default score is Overall Aesthetics, Apple's rating of how good a photo looks. **Rank By** picks another score, and the menu names the score in use.
- **Shuffled**.
- **Most Relevant First**, only while you search.
- **Nearest First**, only in a landmark search.
- **Best Match First** and **Weakest Match First**, on a person's row or **Dominant Colors**. Best Match First is the default there.
- **Album Order**, in a search album you have not saved.
- **Most Confident First**, on a fix's suggestions.

To go back to the default order, choose **Reset Sort**.

A plain click on a score row in the sidebar also sorts the grid by that score, highest first, so the best photos are at the top. **Low Light**, **Blurry** and **Badly Exposed** start with the lowest, hue rows start at red, and **White Balance** starts with the photos farthest from neutral. Choosing an order from **View ▸ Sort By** replaces that order. See [Narrow a score to a range](scores-and-colors.md#narrow-a-score-to-a-range).

## Sort by several levels

**Advanced Sort** orders photos by up to four levels. Photos that tie on one level are sorted by the next level, and then newest first.

1. Choose **View ▸ Sort By ▸ Advanced Sort…**, or the same item in the Sort pull-down menu in the toolbar. The Filter Builder opens on its Sort row.
2. Choose what the first level sorts by, and which way it runs. For the biggest files first, choose **File Size** and **Highest First**.
3. To add a level below a level, click its +. To remove a level, click its −. To move a level, drag it.
4. Click **Apply**. The grid is sorted by your levels.

In every level, photos with no value or with empty text go last. If the field a level sorts by no longer exists, Protos dims that level and skips it.

While a custom sort is in use, **Advanced Sort…** has a checkmark. Choosing a plain order or **Rank By** replaces every level, and **Reset Sort** clears them. **Edit ▸ Undo** brings the levels back.

A [review of an AI Album](ai-albums.md#review), a Tool and the Faces layout keep their own order, so **Advanced Sort…** is dimmed there.

## Save a sort

A saved sort is a custom sort that you keep as an item in the Sort menu. Saved sorts show in every library, and you can keep 10 of them. A saved sort is dimmed in a library that does not have the score its first level sorts by.

1. Set up the sort in the Filter Builder's Sort row. See [Sort by several levels](#sort-by-several-levels).
2. Click **Save to Sort Menu…** under the last level.
3. Type a name. The name starts as a summary of the sort.
4. Click **Save**. The sort is saved even if you then cancel the Filter Builder.

**Save to Sort Menu…** is dimmed in these cases:

- The sort is Default Sort.
- The sort is one plain order.
- The first level works only in the current place.
- You already have 10 saved sorts.
- A level is dimmed because its field no longer exists.

### Use a saved sort

Saved sorts appear in a **Saved Sorts** section of the Sort pull-down menu and of **View ▸ Sort By**. To use a saved sort, choose it. The album or page you are in keeps a copy of it, so changing the saved sort later does not change the order there.

### Rename, reorder or delete saved sorts

1. Choose **Manage Saved Sorts…** in the Sort menu.
2. Rename a sort, drag it to a new place, or click its trash can.
3. Click **Save**.

To delete a saved sort faster, hold ⌥ while the menu is open and choose **Delete "name"**. **Edit ▸ Undo** brings it back.

Exporting, importing and resetting settings all include your saved sorts.

## Group photos under headings

The **Group By** section of **View ▸ Sort By** puts photos under headings. In Data Quality, for example, each heading is a fix Protos suggests, so you can answer the whole group at once. Group By works on a Data Quality row, in a review, on an AI Studio row and in Assign Ratings. Everywhere else it is dimmed, with the reason "Only in a review, a Data Quality row or an AI Studio row". See [How Data Quality Works](data-quality.md#group-a-problems-photos).

Each heading has a checkbox that selects the group, and a triangle that folds it. **View ▸ Groups ▸ Collapse Group** (⌥←), **Expand Group** (⌥→), **Collapse All Groups** and **Expand All Groups** do the same from the menu. **Edit ▸ Select All** skips folded groups.
