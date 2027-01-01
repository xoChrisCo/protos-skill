# Getting Started

> Install Protos, choose a Photos library, wait for the first import and find your way around the four tabs.

Applies to Protos 1.0.

Protos reads an Apple Photos library and copies what Apple Photos knows about each picture into its own database, where you browse it, clean it up, chart it and query it. This page takes you from the first launch to a library you can browse.

## Install Protos

Protos is a Mac app for macOS 27 on Macs with Apple silicon.

1. Install Protos from the Mac App Store.
2. Open Protos.

Protos asks for permission to read your Photos library the first time it needs it. Allow access to the whole library. If access was denied, or covers only the photos you selected, give Protos full access in **System Settings ▸ Privacy & Security ▸ Photos**, then choose the library again. If your library is outside your Pictures folder, Protos asks in a panel instead: click **Allow** there.

## Choose a Photos library

On the first launch, Protos shows a window with the heading **Choose a Photos Library**. It lists the libraries Protos can find, with the System Photo Library selected.

1. Select the library you want. Protos can write changes only to the System Photo Library. A library on an external drive works if the drive is connected.
2. Optional: if your library is not listed, click **Other Library…** and choose a `.photoslibrary` file.
3. Optional: to see this window each time you open Protos, select **Ask which library to open each time**. Otherwise Protos opens the last library you used.
4. Click **Choose Library**. Protos makes a database for the library and starts importing its metadata.

Protos imports nothing until you click **Choose Library**. It works on its own copy and changes nothing in Apple Photos until you write changes back with **File ▸ Write Changes to Apple Photos…**. See [Write Changes to Apple Photos](write-back.md).

You can change which library opens at launch in **Settings ▸ General ▸ Library to Open**. To see this window at any time, hold ⌥ while Protos opens.

Protos works on one Photos library at a time. To read another library later, choose **File ▸ Open Apple Photos Library…**. See [Libraries and Databases](sessions.md).

## Wait for the first import

The first time you open a library, Protos imports its metadata: what Apple Photos knows about your pictures, such as their scores, faces, places and albums. Protos does not copy the photos themselves. The window reads **Importing Apple Photos Metadata**.

While the import runs, the window shows:

- the step running now, in a plain sentence;
- one bar for the whole import, with a percentage and an estimate of the time left;
- **Steps**, with how many are done. Click it to see each step, with a check mark and its count once it is done;
- a short tour of what Protos does, which you can hide with **Skip Tour**;
- a few recipes to start with. A recipe looks for one thing in your photos, such as smiles. The ones you leave selected run when the import is done.

The first import is the slowest, because it reads every photo, so a large library takes a while. You can leave the window open and do something else.

When the import is done, the window says "Protos is ready". To open your library, click **Start Using Protos**. The recipes you selected run in Background Tasks. One of them, **Search by Meaning**, finds photos by what they show. If you left it selected and its model, about 750 MB, is not on your Mac yet, the model downloads after that click.

To see the tour again later, choose **Help ▸ Feature Tour**.

Until you unlock Protos, the app works on a sample of 1 000 photos, with every feature except the Global Filter. The sample is whole days picked at random from across your library, the same ones each time. A strip across the top of the window says how many photos you are seeing. See [Buying Protos](license.md).

### Stop or restart the import

- To stop the import, click **Stop Importing…**. If the import has run for more than 30 seconds, Protos first asks "Stop Importing?", with **Keep Importing** and **Stop Importing**. If you stop a first import, Protos deletes what it read so far. It then quits, or goes back to the library you had open before.
- If you picked the wrong library, click **Choose Another Library…** in the same window. Protos stops this import, deletes what it read so far, and opens the library you pick.
- If the import fails, the window offers **Import Again**, **Choose Another Library…** and **Close Window**.

## Find your way around the four tabs

The main window has four tabs. To switch between them, click the buttons at the top of the window or press their shortcuts.

| Tab | Shortcut | What it is for |
|---|---|---|
| Library | ⌘1 | Look at your photos. It has a sidebar and a grid, and the Filter Bar narrows what the grid shows. See [Browsing Your Photos](browsing.md). |
| Analytics | ⌘2 | Charts of the photos your filters show. When you change the filters, the charts follow. See [Analytics](analytics.md). |
| AI Studio | ⌘3 | Run small AI programs ("models") on your Mac to rate or label your photos, for example how memorable each one is. You download each model once. See [Recipes](recipes.md). |
| Data Studio | ⌘4 | Query your library in SQL, a query language, for example to list every photo above a score. You do not need it to start. See [Data Studio](data-studio.md). |

## Next steps

- When you take new pictures or edit photos in Apple Photos, see [Updating from Apple Photos](updating.md).
- To keep separate databases or work on another library, see [Libraries and Databases](sessions.md).
- For every menu command and shortcut, see [Menu Commands and Shortcuts](reference-commands.md).
