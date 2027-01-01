# Analytics

> Charts and counts for the photos your filter shows: the pages, how to use their cards, export their data, make a PDF report and compare two people, places or periods.

Applies to Protos 1.0.

Analytics shows charts and counts for the photos your Filter Bar and open album show. To open it, choose **Go ▸ Analytics** or press ⌘2. Analytics has a sidebar of its own, with its pages and a **Search Analytics** field, and the same Filter Bar as the Library. Changing the filter changes the charts, except those on Usage and Overview's library card. You can click a count to see its photos. For the cards on each page, see [Analytics Cards](analytics-cards.md).

*Picture: The Analytics tab's Overview page: cards that sum up the library, its photos by year and its scores.*

## Choose an Analytics page

To change the page, use its row under Analytics in the sidebar, or **Go ▸ Analytics Page**. The pages are:

| Page | What it shows |
|---|---|
| Overview | Totals for the photos in the filter: albums by size, photos in albums per year, media types, megapixels and storage. See [Overview](analytics-cards.md#overview). |
| Time | When you took photos, by year, month, day of the week and hour. See [Time](analytics-cards.md#time). |
| Places | Countries, cities, trips and the share of photos with a location, with a map. See [Places](analytics-cards.md#places). |
| People | Named people, faces, the share of photos with faces and who is photographed most. See [People](analytics-cards.md#people). |
| Content | Scene labels, photos with text, the top label and the top word, and the card **What Your Library Answers To**, which shows how many photos are likely to show each word of a built-in list, such as Beach. See [Content](analytics-cards.md#content). |
| Color | Your photos' colors over time, in palettes and as measures, in 14 cards. See [Color](analytics-cards.md#color). |
| Gear | Cameras, lenses and a median exposure. See [Gear](analytics-cards.md#gear). |
| Sources | The apps and people your photos came from, and the apps that edited them. See [Sources](analytics-cards.md#sources). |
| Videos | Your videos: the longest ones, their length, kind, shape and size, resolution and frame rate, and each year's share of videos. See [Videos](analytics-cards.md#videos). |
| AI Albums | How many photos each AI Album has written results for. See [AI Albums](analytics-cards.md#ai-albums). |
| Data Quality | The share of photos that pass every Data Quality check, and how many each check flags. See [Data Quality](analytics-cards.md#data-quality). |
| Usage | How you use Protos: time in each tab, Tool, album and page, the commands you run, what you search for and the photos you view. See [Usage](analytics-cards.md#usage). |

Four more pages open from other pages. To open **Person**, choose a person on People. To open **Camera** or **Lens**, choose a camera or a lens on Gear. To open **Search**, right-click a search on Usage and choose **Show Search Page**. While one of them shows, it has its own row in the sidebar, under its page.

A card that lacks its data says what it needs, such as "Fingerprints Needed". A button that starts with **Run** or **Set Up** collects the data, and beside **Run** is **Show in AI Studio**. While that runs, the card shows its progress. When it has run on only part of the library, the card says "Based on N of M photos" and offers **Run the Rest…**. With less than a fifth processed, it shows no chart yet.

## Open the photos behind a number

To see the photos behind a bar or a figure, click it. On bars, ranked rows, heatmaps, stacked areas and the world map, the photos show under the chart; a half-width card first [opens large](#open-a-card-large). To open them in the Library, click **Show in Library** there, or right-click the bar or row and choose it. On other charts and figures, the Library opens at once. There the Filter Bar shows the filters that narrow the numbers. To return to the Analytics page, choose **Go ▸ Back** or press ⌘[.

## <a id="look-at-one-month-year-trip-or-week-time"></a>Look at one month, year, trip or week

**Analytics ▸ Time** can show one period instead of all your photos. A period has its own cards, and they follow the Filter Bar.

1. Open **Analytics ▸ Time**.
2. Choose **Filter ▸ Choose Period…**, then pick a month, a year, a week or a trip. The page shows that period's cards.

You can also open a period from a card. On a year's **Months** card, right-click a month and choose **Show Month Page**. On a trips card, right-click a trip's row and choose **Show Trip Page**. To return to the year, choose **Go ▸ Back** or press ⌘[.

A period adds cards of its own, such as a month's Calendar, a year's Months and a trip's Day by Day. They are listed under [Time](analytics-cards.md#time) on Analytics Cards.

## Map the countries you visited by year

The **Where** map on **Analytics ▸ Places** shades the countries you have photos in. A country with only a few photos is left out, as set in [Settings](settings.md#analytics), and one marked Not Visited is not shaded.

- To pick a range of years, drag the **From** and **To** handles under the legend.
- To step through the years, click **Play**.

A line under the map gives how many countries the range covers, such as "2014–2019 · 23 countries". While Play runs, the line adds " · 3 new" when a year adds countries.

A country you mark Visited with a first-visit year counts from that year, even before your first photo there. You set this in **Settings ▸ Analytics ▸ Countries Visited Override**. See [Settings](settings.md#analytics).

A visited country with no photos in the range has one muted color, which the legend calls **Visited, no photos**. Clicking such a country does nothing, because it has no photos to open. To see why the country is shaded, point at it. The card's title row then reads, for example, "Portugal · First visit 2016 · No photos in 2014–2019". A country marked Visited with no date looks the same when the range covers all years.

## Show an album in Analytics

Analytics has no page for an album. To see Analytics for one album, use the album as a filter:

1. In the Library, open the album.
2. Choose **Go ▸ Show in Analytics**, or right-click the album's sidebar row and choose **Show in Analytics**.

Analytics opens on the page you used last, with the album in the Filter Bar as its starting point. The cards then count only the album's photos, and **Albums by Size** is hidden. These still count the whole library: the cards on Usage, Overview's library card and Waiting to Sync, and Data Quality's Progress by Tool and Enrich Your Library. The window subtitle gives the album's name and count, such as "Trips · 1 204 photos". While other filters narrow the album, it reads "312 of 1 204 photos".

To count the whole library again, choose **All Photos** in the album's pop-up in the Filter Bar, or click **Show All Photos**. **Clear Filters** removes the other filters and keeps the album.

**Go ▸ Show in Analytics** is dimmed in two cases. Until an album is open, its reason reads "Open an album first". While you are in Analytics, it reads "Already in Analytics".

When the album has no photos and no other filter is set, Analytics says "“Name” has no photos.", with the album's name, and offers **Show All Photos**.

## Compare two people, places or periods

**Compare With** puts up to four subjects side by side on one page. It works on the Person, Camera, Lens, Time, Places, Content and Search pages.

1. Open a page for one subject, such as a person on People or a year on Time.
2. Choose **Filter ▸ Compare With…**.
3. Pick the second subject. The page shows both subjects side by side.

The first subject stays the main one. To make another subject the main one, choose **Filter ▸ Make Main**. To go back to one subject, choose **Filter ▸ Stop Comparing**. On Time, **Filter ▸ Compare With Same Period Last Year** adds the same period one year earlier.

**Compare With** is dimmed when the page has no subject yet, or when it already has four. On a card's ranked row, for a label, a lens or a search, the context menu also offers **Compare With…**.

## Use a card's menu

Each card has a **⋯** menu. The menu shows only the items that apply to that card:

*Picture: How This Is Computed on the Cameras in Use card: a popover from the card's menu that says in words what the chart counts and what it leaves out.*

| Item | What it does |
|---|---|
| **Explore** | Opens the card large, with its photos under it. See [Open a card large](#open-a-card-large). |
| **Refresh Card** | Counts the card again. |
| **How This Is Computed** | Opens a popover with the card's own explanation, what the card leaves out and whether you edited it. After the card's query has been edited, the popover has **Reset to Default**. |
| **Open in Data Studio** | Opens the card's query in Data Studio, selected under Analytics in its sidebar, with your filters and the page's settings written in. |
| **Copy Data**, **Export as PNG…**, **Export as CSV…**, **Export as JSON…** | Take the card's result out of Protos. |
| **Remove Card** | Takes a card that you added off the page. **Edit ▸ Undo** puts it back. |

A pencil beside the card's title marks a card whose query was edited in [Data Studio](shipped-queries.md#change-a-shipped-query). To bring the original back, click **Reset to Default** in **How This Is Computed**.

## Open a card large

**Explore**, in a card's **⋯** menu, shows the card large in place of the page, with its photos under it. On a card of photos, the menu has **Show as Album** instead, which opens them as a temporary album.

To return to the page as you left it, do one of these:

- Click × or press Esc.
- Choose **Go ▸ Back** (⌘[).
- Click the card's title, or the page's sidebar row.

## Export a page's data

1. Choose **File ▸ Export Page Data…**.
2. In the save panel's **Format** pop-up, choose **CSV, one file per card in a folder** or **JSON, one file**.
3. Choose where to save the export. Protos saves the results the page shows.

Protos remembers the format you chose last. In JSON, each card also carries the SQL it ran and the filter it ran under.

**File ▸ Export Page Cards…** and **File ▸ Export All Analytics Cards…** save the cards and their queries in a JSON file, not the numbers. Protos cannot read that file back. To take the cards you added to another library, use [Export Protos Data](backup.md).

## Make a PDF report

**Create Report** makes a PDF of Analytics to show to other people. Protos makes the PDF on your Mac and uploads nothing.

1. Choose **File ▸ Create Report…**.
2. Under **Pages**, choose **This Page** or **All Pages**. To pick pages, choose **Choose** and select the pages you want.
3. If the report may show photos and faces, select **Include photos and faces**. Without it, the report leaves out cards that show photos or faces, and gives names and places as text.
4. Click **Save PDF…** or **Print…**.

The report starts with a cover that gives the library, the date and the filter in words. Each page you chose follows, with its title, its filter line and one card per row. A report leaves out the Overview page, 3D charts and other cards that their page draws in its own way. A card taller than a sheet is scaled down to fit.

## Related pages

- [Analytics Cards](analytics-cards.md) lists every page's cards.
- [Data Studio](data-studio.md) runs the SQL behind any card.
- [Settings](settings.md#analytics) sets the smallest group a chart shows, common words and visited countries.
- [Glossary](glossary.md) defines the terms used here.
