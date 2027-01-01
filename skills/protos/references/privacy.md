# Privacy and Your Data

> Protos works on its own copy and changes nothing in Apple Photos until you write changes back. What stays on your Mac, and the few things that use the network.

Applies to Protos 1.0.

Protos works on its own copy and changes nothing in Apple Photos until you write changes back with **File ▸ Write Changes to Apple Photos…**. It does not upload your photos. It needs no account and sends no telemetry. This page says where your data lives and lists every case where Protos uses the network. The legal text is on [the privacy page of protos.photos](https://protos.photos/privacy.md).

## What Protos reads and what it changes

Protos copies what Apple Photos knows about each picture into its own database. It reads the library to import that metadata, to show originals and to run models on your photos. It changes nothing in the library, its files or its albums until you write changes back from the File menu. See [Write Changes to Apple Photos](write-back.md).

Everything you do in Protos is saved in Protos first. Ratings and captions wait in **Changes to Write** and reach Apple Photos when you write changes. Tags stay in Protos unless you turn on **Also write Assign Tags as keywords** in **Settings ▸ General**; from then on, each tag you give is also written as a keyword. A place, date or rotation you give in Data Quality also waits in **Changes to Write**. A name waits as an album for that person; the first name you give starts an album for each person named in Apple Photos. A mark for deletion stays in Protos, but saving a group in Duplicates or Similar Shots also adds the move to Recently Deleted to **Changes to Write**. Until you write changes, the photos stay where they are in Apple Photos. See [The Database](database.md).

The first time Protos needs to read your library, macOS asks whether to allow access.

## What stays on your Mac

Protos keeps these on your Mac:

- the metadata imported from your library, and everything Protos computes from it
- your answers, ratings, tags, captions and saved queries
- your settings, your search history, your query history, and the usage log behind **Analytics ▸ Usage**, which records how you use Protos and is never sent anywhere
- a Google Maps Timeline export, if you import one
- the models you download, in the models folder all your databases share

Models run on your Mac, unless you connect a model server yourself. See [What uses the network](#what-uses-the-network).

The Mac App Store checks your purchase. Protos sends nothing of its own to check it. See [Buying Protos](license.md).

Keys that you add, such as a model server's, are kept in your macOS keychain. Protos leaves them out of settings files and exports.

## Locked Rows

**Settings ▸ General ▸ Locked Rows** asks for Touch ID or your password before the Library rows for **Hidden in Protos**, Identity Documents (ID cards and passports) and Sensitive Photos show their photos. One unlock opens all of them. They lock again when you quit Protos, when your Mac sleeps or its screen locks, and after 5 minutes with another app in front. The reports and comparisons of Sensitive Photos runs in AI Studio are locked with them, and so are the Smart Albums that use Identity Documents or Sensitive Photos. The [Command Palette](command-palette.md) also leaves those photos out of its results until you unlock them. [Write Changes](write-back.md#what-the-review-sheet-shows) shows one row in place of the changes to hidden photos.

The lock covers those places, not every place a photo can appear. The photos of Identity Documents and Sensitive Photos still show in **All Photos**, in search, in People, in exports and in queries you write.

## Reports you send to support

Protos never sends a report by itself. **Help ▸ Create Diagnostic Report…** and **Help ▸ Send Feedback…** each make a zip file on your Mac, which reaches support only when you send the email. A screenshot you add to feedback shows what was on your screen, which can include your photos. For what the zip holds and leaves out, see [Diagnostic Report](diagnostic-report.md).

## What uses the network

Protos uses the network only for the things in the table. Everything else works offline, without an internet connection. **Settings ▸ Integrations** lists Apple Maps, Hugging Face and the model server, with what each one receives.

A model server is the one case where photos leave Protos. Model servers run on your Mac by default, so the photos stay on your Mac. A server on another computer is possible only after you turn on **Allow a server on another computer** in **Settings ▸ Integrations** and confirm. That server then receives the photos you run recipes on, over your network. Settings imported from another Mac never turn it on. If you never connect a server, no service receives a photo.

| Use | Service | When | What it receives |
|---|---|---|---|
| Model sizes | Hugging Face | Each time Protos opens | The names of the models Protos offers |
| The **Search by Meaning** model, about 750 MB | Hugging Face | When you click **Start Using Protos** on the first screen, unless you untick it there | Which files to fetch |
| Other model downloads | Hugging Face | When you start a download, or a task that needs the model | Which files to fetch |
| Originals and pictures kept in iCloud | Apple, through Apple Photos | When you open, export or write a rotation of a photo whose original is only in iCloud, run a recipe that reads originals, or the grid shows a photo with no picture on this Mac | Nothing from Protos |
| Originals for enrichments | Apple, through Apple Photos | When an enrichment needs an original only in iCloud (Photo File Info, Video Media Info), unless you turn its download switch off | Nothing from Protos |
| Maps and place search | Apple Maps | As you use a map or a place search, only after you turn on **Use Apple Maps**; Protos asks at the first map | The area a map shows, and the text of a place search |
| Place names and addresses | Apple Maps | Only after you turn on **Use Apple Maps** in **Settings ▸ General** and **Look Up Addresses with Apple Maps** in **Settings ▸ Places** | The coordinates of suggested places and, when you open **Settings ▸ Places**, of your own places; and the center of a map you lock or save in the **No Location** bar, if you gave it no name and none of your places is inside it. Never photos |
| Opening a place in Maps | Apple's Maps app | When you click **Open in Maps** on a photo's map or choose **Show in Maps** in **Settings ▸ Places**, even with **Use Apple Maps** off | The coordinates of that one place, and its name if it has one. Never photos |
| Recipes on a model server | Ollama, LM Studio or another server you connect | When you run a recipe on its models | The photos and metadata of the recipes you run |
| Buying Protos | App Store | To show the price, buy Protos or restore a purchase | Nothing about your photos |

## Remove Protos from your Mac

To uninstall Protos, delete the app, its databases, and the folder macOS keeps for it. This changes nothing in Apple Photos: what you wrote there stays, with the albums in its **Protos** folder. What is only in Protos, such as people's names and your answers, is lost unless you export it. The export leaves out changes that still wait to be written, so write those first.

1. Optional: to keep your Protos data, [export it to a file](backup.md#export-your-protos-data-to-a-file). To take back changes you wrote to Apple Photos, [undo them](write-back.md#undo-a-write) first, because the list of writes is in the database.
2. If you chose your own folder for the models, open **Settings ▸ Models**, click **⋯** under the list of models and choose **Delete All Models…**. If you added a model server key, click **Remove Key…** in **Settings ▸ Integrations**, or it stays in your keychain.
3. Choose **File ▸ Show Database in Finder** to see where the open database is. Protos makes its databases in the **Protos** folder in your Pictures folder.
4. Quit Protos, and move the app and your databases to the Trash. If you installed the command-line tool, run `brew uninstall xochrisco/protos/protos` in Terminal.
5. In Finder, choose **Go ▸ Go to Folder…**, enter `~/Library/Containers`, and move the folder **Protos** to the Trash. Its full name is `cloud.conradi.protos`. It holds the downloaded models, the thumbnails, the log and the automatic copies of your Protos data, unless you chose another folder for the models or the copies. Copies in a folder you chose stay there until you delete them.

## Related pages

- [The Database](database.md) shows what Protos stores.
- [Settings](settings.md#integrations) lists the services and keys.
- [Locations](locations.md) describes the place lookups.
