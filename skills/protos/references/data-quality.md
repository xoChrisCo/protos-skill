# How Data Quality Works

> Data Quality lists photos with a missing or wrong date, place, camera, name or rotation, and suggests an answer for each one.

Applies to Protos 1.0.

Data Quality finds photos with something missing or wrong, such as no location, a date that cannot be right or a picture lying on its side, and suggests an answer for each. It is the **Data Quality** group in the Library sidebar. You approve or decline the suggestions, and Protos saves your answers in its own database. You can write an approved turn, place or date back to Apple Photos; the other answers stay in Protos. See [Write Changes to Apple Photos](write-back.md).

*Picture: A Data Quality problem open in the Library, No Date: photos with a placeholder date, the fixes that suggest a date in the sidebar, and the answer buttons under the grid.*

## Problems, fixes, suggestions and answer buttons

These words are used on every Data Quality page:

| Word | What it is |
|---|---|
| Problem | One row in the **Data Quality** group, such as No Location. It lists every photo with that problem, whichever fix found it. |
| Fix | One way of finding the answer to a problem. A problem with fixes has a disclosure triangle, and its fixes are the rows indented under it. A fix works from the photos taken before and after, from a map, from the text in the picture, or from a model trained on your own photos, for example. |
| Suggestion | What a fix offers for one photo. A chip on the photo shows the suggested answer and how sure the fix is, for example "Kari 87 %". |
| Answer buttons | The buttons in the bar at the bottom that you answer with, such as **Approve** and **Decline**. |

## Find the photos that have a problem

Open the Library sidebar and find the **Data Quality** group. Each row is one problem:

| Row | What it lists | Page |
|---|---|---|
| Unnamed Faces | Faces no one has named | [Unnamed Faces](faces.md) |
| No Location | Photos with no place | [Locations](locations.md) |
| Wrong Location | Photos whose place does not fit their time | [Locations](locations.md) |
| No Date | Photos with only a placeholder date | [Dates](dates.md) |
| Wrong Date | Photos dated in the future, or at odds with the people or other clues | [Dates](dates.md) |
| No Camera | Photos with no camera recorded | [Cameras](cameras.md) |
| Clutter | Pictures you may not want to keep: screenshots, recordings, receipts, documents, graphics, copies and small pictures | [Clutter](clutter.md) |
| Rotated | Photos turned on their side or upside down | [Rotated](rotated.md) |
| Duplicates | Copies of one picture | [Duplicates](duplicates.md) |
| Match Imported Photos | Imported photos that could not be matched for sure | [Back Up and Move Your Protos Data](backup.md#match-imported-photos-to-your-library) |

Three more rows are at the bottom of the group. [Received Photos](received-photos.md) lists still images that arrived through a chat app or Shared with You. **Marked Not Applicable** lists everything you have set aside. [No Preview](no-preview.md) shows only while photos with no preview exist.

## Approve or decline suggestions

1. Select a fix under a problem.
2. Read the suggestion on each photo.
3. Select the photos you agree with.
4. Click **Approve**, or press Y.
5. Select the photos you disagree with.
6. Click **Decline**, or press N. See [What Approve and Decline do](#what-approve-and-decline-do).

### What Approve and Decline do

Approve accepts the suggestion and saves it in Protos. What it does depends on the fix: it assigns a place, sets a date, names a face, records a camera, turns a photo upright or marks copies for deletion. A mark for deletion is only a mark inside Protos, and the photos stay in Apple Photos.

Decline (N) says the suggestion is wrong; it is never offered again. Where the fix has another answer for the photo, such as a date, a name or a place, that answer shows at once; otherwise the photo leaves the list. To bring declined suggestions back, choose **View ▸ Restore Declined Suggestions**, or switch the bar's **Show** control to **Declined**.

Every answer is one undo step. The photos you did not answer stay where they are, so the list does not jump while you work. After you answer part of a group, the next photo is selected; after you answer a whole group, the next group is.

### Keys that work in every fix

These keys work in every fix:

| Key | What it does |
|---|---|
| Y | Approves the selected photos. |
| N | Declines the selected photos. |
| S | Skips a photo. |
| X | Marks the photos not applicable. See [Mark a photo as not applicable](#mark-a-photo-as-not-applicable). |
| Space | Opens the photo full screen. |

### See skipped and declined photos

The bar's **Show** control switches the list between **To Review**, **Skipped** and **Declined**.

### Other ways to answer

You can also drag photos onto an answer button. Every answer button that answers on a click also takes a drop, unless it is dimmed.

The bar's **Add to Album** answer button adds the selected photos to an album without answering them. See [Add photos to an album while you review](curating.md#add-photos-to-an-album-while-you-review).

### Choose what happens to photos you pass over

If you answer a photo further down the list without answering the ones before it, **Skipped** in the bar decides what happens to the photos you passed. **Image ▸ Skipped** is the same choice.

| Choice | Photos you pass over |
|---|---|
| Shown | Stay in To Review |
| Hidden (the default) | Move to Skipped |
| Approved | Are approved with their suggested answer, and leave the list like every answered photo |

Unlike Shown and Hidden, **Approved** saves the suggested answer for every photo you pass over. **Approved** is dimmed where approving would mark photos for deletion, with a tooltip that says so.

Beside Hidden or Approved, a button sets the direction: the photos above your answers, or below them. With Hidden or Approved on, the answer buttons count every photo the answer covers, for example "594 photos · 1 selected + 593 above".

## Update suggestions after you answer

Protos learns from your answers only when you click **Update Suggestions**. Until then, the other photos keep their suggestions and their order, even after you reopen the row or relaunch Protos. Only changes that come from Apple Photos refresh a fix when you open it.

1. Answer photos in a fix. The line in the bar counts the new answers.
2. Click **Update Suggestions** in the bar, or choose **Run ▸ Update Suggestions from 23 Answers**. The menu item shows your own count.
3. Wait while the line reads "Learning from 23 answers…". The button is dimmed meanwhile. When the update ends, the line reads "Updated · 128 suggestions changed", and the photos sort again with the new suggestions. The selection stays in view.

Every bar that learns from your answers shows a line and the **Update Suggestions** button. The button carries a badge with the count of new answers. An undo of an answer already learned counts as a new answer. The line tells you where learning stands (the numbers are examples):

| Line | When |
|---|---|
| "Learns from your answers" | Before you answer anything |
| "23 new answers to learn from" | When answers are waiting |
| "Learns from 20 answers · 5 so far" | When a minimum is not met yet |
| "Learned from 340 of your answers" | After an update |
| "Updated · 128 suggestions changed" | Right after an update, until your next answer |

The button is dimmed when you have no new answers, when a fix needs more answers first, and while an update runs. The **Run** menu item acts on the page in front, and is dimmed on a page that does not learn from answers.

**Update Suggestions** is in the bar of Best Guess, of the place, date and Unnamed Faces fixes (Suggested Places and Camera Clock among them) and of a trained AI Album. Camera Look has its own **Train Camera Look** button; see [Cameras](cameras.md).

## Refresh results that are out of date

Data Quality results are worked out from your photos, so they go out of date when your photos or library change. An out-of-date fix shows "As of 2 h ago" with a refresh arrow at the end of the Filter Bar. To work the answers out again, click the arrow. While that runs, the caption reads "Refreshing…". Under **Only when you ask**, a fix that is out of date shows its last answers until you click the arrow or choose **View ▸ Refresh Suggestions**. On Best Guess the item reads **Refresh All Suggestions**.

The status bar counts the results that are out of date; see [Refresh results that are out of date](background-tasks.md#refresh-results-that-are-out-of-date).

## Mark a photo as not applicable

Press X when the question does not fit the photo, such as a screenshot that needs no location. The photo leaves that fix. Protos offers no other guess and records no decline. Protos never marks a photo not applicable by itself.

The answer button has its own name in some problems. Once you mark a photo, the problem gets a row that lists those photos, next to its **Approved** and **Declined** rows:

| Problem | Answer button | Row that lists the photos |
|---|---|---|
| No Date | **Date Unknown** | **Date Not Applicable** |
| Wrong Date | **Date Is Right** | **Date Check Not Applicable** |
| No Location | **Not Applicable** | **Location Not Applicable** |
| Wrong Location | **It's Fine** | **Location Check Not Applicable** |
| No Camera | **Not from a Camera** | **Camera Not Applicable** |
| Clutter | **Not Applicable** | **Clutter Not Applicable** |
| Rotated | **Not Applicable** | **Rotation Not Applicable** |
| Received Photos | **Keep** | **Kept** |

In Unnamed Faces, the answer button is called **Stranger**.

## Let Best Guess choose the answer

When a problem has two or more fixes with answers, **Best Guess** appears as its first fix. Best Guess combines what the fixes below it suggest. Fixes that agree raise the confidence, and fixes that disagree lower it. A fix you approve more often counts for more. Those weights change only when you click **Update Suggestions**.

Until two fixes have answers, the Best Guess row shows an empty circle and the tooltip "Best Guess needs answers from two suggestions". When you approve a guess, Protos records the approval for one of the fixes that suggested the same answer.

## Read a suggestion's confidence

Confidence is how sure a fix is, as a number from 1 to 99 %. A suggestion never reads 0 % or 100 %. Only an answer you gave yourself reads 100 %.

Most fixes measure confidence on your own library: Protos hides answers it already knows, runs the fix and counts how often the fix finds them again. A few fixes, such as Suggested Keeper, score from rules instead.

Fixes open on **Most Confident First**, grouped by suggested answer. To hide suggestions below a level you choose, use the **Confidence** control in the Filter Bar.

## See how many photos have a problem

The number beside a problem counts every photo with that problem. Skipped, answered and not applicable photos count too, and so do photos outside the Confidence range. A photo leaves the number only when the problem is gone. For No Location, that means the photo has a location.

A fix shows its own smaller number. A ring instead of a number means the fix has not run yet; point at it to see what has to run. A dash means the count failed, and its tooltip gives the reason.

To leave photos out of every list and count in the app, set a Global Filter in **Settings ▸ General ▸ Global Filter**. To open it, right-click **All Photos** in the sidebar and choose **Show Global Filter in Settings**.

## Group a problem's photos

Choose **View ▸ Group By**, or Group By in the toolbar's Sort pull-down. The choices depend on the problem:

| Problem | Group By choices |
|---|---|
| Unnamed Faces | Suggested Name, Similar Faces, Day, None |
| No Location, Wrong Location | Suggested Place, Day, None |
| No Date, Wrong Date | Suggested Year, Day in Apple Photos, None |
| No Camera | Suggested Camera, Day, None |
| Rotated | Suggested Rotation, Day, None |
| Clutter | Day, None |
| Clutter ▸ Screenshots | None, Day, and Screenshot Kind once that recipe has run |
| Clutter ▸ Low Resolution | Suggestion, Day, None |

A fix opens grouped by its own suggestions. A problem row opens on None. Protos remembers your choice for each row.

## Right-click a Data Quality row

Right-click a row in the Data Quality group. The menu has these commands:

- **About "<row>"** explains what the row lists and where its data comes from.
- **Refresh Suggestions** runs a place fix again on the library as it is now. On Best Guess it reads **Refresh All Suggestions**.
- **Run "<recipe>"…** opens the Run dialog for the AI Studio recipe or task that fills the row. See [Recipes](recipes.md).
- **Fine-Tune…** asks you a few questions about your photos so the problem's model fits your library. Only some problems have it.
- **Reset Tool** puts the row's filters and its Check control back to their starting values.
