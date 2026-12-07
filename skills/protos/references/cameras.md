# Cameras

> Find which camera took photos that have none recorded: the No Camera problem, its fixes and Camera Look.

Applies to Protos 1.0.

Cameras covers the Data Quality problem of photos with no camera recorded, such as screenshots, downloads and scans. It is the **Data Quality ▸ No Camera** row in the Library sidebar, and Protos suggests which camera took each photo. With a camera name you can filter and sort by camera, and the camera shows in Analytics. Protos saves approved cameras in its own database and does not change Apple Photos.

*Picture: The Data Quality problem for photos with no camera recorded: the photos it found, and the fixes in the sidebar that suggest a camera for each.*

For how Approve, Decline and Best Guess work, see [How Data Quality Works](data-quality.md).

## No Camera

**Data Quality ▸ No Camera** lists every photo with no camera model from Apple Photos. A photo leaves the list when you approve a camera for it or mark it **Not from a Camera**.

1. Select **No Camera**, or one of its fixes.
2. Read the chip on each photo, for example "iPhone 14 Pro Max 87 %". When the model is not sure, the chip names a kind of camera: Phone, DSLR or Mirrorless, Compact Camera, Scanner, Drone, Action Camera or Smart Glasses.
3. Answer each photo in one of these ways:
   - If the camera is right, click **Approve**, or press Y. Protos records the camera the fix suggests.
   - If the camera is wrong, click **Decline**, or press N.
   - If no camera took the photo, such as a screenshot, click the **Not from a Camera** answer button, or press X.

**Not from a Camera** tells Protos that no camera took the photo, and it does not count as a decline. Info shows the answer in its Suggested Camera block.

### Best Guess

**Best Guess** weighs the fixes below it and gives the camera model when it is sure, otherwise the kind of camera. See [Let Best Guess choose the answer](data-quality.md#let-best-guess-choose-the-answer).

### Screenshots

**Screenshots** answers Not from a Camera for photos Apple Photos flags as screenshots or screen recordings, for file names that screenshot tools use, and for the sizes your own screenshots come in.

### File Signature

**File Signature** compares how the photo file is put together with your other photos that have a known camera, and suggests the camera whose files are written the same way. Until **Photo File Info** has run, the row shows "Photo File Info Needed". The software name inside the file can also show that a copy came from another app.

### Size and Shape

**Size and Shape** finds which of your cameras made photos of exactly this size in pixels. If none did, it looks for the same proportions, for example 4:3. It gives the model when one camera made that size, and the kind of camera when several did.

### Photos Before and After

**Photos Before and After** looks at the camera of the photos taken up to an hour before and after, up to two on each side, with photos from the same import first. It is surer when they agree and are close in time. It can be wrong when a copy was saved between your own shots.

### Camera Look

**Camera Look** learns what each camera's photos look like from your photos that already have a camera. It names the model when it is sure, and otherwise the kind of camera. It learns only models with at least 50 photos, and it needs **Embed Photos** to have run. See [Embed and Match](embeddings.md).

1. Open **Camera Look** under No Camera. Before the first training it shows a card that says Training Needed.
2. Click **Train Camera Look** on the card, or choose **Run ▸ Train Camera Look**.
3. Wait for the progress bar to finish.
4. Approve or decline the suggestions.

After you answer, the bar shows **Update Camera Look (n)**, where n is the number of new answers. To train again with them, click it.
