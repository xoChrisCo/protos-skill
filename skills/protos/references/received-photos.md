# Received Photos

> Received Photos lists the pictures people sent you in a chat app or through Shared with You, so you can keep or delete each one.

Applies to Protos 1.0.

Received Photos lists still pictures that people sent you, at any size. It is the **Data Quality ▸ Received Photos** row in the Library sidebar. A photo counts as received when Apple Photos records that it came from a chat app such as WhatsApp, Instagram, Messenger, Signal, Telegram or Messages, from AirDrop, or through Shared with You. A photo with no camera also counts when its file name or size is one a chat app gives.

*Picture: The Data Quality problem for received photos: pictures that came from chat apps, with the fixes that sort them into keep and delete.*

The row keeps these photos apart from your own, because a picture you were sent was usually taken by someone else, often in another place. It lists the likeliest junk first. Keep each photo or mark it for deletion; either way the photo leaves the row. Marking for deletion happens in Protos, and Apple Photos is not changed.

If the row says "Needs Update from Apple Photos", choose **File ▸ Update from Apple Photos**. See [Updating from Apple Photos](updating.md).

For how Approve, Decline and Best Guess work, see [How Data Quality Works](data-quality.md).

## Keep or mark a received photo for deletion

1. Select one of the fixes under **Received Photos**.
2. Select photos.
3. Answer them in one of these ways:
   - To keep them, click the **Keep** answer button, or press X (Kept). Keep takes the photos out of the row and lists them under **Kept**.
   - To mark them for deletion, click the **Mark for Deletion** answer button, or press ⌘⌫. Only the fixes that name a kind have this answer button, and it also confirms the suggested kind. On the **Received Photos** row itself, only ⌘⌫ works.

## The fixes under Received Photos

These fixes belong to the Received Photos problem. Clutter has fixes of its own for other pictures, such as Graphics and Memes. See [Clutter](clutter.md).

A fix lists a photo with a chip that shows how sure the fix is. The first time you open a fix for a library, its row shows a dashed circle and reads "Finding suggestions for the first time", and the fix runs by itself.

### Copy of Yours

**Copy of Yours** finds received photos that are smaller copies of photos you took. Approve keeps your photo and marks the received copy for deletion; the button reads **Approve**, with "Keep yours" under it. Decline says it is not the same picture, and the suggestion does not come back.

With one photo selected, the bar shows the two copies side by side, with a table of what each has. See [Compare a small photo with its larger copy](clutter.md#compare-a-small-photo-with-its-larger-copy).

### Fixes that name a kind of picture

These three fixes each name a kind of picture:

| Fix | What it finds |
|---|---|
| **Meme or Sticker** | Memes, stickers and pictures with words on them |
| **Screenshots** | Forwarded screenshots, which you rarely need to keep |
| **Icon, Logo or Graphic** | Icons, logos, clip art and drawings |

Approve keeps the photo and confirms the kind. **Mark for Deletion** (⌘⌫) marks the photo and confirms the kind.

### Delete Suggestion and Worth Keeping

**Delete Suggestion** finds photos that are blurred, tiny or poorly scored. Approve marks the photo for deletion. Decline says it is worth keeping, and the suggestion does not come back.

**Worth Keeping** finds photos that are sharp, well scored or show faces, and leaves out photos another fix lists. Approve keeps the photo.

## Show only one source

To show only one group of **Received Photos**, use the Check control in the Filter Bar, at the top of the grid:

| Check | Photos it shows |
|---|---|
| Shared with You | Photos that came through Shared with You in Messages |
| Chat Apps | Every other received photo, such as one from WhatsApp, Telegram or AirDrop |

**View ▸ Group By** offers App, Day and None. Under App, a photo whose app is not known goes under Unknown App.

## Where else received photos appear

The **Sources** section of the sidebar has a **Received** row, with **Shared with You** first under it and a row for each app. The **Source** field in [Filters](filters.md) picks Camera, Received, Screenshot, Saved or Unknown, and typing "received" in [Search](search.md) finds the same photos.

Received photos are left out of a few other places:

- **Suggested Places** shows no suggestion for a received photo, because it was often taken somewhere else. See [Locations](locations.md).
- **No Camera** leaves received photos out. See [Cameras](cameras.md).
- **Clutter** gives a small received photo no **Suggested for Deletion**, because the sender's app made it small. See [Clutter](clutter.md).

## Related pages

- [How Data Quality Works](data-quality.md)
- [Clutter](clutter.md)
- [Duplicates](duplicates.md)
