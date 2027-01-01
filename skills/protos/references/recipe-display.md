# How Recipe Scores Are Shown

> Find a run's scores in the Library, change how they read with a recipe's view, and review a run's answers.

Applies to Protos 1.0.

A Score [recipe](recipes.md) rates each photo, for example how memorable it is. A recipe's view decides how that rating reads in the Library: as a score from 0 to 100, as a percent, as steps, as years or in your own unit. You change the view from the score's row in the Library sidebar. Changing the view never changes an answer or a stored score.

## Find a run's scores

When a recipe run finishes, its photos appear in the recipe's AI Album, in the **AI Albums** section of the Library sidebar. A later run on only some photos leaves the album as it is, and a run on one photo makes none. Each score has a row with a histogram; to filter photos by score, drag across the histogram to set a range.

A recipe has one AI Album, and the **AI Album** column in **AI Studio ▸ Runs** shows which run it uses. To use another run, click the check in that run's row, or right-click the run and choose **Use in AI Album**. See [AI Albums](ai-albums.md).

## Change how the scores read

1. In the Library sidebar, click the **⋯** button by a score's histogram, or right-click the score's row.
2. Choose **Show Scores As**, then a unit.

The submenu offers these units:

- **Score (0 to 100)**, listed while the recipe shows its scores that way
- **Percent (0 % to 100 %)**
- **Steps (0 to 9)**, where 9 is the recipe's top step
- **Years (0 to N)**, for a recipe that scores in years, where N is its top
- **Custom Unit…**, listed once the recipe uses a unit of your own. To set one, such as "points", use **Edit View…**.

A recipe offers only the units that make sense for it. When it offers just one, the menu has no **Show Scores As** item.

## Edit a recipe's view

To open the view, choose **Edit View…** from the same menu, or right-click a recipe's row in the sidebar and choose **Edit View…**. A sheet titled "View for" and the recipe's name opens. To save your changes, click **Done**. **Restore Defaults** returns the view to the one Protos ships with.

*Picture: The View sheet for the Smile recipe: scores shown as steps, the names of the low and high ends and their sort order, each step's name, the cut-off, named ranges, and how photos sort and group.*

### Name the ends and steps of a scale

- **Low End** and **High End** are the words for the two ends of the scale, such as Dull and Memorable. Next to each, a sort name sets how sort menus call that end, such as "Most Memorable First".
- **Step Names** is for scales that go no higher than 9. Give each step a short name, such as "Keeper". The Library uses the name in section headers, menus and filters. To use the step's own description instead, leave the name empty.

### Split photos in two at one score

Turn on **Cut-Off** and set a value in the unit shown, say 70. The histogram draws a line there. Menus then offer the high end's name with "(70 or More)" and the low end's with "(Under 70)", and **Group By** offers **Above and Below Cut-Off**. A cut-off changes only how the scores are shown.

### Name score ranges

**Named Ranges** is a table with a **Name**, a **From** and a **To** for each range. To add a range, click **+**; to remove the selected one, click **−**. A view takes up to 8 ranges.

Each range becomes a choice in the histogram's pop-up menu and in the row's menu, and a section under Group By. Without named ranges, those menus offer each step if the scale goes no higher than 9 and its steps have names. Otherwise they offer the lowest and the highest tenth of the photos.

### Set the first sort and grouping

**Sort By** in the view chooses which end comes first, for example "Most Memorable First", using the names you gave. **Group By** chooses how the recipe's AI Albums group their photos when they open. The **View** menu changes both in one window, without changing the recipe.

## Review a run's answers

A run's scores are a model's guesses. To check them, review the run's AI Album: approve the scores the model got right, and give the others the step that fits. On a scale that goes higher than 9, click **Decline** instead. See [Review an AI Album](ai-albums.md#review).
