# Locations

> Add a place to photos that have none and check places that do not fit: the No Location and Wrong Location problems and their fixes.

Applies to Protos 1.0.

Locations covers two Data Quality problems: photos with no place, and photos whose place does not fit. They are the **Data Quality ▸ No Location** and **Data Quality ▸ Wrong Location** rows in the Library sidebar. Protos suggests a place from the photos taken just before and after, from photos that look alike, and from your Google location history, and you approve or decline each suggestion.

*Picture: The No Location tool: photos without a place, grouped, with the place Protos suggests for each group.*

A place you give is saved in Protos and stands in for the one in Apple Photos. It is also added to **Changes to Write**, and Photos changes only when you write the changes. See [Write Changes to Apple Photos](write-back.md). For how Approve, Decline and Best Guess work, see [How Data Quality Works](data-quality.md).

## No Location

**Data Quality ▸ No Location** lists photos with no place, such as scans, downloads and old pictures. To put them on the map, give them a place, write it to Apple Photos, and then choose **File ▸ Update from Apple Photos**. Sidebar search also finds the row as Assign Locations or Missing Location.

1. Select **No Location**.
2. Drag photos onto a saved place in the bar at the bottom, or select them and press the place's number key. The photos take that place. If you have no saved places yet, first click **+** or **⋯** in the bar and choose **New Place…**.

To work from suggestions instead, see [Fixes under No Location](#fixes-under-no-location).

You can also make saved places in **Settings ▸ Places**. See [Places of your own](places.md#places-of-your-own). For photos that should have no location, such as screenshots, click the **Not Applicable** answer button, or press X. They leave the list and stay out of every location fix.

To take back an answer, press ⌘Z; to redo it, press ⇧⌘Z. If **Update Suggestions** has already used the answer for nearby photos, their suggestions change back, or change again, at once.

### Pick Location on Map

**Pick Location on Map…** gives the selected photos one point of your choice, without saving a place.

1. Select the photos.
2. Choose **Tool ▸ Assign Location ▸ Pick Location on Map…**, or right-click a photo and choose the same item.
3. Search for a place, or click the map.
4. Click **Assign to 3 Photos**. The button names how many photos you selected.

### <a id="new-map"></a>Add a map to the bar

A map in the **No Location** bar takes photos for places you have not saved. Drop photos on a spot, and they get the point under the pointer. A drop near a saved place snaps to it; hold ⌘ to turn the snap off. A point dropped on a map is never saved as a place.

1. Click **+** or **⋯** in the bar and choose **New Map**. The map appears in the bar, over all your places.
2. Frame an area in the map.
3. Click the padlock (**Lock Map**) to keep that area.

Protos names the map after your saved place nearest its center. With **Use Apple Maps** on in **Settings ▸ General** and **Look Up Addresses with Apple Maps** on in **Settings ▸ Places**, it can use the Apple Maps name there. Otherwise the name is Map.

## Fixes under No Location

Each fix suggests places for the photos in No Location; approve the ones that are right. Best Guess comes first; until two fixes have answers, its row shows a question mark.

*Picture: The Location History fix under No Location: where to import your Google Location History, so Protos can place photos by where you were.*

### Best Guess

**Best Guess** combines every fix below it, plus one more clue, **Landmarks**, which has no row of its own: whether the photo looks like photos you took at a landmark Apple Photos names. It shows the place it trusts most for each photo, so start here. Landmarks needs **Embed Photos** to have run; see [Embed and Match](embeddings.md). See [Let Best Guess choose the answer](data-quality.md#let-best-guess-choose-the-answer).

### Photos Before and After

**Photos Before and After** gives a photo the place of the nearest photo you took just before or after it. It uses up to four photos with a place on each side, taken within 6 hours. The confidence is higher when they agree, and photos from the same camera count for more. The reason on each photo reads like "3 photos within 12 min, same camera".

### Suggested Places

**Suggested Places** shows guesses from Place Guess, a built-in recipe. See [Place Guess](recipe-place-guess.md). It uses photos taken within two days, photos that look alike, and the albums and imports a photo shares. Each group is one place, surest first.

1. Select **Suggested Places**.
2. Set the Confidence range. It starts at 80 % to 100 %.
3. Select a group.
4. To give its photos the place, click **Approve**, or press Y. If the place is wrong, click **Decline**, or press N.

A suggestion within 1 km of a saved place joins that place, and approving it assigns the saved place. A declined place is not suggested again for that photo, and the photo shows its next best place at once. Each photo's chip shows the place's name and how sure the guess is, such as "Paris 92 %". Its tooltip says Very likely (90 % or more), Likely (70 to 90 %) or Possible. A place from Location History, or from your answer for a photo nearby, shows no percentage, only a ? below 90 %.

### Location History

**Location History** finds where your phone was when you took a photo, from a Google location history you import. Use it for photos whose camera recorded no place.

1. Choose **File ▸ Import ▸ Google Location History…**.
2. Pick the file you exported from Google.
3. Open **Location History** under No Location.

Protos looks for a stay that covers the photo's time, or else the points on either side. If you stayed in one place, they can be up to 6 hours apart; if you were moving, up to 30 minutes. One point is enough if it is within 15 minutes. It ignores readings that are not precise enough (worse than 500 m). The history stays on your Mac, and Protos makes the matches again after each import. See [Import your Google location history](places.md#import-your-google-location-history).

## Refresh and update the suggestions

A place fix reads your library when you open it, and again when something it reads has changed. To make it read the library as it is now, choose **View ▸ Refresh Suggestions**, or right-click the fix and choose **Refresh Suggestions**. On Best Guess the item reads **Refresh All Suggestions**. The Filter Bar shows when the suggestions were last made, for example "As of 2 h ago". Suggested Places and Location History cannot be refreshed this way. Location History makes its matches again after each import and update.

Your approvals and declines teach Protos which suggestions to trust, but other photos' suggestions change only when you click **Update Suggestions** in the bar. Its badge counts the approvals, declines and corrections since it last ran. A failed update says "Couldn't update suggestions". See [Update suggestions after you answer](data-quality.md#update-suggestions-after-you-answer).

## Wrong Location

**Data Quality ▸ Wrong Location** lists photos whose place does not fit their time. A photo is listed when it is 50 km or more from the photo before or after it of the same named person, farther than a plane flies in the time between them (about 1 000 km/h). A photo with no named person is never listed. Sidebar search also finds it as Too Fast.

1. Select **Wrong Location**.
2. Open the photo's Info. Its **Wrong Location** block shows why the photo was flagged: the distance, the time between, the speed and the neighboring photo it was compared with. When the two photos have different time zones, or the missing flight time is close to whole hours, Info adds "Probably the wrong time".
3. Click one of the answer buttons in the bar at the bottom.

The answer buttons are:

- **Wrong Date** marks a photo whose date or time is wrong. The photo moves to [Wrong Date](dates.md#wrong-date).
- **Wrong Location** confirms the place is wrong. The photo leaves To Review and stays in the fixes until it has another place or date.
- **Wrong Person** marks a photo taken by someone else, such as a shared photo or another person's camera.
- **It's Fine** marks a photo that really was there then. The photo is no longer flagged.

Under Wrong Location, **Best Guess** comes first and combines the clues. See [Best Guess and Photos Before and After](#best-guess-and-photos-before-and-after).

### Wrong Date Instead

**Wrong Date Instead** checks whether the photo's clock was set to the wrong time zone. If moving its time to another time zone, usually a whole number of hours (up to 14), puts it where it belongs next to its neighbors, the fix suggests that shift. A chip reads "Off by 6 h 87 %". Approve records the photo as Wrong Date. Decline if the date is right.

### Best Guess and Photos Before and After

Under Wrong Location, **Best Guess** and **Photos Before and After** ask where the photo was, as if it had no place. Photos Before and After works as it does under No Location. **Location History** and **Landmarks** have no row under Wrong Location, but they count as clues in Best Guess. So a Google location history you imported still helps, and Landmarks still needs **Embed Photos** to have run.

Best Guess suggests only places more than 1 km from where the photo is now. Approve moves the photo to the suggested place. Decline if where it is now is right.
