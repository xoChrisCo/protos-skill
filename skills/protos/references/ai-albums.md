# AI Albums

> An AI Album is what a recipe finds when you run it. A trained AI Album learns from an album of yours and finds more photos like it.

Applies to Protos 1.0.

An AI Album is a set of photos that Protos picked by asking a question about every photo, such as "Which are funny?" or "What activity is this?". AI Albums are in the **AI Albums** section of the Library sidebar, and **AI Studio ▸ Recipes** links to each one. Each question is a recipe, and its AI Album fills when you run it.

*Picture: The New AI Album sheet: a name for the album, the album of example photos it learns from, and notes on which examples work well and which work poorly.*

There is a second kind, a trained AI Album. It learns from an album of yours whose photos share a look, and finds more photos like them. See [Trained AI Albums](#trained-ai-albums). Everything runs on your Mac, and no photo is uploaded.

## Open an AI Album in the Library

Every recipe has a row in the sidebar's **AI Albums** section, except those under **Embeddings** and Place Guess, whose guesses you approve in **Data Quality ▸ No Location ▸ Suggested Places**. Style has two rows, **Style** and **Stereotype**. Rows with answers come first. Recipes not run yet follow, by name, with no count. To open an album, click its row.

### Run a recipe from its empty album

1. Click the row of a recipe that has not run. The page says **Not Run Yet**.
2. Click the **Run** button, which carries the recipe's name, such as "Run Funny…". The Run dialog opens.
3. Choose how to run the recipe and start it. While it runs, the page says "Running", and the photos appear when the run finishes.

A run on the whole library replaces what the album held, and a Smart Album built on that album updates too. The recipe's newest 10 runs stay in **AI Studio ▸ Runs**. A run on a few photos leaves the album as it is. At the bottom of the grid, a line such as "The recipe has not run on 3 200 of 12 000 photos" has **Run on the Rest…**. See [Recipes](recipes.md).

A few albums only feed other pages, such as the page for activities. You can browse them but not review them: their Review item is dimmed, and its tooltip names the page that reads them.

## The order an AI Album opens in

An AI Album opens in an order that fits its recipe:

- A recipe that gives each photo a score, such as Funny, opens with the highest score first, in and out of review.
- A recipe that gives each photo an answer from a list, such as Indoor / Outdoor, opens grouped by answer, the answer with the most photos first and Not Applicable last. Activities, Occasion, Screenshot Kind, Style and Stereotype open with the answers in alphabetical order, and Horizon and Art in an order of their own. Inside a group the newest photos come first. In review, the groups keep the recipe's own order, and Style and Stereotype have no groups.
- Other albums open with the newest photos first.
- A recipe that describes each photo, such as Kids' Art, shows the photos it found something in. The photos it called Not applicable sit in a last group, **Not Applicable**, closed; click its header to open it and correct one. The sidebar count leaves them out.

A sort or grouping you choose stays until you start or end a review, or the album opens again. See [How Recipe Scores Are Shown](recipe-display.md).

## <a id="review"></a>Review an AI Album

Review is where you check what a run found. Approve a photo when the model was right, and decline it when the model was wrong. A trained AI Album has its own review; see [Review a trained AI Album](#review-a-trained-ai-album).

1. Open a run's AI Album in the Library. The toolbar has a purple **Review** button, and its tooltip says how many photos are left to answer.
2. Click **Review**, or choose **Image ▸ Review AI Album** (⌃⌘R). The bar under the toolbar changes.
3. Choose what to show with **Show**: **To Review**, **Reviewed** or **All**, each with its count.
4. Optional: sort the photos with the **Order** pop-up. If the run records how sure the model was, use the **Show by Confidence** pop-up, which reads **Any Confidence** at first. Choose **At Least** or **Less Than** in it, then move its slider to limit the photos to the ones the model was more or less sure of. To see every photo again, click **Reviewed**, then **To Review**.
5. Select photos. The badge at the bottom says how many are selected.
6. If the answer is right, click **Approve**, or press Y. If it is wrong, click **Decline**, or press N. A recipe that scores in steps has no **Decline**, and N answers Not Applicable.
7. To leave review, click **Done** in the toolbar. The album's photos show again, and Protos keeps your answers.

Under **To Review**, which review opens on, an answered photo leaves the list and the next one is selected. If the recipe gives an answer from a list, answered photos stay where they are. Clicking a lit **Approve** or **Decline** button takes the answer back. If the recipe gives a score in steps, an answer button for each step appears under the grid; drag photos onto the one that fits. If the recipe gives an answer from a list, you can drag a photo to another group. **Approve All…** in the bar answers every photo left that the confidence filter shows, except in closed groups, after an alert. **Decline All…** is in the toolbar's **More** menu, except for a recipe that scores in steps.

When every photo is answered, the button reads **Review Again**. A browse-only album has no Review button. **Run ▸ Show Run Settings** shows what the run used.

The **Left to Answer** column in **AI Studio ▸ Runs** goes down as you answer. Your answers stay on your Mac. When you delete a run, your latest answer for each photo stays. Sensitive Photos and Old Prints can [train on them](fine-tune.md), so the next version of the recipe fits your answers better.

## Find an AI Album from AI Studio

In AI Studio, AI Albums are listed in the Recipes table. To open it, choose **Go ▸ AI Studio** (⌘3) and click **Recipes** in its sidebar. These parts of the table are about AI Albums:

| Part | What it shows |
|---|---|
| **AI Album** column | The recipe's album. Click the name to open the album in the Library. The album is empty until the recipe runs. A recipe with no album shows "N/A". |
| **Reliability** column | How well a trained AI Album fits your photos. It reads **Not trained yet** until you train the album, and "N/A" for a recipe. |
| **State** column | For a trained album: **Training**, **To retrain** or **Up to date**. |
| **In AI Albums Only** | Above the table. Hides every recipe without an AI Album. |

These commands go between an AI Album and AI Studio:

| Where you are | Command | Goes to |
|---|---|---|
| A run's album in the Library, right-click | **Show Run in AI Studio** | The run in **AI Studio ▸ Runs** |
| A recipe's page in AI Studio, once it has run | **Show AI Album** at the top, or **Run ▸ Show AI Album** | The album in the Library |
| A recipe not run yet, in the Library, right-click | **Show Recipe in AI Studio** | The recipe's page |
| A recipe's album in the Library | **Run ▸ Show Recipe in AI Studio** | The recipe's page |

To rename a run's album, select it in the Library and choose **File ▸ Rename AI Album…**. Most albums also have **Rename AI Album…** in their right-click menu. Type the new name in the alert. **Edit ▸ Undo** puts the old name back.

## Trained AI Albums

A trained AI Album learns from an album of yours and finds more photos like it. It is listed under **My Recipes** in the AI Studio sidebar, and its page opens on a double-click or Return. In the Library, its right-click menu has **Include**, **Learn From**, **Review Photos** and **Train Again**.

To rename a trained AI Album, right-click it in the **My Recipes** list and choose **Rename AI Album…**, or select or open it and choose **File ▸ Rename AI Album…**. In the Library sidebar, rename it in place.

### Make a trained AI Album

The album you start from decides how well the trained album works. Good choices are a landmark, a car, a style or a camera's look: 20 or more photos from different days and angles, with one thing you can see in every photo. Events and people work poorly, because what links their photos is not visible. Bursts of near-identical shots and albums of several unrelated things also work poorly.

1. Choose **File ▸ New AI Album…** (⌥⌘N while AI Studio is in front).
2. In **Album**, choose an album whose photos share a look. Protos names the new album after it, as in "My red Toyota (AI)".
3. Optional: change the **Name**. Protos refuses a name already in use.
4. In **Learn From**, choose one:
   - **Scene Print**: Apple's own measure. It matches photos that look alike in color and layout.
   - **Embeddings**: photos that show the same kind of thing. It reads "Embeddings (Not Set Up)" until your photos are embedded. See [Embed and Match](embeddings.md).
5. Read the line under the pop-up. It says how many photos in the album can be used, and warns if there are too few.
6. Click **Create AI Album**. Protos trains the album and opens it in the Library, best photos first.

For example, from an album named "My red Toyota", the trained album finds red cars and streets like yours.

You can also select a regular album and choose **File ▸ Train AI Album from "name"**, which opens no sheet: the new album takes the album's name, ready to rename, and learns from embeddings when every photo has one. The command is dimmed for an AI Album, and its tooltip says why.

### Review a trained AI Album

To review a trained album, choose **Image ▸ Review Photos** (⌃⌘R). **Review Photos** is also in the album's right-click menu, in the Library and in AI Studio's Recipes table. Review is available once the first training has finished.

1. Open the trained album and choose **Image ▸ Review Photos**.
2. Press Y for photos that belong and N for those that do not.

The album learns from your answers when it trains again.

### Choose how many photos a trained album includes

With a trained album selected, choose **Filter ▸ AI Album Includes** and pick **Very Likely**, **Likely** or **Possible**. The default is Likely.

- If the album shows too many wrong photos, choose **Very Likely**. It shows fewer photos and is surer.
- If it shows too few, choose **Possible**. It shows more photos and is less sure.

### Change what a trained album learns from

To switch between Scene Print and Embeddings, choose **Filter ▸ AI Album Learns From**, or **Learn From** in the album's right-click menu in the Library, and pick the other source. The album retrains as a new version.

To retrain on the same source, for example after you add photos to the album it came from, choose **File ▸ Train AI Album Again**. Until then, the album's **State** in **AI Studio ▸ Recipes** reads **To retrain**.

### Switch between versions of a trained album

A trained album's page in AI Studio has **Show AI Album**, **Train It on Your Answers**, **How Well It Fits Your Answers** and **Versions**.

Each time a trained album learns again, Protos keeps the new version when it fits your photos about as well as the one in use or better, and always after you change **Learn From**. Each row under **Versions** shows **Version**, **Made**, **Learned From** and **Reliability**, and one of these:

- **In Use**: the version the album uses now.
- **Kept**, with a **Use** button: an earlier version you can switch back to.
- **Not kept**: the version fit your photos less well than the one in use.
