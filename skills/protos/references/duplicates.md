# Duplicates

> Duplicates finds copies of the same picture and helps you keep the best one.

Applies to Protos 1.0.

Duplicates finds groups of copies of one picture and lets you choose which copy to keep. It is the **Duplicates** row in the Data Quality group of the Library sidebar. Protos marks the copies you do not keep for deletion inside Protos. Duplicates itself deletes nothing. When you save a group's marks, moving the marked copies to Recently Deleted waits in **Changes to Write**. Protos changes nothing in Apple Photos until you write changes; see [Write Changes](write-back.md).

*Picture: The Duplicates tool showing one group of near-identical photos side by side, with the suggested keeper marked.*

Under **Duplicates** in the sidebar, **Compare in Pairs** comes first. The number on **Duplicates** is all the photos in groups of copies. The rows below split them by your answer: **Not Decided**, **Kept**, **Marked for Deletion** and **Not a Duplicate**. Together they add up to that number. The line under **Marked for Deletion** says how much space deleting those photos would free. Click a row to see its photos in Duplicates.

## Fingerprint your photos

Duplicates needs fingerprints to find copies. Until they exist, the row shows an empty circle, the page reads **Fingerprints Needed**, and the **Tier** control is off with the reason "Available after Fingerprint Photos has run".

1. Open **AI Studio ▸ Recipes** and select **Fingerprints**, under **Unlocks App Features**.
2. Click **Run…**, then click **Run** in the sheet.
3. Wait for the **Fingerprint Photos** task to finish. Duplicates then lists the groups.

A photo you edit in Apple Photos leaves Duplicates after your next [update](updating.md), until **Fingerprint Photos** has read the edited picture.

Fingerprints come from thumbnails. They match copies that were resized, recompressed, rotated or mirrored. The Fingerprint page has two switches, **Rotated copies** and **Mirrored copies**, both on by default. Each one stores more fingerprints for every photo.

## Choose how alike two photos must be

The bar at the bottom of Duplicates has a **Tier** control with two choices:

- **Exact** shows copies whose fingerprints are equal, though the files can still differ a little.
- **Near-Duplicate** shows copies that differ only by edits or compression.

The **Image Likeness** slider beside it sets how alike copies must be. It starts at 70 %, on a scale where 100 % means that every pixel is the same and unrelated photos are near 0 %. **Exact** is the slider at 99 %.

A higher percent finds only closer copies. A lower percent finds more copies, and more wrong ones. When you drag the slider and let go, Protos regroups the photos from the pairs it already found. The arrow keys move the slider too, and a run of key presses regroups once.

The same value is the first filter above the photos, **Image Likeness ≥ 70 %**. Click it to change it there. Its − button shows copies from 50 %, the lowest Protos keeps. Undo brings the last value back. Every photo listed has a copy at least that much alike; two copies in one group can be less alike.

## Filter the groups

Click **+** in the filter bar to narrow the groups. On Duplicates the menu opens with four ready-made filters:

- **Same Metadata** shows groups where every copy has the same details.
- **Different Metadata** shows groups where two copies have different values for a detail, such as two dates.
- **Missing Metadata** shows groups where one copy has a detail that another lacks.
- **Large Groups** shows groups of three copies or more.

A listed group also shows its copies that do not match, but never hidden ones or ones the Global Filter leaves out. Copies you marked for deletion in favor of one you kept are left out while at least two others remain. Most filters list a group only when two of its copies match. One is enough for **Image Likeness**, **Metadata Likeness**, **Different Metadata**, **Missing Metadata** and the rows under **Duplicates** in the sidebar.

Bursts and other shots of the same moment are not copies. To go through them, use [Similar Shots](curating.md#similar-shots) in Curation.

## Remove duplicates and keep the best copy

1. Select **Duplicates** in the Data Quality group.
2. In the toolbar's **View** picker, choose **Groups**. Each row is one group of copies, with a header such as "3 copies · 4.2 MB extra · Adds Location from the other copies · Clears Caption". The picker's first choice, **Grid**, shows the same photos in the ordinary grid.
3. Click the photo you want to keep. It gets a green check, and the others fade and get a red trash can.
4. To change one photo, point at it and click **Keep**, **Delete** or **Not a Duplicate**. Click the same button again to clear the mark.
5. Click the red **Delete N Marked** button in the bar, or press Return for the group you are on.

Protos marks those photos for deletion and keeps the others, and a group with nothing left to decide leaves the list. You can take it back with **Edit ▸ Undo Delete Marked**.

A crown marks the copy Protos suggests you keep. It is only a suggestion.

To choose another mark, point at a photo and use the three buttons in its corner, or right-click it:

- **Keep** keeps the photo. You can keep more than one in a group.
- **Delete** marks it for deletion.
- **Not a Duplicate** keeps a photo that is no copy of the others.

To mark many photos at once, click **Auto Mark** in the bar, or **Keep Best** in a group's header. Both follow your keeper rules and never change a photo you have already decided. **Clear Marks** takes the marks off again. The bar says how many copies are to delete and their size, and how many are not decided. A group where you marked photos but kept none waits until you keep one. Marks you have not saved are gone when you quit Protos.

These buttons can't mark the last copy in a group, or a copy that [**Never Mark Photos You Kept**](#choose-keepers-for-many-groups-by-rule) protects.

Between the copies you see how alike they are, each compared with the best copy; see [How the scores work](#likeness-scores). Under each copy you see its file name, size and file size. A copy that a chat app made has a chip that names the app, such as "From WhatsApp".

These keys work in the Groups view:

| Key | What it does |
|---|---|
| ↑ and ↓ | Move between groups |
| ← and → | Move between copies |
| 1 to 9 | Keeps the nth copy and marks the others, except copies with a lock badge |
| Return | Saves the group's marks; with none, keeps the suggested copy and marks the others |
| S | Skips the group and moves it to Skipped |
| Space | Opens the highlighted copy, as a double-click does |
| M | Lays the copies on top of each other |

On top of each other, press M or click the photo to switch between two copies: the one to keep and one other. The strip above shows every copy. A thick ring and **Showing** mark the copy on screen, and **M** marks the one M shows. In a group of three or more, press ← or →, or click a small picture, to choose the other copy. The table has both copies' facts. Press Esc to go back to the groups. **Overlay** on the highlighted group does the same as M, and **Compare in Pairs** opens that group [two copies at a time](#compare-in-pairs).

To bring skipped groups back, choose **Unskip All** in the bar's ⋯ menu.

## <a id="likeness-scores"></a>How the scores work

Between the photos of a group stand two scores. Point at them to see what they mean for those two copies.

- **Image Likeness** compares small versions of both pictures. File size, resolution and rotation hardly lower it, and small details and color changes may not show in it. From 90 %, it is nearly the same picture, often a resized or resaved copy. From 70 to 89 %, the pictures are clearly alike, such as an edit or another shot of the same moment. Under 70 %, look closely before you delete one.
- **Metadata Likeness** is the share of details that are exactly the same in both copies, such as the date, camera, location, title and albums. Details that neither copy has are not counted.

"69 % or less" means that the two copies were never compared directly. 100 % means that every pixel of the two pictures is the same; their details can still differ. Protos compares them by itself, in the task **Compare Duplicate Pixels**, when two copies have the same fingerprint and size. Two videos, and the videos of two Live Photos, must also be the same file, so a clip that was saved again stays below 100 %. The task reads only originals that are on this Mac. At 99 %, point at the score to see whether the pixels differ or couldn’t be compared.

## <a id="suggested-keeper"></a>Let Suggested Keeper choose the copy

Protos scores each copy in a group and puts a crown on the best one. To see why, point at the crown, or in **Compare in Pairs** at the info button beside it. The info panel also lists each copy's share of the score; the shares of a group add up to 100 %. A crown alone marks nothing.

When a still has clearly more detail than the Live Photo in its group, no copy gets a crown. The still reads **Larger Still?**, and **Auto Mark** leaves the group to you.

1. Select **Duplicates**. The most alike group is first; for the surest suggestion first, choose **Most Confident First** in Sort.
2. To keep the copy with the crown and mark the others for deletion, press Return.
3. To keep another copy instead, press 1 to 9 or click it, then press Return. The crown stays on the suggested copy.

To follow the suggestions in many groups at once, click **Auto Mark**, look at the marks, then click **Delete Marked**.

To teach Protos which copies you tend to keep, right-click **Duplicates** and choose **Fine-Tune Suggested Keeper…**.

### How Suggested Keeper scores a copy

Suggested Keeper prefers, in this order, a RAW file, a Live Photo over a still, an original over an upscale or a received copy, and the copy with the most detail. Between copies still equal, it looks at your Fine-Tune, then prefers the unedited copy, the less compressed one and HEIC or RAW. Favorites, albums and metadata never choose. The score shares follow that order.

The rules in **Keeper Rules…** in the bar's ⋯ menu apply in list order. **Suggested Keeper** is on and first by default, so a rule you turn on decides after it unless you move it above.

When a larger copy of a camera photo was added to the library later than the photo, Protos treats it as an upscale and scores it below the photo, so the original still ranks first.

## Choose keepers for many groups by rule

**Keeper Rules…** picks the keeper in many groups at once, by a list of rules. Choose **Tool ▸ Duplicates ▸ Keeper Rules…** while a group is open, or **Keeper Rules…** in the bar's ⋯ menu.

1. Select the rules you want.
2. Drag the rules into order. Each rule decides between the copies that the rules above it leave equal.
3. Under **Apply To**, choose **Groups Not Yet Done** or all the groups of the tier you are in.
4. Read the line "Keeps N · marks N for deletion". It counts what the rules would do.
5. Click **Mark N for Deletion**. It is dimmed with the reason "These rules mark no copy for deletion" when no copy would be marked. To keep the rules and choices without marking anything, click **Save Rules**.

The rules are:

- **Suggested Keeper**
- **Highest Resolution**
- **Largest File**
- **Oldest**
- **Newest**
- **Earliest Added to Library**
- **Best Quality Score**
- **Most Metadata**
- **Favorite First**
- **In the Most Albums**
- **Original over Edited**, which has a pop-up to reverse it: **Edited over Original**
- **HEIC or RAW over JPEG**
- **Prefer Not a Screenshot**

Below the rules, **The Kept Copy Takes Over** says what the keeper gets from the copies you mark. Both are on by default, and every way to approve in Duplicates follows them:

- **Favorite Status**: when a marked copy is a favorite, the keeper becomes one. Turned off, the sheet says how many favorites are marked without that.
- **Albums**: the keeper joins the albums of the marked copies.

To choose otherwise for one group, use [**Show Details**](#choose-what-the-kept-photo-takes).

**Never Mark Photos You Kept**, also on, covers a photo you kept in Cull and a photo you kept as the keeper of another group. Such a copy shows a lock badge. It can still be the keeper, but the rules, and the **Approve Group** button in **Grid**, skip it when they mark copies. A locked copy does not count in the extra size of a group or in the marked total. To mark it yourself, move to it with ← or → and press ⌘⌫. Don't click it first: in **Groups**, a click keeps that copy and marks the others for deletion.

In the groups the rules answer, the copy they choose is kept, and Protos marks the other copies for deletion. Choices you made in those groups are replaced. Groups you skipped or marked **Not Duplicates** stay as they are, and a copy you kept before stays kept while **Never Mark Photos You Kept** is on. **Edit ▸ Undo Apply Keeper Rules** takes the whole step back. Protos remembers the list, and the crown marks the copy the rules choose.

## Go through one group at a time

**One Group** shows one group of copies at a time, with one copy large. It is the third choice in the toolbar's **View** picker, after **Grid** and **Groups**. You can also choose **View ▸ as One Group**.

1. Select **Duplicates** and choose **One Group** in the **View** picker.
2. Pick a group in the list on the left. The list is hidden when the window is narrow; ↑ and ↓ also move between groups.
3. Press ← and → to switch between the copies of the group. The picture changes at once and keeps its zoom, so you can compare a detail.
4. Mark the copy with the three buttons under the picture, or press 1 to 9 to keep one copy and mark the others.
5. Press Return to save the group's marks. To skip the group instead, press S. If the photos are not copies, press N for **Not Duplicates**.

To flick between the copy you are looking at and the keeper, hold M. The keeper shows while you hold the key, and the copy comes back when you let go. To stay on the keeper, tap M once. The button under the picture reads **Show Keeper**, then **Show Copy n** to go back.

Under the pictures, the line that starts "Adds" says what the keeper gains from the other copies, as in **Groups**. It reads "Nothing to merge" when the other copies have nothing the keeper lacks. To change what the keeper gets, open the group in **Groups** and use **Show Details**.

## <a id="compare-in-pairs"></a>Compare copies in pairs

**Compare in Pairs** shows one group at a time, two copies at a time.

*Picture: Compare in Pairs: two copies of the same photo side by side, with each one's size, file size, date, albums and place, and the buttons Keep Left, Not Duplicates, Skip Group and Keep Right.*

1. Select **Compare in Pairs**.
2. Look at the two halves. Under them a table lists Size, File Size, Format, Date Taken, Edited, Favorite, In Albums, Location and GPS. Rows where the copies differ are shaded, and the better value is green with a check mark.
3. To keep the left copy, click it or press ←. To keep the right copy, click it or press →.
4. Repeat for the next pair.

To see everything recorded about the two copies, click **Compare Details** under the table. Title, caption, keywords, people and what the file itself says are there too; see [Compare the details of several photos](browsing.md#compare-the-details-of-several-photos). Press Esc to come back to the same pair.

To compare a group from the **Groups** view here, click **Compare in Pairs** on that group.

To see small differences, lay the copies on top of each other: press M, click **Overlay** above the photos, or choose **Tool ▸ Duplicates ▸ Overlay Copies**. Then press M or click the photo to switch between them. The strip and the name above the photo say which copy is showing, and the table has both copies side by side. Press Esc, or click **Side by Side**, to go back.

Both copies zoom together. **View ▸ Zoom In** and **Zoom Out**, or a pinch, resize both. Once zoomed in, a drag or **View ▸ Pan** moves both to the same point. The zoom stays across pairs, and each pair opens centered. Info and the **Image** menu follow the copy the pointer was last over, the left one at first.

A group of n copies is n − 1 pairs. The kept copy stays on its side, and the next copy comes in on the other. After the last pair, Protos saves the group: it marks the copies you turned down for deletion.

Other keys: N marks the new copy Not Duplicates, S skips the group, Return keeps the copy that Suggested Keeper scores higher, and ⌘Z steps back one pair. The bar says where you are, for example "Group 12 of 340 · Pair 1 of 2".

## Mark photos that are not duplicates

Press N, or click **Not Duplicates**, when the photos in a group are not copies of each other. The whole group leaves the list, and this marks none of its photos for deletion. A photo you had already marked stays marked. In the sidebar, the photos move from **Not Decided** to **Not a Duplicate**. To take out only one photo that is not a copy, mark it **Not a Duplicate**, decide the other copies, and press Return. The copies you keep are listed under **Duplicates ▸ Kept**, and the ones you marked under **Marked for Deletion**.

## <a id="when-one-copy-may-be-edited"></a>Choose between copies when one may be edited

Sometimes two copies are the same size but their pixels differ, because one of them was edited and the edit is saved in its file. Protos can't tell which is the edited one, so it shows **Edited Copy?** on both, in the groups and on their tiles in the grid, and doesn't choose a keeper for you. The group's header also says **Edited Copy?**.

- To choose the keeper, press 1 to 9, then Return. **Auto Mark** leaves the group to you.
- To keep both copies and mark neither for deletion, press N, or click **Keep Both**. In a group of three or more copies the button reads **Keep All**.
- **Keeper Rules** leaves these groups alone, so they wait for you, and no copy gets a crown.

In **Compare in Pairs**, N keeps both copies of an edited pair, and the next copy comes in.

## <a id="choose-what-the-kept-photo-takes"></a>Choose what the keeper gets from the other copies

The end of a group's header says what the keeper will gain from the other copies, such as "Adds Location, Caption from the other copies", and what it will lose, such as "Clears Rating". To change this, click **Show Details** in the group's header in **Groups**, or double-click the group outside its photos and buttons. **Delete N Marked** applies the choices whether **Show Details** is open or not.

The table under **Show Details** compares the copies and sets what the keeper gets from the other copies:

| Rows | What you can do |
|---|---|
| Resolution, File, Camera, Added, Edited, Quality | Read them. The better value is in bold. |
| Captured, Location, Rating, Title | Where the copies differ, choose one value with a radio button. A copy with no value offers **None**. By default the keeper keeps its own value. If it has none, it takes the value from the copy Protos thinks best. |
| Caption | Select the captions to keep. See [Keep every caption and title](#keep-every-caption-and-title-when-you-merge). |
| Keywords, Albums, Favorite | Select what to add. Everything is selected by default, unless you turned off **Favorite Status** or **Albums** in **Keeper Rules…**, and what the keeper already has stays selected. |

**None** on Rating clears the keeper's own value. Captured has no **None**, and a place that comes from Apple Photos can't be removed here, so its **None** is dimmed. A merged Captured date keeps the date and the time of the copy it comes from, not only the day.

Your choices are saved when you save the group, and are gone if you quit before that. They reach Apple Photos only when you write changes. Selecting Favorite makes the keeper a favorite, and a Title you choose sets its title; both wait in **Changes to Write**. Every merge works the same way: **Approve Group**, **Delete Marked**, **Keeper Rules…** and **Compare in Pairs**. See [Write Changes to Apple Photos](write-back.md).

### Keep every caption and title when you merge

1. In the **Caption** row, select the copies whose captions you want. Each captioned copy has a checkbox, selected by default, and you can deselect the keeper's own.
2. Read the **New Caption** line under the row. The line appears when the new caption has two or more lines, or includes a title from another copy.
3. Press Return.

Protos joins the selected captions one to a line, the keeper's first. If one selected caption already contains another word for word, Protos adds it only once. That caption's checkbox stays selected and dimmed, with the reason "Already part of Copy n's caption".

**Title** keeps its choice of one copy or **None**. Protos adds the other titles to the caption, after the captions, unless the caption already holds them. The group header then reads, for example, "Keeps Title from the other copies in Caption", and "Clears Caption" only when nothing is left. **Delete Marked** and **Keeper Rules…** also keep every caption and title.

## See the space the marked copies would free

The bar's tally lists the groups done, skipped and left. Once copies are marked for deletion, it adds their count and size, such as "540 marked · 1.2 GB". Point at it to read "540 copies marked for deletion; deleting them in Apple Photos frees 1.2 GB". The size is what deleting them in Apple Photos would free. When the window is narrow, the tally leaves out the marked count and size. Each group header also shows its own "n MB extra".
