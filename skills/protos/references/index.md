# Protos Help

> How to use Protos, the Mac app for browsing, cleaning up, analyzing and querying your Apple Photos library.

Applies to Protos 1.0.

Protos is a Mac app for working with your Apple Photos library as a dataset. It copies what Apple Photos knows about each photo into its own database. There you can find photos by anything Apple Photos recorded about them, fix what is missing or wrong, chart the library, query it in SQL and run AI models on your Mac.

*Picture: The Protos window on the Sample Library: the sidebar on the left, the photo grid of All Photos, and the Library, Analytics, AI Studio and Data Studio tabs in the toolbar.*

Protos keeps its results in its own database and changes nothing in Apple Photos until you write changes back. Your photos are not uploaded, there is no account and there is no telemetry. See [Privacy and Your Data](privacy.md).

If you are new, start with [Getting Started](getting-started.md). It takes you from the first launch to a library you can browse.

## What you can do in Protos

- **Find photos.** Browse, search and filter by people, places, dates, cameras and colors. You can also filter by the scores Apple Photos computes for every photo and never shows, such as sharpness, lighting and composition. See [Library](browsing.md).
- **Decide what to keep.** Cull, rate, rank, tag and caption photos, and keep the best of a burst. See [Curation Tools](curating.md).
- **Fix your library's data.** Work through the photos with no location, a wrong date, an unnamed face or no camera, and through duplicates and clutter. See [Data Quality](data-quality.md).
- **Run AI models on your Mac.** Download a model and have it score, label or describe your photos, or search them by meaning. See [AI Studio](recipes.md).
- **See the library in charts.** Analytics draws the photos your filters show: over time, by place, by person and more. See [Analytics](analytics.md).
- **Query the library in SQL.** Every value in Protos's database is a column you can ask about. See [Data Studio](data-studio.md).
- **Write changes back to Apple Photos.** Changes such as favorites, keywords, captions, dates, places and ratings reach Apple Photos only after you review them. See [Write Changes to Apple Photos](write-back.md).

## Features that are easy to miss

- **Run any command by name.** Press ⌘K and type. The [Command Palette](command-palette.md) finds every menu command, and your albums, people, places and saved queries.
- **Have any chatbot write a query or a filter.** The wand beside a SQL editor or a filter field writes the query or the filter from your description, with a model on your Mac. Its **⋯** menu also has **Copy Context for AI**: paste it into any chatbot you choose, then bring its reply back with **Paste Answer from AI**. See [Use a chatbot instead](ai-helpers.md#use-a-chatbot-instead).
- **Answer with single keys.** The grid, the Curation Tools and the Data Quality fixes take single keys without ⌘. In the grid, 1 to 5 rate a photo and 0 clears the rating; in a review, keys such as Y, N and S answer or skip. See [Use keys without ⌘ in the grid and Tools](shortcuts.md#use-keys-without--in-the-grid-and-tools).
- **Undo an answer, a selection or a write.** Each answer, sort and filter change is one step of **Edit ▸ Undo**, and **Edit ▸ Undo Selection** brings back the selection you had. Most changes in a write to Apple Photos can be taken back too, with **File ▸ Changes Written to Apple Photos**. Some can't, such as a deletion, a rotation or a new album; you recover a deleted photo in Apple Photos, from Recently Deleted. See [Undo a write](write-back.md#undo-a-write).
- **Set a range on any score's histogram.** Every score in the sidebar opens a histogram of your own library, and you drag across it to keep only that range. In Data Studio, **Column Profile** (⌘I) shows the spread and the top values of any column. See [Narrow a score to a range](scores-and-colors.md#narrow-a-score-to-a-range) and [See what is in a column](data-studio.md#see-what-is-in-a-column).
- **⌘-click an album to add it as a filter.** A plain click shows the album alone. A ⌘-click adds it to the filters you already have, and the same works for most rows in the sidebar. See [Show the photos of a row](sidebar.md#show-the-photos-of-a-row).

## Settings, automation and reference

- [Settings](settings.md): every option, by pane.
- [Automation](automation.md): AppleScript and the [command-line tool](cli.md). [Keyboard Shortcuts](shortcuts.md) and the [Command Palette](command-palette.md) are under Getting Started, and [Background Tasks](background-tasks.md) is under AI Studio.
- Privacy and Support: [what Protos reads, keeps and sends](privacy.md), and the [Diagnostic Report](diagnostic-report.md) to send support.
- [Reference](features.md): lookup tables for:
  - [menu commands and shortcuts](reference-commands.md)
  - [settings options](reference-settings.md)
  - the [glossary](glossary.md)
  - the [database schema](reference-schema.md)
  - [AppleScript commands](reference-scripting.md)
  - [command-line commands](reference-cli.md)
  - [menu actions on the command line](reference-cli-menu-actions.md)

## Get more help

If something is not covered here, or to report a bug, contact support at [support@protos.photos](mailto:support@protos.photos). To send support a report of what went wrong, see [Diagnostic Report](diagnostic-report.md).
