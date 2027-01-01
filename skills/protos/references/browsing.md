# Browsing Your Photos

> Look through your Apple Photos library in the Library tab: grid sizes and layouts, selection, the photo viewer, zoom, Info, Compare, and Back and Forward.

Applies to Protos 1.0.

The **Library** tab shows every photo in your Apple Photos library as a grid. In it you open a photo, zoom into it, compare photos and read what Protos knows about each one.

*Picture: The photo grid of All Photos; the status bar at the bottom says that three photos are selected.*

The first time you open a library, the grid is sorted oldest first and opens scrolled to your newest photos, as Apple Photos does. When **Continue where you left off** is on, in **Settings ▸ General ▸ Windows ▸ Last View**, the grid opens where you stopped.

## Arrange the grid

### Change the thumbnail size

To make the thumbnails larger or smaller, choose **View ▸ Zoom In** (⌘+) or **View ▸ Zoom Out** (⌘−). To go back to the default size, choose **View ▸ Default Size** (⌘0). You can also pinch on a trackpad, or hold ⌘ and scroll with a mouse.

Each step changes how many photos fit across, from 1 to 64. Tiles narrower than about 66 points are cropped to a square and sit edge to edge. Larger tiles show each whole photo inside a square cell while **Aspect Ratio Grid** is on, and a square crop while it is off.

The default size is in **Settings ▸ Grid & Thumbnails**. See [Settings reference](reference-settings.md).

### Show whole photos or square crops

Choose **View ▸ Aspect Ratio Grid**, or click its button in the toolbar. The tiles switch between whole photos and square crops, and Protos remembers your choice.

### Choose a layout

The **View** menu has seven layouts:

- **as Years** (⌃⌘1) shows one wide card for each year. The card's photo is that year's best by Apple's aesthetic score. Clicking a card opens that year's last month.
- **as Months** (⌃⌘2) shows a section for each month with its best photos. Clicking a tile opens the grid at that photo.
- **as Grid** (⌃⌘3) is the plain grid.
- **as One Photo** shows one photo at a time while a Curation or Data Quality tool is open. It has no keyboard shortcut. In Pairs it reads **as Pairs**, and in Duplicates and Match Imported Photos **as Groups**. To open a single photo anywhere else, see [Open a photo](#open-a-photo).
- **as One Group** shows one group at a time. It works only in Duplicates.
- **as Faces** (⌃⌘4) shows every face in the photos that the sidebar and the Filter Bar choose.
- **as Map** (⌃⌘5) shows the photos on a map. See [Places and the Map](places.md).

While a Curation or Data Quality tool is open, **as Years**, **as Months**, **as Faces** and **as Map** are dimmed. To use them, close the tool first.

To sort the grid, or group photos under headings, see [Sort and Group Photos](sorting.md).

## Select photos

| To | Do this |
|---|---|
| Select one photo | Click it. |
| Add or remove one photo | ⌘-click it. |
| Select a range | ⇧-click a photo. To extend the selection, press ⇧ with an arrow key. |
| Select the photos in an area | Drag from empty space. Each photo the rectangle covers lights up as you drag. |
| Select every photo in the result | Choose **Edit ▸ Select All** (⌘A). Photos in folded groups are left out. |
| Clear the selection | Choose **Edit ▸ Deselect All** (⇧⌘A), or click the empty space around a photo that is smaller than its tile, without holding ⌘ or ⇧. |
| Select a group, or the next group | In a grouped grid, choose **Edit ▸ Select Group** or **Select Next Group** (⌥↓). |

When you click an album, a sidebar row or a Data Quality fix, Protos selects the photo at the end it opens at, which is the last one under **Oldest First** (the default), so the arrow keys move through the grid at once.

Photos that a filter hides stay selected, and the status bar says so, for example "3 hidden by the filters". With the status bar hidden, the toolbar subtitle says it instead. A plain click, a plain arrow key, a drag or Select All replaces them.

To undo a change to a selection of several photos, choose **Edit ▸ Undo Selection** (⌘Z).

## Open a photo

Double-click a tile. You can also select it and press Return or Space, or choose **Image ▸ Open Photo** (⌘O). The photo opens in the viewer, in place of the grid.

- ← and → step to the previous and next photo. If you selected several photos, they step through those.
- Esc, Space or a double-click closes the viewer, and the grid returns with that photo selected.
- Videos play when you open them. Space plays and pauses. **Image ▸ Play Video** is ⌥Space. Videos do not zoom.

When you open a photo, Protos first shows the small copy it has on disk, then asks Apple Photos for the full original and swaps it in. Info's camera section says which one you see:

- "Original": the full original.
- "Downloading original 42 %": the original is on its way. A download that takes more than half a second also shows a "Downloading Original" label in the corner of the picture.
- "Smaller copy, original not available": the download failed. "Original Not Available" shows on the picture for three seconds.
- "Smaller copy, not in the System Photo Library": the original is not on this Mac, and only the System Photo Library downloads from iCloud.

The download goes through Apple Photos and uses your network. Moving to another photo cancels it.

### Zoom into a photo

In the viewer, the toolbar has a zoom slider with − and + buttons. **View ▸ Zoom In** (⌘+) and **Zoom Out** (⌘−) step through the sizes. **View ▸ Actual Size** (⌘0) shows one image pixel for each screen pixel.

You can zoom from the fitted photo up to 3 200 %. To zoom at the pointer, pinch, or hold ⌘ and scroll. To pan, drag. A two-finger double-tap zooms in and back out.

From 800 % up, **View ▸ Photo Overlays ▸ Pixel Grid** (⌘') draws a grid line around each pixel. ← and → return to the fitted size. Protos does not remember the zoom between photos.

## Read a photo's Info

To show or hide Info, choose **View ▸ Show Info** (⌘I), or click the info button in the toolbar. Info is a panel on the right, in the grid and in the viewer, and Protos remembers whether it is open.

*Picture: Info for three selected photos: a field the photos share shows its value, and a field where they differ reads Multiple Values, so an edit sets all three at once.*

Info shows the one photo you selected or opened, not the photo under the pointer. From the top, it shows:

- the title, caption, file name and date taken, and a thumbnail;
- the camera section, with lens, pixel size, file type, ISO, focal length, aperture and shutter;
- badges for flags that are true, such as HDR or Portrait;
- a round crop of each face. To see a face's details, click it;
- how a search matched this photo, and the search terms and keywords;
- the place and a map;
- **Apple's Measures**: each score with a marker on the library's histogram and "Higher than N % of the library". **Hide Histograms** turns the markers off;
- **AI Model Scores** and **AI Model Descriptions** from AI Studio;
- **Details**: everything recorded for the photo, grouped by source.

Apple Photos does not tell Protos a video's codec, frame rate or bit rate. To read them, run the Video Media Info task. See [Enrichments](enrichments.md).

With several photos selected, Info shows the values they share, and a value that differs reads "Multiple Values". The header says how many photos are selected and how many the filter hides.

## <a id="bursts"></a>Bursts

A burst is a run of photos taken in quick succession. Apple Photos shows one photo for a burst, its key photo or the frames you picked, and keeps the other frames out of the library view. Protos does the same: grids and counts show a burst as one photo, so a burst adds 1 to a count, or 1 for each frame you picked, not the number of all its frames.

A burst photo's tile has a Bursts symbol in its top-left corner. Pointing at it shows "Burst of N photos". The symbol is hidden on very small tiles and where tiles sit edge to edge.

To see the other frames:

1. Select a burst photo.
2. Choose **File ▸ Show All N Photos in Burst**, where N is the number of frames. The same command is in the context menu.
3. Protos opens a page titled **Burst** with every frame, oldest first. Frames are captioned **Key Photo** or **Picked**.
4. To return to the grid, click Back.

Info has a **Burst** row on a burst photo. Its link, for example **4 Photos**, does the same as the menu command. After it, Info says whether this frame is the **Key Photo**, **Picked** or **Not Picked**.

You cannot change which frames Apple Photos picks from Protos. A frame that is not picked has every action that writes to Apple Photos dimmed, with the reason "Not picked in this burst; pick it in Apple Photos first". Actions that stay inside Protos still work. To copy every frame into files, see [Include all photos of a burst](export.md#export-bursts).

## Compare photos

### <a id="compare-two-photos"></a>Compare photos side by side

1. Select two to nine photos in the grid.
2. Press C, or choose **View ▸ Compare Photos**. The photos open in Compare.
3. Choose **Grid** (the default), **Side by Side**, **Stacked** or **Overlay** in the toolbar. O switches to Overlay and back.

Side by Side shows the photos next to each other. Click one to make it the active photo. The keys for rating and answering then act on that photo.

Overlay stacks the second photo over the first in one frame. The opacity slider blends them and snaps to 0, 50 and 100 %. **View ▸ Comparison** sets the Overlay Size (Fit, Fill or Actual Pixels) and the Position (Center or a corner). To swap the photos, press \.

Zoom and pan are linked, so both photos show the same part of the scene. To return to the grid, press Esc, Space or C.

### Compare the details of several photos

1. Select two to ten photos.
2. Choose **View ▸ Comparison ▸ Compare Details**, or click the Compare Details button at the top of Info.

Compare Details shows one column per photo and one row per value from Info: title, caption, people, albums, GPS and keywords, then Apple's measures, AI model scores and details. **File Metadata** at the end is what the photo's own file says. It reads "Not Read" until [Photo File Info](enrichments.md) has read the file. **Only Show Differences** hides the rows that match. In each quality row that differs, the best value is bold. To open a photo, double-click its thumbnail. To take a photo out of the table, click the × on its thumbnail, or choose it under **View ▸ Comparison ▸ Remove from Comparison**; at least two photos stay.

## Go back and forward

Choose **Go ▸ Back** (⌘[ or ⌘←) or **Go ▸ Forward** (⌘] or ⌘→). The ‹ and › buttons are right after the sidebar button in the toolbar. To see a list of up to 15 pages, hold one of the buttons.

Back and Forward move between pages: the four tabs, an Analytics page, an open photo and Compare. They do not undo changes to filters, sorting or selection. For those, use **Edit ▸ Undo**.

In a text field, ⌘← and ⌘→ move to the start and end of the line, and ⌘[ and ⌘] still go back and forward.

## Wait for photos to load

When the grid takes more than a second to show a new list of photos, it says "Loading photos…". After three seconds, the grid also says why it takes long, for example that the library is still being read. You can click something else while you wait.

## Read the status bar

The status bar is one slim line under the window's content. To show or hide it, choose **View ▸ Show Status Bar**. A part with nothing to say is left out, and each part is a button that takes you to more:

| Part | What it shows | What a click does |
|---|---|---|
| **x of y selected** | The Library selection, in the Library | Goes to the Library. |
| **n hidden by the filters** | Selected photos that the filter hides, in the Library | Clears the filters. |
| **n changes to write** | Changes that wait to be written to Apple Photos | Shows those photos. See [Write Changes to Apple Photos](write-back.md). |
| The running task | Its name, or a count such as "3 tasks running" | Opens Background Tasks. |
| **n rows, 12 ms** | The last result, or **Query failed**, in Data Studio | Keeps you in Data Studio. |
| **n out of date** | Prepared results that are out of date | Opens a list of them. See [Refresh results that are out of date](data-quality.md#refresh-results-that-are-out-of-date). |
| **n errors** | Errors in the Console that you have not seen | Opens the Console at its errors. |
| **Sample of 1 000 of n photos** | In the free version, after you close the strip at the top | See [Buying Protos](license.md). |

The status bar also reports what some commands just did, for example "3 added to "Trip", 2 already in it" after **Add to Album**, or how many photos you hid.
