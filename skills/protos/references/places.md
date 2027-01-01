# Places and the Map

> Browse photos by country, city and landmark, see them on a map, and use your Google location history to place photos that have no location.

Applies to Protos 1.0.

Places shows where your photos were taken. It is the **Places** section of the sidebar, with the map at **View ▸ as Map** and place names at **Settings ▸ Places**. The place names come from Apple Photos. Protos adds a map of the Library, the nearest landmark for each photo that is within 500 m of one and a way to place photos from your Google location history.

*Picture: The Places page of Analytics: how many countries, cities and trips the library holds, then the Forgotten Gems taken away from home, with the map further down.*

Protos keeps any place you give a photo, and you can write it to Apple Photos. See [Write Changes to Apple Photos](write-back.md). To add a place to photos that have none, see [Locations](locations.md).

## Browse photos by country and city

The **Places** section of the sidebar lists countries. Select a country and its cities open under it. Select a city and its areas of interest open under that. An area of interest is a landmark, school, park or venue that Apple Photos names.

A place row filters the grid like any other row. A second country or city replaces the first when you ⌘-click it. To see the photos from both, start from **All Photos**, ⌘-click the first and ⇧⌘-click the second. The 10 countries with the most photos show first, followed by a "Show N More" row.

A place of your own is listed under the city where most of its photos are. Its row shows the photos within its radius. See [Places of your own](#places-of-your-own).

Apple Photos also finds trips. They are in the **Trips** section of the sidebar, newest first. The section shows only when your library has trips.

## See your photos on a map

1. Choose **View ▸ as Map** (⌃⌘5). The grid becomes a map with every located photo in your current filters.
2. To go back to the grid, choose **View ▸ as Grid** (⌃⌘3). The grid scrolls to your selection.

Nearby photos share one tile. The tile shows its first photo, and a count when it holds several. On the map:

- Click a tile to select its photos. ⌘-click adds them to the selection.
- Double-click a tile of several photos to zoom into it. Double-click a single photo to open it.
- Press Space or Return to open the selection.
- To zoom, click the − and + buttons, or choose **View ▸ Zoom Out** (⌘−) and **Zoom In** (⌘+).
- To switch between **Standard** and **Satellite**, use **View ▸ Map Style**.

With **Use Apple Maps** on in **Settings ▸ General**, the map loads its tiles over the internet. Until you turn it on, Protos draws a plain land map on your Mac.

## See a photo's place in Info

Choose **View ▸ Show Info** (⌘I) for a located photo. The place section shows:

- the place name, the larger places it sits in, and a map across Info's width;
- an **Area of Interest** row, which is Apple's name for a landmark, school, park or venue the photo is in;
- a **Nearest Landmark** line such as "Old Tower, 340 m away".

Scrolling over the map scrolls Info. To move the map, drag it, and pinch to zoom. To scroll the map with the wheel, click it; the wheel works the map until the pointer leaves it.

To see every photo from that place, right-click the Area of Interest row and choose **Show Photos at** the place.

## Places of your own

A place of your own is a name, an icon and a spot on the map with a radius. You drop photos on it in **Data Quality ▸ No Location**, and they take its location in Protos, ready to write to Apple Photos. See [Locations](locations.md).

### Make a place of your own

1. Open **Settings ▸ Places** and click the add button under the outline. With no places yet, click **New Place…**.
2. Fill in the **New Place** sheet. The fields are in the table below.
3. Click **Add Place**.

You can also start from the **No Location** bar in Data Quality: click an empty slot and choose **New Place…**, or type a name and choose **New Place** with that name. The **No Location** bar also has **New Map**, for an area, and **Pick Location on Map…**, for one point without saving a place. See [New Map](locations.md#new-map) and [Pick Location on Map](locations.md#pick-location-on-map).

| Field | What to enter |
|---|---|
| **Name** | The place's name. Protos refuses a name another place already has. |
| **Icon** | One of the 24 icons in the grid. |
| Search field and map | Search for a place or address and click a result to put the pin there, or click the map. |
| **Radius** | Set it with the pop-up or the slider, from 25 m to 5 km. A new place starts at the **New Place Radius** from **Settings ▸ Places**, 250 m unless you change it. A count beside it shows how many photos fall inside. The sheet you open from the **No Location** bar has no **Radius**. |

### Edit a place of your own

1. Open the **Edit Place** sheet in one of these ways:
   - Double-click the place in **Settings ▸ Places**.
   - Select the place in **Settings ▸ Places** and choose **Edit Place…**.
   - Right-click a group header in the grid that is named for the place and choose **Edit Place…**.
2. Change the fields. They are the same as in the **New Place** sheet.
3. Click **Done**.

On a group header for a spot that no place of yours names yet, **Edit Place…** opens a new place at that spot.

## Copy a place from one photo to others

1. Select a photo that has the place you want.
2. Choose **Image ▸ Location ▸ Copy Location**.
3. Select the photos that should have it.
4. Choose **Image ▸ Location ▸ Paste Location**. Protos keeps the pasted location.

To take the paste back, choose **Edit ▸ Undo**. To go back to the place in Apple Photos, choose **Image ▸ Location ▸ Revert to Photos' Location**. Once a place is written to Apple Photos, undo it in **File ▸ Changes Written to Apple Photos** instead.

## Find photos near a landmark

To find the photos taken at or near a landmark, type its name in the toolbar search. **Filter ▸ Search Within** sets how near a photo must be. See [Search near a landmark](search.md#search-near-a-landmark).

## Import your Google location history

If your phone kept a Google Maps Timeline, Protos can match a photo's time to where your phone was, and so give a place to photos with no location. The history is a file on your Mac, and Protos does not upload it.

1. Export your Timeline from your phone, and move the file to your Mac. On an iPhone, export it in the Google Maps app. On other phones, export it in **Settings ▸ Location ▸ Location services ▸ Timeline**.
2. Choose **File ▸ Import ▸ Google Location History…**.
3. Pick the file, folder or `.zip` you exported. Protos reads both the newer phone export (Timeline.json) and the older Google Takeout export (Records.json and Semantic Location History).
4. Wait for the task "Import Location History" in Background Tasks. A big file can take a while. When the import ends, Protos says how many photos without a location now have a suggested place.
5. To review the suggestions, open **Data Quality ▸ No Location ▸ Location History**. See [Locations](locations.md#location-history).

A newer export merges with the one you imported, and importing the same file again adds nothing. **Edit ▸ Undo** takes back the import in one step. **Settings ▸ Integrations** shows what is imported and has **Remove Location History…**.

If your Photos library and your phone use different time zones, the match still works, because Protos converts photo times and history times to one clock.

## Rename, group and merge place names

Use **Settings ▸ Places** when Apple Photos names a place in a way you do not like. The pane shows every place in one outline: country, then regions you make, then city, then area. Your changes stay in Protos, and Apple Photos is not changed. **Edit ▸ Undo** takes back each change in one step.

To open the pane on a place, choose **Manage Places…** from the menu of the sidebar's **Places** header or of a place row.

In the pane:

- Select a name to see its photos and years in the inspector.
- Right-click a name to see the commands for it. The ⋯ menu lists every command and dims the ones that do not apply, with a tooltip that gives the reason.
- Press ⌘F to filter the outline.
- To list addresses looked up in Apple Maps, choose **Looked Up in Apple Maps** from the **Show** pop-up. They stay out of the outline until you do.
- **Places to Name**, under the outline, lists spots with many photos that no place of yours names.

### Your own places in the outline

Your own places show **yours** and their radius in the **Radius** column. To change the radius, choose another size there, or double-click the place to edit it on the map. You cannot drag or merge your own places, because each one is tied to its point on the map. A place of your own sits under the city where most of its photos are. If its photos fall in two cities, the inspector names the other city. A place with no photos yet sits in the country of the nearest photo within about 100 km, and with none it sits at the end of the outline. A place named Home is listed first among the places in its city.

### Make a region

1. Select the cities and areas to put in the region, all in one country. To start an empty region, select one country instead.
2. Choose **New Region from Selection…**, or **New Region Here…** for a country. The region appears inside its country as **New Region**, with the names you chose under it.
3. Double-click the region and type its name.

### Move a city or an area

1. Drag a city or area onto a region, or an area onto a city, or choose **Move To** and pick a region. The moved name shows **Moved**.
2. To undo the move, drag the name back onto its country, or choose **Restore Photos' Place**.

### Merge place names

1. ⌘-click two or more names.
2. Choose **Merge…**.
3. Type the name the merged place keeps, or accept the name of the biggest place.
4. Click **Merge**. The photos show as one place.

To separate them again, select the merged name and choose **Split Again**.

If you rename a city or area to the name of another of the same kind in the same country, Protos asks "There's already a place called X. Merge them?" To merge the two, click **Merge**. To keep both, click **Cancel**. For a region or one of your own places, Protos only says that the name is taken.

### Rename or delete a place name

- To rename a name, double-click it, or choose **Rename…**. On one of your own places a double-click opens **Edit Place**, so choose **Rename…** or press Return.
- To see the photos under a name, choose **Show Photos**.
- To remove a region, choose **Delete Region**. The names you moved into it go back to where Apple Photos puts them.
- To remove a place of your own, choose **Delete Place**. Its photos keep their location.
