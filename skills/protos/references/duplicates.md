# Duplicates

> Duplicates finds copies of the same picture and helps you keep the best one.

Applies to Protos 1.0.

Duplicates finds groups of copies of one picture and lets you choose which copy to keep. It is the **Duplicates** row in the Data Quality group of the Library sidebar. Protos marks the copies you do not keep for deletion inside Protos. Duplicates itself deletes nothing: marked copies reach Recently Deleted in Apple Photos only after you choose **Image ▸ Move N Marked Photos to Recently Deleted** and then write changes. Protos changes nothing in Apple Photos until you write changes; see [Write Changes](write-back.md).

*Picture: The Duplicates tool showing one group of near-identical photos side by side, with the suggested keeper marked.*

Under **Duplicates** in the sidebar, **Compare in Pairs** comes first, then the fix **Suggested Keeper**. **Kept** lists the copies you keep, and **Marked for Deletion** lists the ones you marked.

## Fingerprint your photos

Duplicates needs fingerprints to find copies. Until they exist, the row shows **Fingerprints Needed**, and the **Tier** control is off with the reason "Available after Fingerprint Photos has run".

1. Open **AI Studio ▸ Recipes** and select **Fingerprints**, under **Unlocks App Features**.
2. Click **Fingerprint Photos**.
3. Wait for the task to finish. Duplicates then lists the groups.

A photo you edit in Apple Photos leaves Duplicates after your next [update](updating.md), until **Fingerprint Photos** has read the edited picture.

Fingerprints come from thumbnails. They match copies that were resized, recompressed, rotated or mirrored. The Fingerprint page has two switches, **Rotated copies** and **Mirrored copies**, both on by default. Each one stores more fingerprints for every photo.

## Choose how alike two photos must be

The bar at the bottom of Duplicates has a **Tier** control with two choices:

- **Exact** shows copies with identical pixels. It has no slider.
- **Near-Duplicate** shows copies that differ only by edits or compression. Its **Similarity** slider runs from 82 % to 100 % and starts at 88 %.

A higher percent finds only closer copies. A lower percent finds more copies, and more wrong ones. When you drag the slider and let go, Protos regroups the photos from the pairs it already found. The arrow keys move the slider too, and a run of key presses regroups once.

Bursts and other shots of the same moment are not copies. To go through them, use [Similar Shots](curating.md#similar-shots) in Curation.

## Remove duplicates and keep the best copy

1. Select **Duplicates** in the Data Quality group.
2. In the toolbar's **View** picker, choose **Groups**. Each row is one group of copies, with a header such as "3 copies · 4.2 MB extra · Adds Location from Copy 2 · Clears Caption". The picker's first choice, **Grid**, shows the same photos in the ordinary grid.
3. Choose the copy to keep, the keeper: right-click it and choose **Make Keeper**, or press 1 to 9 for the nth copy. The keeper has a colored ring around it.
4. Press Return, or click **Approve Group**.

The copy you chose stays. Protos marks the others for deletion, and the group leaves the list.

Under each copy you see its size and file size. A copy that a chat app made has a chip that names the app, such as "From WhatsApp".

These keys work in the Groups view:

| Key | What it does |
|---|---|
| ↑ and ↓ | Move between groups |
| ← and → | Move between copies |
| S | Skips the group and moves it to Skipped |
| Space | Opens the highlighted copy |

To bring skipped groups back, choose **Unskip All** in the bar's ⋯ menu.

## <a id="suggested-keeper"></a>Let Suggested Keeper choose the copy

**Suggested Keeper** is the fix under Duplicates that scores each copy in a group and suggests the best one. It covers near-duplicate groups only, so the **Tier** control stays on Near-Duplicate while you review.

1. Select **Suggested Keeper**. The groups are listed surest first, and the suggested copy is selected with a chip such as "Suggested 87 %". To see why, point at the chip.
2. To keep the suggested copy, click **Keep Suggested Copy**, or press Y or Return.
3. To keep another copy instead, press 1 to 9. The button then reads "Keep Copy n".
4. To decline, press N. The group leaves To Review and stays in Duplicates.

Each copy shows how much of the group's score it holds, so the copies of a group add up to 100 %. The suggested copy has the largest share. A copy you chose yourself reads "Keep" with no percentage.

**Tool ▸ Duplicates ▸ Approve All Suggested Keepers…** approves every suggestion, and asks first. **Decline Suggested Keeper** is in the same menu.

To teach Protos which copies you tend to keep, right-click **Duplicates** and choose **Fine-Tune Suggested Keeper…**.

### How Suggested Keeper scores a copy

The score looks first at the copy's resolution, which counts most. Then it weighs the file size, Apple's quality score, whether the copy is the original rather than an edit, its format (HEIC or RAW over JPEG), whether it is a screenshot, whether it is a favorite, its albums and its metadata. Rules you set in **Apply Rules…** in the bar's ⋯ menu still decide first.

When a larger copy of a camera photo was added to the library later than the photo, Protos treats it as an upscale and gives it the photo's own score, so the original still ranks first.

## Choose keepers for many groups by rule

**Apply Rules…** picks the keeper in many groups at once, by a list of rules. Choose **Tool ▸ Duplicates ▸ Apply Rules…** while a group is open, or **Apply Rules…** in the bar's ⋯ menu. A sheet titled **Choose Keepers by Rule** opens.

1. Select the rules you want.
2. Drag the rules into order. Each rule decides between the copies that the rules above it leave equal.
3. Under **Apply To**, choose **Groups Not Yet Done** or all the groups of the tier you are in.
4. Read the line "Keeps N · marks N for deletion". It counts what the rules would do.
5. Click **Mark N for Deletion**. It is dimmed with the reason "These rules mark no copy for deletion" when no copy would be marked.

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

Above the rules, **Never Mark** lists what Protos never marks for deletion. It has two checkboxes, **Favorites** and **Photos You Kept**, both on by default. **Photos You Kept** covers a photo you kept in Cull and a photo you kept as the keeper of another group. A protected copy shows a lock badge. It can still be the keeper, but the rules and **Approve Group** skip it when they mark copies. To mark it yourself, select it and press ⌘⌫. Protected copies do not count in the extra size of a group or in the marked total.

Each group keeps the copy the rules choose, and Protos marks the other copies for deletion. Choices you made in those groups are replaced. **Edit ▸ Undo Apply Rules** takes the whole step back. Protos remembers the list, and the groups open on the copy the rules choose.

## Go through one group at a time

**One Group** shows one group of copies at a time, with one copy large. It is the third choice in the toolbar's **View** picker, after **Grid** and **Groups**. You can also choose **View ▸ as One Group**.

1. Select **Duplicates** and choose **One Group** in the **View** picker.
2. Pick a group in the list on the left. The list is hidden when the window is narrow; ↑ and ↓ also move between groups.
3. Press ← and → to switch between the copies of the group. The picture changes at once and keeps its zoom, so you can compare a detail.
4. Press 1 to 9 to make a copy the keeper.
5. Press Return to approve the group. To skip the group instead, press S. If the photos are not copies, press N for **Not Duplicates**.

To flick between the copy you are looking at and the keeper, hold M. The keeper shows while you hold the key, and the copy comes back when you let go. To stay on the keeper, tap M once. The button under the picture reads **Show Keeper**, then **Show Copy n** to go back.

Under the pictures, the line that starts "Adds" says what the keeper gains from the other copies, as in **Groups**. It reads "Nothing to merge" when the other copies have nothing the keeper lacks. To change what the keeper gets, open the group in **Groups** and use **Show Details**.

## <a id="compare-in-pairs"></a>Compare copies in pairs

**Compare in Pairs** shows one group at a time, two copies at a time. Its number in the sidebar is the groups left.

*Picture: Compare in Pairs: two copies of the same photo side by side, with each one's size, file size, date, albums and place, and the buttons Keep Left, Not Duplicates, Skip Group and Keep Right.*

1. Select **Compare in Pairs**.
2. Look at the two halves. Under them a table lists Size, File Size, Format, Date Taken, Edited, Favorite, In Albums and Location. Rows where the copies differ are shaded, and the better value is bold.
3. To keep the left copy, click it or press ←. To keep the right copy, click it or press →.
4. Repeat for the next pair.

Both copies zoom together. **View ▸ Zoom In** and **Zoom Out**, or a pinch, resize both. Once zoomed in, a drag or **View ▸ Pan** moves both to the same point. The zoom stays across pairs, and each pair opens centered. Info and the **Image** menu follow the copy the pointer was last over, the left one at first.

A group of n copies is n − 1 pairs. The kept copy stays on its side, and the next copy comes in on the other. The last pair approves the group.

Other keys: N marks the new copy Not Duplicates, S skips the group, Return keeps the copy that Suggested Keeper scores higher, and ⌘Z steps back one pair. The bar says where you are, for example "Group 12 of 340 · Pair 1 of 2".

## Mark photos that are not duplicates

Press N, or click **Not Duplicates**, when the photos in a group are not copies of each other. The whole group leaves the list, and none of its photos is marked for deletion. To take out only one photo that is not a copy, compare the group in pairs. See [Compare in Pairs](#compare-in-pairs). The copies you keep are listed under **Duplicates ▸ Kept**, and the ones you marked under **Marked for Deletion**.

## <a id="when-one-copy-may-be-edited"></a>Choose between copies when one may be edited

Sometimes two copies are the same size but their pixels differ, because one of them was edited and the edit is saved in its file. Protos can't tell which is the edited one, so it shows **Edited Copy?** on both, in the groups and on their tiles in the grid, and doesn't choose a keeper for you. The group's header also says **Edited Copy?**.

- To choose the keeper, press 1 to 9, then Return. Until you choose, **Approve Group** is dimmed.
- To keep both copies and mark neither for deletion, press N, or click **Keep Both**. In a group of three or more copies the button reads **Keep All**.
- **Apply Rules** and **Approve All** leave these groups alone, so they wait for you. Suggested Keeper doesn't suggest a keeper for them either.

In **Compare in Pairs**, N keeps both copies of an edited pair, and the next copy comes in on the right.

## <a id="choose-what-the-kept-photo-takes"></a>Choose what the keeper gets from the other copies

The end of a group's header says what the keeper will gain from the other copies, such as "Adds Location from Copy 2, Caption from Copy 3", and what it will lose, such as "Clears Rating". To change this, open **Show Details** under the group in **Groups**. **Approve Group** applies the choices whether **Show Details** is open or not.

The table under **Show Details** compares the copies and sets what the keeper gets from the other copies:

| Rows | What you can do |
|---|---|
| Resolution, File, Camera, Added, Edited, Quality | Read them. The better value is in bold. |
| Captured, Location, Rating, Caption, Title | Where the copies differ, choose one value with a radio button, or **None**. By default the keeper keeps its own value. If it has none, it takes the value from the copy Protos thinks best. |
| Keywords, Albums, Favorite | Select what to add. Everything is selected by default, and what the keeper already has stays selected. |

**None** on Rating clears the keeper's own value. Captured has no **None**, and a place that comes from Apple Photos can't be removed here, so its **None** is dimmed. A merged Captured date keeps the date and the time of the copy it comes from, not only the day.

Protos saves your choices for the group. They reach Apple Photos only when you write changes. Selecting Favorite makes the keeper a favorite, and a Title you choose sets its title; both wait in **Changes to Write**. Every merge works the same way: **Approve Group**, **Approve All Suggested Keepers…**, **Apply Rules…** and **Compare in Pairs**. See [Write Changes to Apple Photos](write-back.md).

### Keep every caption and title when you merge

1. In the **Caption** row, select the copies whose captions you want. Each captioned copy has a checkbox, selected by default, and you can deselect the keeper's own.
2. Read the **New Caption** line under the row. The line appears when the new caption has two or more lines, or includes a title from another copy.
3. Press Return, or click **Approve Group**.

Protos joins the selected captions one to a line, the keeper's first. If one selected caption already contains another word for word, Protos adds it only once. That caption's checkbox stays selected and dimmed, with the reason "Already part of Copy n's caption".

**Title** keeps its choice of one copy or **None**. Protos adds the other titles to the caption, after the captions, unless the caption already holds them. The group header then reads, for example, "Keeps Title from Copy 4 in Caption", and "Clears Caption" only when nothing is left. **Approve All Suggested Keepers…** and **Apply Rules…** also keep every caption and title.

## See the space the marked copies would free

The bar's tally lists the groups done, skipped and left. Once copies are marked for deletion, it adds their count and size, such as "540 marked · 1.2 GB". Point at it to read "540 copies marked for deletion; deleting them in Apple Photos frees 1.2 GB". The size is what deleting them in Apple Photos would free. When the window is narrow, the tally keeps only the size. Each group header also shows its own "n MB extra".
