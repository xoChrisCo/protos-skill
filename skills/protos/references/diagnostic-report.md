# Diagnostic Report

> Make a file for support that shows what went wrong, and read what it holds before you send it.

Applies to Protos 1.0.

A diagnostic report is a zip file that tells support what state your Mac and Protos are in when something goes wrong, for example after Protos crashed or froze. To make one, choose **Help ▸ Create Diagnostic Report…**. Protos makes the report on your Mac and sends nothing. You read the report first, then save it or email it yourself.

## Make a report and send it to support

1. Choose **Help ▸ Create Diagnostic Report…**. The Diagnostic Report window opens and starts gathering at once. The command works even when no library window is open.
2. Wait while each part fills in. The footer reads "Gathering 3 of 9", then the size of the zipped file.
3. Optional: to read what a part adds to the file, click its arrow. The window shows the first 100 KB of a long part.
4. To start a message in Mail with the report attached, click **Email to Support…**. To save the zip and attach it yourself, click **Save…** instead; the window then closes, and Finder shows the file.

If the report could not be made, the footer says why. **Email to Support…** is dimmed when no mail account is set up in Mail; save the file instead. **Cancel** closes the window and keeps nothing.

## Send feedback

To report a bug or tell support what happened, choose **Help ▸ Send Feedback…**. Write what happened, and add a screenshot if it helps: paste it, drop it on the screenshot area, or click **Choose…**. The window lists the parts of the diagnostic report that go with it, each with a switch; Machine, App and Library are on to start, and the ⓘ beside each says what it holds. Click **Preview…** to read the parts before they are sent; a long one shows only its first 100 KB. **Send** opens a new email to support in Mail with your note and the zip attached; nothing goes until you send that email. When Mail can't take it, Protos saves the zip to a folder you choose and shows the address, subject and text to copy into your own email.

To contact support without a report, choose **Help ▸ Contact Support…**. It opens a new email with the versions of Protos and macOS filled in.

## What the report holds

The window lists nine parts:

- **Machine**: your Mac's model, chip, memory, macOS version, displays, free space, graphics processor, heat, power and uptime, and your region, preferred languages and time difference from UTC.
- **App**: the version and build, where it was installed from (the App Store or a development build), how long it has run, and its state.
- **Library**: the counts the open library keeps, and the size of its database. This part holds counts and sizes only, no names. With no library open, the part says so.
- **Settings**: your settings. A setting that holds your own text shows only its length.
- **Problems**: failed model jobs, runs and writes to Apple Photos, and tasks that failed since the app started, each with its error.
- **Crashes and Hangs**: the crash and hang reports macOS made for the app.
- **Models**: where each model's check on this Mac stands, and the log of the last check of each.
- **Changes to Write**: how many changes wait to be written to Apple Photos, by kind. See [Write Changes to Apple Photos](write-back.md).
- **Log**: the app's own log of the last seven days.

## What the report leaves out

The report has no photos and none of their titles, captions, keywords, people's names, places, file paths or photo ids. In the log and in error messages, paths and file names, quoted text, ids, email addresses and keys are replaced with ‹file›, ‹text›, ‹id›, ‹email› and ‹key›.

The file stays under 10 MB. When there is more, Protos drops the oldest days of the log first. The README inside the zip says what was trimmed.
