# Rotated

> Turn photos that lie on their side or upside down, and send the rotation to Apple Photos.

Applies to Protos 1.0.

Rotated lists photos that lie on their side or upside down and suggests the rotation that sets each one upright. It is the **Data Quality ▸ Rotated** row in the Library sidebar. A rotation is saved in Protos first. It also waits to be written, and nothing reaches Apple Photos until you write the change. You can undo a rotation.

*Picture: Data Quality's Best Guess for rotated photos: photos that look turned on their side, with the turn Protos suggests and the answer buttons under them.*

For how Approve, Decline and Best Guess work, see [How Data Quality Works](data-quality.md).

## Rotated

**Data Quality ▸ Rotated** lists photos that look rotated. Sidebar search also finds it as Rotated Left, Rotated Right, Upside Down, Orientation or Sideways. The Check control in the Filter Bar splits the row into Left, Right and Upside Down.

1. Select **Rotated**, or one of its fixes.
2. Read the chip on each photo, for example "Rotated Left 98 %".
3. Select the photos and answer them in one of these ways:
   - To rotate them as suggested, click **Approve**, or press Y. The photos rotate and leave the list.
   - If the suggestion is wrong and you are not sure which way the photo goes, click **Decline**, or press N.
   - If you know which way the photo goes, click one of the four answer buttons in the table below.

Each answer button's name says how the photo is rotated now, and the button rotates it back:

| Answer button | Key | What it does |
|---|---|---|
| Not Rotated | 1 | The photo is the right way up. Nothing rotates. |
| Rotated Left 90° | 2 | Rotates the photo right. |
| Rotated Right 90° | 3 | Rotates the photo left. |
| Upside Down 180° | 4 | Rotates the photo 180°. |

The photos open grouped by Suggested Rotation, the surest first. The sections are Rotated Left 90°, Rotated Right 90°, Upside Down 180° and No Suggestion.

On the **Rotated** row itself, Approve uses your own answer for a photo if you gave one, otherwise Best Guess's suggestion, otherwise the suggestion of the fix that is most sure.

### Rotate photos by hand

Choose **Image ▸ Rotate Left** (⌘R), **Rotate Right** (⌥⌘R) or **Rotate 180°**. On a Rotated row these act as the answer buttons do. **Image ▸ Mark Not Rotated** does the same as the Not Rotated answer button, and works on a Rotated row, in To Review.

### Undo a rotation

A rotated photo leaves Rotated and is listed under **Turned in Protos**, the first row under Rotated. To undo a rotation, do one of these:

- To undo one photo, select it and choose **Image ▸ Revert to Photos' Rotation**.
- To undo them all, right-click **Turned in Protos** and choose **Revert All to Photos' Rotation**.

If you later edit the photo in Apple Photos, Protos drops its rotation and lists the photo under Rotated again.

### Write a rotation to Apple Photos

A rotation you give is a change that waits to be written. The photo shows an up-arrow in a white circle and counts in "N changes to write". To review and write it, choose **File ▸ Write Changes to Apple Photos…**. Photos stores the rotation as an edit, and **Revert to Original** in Apple Photos undoes it, along with any other edit to the photo. Edits you made in Apple Photos before the rotation still show, but you can't adjust them afterwards. To discard a rotation before it is written, select the photo and choose **Image ▸ Discard Changes to Write**. See [Review the changes and write them](write-back.md#review-the-changes-and-write-them).

## Rotated's fixes

### Best Guess

**Best Guess** combines Rotation, Text Direction and Face Direction. See [Let Best Guess choose the answer](data-quality.md#let-best-guess-choose-the-answer).

### Rotation

**Rotation** shows the answers of the Rotation Check recipe, which looks at the whole picture. Until the recipe has run, selecting the row shows **Rotation Answers Needed**, with a button to run it. The percent on a photo's chip is how sure Protos is.

### Text Direction

**Text Direction** checks which way the text in a photo reads and suggests the rotation that makes it upright. It reads photos in which Apple Photos found text. Until Text Direction has run once, its page shows a button to run it. You can also choose **Run ▸ Read Text Direction**.

### Face Direction

**Face Direction** checks which way faces point and, when two or more faces point the same way, suggests the rotation that puts the eyes above the mouth. It reads photos in which Apple Photos found faces, and skips scenes such as beds and beaches. Until Face Direction has run once, use the button on its page or choose **Run ▸ Check Face Direction**. A reason reads like "3 faces stand upright after turning it left".

## Fit the rotation suggestions to your library

1. Right-click **Rotated** and choose **Fine-Tune**. The submenu has **Text Direction** and **Face Direction**.
2. Choose one.
3. Answer a few questions about your photos. Then click **Update Suggestions** so that the suggestions fit your library better.

To match imported photos that Protos could not place, see [Match imported photos to your library](backup.md#match-imported-photos-to-your-library).
