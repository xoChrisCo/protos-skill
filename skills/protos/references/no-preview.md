# No Preview

> Find the photos that have no preview on your Mac, see why, and let Apple Photos make one.

Applies to Protos 1.0.

**Data Quality ▸ No Preview** lists photos that have no preview file on your Mac. Protos can often still show them, because the grid asks Apple Photos for the picture. Recipe runs skip these photos: the Run dialog says "N photos have no preview on this Mac and are skipped" and has a **Show Photos Without a Preview** link that opens this row.

*Picture: The Data Quality problem for photos with no preview: the photos with no saved preview file on this Mac, listed so you can find them.*

The row appears only while such photos exist, or while it is selected. Protos checks when the library opens and after **File ▸ Update from Apple Photos**. It also checks the listed photos again each time you come back to the app. **Info** shows "Preview: None on this Mac" and "Problem" with the cause for these photos.

## What to do for each cause

**Group By** offers Cause, Day and None. Each Cause group says why the photos have no preview and what to do:

| Group | What to do |
|---|---|
| No Access to Photos | Click **Open Privacy Settings** and allow access. |
| Access to Photos Restricted | Your Mac's settings block access. Change them in System Settings. |
| Image Not on This Mac | Only the System Photo Library downloads from iCloud. To make this library that one, open it in Apple Photos and choose **Settings ▸ General ▸ Use as System Photo Library**. |
| Not in Your Library | The photo is only in a shared album or link. Save it to your library in Apple Photos. |
| No Longer in Photos | Click **Update from Apple Photos**. |
| Couldn't Download from iCloud | Check that your Mac is online, then click **Try Again**. In Photos, **Settings ▸ iCloud ▸ Download Originals to this Mac** keeps originals on your Mac. |
| Can't Open Image | The file is damaged. Quit Photos, hold Option-Command while you open it and click Repair, or delete the photo. |
| Image Not Available | Show it in Apple Photos. If Photos can't open it either, repair the library as above. |
| Preview Not Saved | Photos can show the photo but has not saved a preview. Show it in Apple Photos. |

## Let Apple Photos make a preview

To let Photos make a preview for a photo:

1. Select the photo.
2. Click **Show in Apple Photos** in the bar, or choose **File ▸ Show in Apple Photos**. The right-click menu has it too. The first time, macOS asks whether Protos may control Photos (**Privacy & Security ▸ Automation**). Writing changes uses the same permission.
3. In Photos, let it download the photo or make a preview.

The bar also has **Hide** (**Image ▸ Hide Photo**, ⌘L) and **Move to Recently Deleted**. Both make a change that waits to be written, and nothing changes in Apple Photos until you choose **File ▸ Write Changes to Apple Photos…**. See [Write Changes to Apple Photos](write-back.md).
