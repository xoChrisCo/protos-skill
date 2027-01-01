# Albums and Smart Albums

> Keep sets of photos in Protos: albums you fill by hand, Smart Albums that fill themselves from filters, and the albums that come from Apple Photos.

Applies to Protos 1.0.

An album is a named set of photos. Albums are in the **Albums** section of the Library sidebar. Protos has three kinds. An **Album** holds the photos you put in it. A **Smart Album** keeps a set of filters and shows every photo that matches, now and later. An **AI Album** holds what an AI model found in your photos, and has a sidebar section of its own. The albums from your Apple Photos library are in the same list.

*Picture: An album open in the Library, its photos in the grid and the album selected in the Albums section of the sidebar.*

Changes you make to an album from Apple Photos wait in **Changes to Write** until you write changes to Apple Photos. An album you make in Protos goes to Apple Photos only when you choose **Add to Apple Photos…**, or when you make it with **File ▸ New Album in Apple Photos…**. See [Change an album from Apple Photos](#change-an-album-from-apple-photos).

## Make an album

1. Optional: select the photos you want to start with.
2. Choose **File ▸ New Album…** (⌘N). With photos selected, the item reads "New Album with Selection".
3. Type a name. The sheet suggests "Untitled Album".
4. Choose **Album**, then choose whether it starts with the selected photos or with none.
5. Click **Create Album**. The album appears in the **Albums** section of the sidebar, which opens and scrolls to it.

## Make a Smart Album

1. Choose **File ▸ New Smart Album…** (⌥⌘N).
2. Type a name. The sheet suggests "Untitled Smart Album".
3. Set the filters in the Filter Builder. To start from the filters that are on in the window, click **Use Current Filters**. The count at the bottom shows how many photos match. See [Filters](filters.md).
4. Click **Create Smart Album**.

A Smart Album keeps the filters, the sort and the search, but not the selection. It fills itself each time you open it. A Smart Album can use a saved query, an album or another Smart Album as a filter, but not itself.

To change the filters later, right-click the Smart Album in the sidebar and choose **Edit Smart Album**.

To make an AI Album, choose **AI Album** in the New Album sheet. See [AI Albums](ai-albums.md).

## Add or remove photos in an album

Do one of these:

- Drag photos from the grid, the filmstrip or One Photo onto the album's row in the sidebar.
- Select photos and choose **Image ▸ Add to Album**. The menu lists the last four albums you used, then every album, with folders as headings. **New Album with Selection…** is at the top.
- To file the selection in the album made in Protos that you used last, choose **Image ▸ Add to Last Album** (⌃⌘A).

While you drag, the photos you picked up dim in the grid. An album that can take them lights up in the accent color, and its count reads "+3", the number of photos it would add. A Smart Album, or an album that already holds every dragged photo, shows the no-drop pointer and stays unlit.

After a drop, the row keeps "+3" for 2 seconds. The status bar then says what happened, for example "3 added to "Trip", 2 already in it". **Image ▸ Add to Album** reports the same way.

To take photos out of an album, open the album, select the photos and choose **Image ▸ Remove from "Trip"** (⌫), where Trip is the open album's name. Outside the album, **Image ▸ Remove from Album ›** lists the albums that hold the selection. The photos stay in your library.

### Add photos to an album while you review

Most review tools have an **Add to Album** slot in their answer bar (A), which files the selected photos in an album without answering them. See [Add photos to an album while you review](curating.md#add-photos-to-an-album-while-you-review).

## Open, rename, duplicate or delete an album

A plain click on an album shows its photos. To add the album as a filter to the filters you already have, ⌘-click it. See [Show the photos of a row](sidebar.md#show-the-photos-of-a-row).

Right-click an album for **Add as Filter**, **Rename**, **Duplicate** and **Delete**. **Delete** appears only for albums that are not in Apple Photos. Smart Albums and AI Albums also have **Duplicate as Album**, which turns their current photos into a fixed album.

The ⋯ menu in the header of the Albums section has **Sort By**, with Custom Order, Name, Newest First and Photo Count. Your own albums come first, then the albums from Apple Photos, each by name until you choose another order. A long list folds to its first rows, with a "Show N More" row.

### See which albums hold a photo

A photo can be in any number of albums. To see them, select the photo and choose **File ▸ Show in Album**. The menu lists the albums that hold it. To open one with that photo shown, choose it.

### Set an album's cover

Open an album or Smart Album of your own, select a photo and choose **Image ▸ Make Album Cover** (⇧⌘K). The photo becomes the album's picture.

### Show a photo in All Photos

Choose **File ▸ Show in All Photos**, or right-click a photo and choose **Show in All Photos**. Protos leaves the album, clears the search and filters, and selects the photo in All Photos. Locked filters stay, and Protos asks first if they hide the photo. **Edit ▸ Undo** takes you back in one step.

## Make an album match the filters

**Update Album from Filter** changes the open album to hold what the Filter Bar shows. Use it when you have filtered an album down to what it should hold. It uses every filter in the bar, whichever one you right-click.

1. Open an album and add filters. See [Filters](filters.md).
2. Right-click a filter in the Filter Bar, or open the **Filter** menu, where the item follows **Filter Builder…**.
3. On an Album, choose **Update Album: Remove 12 Photos**. On a Smart Album, choose **Add Filter to Smart Album**, or **Add 3 Filters to Smart Album**.

The filters clear, except locked ones, and the grid stays as it was. **Edit ▸ Undo** restores the album and the filters in one step.

- An Album loses the photos the Filter Bar hides. Photos hidden only by the Global Filter or by the free version's limit stay in the album.
- A Smart Album adds the filters to its rule. Its sort does not change.
- A Smart Album takes all the filters or none. If the bar holds something it cannot keep, such as a click through from an Analytics chart, a review's answer, a second search or a search by meaning, the item is dimmed and names that filter.

An album from Apple Photos can be updated. The change is saved in Protos and waits in **Changes to Write** until you write changes to Apple Photos. An AI Album and an Apple Photos Smart Album cannot be updated: in the **Filter** menu the item is dimmed for them, and the right-click menu leaves it out.

## Albums from Apple Photos

Your Apple Photos albums, Smart Albums and folders come into Protos when it opens or updates the library. See [Updating from Apple Photos](updating.md). Unlike your own albums, they cannot be deleted or given a cover, and **Add to Last Album** skips them.

A folder holds albums and opens or closes. It is not a set of photos.

An album you delete in Apple Photos also goes from Protos at the next update, even one you made in Protos and added to Apple Photos. It stays only if a change you made to it still waits to be written. Then it is marked "Deleted in Apple Photos; kept here and will not sync". If you renamed an album in both places, your name stays and waits in **Changes to Write**: writing it keeps your name, and **Revert Change** in the Write Changes review takes the one from Apple Photos.

### Change an album from Apple Photos

You can add photos to an Apple Photos album, remove them, and rename or move the album. Each change is saved in Protos at once and waits in **Changes to Write** until you choose **File ▸ Write Changes to Apple Photos…**, which makes the same change in Apple Photos. Meanwhile the album has the color of your own albums and a mark, a pencil after a rename or move and an up arrow after photos are added or removed, whose tooltip says what changed, such as "Changed here: 12 added, 3 removed, renamed". See [Write Changes to Apple Photos](write-back.md).

To undo the changes, choose **Revert Album** in the album's menu.

An album you make in Protos is not in Apple Photos. To add it there, choose **Add to Apple Photos…**; the next write then creates the album and its folders. An AI Album or a Smart Album cannot be added this way, because Apple Photos cannot take one from another app: duplicate it as an album, then choose **Add to Apple Photos…** for the copy. A Smart Album that came from Apple Photos cannot be renamed or moved in Protos, and nothing about it is written. See [What Protos cannot write](write-back-reference.md#what-protos-cannot-write).

### Use a Smart Album from Apple Photos

An Apple Photos Smart Album shows the photos its rules match. Protos reads rules for favorites, videos and screenshots, having a location or not, people, albums and date ranges, and no others. A Smart Album with a rule Protos cannot read is dimmed with a warning, because it works only in Apple Photos.

You cannot edit an Apple Photos Smart Album. To get one you can edit, choose **Duplicate Smart Album**, which makes a Smart Album of your own with the same rules.

## <a id="temporary-albums"></a>Temporary Albums

**Temporary Albums** in the sidebar lists the albums that Protos opened for you without saving them: a photo card in Analytics, or an Advanced Search, can open as such an album. Protos keeps the last 100. **Keep Search History** in **Settings ▸ Search** also decides how long an Advanced Search stays: with Never it is not kept, and with For a Month or For a Year it goes when you have not opened it for that long. **Clear Search History…** removes the Advanced Searches, not the albums from Analytics. Each time you open a temporary album, its search runs again.

To keep a temporary album, open it and choose **File ▸ Save Album…** (⌘S). It becomes a Smart Album with the same filters and order.
