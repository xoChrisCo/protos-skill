# The Sidebar

> The Library sidebar lists ways to narrow the grid: your ratings, pinned rows, albums, people, places, cameras, media types and more.

Applies to Protos 1.0.

The Library sidebar lists ways to narrow the grid, and every row shows how many photos it holds. It is the column on the left of the **Library** tab. Its rows include the scores that Apple Photos computes for each picture and never shows, and the colors Protos measures itself; those rows are explained in [Scores and Colors](scores-and-colors.md).

To hide or show the sidebar, choose **View ▸ Hide Sidebar** (⌃⌘S). To find a row by name, choose **View ▸ Sidebar Row ▸ Search Sidebar** (⌥⌘J).

## Show the photos of a row

Click a row, and the grid shows only the photos that match it. A plain click makes that row the only row filter, so it also clears the search, the years and any other filter. When **Filter ▸ Lock Filters** is on, Protos keeps your current filters when you click a row. See [Filters](filters.md).

*Picture: The About popover of the Favorites row in the sidebar, opened from its info button: what the row shows and where its photos come from.*

To combine rows, ⌘-click them. "Favorites" and "Closed Eyes" together show the photos that are both. A second camera shows photos from either one, and a second place or rating replaces the first. Rows in use are bold and have a ⊖. To take a row out again, ⌘-click it or click its ⊖.

A row's count is the number of photos a plain click on that row would show. **All Photos** shows the whole library, except photos you hid and what a search, the years, the Global Filter or your choice of Personal or Shared Library leaves out.

## Sidebar sections

By default, the sidebar has these sections, from the top. All Photos and Rating always come first. After **Pinned**, the other sections run A to Z by name.

| Section | What it holds | More |
|---|---|---|
| All Photos | The whole library. It has no heading. | |
| Rating | A row of stars directly under All Photos. It has no heading. | [Rating](#rating) |
| Pinned | Shortcuts to rows from other sections | [Pinned](#pinned) |
| Added By | Who added each photo to a Shared Library | [Added By](#added-by) |
| AI Albums | What AI models find in your photos, with an album for each [recipe](recipes.md) you run | [AI Albums](ai-albums.md) |
| Albums | Your albums and the albums from Apple Photos | [Albums and Smart Albums](albums.md) |
| Apple Photos Qualities | 28 of the 32 measures Apple Photos computes, and **Closed Eyes** | [Apple Photos Qualities](scores-and-colors.md#apple-photos-qualities) |
| Camera | Cameras, lenses and exposure settings | [Camera](#camera) |
| Colors | Measures Protos computes from the pixels | [Colors](scores-and-colors.md#colors) |
| Curation | The tools that sort, rate, rank, tag, file and caption photos | [Curation Tools](curating.md) |
| Data Quality | The problems Protos finds, and their fixes | [How Data Quality Works](data-quality.md) |
| Media Types | Photos and videos by type | [Media Types](#media-types) |
| People | People, a category from Apple Photos | [People](people.md) |
| Places | Places, a category from Apple Photos | [Places and the Map](places.md) |
| Shape | Photos by the ratio of width to height | [Shape](#shape) |
| Sources | The app that brought each photo in | [Sources](#sources) |
| Temporary Albums | Your last 100 searches and photo lists, until you save them as albums. **Keep Search History** in **Settings ▸ Search** can remove searches earlier | [Temporary Albums](albums.md#temporary-albums) |
| Trips | The trips Apple Photos found | [Trips](#trips) |
| Utilities | Favorites, Hidden in Protos, Changes to Write and other lists | [Utilities](#utilities) |

Some sections show only when they have something in them. Camera needs photos with a camera model, Added By needs a Shared Library, and Trips needs trips that Apple Photos found. To see a section even when it is empty, turn off **Hide When Empty** for it in **Settings ▸ Library Sidebar**.

When you first open Protos, only **Pinned** is open, and the other sections are closed. To open or close a section, click its chevron. A long section shows its first rows and a "Show N More" row.

Your section order, and which sections are open, apply to every library you open. To change the order, open **Settings ▸ Library Sidebar**. That pane lists every section except All Photos and Rating. See [Settings reference](reference-settings.md).

## Rating and Pinned

### <a id="rating"></a>Rating

*Picture: The rating bar under All Photos in the sidebar: a trash can for photos marked for deletion and five stars, each with its count of photos.*

**Rating** is one row of seven cells under **All Photos**: **Marked for Deletion** (the trash), **Unrated**, and **1** to **5 Stars**. Each cell is a filter and shows how many photos it holds. The Rating row has no heading and no ⋯ menu, and it cannot be folded or pinned. **Settings ▸ Library Sidebar** does not list it.

To rate photos from the sidebar:

1. Select photos in the grid.
2. Drag them onto a cell of the Rating row. A star gives the photos that rating, **Unrated** clears their rating, and the trash marks them for deletion.

Each drop is one step for **Edit ▸ Undo**.

You can also rate the selected photos with the keyboard. Press 1 to 5 to give a rating and 0 to clear it. Press ⌘⌫ to mark a photo for deletion, or to unmark it. **Image ▸ Rating** has the same ratings, and **Image ▸ Mark for Deletion** marks or unmarks the photo.

A rating reaches Apple Photos when you write changes; see [Star ratings](write-back-reference.md#star-ratings). Marked for Deletion deletes nothing. It is a mark you can filter on. The mark replaces the photo's stars, and removing it does not bring back stars you have not written to Apple Photos; **Edit ▸ Undo** does.

### <a id="pinned"></a>Pinned

**Pinned** holds shortcuts to rows from other sections. It starts with **Favorites**, **Forgotten Gems**, **Named Person**, **Overall Aesthetics**, **Videos**, **Wrong Face**, **Duplicates**, **Has Birth Date**, **No Location**, **Rotated** and **Accidental Shots**, in that order. After them come the AI Albums **AI Image**, **Funny**, **Kids' Art**, **Old Prints**, **Sensitive Photos**, **Stereotype** and **Style**. A starting row that your library does not have yet shows once it does.

To pin a row, such as **Timing** from Apple Photos Qualities, right-click it and choose **Pin**, or choose **View ▸ Sidebar Row ▸ Pin or Unpin Row**. The row keeps its name, icon and range, and stays in its own section too. In Pinned, it goes after the starting rows, with your other pins in order of name. Once you drag a row in Pinned, your order stays, and rows you pin later go to the end. To take a row out of Pinned, right-click it and choose **Unpin**. You can unpin the starting rows too.

## Category sections

To show the photos of a row in one of these sections, click the row. To add another row to the ones in use, ⌘-click it. See [Show the photos of a row](#show-the-photos-of-a-row).

### <a id="added-by"></a>Added By

The **Added By** section shows only when your library has a Shared Library. It has a row for each participant: You first, then the others by number of photos. A participant with no name in Apple Photos reads "Unnamed Participant", with a number when there are two or more. For a photo in the Shared Library, Info shows the same name on an **Added By** row.

### <a id="camera"></a>Camera

The **Camera** section lists what the camera recorded. It shows only when some photo has a camera model. It has these rows:

- A parent row for each kind of camera, with the cameras of that kind under it: Phones, Mirrorless Cameras, DSLRs, Compact Cameras, Video Cameras, Action and 360 Cameras, Smart Glasses, Drones, Scanners, and Tablets and Computers. Cameras that Protos has not sorted yet are under **Unsorted**.
- A row for each camera model and each lens, most photos first.
- **Flash Fired**.
- **ISO**, **Focal Length**, **Aperture** and **Shutter Speed**. You can narrow each of these to a range, like the score rows. See [Narrow a score to a range](scores-and-colors.md#narrow-a-score-to-a-range).

Photos with no camera model are in **Data Quality ▸ No Camera**, except photos you received. See [Cameras](cameras.md).

### <a id="media-types"></a>Media Types

The **Media Types** section has these rows:

| Row | What it lists |
|---|---|
| Videos | Videos rather than still photos |
| Selfies | Photos taken with the front camera |
| Live Photos | Live Photos, with the moments before and after the shot |
| Portrait | Photos with a depth map, as taken in Portrait mode |
| Panoramas | Panoramas |
| Time-lapse | Time-lapse videos |
| Slo-mo | Slow-motion videos |
| Cinematic | Videos shot in Cinematic mode, with a depth map |
| Bursts | Photos taken as part of a burst |
| Screenshots | Screenshots saved on an iPhone, iPad or Mac |
| Screen Recordings | Recordings of an iPhone, iPad or Mac screen |
| Animated | Animated images such as GIFs, and looping videos |
| RAW | Photos stored as a RAW file |
| Dual Capture | Videos recorded with the front and back cameras at once |
| HDR | Photos stored with high dynamic range |
| Long Videos | Videos 5 minutes or longer |
| High Frame Rate | Videos at 48 fps or more, apart from Slo-mo |
| Silent Videos | Videos with no sound track |

Long Videos, High Frame Rate and Silent Videos stay empty until the Video Media Info task has read the videos. See [Enrichments](enrichments.md).

### <a id="shape"></a>Shape

The **Shape** section groups photos by the ratio of width to height (width ÷ height, so 1.50 is 3:2 landscape and 0.67 is 2:3 portrait). The shapes are fixed, and every photo falls in exactly one:

| Shape | Width ÷ height |
|---|---|
| **Panorama** | 2.00 and up |
| **Landscape** | 1.05 up to 2.00 |
| **Square** | 0.95 up to 1.05 |
| **Portrait** | 0.50 up to 0.95 |
| **Vertical Panorama** | under 0.50, such as tall panoramas and iPhone screenshots |

A row's tooltip gives its range. The section is hidden when the library's metadata has no ratios.

For a split of your own, write a query in **Data Studio** on the `aspect_ratio` column. For example, this finds photos close to 16:9, either way round:

```sql
SELECT uuid, aspect_ratio FROM photo
WHERE aspect_ratio BETWEEN 1.74 AND 1.82
   OR aspect_ratio BETWEEN 0.55 AND 0.575
```

### <a id="sources"></a>Sources

The **Sources** section sorts photos by the app that brought them in. It has a row for each kind of source, with a row for each app under it, most photos first. A kind with no photos is not shown. The kinds are:

| Row | What it lists |
|---|---|
| Received | Photos people sent you. **Shared with You** comes first under it. See [Received Photos](received-photos.md). |
| Saved | Photos saved from an app such as a browser or mail |
| Camera Apps | Photos from a camera app such as GoPro, DJI or Canon Camera Connect |
| Other Apps | Photos from any other app |
| Edited in Other Apps | Photos last edited in an app other than Apple's Camera and Photos, with a row per app |

### <a id="trips"></a>Trips

The **Trips** section lists the trips Apple Photos found in your library, newest first. Protos does not make or change trips. It reads them from Apple Photos when it opens or updates the library, and the section shows only when Apple Photos found some. See [Updating from Apple Photos](updating.md).

A row is named for the trip's places and year, such as "Japan 2019". When two trips have the same name, Protos adds the start month ("Oslo Jun 2023"), and then the days. A trip with no places uses Apple Photos' date line. Short trips are listed too.

A long list shows the 10 newest trips and any trips in use. To see the rest, click the "Show N More" row.

### <a id="utilities"></a>Utilities

The **Utilities** section has these rows:

| Row | What it lists |
|---|---|
| Favorites | Your favorites in Apple Photos, with the changes you made in Protos that wait to be written |
| Hidden in Protos | Photos you hid in Protos. Apple Photos still shows them until you write the hide. |
| Changes to Write | Photos with changes waiting to be written to Apple Photos. See [Write Changes to Apple Photos](write-back.md). |
| Captured by Me | Photos and videos you took yourself, as Apple Photos counts them |
| Identity Documents | ID cards, passports, driving licenses and visas Apple Photos found |
| Receipts | Receipts Apple Photos found |
| Handwriting | Photos of handwriting |
| Illustrations | Drawings, diagrams and other illustrations |
| Documents | Photos of documents |
| Recently Saved | Photos added to the library in the last 30 days |
| Recently Viewed | Photos you opened in Apple Photos in the last 15 days |
| Recently Edited | Photos you edited in the last 15 days |
| Recently Shared | Photos you shared in the last 15 days |
| Imports | Photos imported on your Mac rather than synced from iCloud |
| Map | Opens the photos that have a location on a map |
| Photos of Screens | Photos of a monitor, TV or phone screen that Apple Photos detected |
| Never Viewed | Photos you have never opened in Apple Photos |
| Shared at Some Point | Photos you have shared at least once |
