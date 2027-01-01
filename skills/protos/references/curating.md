# Curation Tools

> Go through your photos one at a time and keep, rate, rank, tag, file or caption them with the Curation tools: Forgotten Gems, Similar Shots, Cull, Assign Ratings, Rank in Pairs, Assign Tags, Assign Albums and Captions.

Applies to Protos 1.0.

A Curation tool takes you through your photos so you can answer for each one. Most show a bar of slots along the bottom, and you sort each photo into a slot. Open a tool from the **Curation** section of the sidebar, or from **Go ▸ Curation**. To sort a photo, drag it onto a slot or press the slot's number key. The slot you choose is called your answer. Cull and Captions open with one photo at a time, and Rank in Pairs and Similar Shots have views of their own. An answered photo leaves the list.

*Picture: The Cull tool: one photo large, with the answer bar under it for keeping or setting aside each photo.*

A tool works on the photos in your current filters. To make the job smaller, open the tool first and then filter, because clicking a tool in the sidebar clears the sidebar rows you had chosen. Similar Shots has filters of its own. See [Filters](filters.md).

Protos keeps your answers. A tool does not change Apple Photos. To send a favorite, hidden photos, keywords or a deletion to Apple Photos, see [Write Changes to Apple Photos](write-back.md).

## Keys and commands in every tool

Cull, Assign Ratings, Assign Tags and Assign Albums share these keys. The other Curation tools have keys of their own, given in their sections.

| Key | What it does |
|---|---|
| 1 to 9 | Puts the selected photos in slot 1 to 9, counted from the left. Each slot shows its key in its corner. |
| X | Answers Not Applicable. Use it for photos the tool should not judge, such as screenshots. |
| S | Skips the photo and moves on. In Cull and Assign Ratings, which have no Skip, it shows the next photo. |
| Space | Opens the photo in the window, in place of the grid. |
| Return | Takes the suggested answer, in Cull and Assign Ratings. |

Every answer is one undo step, and **Edit ▸ Undo** takes it back.

In Assign Ratings and Captions, your answers get rows of their own under the tool's row in the sidebar, for example **Captioned** and **Not Applicable** under Captions. To see the photos in a slot, click the slot while no photo is selected, or choose **Tool ▸ Open Box** (the menu calls a slot a box).

**View ▸ as One Photo** shows one large photo with a strip of its neighbors.

### Skipped photos

A photo you skip leaves the list. To bring skipped photos back, choose **Show Skipped Photos** or **Unskip All Photos** in the **Tool** menu while a tool is open.

Assign Tags, Assign Albums and Captions also skip the photos you move past in the grid with the arrow keys when you answer one further on. To keep those in the list, choose **Image ▸ Skipped ▸ Shown**, or **Shown** in the bar.

Cull and Assign Ratings have no Skip, so a photo you pass stays in the list until you answer it.

### Progress

A ring in the bar shows your progress, for example "62 % done". To see the number of photos, hold the pointer over it. To start over, choose **Restart Progress**.

### Suggestions

A purple chip on a photo is a suggestion. **Show Suggestions** turns the chips on and off, and in Cull and Assign Ratings, Return accepts a suggestion. Suggestions come from your own data:

- Cull suggests from Overall Aesthetics, Apple's score for how good a photo looks.
- Assign Ratings suggests from Overall Aesthetics plus your own favorites and ratings.
- Captions suggests a caption that AI Studio wrote, and Tab takes it.

### Add photos to an album while you review

The answer bar of most review tools, Data Quality fixes included, has an **Add to Album** slot at the right end of its second line.

1. Select the photos.
2. Click **Add to Album**, or press A. A menu opens.
3. Choose **Add to** followed by the name of the album made in Protos that you used last (⌃⌘A), **New Album with Selection…**, or any album in the list.

You can also drag photos onto the slot and choose the album. Albums that already hold the photos are checked.

**Add to Album** does not answer the photo: it stays selected and keeps its place. **Edit ▸ Undo Add to Album** takes the step back.

When the album is from Apple Photos, the photos you add wait in **Changes to Write**. See [Change an album from Apple Photos](albums.md#change-an-album-from-apple-photos). If you choose an AI Album, the photo is answered Yes for that AI Album, as **Image ▸ Add to Album** does. The Similar Shots, Assign Albums, Duplicates and Match Imported Photos tools do not have the slot.

## Forgotten Gems

Use **Forgotten Gems** to find highly scored photos that you have not made favorites. It is in the **Curation** section of the sidebar. Its badge counts the photos in the view you last used there. **Unanswered** lists the photos with an Apple aesthetic score of 60 or more that are not favorites and that you have not ignored. To change the 60, use **Gem Settings** on the Forgotten Gems shelf in [Analytics ▸ Overview](analytics-cards.md#overview).

The bar at the bottom has a control for **Unanswered**, **Gems** and **Ignored**, each with its count, and two slots:

- **Add to Favorites**, or press Y, makes the photo a gem and a favorite, in one undo step. The favorite reaches Apple Photos when you write changes; see [Write Changes to Apple Photos](write-back.md).
- **Ignore**, or press N, stops Protos listing the photo again.

**Image ▸ Approve** and **Image ▸ Decline** do the same as the two slots. A slot is lit when every selected photo already has that answer. Clicking a lit slot takes the answer back.

Answered photos leave the list at once and the selection moves on. When no photos are left, the list reads "No Forgotten Gems", with **Show Gems**.

## Similar Shots

Use **Similar Shots** to keep the best shots of a burst, or of several frames of the same moment, and mark the rest for deletion inside Protos. It is in the **Curation** section of the sidebar.

### How shots are grouped

Similar Shots groups shots taken moments apart that look alike. The **Similarity** slider sets how alike shots taken within a day must look. It starts at 60 %, and a lower value finds more groups.

When **Duplicates** already found copies of a shot, only the copy to keep appears here, with a badge that reads "Has 1 more copy in Duplicates; review it there". Photos already marked for deletion are left out.

### Keep the best shots of a group

1. Select **Similar Shots**. Protos picks the shot with the best Apple quality score first.
2. Press 1 to 9 to keep only that shot. To also keep another shot, or to stop keeping one, press ⇧1 to ⇧9, or ⌘-click it.
3. Press Return. The button reads "Keep Shot 2" or "Keep 2 Shots". Protos marks the shots you did not choose for deletion, and the group leaves the list.
4. To move the marked shots to Recently Deleted in Apple Photos, choose **File ▸ Write Changes to Apple Photos…**. Apple Photos asks first. See [Write Changes to Apple Photos](write-back.md).

To keep every shot in a group and mark none, press N (**Keep All**). To come back to a group later, press S (**Skip Group**). **Tool ▸ Unskip All Photos** brings skipped groups back.

To see all groups or one at a time, switch between **Groups** and **One Group**. In **One Group**, hold M to see the kept shot, and let go to return.

To keep one shot from the mouse, right-click it and choose **Keep Only This Shot**. In **One Group**, the filmstrip's right-click menu has **Open Photo** and **Keep Only This Shot**; the other commands are in **Image ▸ Similar Shots**. To move between groups, choose **Go ▸ Previous Group** or **Go ▸ Next Group**.

### What happens to the shots you do not keep

Similar Shots never merges shots. A marked shot's caption, title, keywords and albums are not carried to the shot you keep, and the card says "Not carried over: this shot is marked for deletion". Similar Shots never marks a favorite for deletion. It also keeps a photo you already chose to keep, as long as **Never Mark Photos You Kept** is on in the [**Keeper Rules…** of Duplicates](duplicates.md#choose-keepers-for-many-groups-by-rule).

## Cull

Use **Cull** to decide which photos to delete. It lists photos worst first and gives you three slots:

- **Keep** keeps the photo, and the photo leaves Cull.
- **Maybe** takes the photo out of the list too. The photo comes back when you choose **Restart Progress**.
- **Delete** marks the photo for deletion in Protos. Apple Photos keeps it until you choose **Image ▸ Move N Marked Photos to Recently Deleted** and write the change.

You can also right-click a photo and choose **Cull ▸ Keep** or **Maybe**. **Image ▸ Mark for Deletion** (⌘⌫) does the same as Delete.

Protos suggests Delete for the lowest tenth of your photos by Apple's Overall Aesthetics score, and Keep for the top thirty percent.

When no photo is left, Cull shows "Nothing Left to Cull" with the counts.

## Assign Ratings

Use **Assign Ratings** to give many photos a star rating. It has **Approve** and **Decline** slots for the suggested rating, a Not Applicable slot and a slot for each of 1 to 5 stars. Drag photos onto a slot, or press its key:

- **Approve**, or press Y or Return, gives the photo the suggested rating, rounded to a whole star.
- **Decline**, or press N, says the suggestion is wrong, so it is not offered again; see [What Approve and Decline do](data-quality.md#what-approve-and-decline-do). **Tool ▸ Decline Suggestion** does the same, and **Edit ▸ Undo** brings the suggestion back.
- 1 to 5 gives the photo that many stars instead.

**Tool ▸ Hide Rated Photos** is on at first, so the list has only unrated photos. To see rated ones too, turn it off. A rating waits in **Changes to Write** and becomes the photo's star rating in Apple Photos when you write changes. See [Star ratings](write-back-reference.md#star-ratings). To rate photos by dragging or by key outside this tool, see [Rating](sidebar.md#rating).

### How Suggested Rating is worked out

Suggested Rating is Protos's guess at the stars you would give. It is a number from 1.0 to 5.0, shown on the photo as a chip, for example "★ 3.7". A photo that Apple Photos has not analyzed gets no suggestion.

The guess starts from where the photo's Overall Aesthetics score sits in your library. It then moves toward your own habits as you answer and click **Update Suggestions**:

- What you like: with at least 20 favorites and high ratings, Protos learns on your Mac what you like to photograph, and blends that with Overall Aesthetics. It does this only if what it learned predicts your favorites better than Overall Aesthetics does.
- How you rate: after 20 ratings across at least 3 different stars, the suggestions follow the way you hand out stars.
- Rank in Pairs: a photo with at least 3 comparisons in a ranking about looks moves up or down by as much as one star.
- Favorites: a photo that is a favorite in Apple Photos gets at least 4.0. One you make a favorite in Protos counts after you write changes.

Protos does not learn from stars you accepted from a suggestion. What it learns stays with this library. **Update Suggestions** in the bar learns again once there are 25 new answers.

**Rank By** lists **Suggested Rating** first, and photos with no suggestion sort last. While **Show Suggestions** is on, the **Suggested Rating** filter in the Filter Bar shows only the photos in the range you set, in steps of 0.1. Photos with no suggestion drop out when you narrow the range.

## Rank in Pairs

Use **Rank in Pairs** to build your own ranking of photos by choosing the better of two photos at a time. It shows two photos side by side. Every photo starts with the same rating, and each answer moves both ratings. These are not star ratings.

| Key | What it does |
|---|---|
| 1 or ← | Picks the left photo (**Left Is Better**). |
| 2 or → | Picks the right photo (**Right Is Better**). |
| 3 | **Both Equal** |
| S | **Skip Pair** |

A ring in the bar shows your progress, for example "62 % settled". To see the number of photos, hold the pointer over it. A photo is settled after about ten comparisons, and you can stop at any time. Above the photos, in a ranking about how photos look, Protos says how often Apple's aesthetic score agrees with you, once you have made 20 comparisons.

Your ranking works as a score. It appears under "Your Rankings" in **Rank By** in the Sort By menu, so the grid can sort by it, and Info shows its place in a row named after the ranking, for example **Best Photo** "#38 of 1 528", with its rating and number of comparisons.

### Make a ranking

1. Choose **New Ranking…** from the pop-up that names what you are ranking.
2. Fill in the **New Ranking** sheet:

   | Field | What to enter |
   |---|---|
   | **Name** | Up to 40 characters, such as "Best Memory". Protos refuses a name that another ranking or a measure already uses. |
   | **Question** | Up to 80 characters, such as "Which brings back more?". Rank in Pairs shows it over each pair. |
   | **About how photos look** | Select it to have Protos show how often Apple's aesthetic score agrees with you. |

3. Click **Create**.

The bar's **⋯** menu has **Edit Ranking…**, **Reset Ranking…** and **Delete Ranking…** for an existing ranking. **Edit Ranking…** opens the same sheet, ending with **Save**.

## Assign Tags

Use **Assign Tags** to tag photos with words you choose. Its slots are tags you type, and a set of slots is a Tag Group. To switch between groups, use the **Tag Group** pop-up. **New Tag Group…** and **Edit Tag Group…** are in the **Tool** menu and the bar's **⋯** menu.

As you type a tag, Protos suggests tags already used and words from your keyword list. A photo leaves the list once it has the tag, while **Hide Tagged Photos** is on. Every group also has a Not Applicable slot for photos that no tag fits.

You can filter and export by tags. Tags stay in Protos unless you have them written as keywords; see [Assign Tags as keywords](write-back-reference.md#assign-tags-as-keywords).

### Make a tag group

1. Choose **New Tag Group…** from the **Tag Group** pop-up.
2. Fill in the **New Tag Group** sheet:

   | Field | What to enter |
   |---|---|
   | **Start From** | **Empty**, or a preset group. |
   | **Name** | A name such as "Kind". Protos refuses another group's name. |
   | **Key** | Optional. A prefix saved before each tag, so a key of "kind" saves "kind:receipt". The line under it shows how tags will be saved. The default Tags group has no key. |

3. Click **Create**.

**Edit Tag Group…** opens the same sheet, ending with **Save**.

## Assign Albums

Use **Assign Albums** to file photos in your albums. Its slots are your albums: drag photos onto a slot to add them to that album. To make or manage albums, see [Albums and Smart Albums](albums.md).

## Captions

Use **Captions** to write a caption for each photo. It shows one photo at a time with a text field.

1. Type a caption. If AI Studio has written a caption, it shows as the placeholder, and pressing Tab takes it.
2. Press Return. Protos saves the caption, and the next photo comes up.

Info's **Caption** field shows the same caption, and you can type it there too. With several photos selected, pressing Return or leaving Info's **Caption** row sets the text on all of them as one undo step (Esc drops what you typed), and **Clear Captions** removes their captions. Your caption is used in place of the one from Apple Photos, and search finds it.

Each caption you save waits to be written to Apple Photos with your other changes. A suggestion you did not take is never sent. See [Write Changes to Apple Photos](write-back.md). Once Protos has written a caption, Apple Photos holds it, and Protos shows a later edit you make in Apple Photos.

To have a model suggest tags or activities for your photos, see [Suggest Tags](recipes-describe.md#suggest-tags) and [Activities](recipes-describe.md#activities).
