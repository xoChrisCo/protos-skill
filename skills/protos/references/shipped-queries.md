# Shipped Queries

> The queries that come with Protos in Data Studio's sidebar: what each finds, and how to run, copy, change and reset them, and try a sidebar template with your own value.

Applies to Protos 1.0.

Besides your own queries in **My Queries**, Data Studio's sidebar has four groups of queries that come with Protos:

*Picture: Data Studio with a query in the editor and, in the sidebar, the queries that come with Protos, grouped under Recipes and the other headings.*

- **Examples** are ready-made queries to learn from. Changing one changes nothing else in the app, except **Photos with People**: the Candid or Posed and Style recipes start on its photos.
- **Library Sidebar** holds the SQL behind the Library sidebar's rows.
- **Analytics** holds the SQL behind the built-in Analytics cards.
- **Recipes** holds the queries each AI Studio recipe uses, and one query for each recipe's answers, such as "Photos by Funny Score".

To open Data Studio, choose **Go ▸ Data Studio** (⌘4); for writing your own queries, see [Data Studio](data-studio.md). The ⓘ beside a query says what each column means, gives a short example to start your own SQL from, and shows a made-up row or two of what the query returns.

## Find a shipped query by what it finds

The **Examples** group, and the recipes' queries, by what they find:

| Query | What it finds |
|---|---|
| **Needs Fixing** | Photos not yet edited in Apple Photos that look crooked, dark or badly framed. |
| **Revisited, Never Favorited** | Photos you looked at ten times or more and never made a favorite. |
| **One a Day** | The best photo of each day, by Apple's curation score. |
| **Same Place, Years Apart** | Places within about 100 m with photos taken five or more years apart. |
| **First Photo in Each Country** | The earliest photo taken in each country. |
| **Top of the World** | The highest photo in each country, by the altitude the camera recorded. |
| **Photos with Text** | Every photo Photos read text in, the most text first. |
| **Screenshots** | Photos Apple detected as screenshots. |
| **Photos with People**, **Photos with Named People**, **Animal Photos** | Photos where Apple Photos found a person, a named person or an animal. |
| **Drawings and Handwriting** | Photos that look like a drawing or handwriting. |
| **Photos Without a Place** | Photos with no location. The place recipes start from these. |
| **Ticket and Pass Screenshots** | The screenshots the Tickets & Passes recipe reads. |
| **Past Tickets and Passes** | The Tickets & Passes recipe's answers whose event date has passed. |
| **File vs Photos**, **File vs Photos, Counts** | Where a photo's original file and Apple Photos disagree, listed or counted. |
| **Named People's Faces**, **Body in Frame** | The faces that the age and outfit recipes read. |
| **People Aged 3 and Over** | The faces the Odd Moments recipe reads. |
| **Known Age**, **Apple's Text** | Answers to compare the age and text recipes with. |

### What Needs Fixing looks for

**Needs Fixing** goes by Apple's own scores, and a photo needs to fail only one of three cut-offs to show up. How many photos each cut-off catches depends on your library. The cut-offs are fixed, and meant to catch only the worst photos on each score:

- Crooked: `camera_tilt` below −15.
- Dark and badly exposed: `low_light` above 80 and `exposure` below 30.
- Badly framed: `framing` below −50.

Apple's scores are rough, so some results can look random. To look at the photos, select **Needs Fixing** in the sidebar, press ⌘↩, then choose **Query ▸ Show in Library**. [Data Quality](data-quality.md) covers problems and their fixes.

## Run or copy a shipped query

To read a shipped query's SQL, click it in the sidebar. The comments at the top say what it finds. You can copy from it, and run it with ⌘↩.

To make a copy that is yours to change, choose **File ▸ Duplicate Query**. The copy goes to **My Queries**.

## Change a shipped query

To change a shipped query, edit it and save with ⌘S. A reset arrow marks an edited query, and your version is kept when Protos updates. An edit of a Library Sidebar row or an Analytics card changes that row or card.

An edited query has a strip above the editor with **Compare…**. **Compare…** opens a sheet that shows your edit beside the original, or beside the new default after an update changed it. Lines only in the default are green, and lines only in your edit are red. To close the sheet, click **Done**.

To put the original back, choose **Query ▸ Reset to Default**, or click **Reset to Default** in the strip. ⌘Z undoes the reset. To reset every example at once, click **Reset All to Defaults…** in the Examples header.

When an update to Protos changes the default of a query you edited, your edit stays in use. To take the new default, choose **Query ▸ Reset to New Default**. To keep yours, choose **Query ▸ Keep My Edit**. The strip offers both buttons too.

## <a id="templates-and-placeholders"></a>Try a sidebar template with your own value

The Library Sidebar group also holds templates, such as **Each Rating**, **Each Camera** or **Each Place**. A template is the one statement that many sidebar rows share. Each row puts its own value in place of a word that starts with a colon, such as `:position` or `:country`.

You cannot edit a template, but you can try it:

1. Select the template in the sidebar. Below the editor, a box for each colon word shows its name and an example. To see what goes in a box, point at it.
2. Type a value in each box. In **Each Rating**, type −1 (rejected) to 5, or leave the box empty for the photos not rated yet.
3. Click **Run** or press ⌘↩. The grid shows the photos of the row with that value.

A value that cannot run, such as 7 for a rating or a word where a number goes, is refused, and the reason shows beside its box. When the run finds nothing, Protos says so. To change a template, choose **File ▸ Duplicate Query** and edit the copy in **My Queries**.

## Related pages

- [Data Studio](data-studio.md) covers writing, saving and running queries.
- [The Database](database.md) explains the tables the queries read.
