# Write Changes to Apple Photos

> Make favorites, hidden photos, keywords, titles, captions, rotations and deletions in Protos, review them, and write them to Apple Photos in one batch.

Applies to Protos 1.0.

Write Changes to Apple Photos sends changes you made in Protos, such as favorites, hidden photos, keywords, captions, dates, places, rotations and deletions, to Apple Photos. You start it from **File ▸ Write Changes to Apple Photos…**. Protos works on its own copy and changes nothing in Apple Photos until you review the changes that wait to be written and write them.

For what Protos can and cannot write, and the albums that stand in for what Apple Photos cannot take, see [What Protos Writes to Apple Photos](write-back-reference.md).

## <a id="make-a-change-to-write"></a>Make a change for Apple Photos

A change that waits to be written is one you made in Protos that Apple Photos does not have yet. It stays in Protos until you write it.

1. Select one or more photos in the Library.
2. Choose a command from the **Image** menu: **Add to Favorites**, **Hide Photo**, **Add Keywords…**, **Move N Photos to Recently Deleted** or **Move N Marked Photos to Recently Deleted**.
3. For **Add Keywords…**, enter the keywords in the sheet and confirm. The change now waits to be written.

Each of these commands is one undo step.

**Mark for Deletion** (⌘⌫) is a mark in Protos only, and Write Changes never sends it by itself. To delete marked photos in Apple Photos, choose **Image ▸ Move N Marked Photos to Recently Deleted**, which makes a change for every marked photo that shows; the count in the menu says how many. **Move N Photos to Recently Deleted** also marks the photos for deletion in Protos.

These changes wait to be written without a separate command:

- The photos you did not keep, when you save a group in Duplicates or Similar Shots: their move to Recently Deleted.
- Adding photos to an album from Apple Photos, or removing them. The album shows an up-arrow in a circle until you write the change.
- An album of the photos on a page, such as the funniest ones, with **File ▸ New Album in Apple Photos…**. Hidden photos never go in, and sensitive photos and identity documents stay out unless you select **Include N sensitive photos** in the sheet.
- An album of your own, with **File ▸ Add Album to Apple Photos…**. Hidden photos stay behind; for sensitive ones, see [Sensitive photos in albums](#sensitive-photos-in-albums).
- A title or caption, when you save it. Info shows the value Apple Photos will get. If Info offers a suggested title, click the empty Title field and press Tab to take it.
- A rotation, as you make it with **Image ▸ Rotate Left**, **Rotate Right**, **Rotate 180°** or in [Rotated](rotated.md).

## <a id="see-the-changes-to-write"></a>See the changes that wait to be written

An up-arrow marks a photo whose change waits to be written: in a white circle on its tile, pink in Info. A red exclamation mark means the last write failed for that photo. A change that Apple Photos already holds, or whose photo is gone from Apple Photos, is not counted or marked, because there is nothing left to write.

*Picture: The Photos Sync window: the changes made in Protos that wait to be written to Apple Photos, grouped by kind, and any Apple Photos refused.*

*Picture: The status bar at the foot of the Library: 11 changes to write on 8 photos.*

Info lists one photo's changes under the camera details, in **Waiting for Write Changes**. Each line shows the value Apple Photos holds now and the value it gets, as the review shows them. Click a line to go to its field, when Info has one. Each field whose change waits has a pink up-arrow, and most have a pink background; point at the arrow to see the value it had, or, for a favorite, that it is waiting. **Review Changes…** at the end of the list opens the review. Click the section's heading to close it; it stays closed for every photo until you open it again.

The status bar reads "N changes to write on N photos" while changes wait to be written. The changes are the number **Write Changes** sends, the same number the File menu, the command palette and the Photos Sync window show. The photos are those on the **Changes to Write** row, which leaves out photos hidden by the Global Filter or hidden in Apple Photos. A photo can hold several changes, and an album's own change has no photo, so the photos can be fewer. In the Sample Library you can make changes to see how this works, but they can't be written: the Sample isn't in Apple Photos, so the count reads "N changes (the Sample can't write to Apple Photos)" and Write Changes stays dimmed. To see only the photos with changes, click the count, or select **Changes to Write** under **Library ▸ Utilities**. That row shows in the sidebar while changes wait. With a Global Filter on, "N outside the Global Filter" beside the count is the number of photos whose changes stay in Protos until the filter lets them in; click it to open the filter.

To discard the changes, select the photos and choose **Image ▸ Discard Changes to Write**. A rating, caption, date, place or deletion mark you gave stays in Protos. Only the change that waits for Apple Photos goes. Photos you added to or removed from an album stay; the album's **Revert Album** takes those back. Discarding a rotation that waits to be written also returns the photo in Protos to how it looked before.

## Review the changes and write them

**File ▸ Write Changes to Apple Photos…** shows the number of changes waiting, such as **Write 12 Changes to Apple Photos…**. The command is dimmed, with a reason, when no change waits, when the window shows a library other than the System Photo Library, and while a write is running. The System Photo Library is the one chosen in **Photos ▸ Settings ▸ General**. If you use iCloud Photos, the changes you write also reach your iPhone and other devices, deletions included.

*Picture: The review sheet of Write Changes to Apple Photos: each change waiting to be written, grouped by kind, with its photo, the value now and after, and the Write button.*

1. Choose **File ▸ Write Changes to Apple Photos…**.
2. Check the top of the sheet: the **System Photo Library** badge and the number of photos.
3. Deselect any kind or single change that you do not want written.
4. Click **Write**. The write runs as a task in Background Tasks (⌘9).

### What the review sheet shows

The review sheet has these parts:

| Part | What it shows |
|---|---|
| Top of the sheet | The title, a **System Photo Library** badge once Protos has checked the library, and how many photos it holds. The count includes hidden photos, every photo of a burst and photos in shared albums; Apple Photos keeps a few to itself, so it can be a little under the count Apple Photos shows. **Open in Photos** opens the library so you can check it first. |
| **All**, **Group By**, **Show** and **Search Changes** | **All** selects or deselects the changes that can be written, leaving out those with a newer value in Apple Photos; under **Show** or a search, only the lines shown. **Show** and **Search Changes** narrow the list, and **Group By** regroups it. |
| A row for each kind of change | A checkbox, the kind, how many of its changes are selected, the photos where that number differs, and one example under **Now** and **After**. Rotations, hiding and deletions also have a pop-up that sets how they are written; see [Write or collect](#write-or-collect). Hiding and deleting have a warning mark. |
| The changes under a kind | Click a kind's arrow to see its changes, at most 200 a kind; a kind with more ends with a row that says how many show. Grouped another way, or under **Show** or a search, one line over the list reads "Each kind lists its first 200 changes · search to find one". **Search Changes** also finds changes past the first 200. Each change has a checkbox, a thumbnail, **Now**, **After** and a status. With many changes the kinds start closed, and each kind stays open or closed as you last left it. |
| **Changes to hidden photos** | One row in place of the changes to photos you hid, in Protos or in Apple Photos, while [Locked Rows](privacy.md#locked-rows) keeps them locked. Hiding a photo is one of these changes. The row is selected at first. To see the changes, click **View Changes** and use Touch ID or your password. If a hidden photo is set to move to Recently Deleted, its changes wait until you view them. |
| **Collected in Albums** | The albums an earlier write filled, one row each, when there are any. They show only when **Group By** is **Kind**, **Show** is **All** and you are not searching. |
| **Include N sensitive photos** | Shows only while sensitive photos wait to go into albums; see [Sensitive photos in albums](#sensitive-photos-in-albums). |
| Warning line | What Apple Photos cannot undo. **Details** lists what the selected changes do, and the questions Apple Photos will ask. |
| Footer | The **?** button for this page, **Revert Unselected**, and how many changes and photos are selected. |

Deselecting a kind's row leaves out every change of that kind, except those behind **Changes to hidden photos**, which has its own checkbox. Some changes start deselected or cannot be selected:

- A change that Apple Photos has changed since you made it starts deselected.
- A change you deselected in an earlier write starts deselected, unless it changes one of your albums. A change that came back from a [copy of your Protos data](backup.md#restore-from-a-copy) starts deselected too.
- A change that is already done, or whose photo is gone, cannot be selected.
- A change to a photo from a shared album cannot be selected. Its row reads **Can't Be Written**.

### <a id="sensitive-photos-in-albums"></a>Sensitive photos in albums

With iCloud Photos, an album in Apple Photos shows on your other devices too. So photos found by **Sensitive Photos** or **Identity Documents** go into an album, a [People album](people.md#write-person-albums-to-apple-photos) included, only when you say so:

- Select **Include N sensitive photos** to add them with this write. The box is off each time the review opens, except that sensitive photos you included in **New Album in Apple Photos…** are already in.
- Leave it off to write everything else. Those photos stay in the album in Protos and wait for a later write.

A run of **Sensitive Photos** on **All Photos** [checks no videos](recipe-explicit.md), so videos are not held back.

Photos you hid, in Apple Photos or in Protos, never go into an album, and one that is in a People album already stays there. The albums that hold your rotations and deletions take every photo you changed. If Protos can't check for sensitive photos, it adds no photos to albums and still writes your other changes; click **Try Again** to check again.

## Write or collect

Rotations, hiding and deletions each have a pop-up in their row in the review. If you see no row for hiding, click **View Changes** first. It sets what **Write** does with that kind of change:

- **Rotate in Photos**, **Hide in Photos** or **Delete in Photos**: Protos rotates the photos, hides them or moves them to Recently Deleted in Apple Photos.
- **Collect in an Album**: Protos leaves the photos as they are and adds them to an album in the **Protos** folder in Apple Photos. You make the change there yourself.

Choose **Collect in an Album** to look the photos over in Apple Photos before anything happens to them. To undo a collect, remove the photos from the album in Apple Photos or delete the album there, then choose **File ▸ Update from Apple Photos**. Until you update, Protos still counts the photos as collected, and writes their changes if you select the album. Albums filled by an earlier write are listed under **Collected in Albums**; select one to write its photos' changes with the next write.

Nothing reaches Apple Photos, not even an album, until you click **Write**.

## Delete a photo that belongs to a burst

When you delete the key photo of a [burst](browsing.md#bursts), Apple Photos also moves the burst's frames that you did not pick to Recently Deleted. The review counts them, for example "1 photo and 3 more of its burst".

If one of those frames has an album, a favorite, a rating or something else of yours, **Image ▸ Move N Photos to Recently Deleted** asks before it does anything. To delete those frames too, click **Move to Recently Deleted** in the alert.

Some of these deletions have to be made another way:

- A frame you picked stays in its burst when you delete it, so Protos removes its mark for deletion. To delete it, delete the burst in Apple Photos.
- If a hidden frame could be deleted too, or Protos can't tell which frames would be, the deletion waits. Delete the burst in Apple Photos.
- If the review says other photos of the burst would go too, use **Image ▸ Move N Photos to Recently Deleted** on the photo.

## What happens after a write

When the write ends, a notice says how many changes were written, how many were not, and why. Its **Show** button opens that run in the history. When a change failed, the button is **Show Failed Changes** instead and opens only those.

Protos updates its own copy of what it wrote, so the grid matches Photos without a new update from Apple Photos. A rotated photo shows as edited, because Apple Photos stores the rotation as an edit.

Once a caption, place or date is written, Apple Photos holds it. If you change it later in Apple Photos, Protos shows your edit after **File ▸ Update from Apple Photos**.

## Undo a write

1. Choose **File ▸ Changes Written to Apple Photos**. Each write is listed, newest first.
2. Select the changes to take back.
3. Click **Undo N Changes…**. The review opens with the reverse of each change that can be reversed, waiting to be written.
4. Check the review and click **Write**, as for any other write.

Undo does not change Apple Photos by itself; the write in step 4 does. Protos cannot reverse a deletion, a rotation, a new album or folder, or a person album. For a rotation, use **Revert to Original** in Apple Photos, which also removes its other edits. Delete a new album in Apple Photos. To get a deleted photo back, open **Recently Deleted** in Apple Photos and choose **Recover** there. Apple Photos deletes it for good after about 30 days.

## If a change cannot be written

### <a id="photos-asks-before-hides-and-deletions"></a>Apple Photos asks before hides and deletions

Apple Photos shows its own alert before it hides photos, and again before it moves photos to Recently Deleted. If you decline the alert, those changes wait to be written in a later write.

### Hidden, Locked

Apple Photos has a **Use Password** setting in **Photos ▸ Settings ▸ General**. While it is on, Apple Photos keeps hidden photos from other apps, so a change to a hidden photo shows "Hidden, Locked" and cannot be written. To write it, turn the setting off. If the setting is already off, the photo may have been deleted in Apple Photos: choose **File ▸ Update from Apple Photos**.

### Photos in shared albums

Apple Photos doesn't let other apps change photos in shared albums. A change to such a photo reads **Can't Be Written** in the review, and the row says to make the change in Apple Photos.

### What a rotation does to the photo

Protos writes a rotation as an edit in Apple Photos, so **Revert to Original** in Apple Photos brings the original back. Rotating saves the picture again as a new full-size file. An HDR photo keeps its HDR, unless an earlier edit already removed it. Rotating it in Apple Photos would not bring that HDR back either; **Revert to Original** does. A rotated photo loses its depth data, such as Portrait mode's. A photo you edited in Apple Photos keeps its look, but you can't adjust those edits afterwards. A Live Photo turns its picture and its video together. If a Live Photo would lose its HDR, Protos does not rotate it: it puts the photo in an album such as **Photos to Rotate Left** in the Protos folder, and the result says how many. Rotate it there in Apple Photos.

See [Privacy](privacy.md) for what Protos reads from your library and when.
