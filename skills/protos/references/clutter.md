# Clutter

> Find pictures that are not photos: screenshots, recordings, receipts, documents, notes, graphics, copies and accidental shots.

Applies to Protos 1.0.

Clutter lists pictures in your library that are not photographs you took to keep: screenshots of any size, screen recordings, receipts, documents and handwriting, visual notes, graphics and memes, copies a chat app made, accidental shots and very small pictures. It is the **Data Quality ▸ Clutter** row in the Library sidebar. ID cards and passports that Apple Photos recognized are left out.

*Picture: The Data Quality problem for clutter: small and low-resolution pictures such as screenshots and receipts, with the fixes that sort them in the sidebar.*

Marking a picture for deletion is a mark inside Protos and does not change Apple Photos. For how Approve, Decline and Best Guess work, see [How Data Quality Works](data-quality.md).

The fixes on this page belong to the Clutter problem. Pictures that arrived through a chat app or Shared with You also have a problem of their own, with its own fixes. See [Received Photos](received-photos.md). Pictures of a print or a screen are found by **Photo of a Photo**, a Wrong Date fix. See [Dates](dates.md#photo-of-a-photo).

## Keep or delete clutter

**Data Quality ▸ Clutter** has one fix for each kind of picture. A picture can sit in several fixes, and Best Guess picks one kind for each.

1. Select a fix under **Clutter**. Each fix lists the pictures of one kind.
2. Read the chip on each picture. It names the kind and how sure Protos is.
3. Answer each picture:
   - To keep it, click **Approve**, or press Y. The picture leaves Clutter and stays in your library. In every fix, Approve keeps the picture, except in two sections of Low Resolution and for a Best Guess that suggests the same.
   - To mark it for deletion in Protos, click **Mark for Deletion**, or press ⌘⌫.
   - If the picture is not that kind, click **Decline**, or press N.

In Larger Copy Found and Suggested for Deletion, Approve marks the small photo for deletion instead. There the button still reads **Approve**, with **Keep the larger copy** or **Mark for deletion** under it. See [Low Resolution](#low-resolution).

Screenshots, Screen Recordings, Photos of Screens, Receipts, Documents, Accidental Shots and Low Resolution list pictures before you run **Embed Photos**. From Chat Apps needs **Embed Photos** to have run. Screenshots and Graphics and Memes list more pictures after it has run, because they then also match by how a picture looks. See [Embed and Match](embeddings.md).

## Clutter's fixes

### Best Guess

**Best Guess** picks one kind for each picture from what the fixes below it suggest. Approving a guess does what Approve does in that kind's fix.

### Screenshots

**Screenshots** lists screenshots at any size. It uses what was saved as a screenshot, the file name a screenshot tool gives, and how the picture looks.

Once the **Screenshot Kind** recipe has run, **View ▸ Group By** offers **Screenshot Kind**.

### Screen Recordings, Receipts and Documents

These fixes only list a kind of picture:

| Fix | What it lists |
|---|---|
| **Screen Recordings** | Videos Apple Photos marks as screen recordings |
| **Photos of Screens** | Photos of a monitor, TV or phone screen that Apple Photos detected |
| **Receipts** | Pictures in Apple Photos' Receipts collection, and screenshots read as an order or receipt |
| **Documents** | Pictures in Apple Photos' Documents and Handwriting collections |

### Visual Notes

**Visual Notes** lists the pictures the Visual Notes recipe answered "Visual Note". Before that recipe has run, the page shows **Visual Notes Needed** with **Show in AI Studio** and **Run Visual Notes…**.

### Graphics and Memes

**Graphics and Memes** lists icons, logos, clip art, drawings, memes and stickers, and pictures in Apple Photos' Illustrations collection. Received Photos has its own fixes for these kinds of picture.

### From Chat Apps

**From Chat Apps** finds photos a chat app shrank when it sent them. It recognizes them by the file names and software tags the apps give their copies, and by the sizes the apps send.

From Chat Apps opens with **View ▸ Group By ▸ Larger Copy**, which splits the list in two. **Larger Copy Found** holds the photos for which Protos found a larger copy it is sure about. **Only Copy** holds the rest. The chip names the app when Protos can tell, such as "From WhatsApp 97 %", and otherwise reads "From Chat Apps".

To keep the larger copy instead, click **Keep Larger Copy**, or press 1. See [Compare a small photo with its larger copy](#compare-a-small-photo-with-its-larger-copy).

### Accidental Shots

**Accidental Shots** lists camera photos with no face, not favorites, that look taken by accident: in a pocket, of the floor, a black or white frame, or a blur. The worst come first, and the chip says why, for example "Failed shot, near black".

### Low Resolution

**Low Resolution** lists every still under 2 megapixels, which is too small to print or show full screen, in three sections. What Approve does depends on the section:

| Section | What Approve does |
|---|---|
| **Larger Copy Found** | Approve to keep the larger copy and mark the small one for deletion. The button reads **Approve**, with "Keep the larger copy" under it. Decline if the two are not the same picture. |
| **Suggested for Deletion** | Approve marks the photo for deletion. The button reads **Approve**, with "Mark for deletion" under it. The suggestion uses Apple's blurriness, failed-shot and aesthetics scores, and faces and people count against deletion. |
| **Only Copy** | Approve keeps the picture as it is. |

Larger Copy Found works best after you run **Fingerprint Photos**, so it can match copies exactly. See [Enrichments](enrichments.md). To see a photo beside its larger copy, select one photo.

## <a id="compare-a-small-photo-with-its-larger-copy"></a>Compare a small photo with its larger copy

When you select one photo in **Low Resolution ▸ Larger Copy Found**, **From Chat Apps** or [**Received Photos ▸ Copy of Yours**](received-photos.md#copy-of-yours), the bar shows the photo beside its larger copy. Under the larger copy is how sure Protos is that the two are the same picture, and a table to the right shows what each has.

When there is no larger copy, the bar says "No larger copy in your library". For a photo someone sent you, it says the original is not in your library and the sender has it.

The table is the same one Duplicates uses to choose what the kept photo takes from the copies. See [Duplicates](duplicates.md#choose-what-the-kept-photo-takes). **Show in Duplicates** opens the two as one group. It is dimmed when the two are not close enough for Duplicates. Approve here also counts in Duplicates, and **Not Duplicates** there counts here. **Decline** counts only in this fix.

**Keep Larger Copy** (1) in the From Chat Apps bar keeps the larger photo, applies the table's choices to it, and marks the small one for deletion in Protos. Approve does the same in Larger Copy Found and in Copy of Yours.

With several photos selected, no pair is shown, and each photo merges with its own larger copy using the table's defaults. **Keep Larger Copy** skips matches that Protos is not sure about.

## Fit Clutter's suggestions to your library

1. Right-click **Clutter** and choose **Fine-Tune**. The submenu has **Kinds**, **Larger Copy** and **Delete Suggestion**.
2. Choose one.
3. Answer a few questions about your photos. Then click **Update Suggestions** so that the suggestions fit your library better.

Your answers train only your own copy of the model, on your Mac.
