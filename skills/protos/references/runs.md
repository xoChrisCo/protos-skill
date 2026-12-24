# Runs and Comparisons

> Find every recipe run in AI Studio ▸ Runs, read its report and settings, and compare runs on the same photos.

Applies to Protos 1.0.

A run is one pass of a recipe over a set of photos, with one model and one set of settings. **AI Studio ▸ Runs** lists every run you have made. From there you open a run's report, read what settings it used, and compare runs of one recipe side by side. To start a run, see [Run a recipe](recipes.md#run-a-recipe).

*Picture: AI Studio's Runs table: every run of a recipe, with its model, the photos it answered and when it ran.*

## Find your runs

**AI Studio ▸ Runs** lists every run you have made, one row each. The columns are **Recipe**, **Run**, **Ran On**, **Photos**, **Left to Answer**, **AI Album**, **Comparison**, **Started** and the run's state.

To narrow the list, use the **Recipe** pop-up menu or **Search Runs**. Right-click a run for **Show Report**, **Show Recipe**, **Export Results…**, **Rename Run…** and **Delete Run…**. When photos were skipped or failed, **Retry Skipped and Failed** is there too. Deleting a run removes its results from Protos and keeps the answers you gave. To review a run's answers, see [Review a run's answers](recipe-display.md#review-a-runs-answers).

## Read a run's report

To open a run's report, double-click the run in **AI Studio ▸ Runs**, or right-click it and choose **Show Report**. A report shows how many photos a run answered, how sure it was, and which photos to check first. It has sections for the run's settings, its **Scores**, **Classes** or **Descriptions**, **Confidence**, **Least Sure** photos and **Your Review**. Buttons in the header include **Show Album**, **Copy Prompt** and **Review Least Sure First**. A report for a run that is still going says "Running · figures so far".

*Picture: A recipe run's report in AI Studio: when it ran, how many photos it answered and how fast, the scale it scores on, and the histogram of its scores.*

## <a id="read-or-change-a-runs-settings"></a>Read a run's settings

A run asks what its recipe asks; the Run dialog sets only the run's own choices, such as the model, the photos and its name.

To read what a finished run used:

1. Open the run's AI Album in the Library and start its review.
2. Choose **Run ▸ Show Run Settings**, or the same item in the review bar's **More** menu. The **Run Settings** sheet names the model and the run, then lists each setting with its value, such as **Model** and **Prompt**. The prompt reads "From Settings" or "Edited as Text".
3. Click **Done**.

**Show Run Settings** works only in an AI Album review, and is dimmed elsewhere.

## <a id="compare"></a>Compare runs on the same photos

A comparison puts two or more runs of one kind (Score, Classify or Describe) side by side, for example the same recipe on two models. Use it to decide whether a faster model is good enough. The **Comparison Report** shows how well the runs agree, how often each one is right by your answers, and how long each took.

To make a comparison:

1. Choose **Run ▸ Run…** on a recipe.
2. Click **Add Comparison Run**. The dialog gets one tab for each run.
3. Give the new run another model, then click **Run**.

You can also right-click a run in **AI Studio ▸ Runs** and choose **New Comparison With** or **Add to Comparison**. **Remove from Comparison** takes one run out, and **Ungroup Comparison 1** (with the comparison's number) ends the comparison.

To open the report, right-click a run whose **Comparison** column reads "Comparison 1" and choose **Show Comparison Report**. While a comparison is open in the Library, **Run ▸ Show Comparison Report** opens it too. The report has these parts, top to bottom:

- The header has **Swap**, which exchanges the left and right columns, and **Compare**, which opens the two runs side by side in the Library so you can answer them.
- **Your Evaluation** gives each run a percentage: the share of your answers that approved it, with "N of M right" under it. A run you have not answered shows a dash and "No answers yet". For Score and Classify, your answer on one run counts for every run that gave the same answer.
- **Overview** gives each run's speed in photos a second, the time per photo, the total, the photos answered, and how long the whole library would take at that pace. Time paused is not counted.
- **Agreement** compares the two runs photo by photo. A bar shows how many photos fall in each level: **Agree**, **Partly**, **Disagree** and **Only in One Run**, the last for a photo only one run answered.
- For Score and Classify, a grid headed "Left down, right across" counts the photos for each pair of answers. The outlined diagonal is where the runs agree. A Describe comparison shows two histograms instead, **Text likeness** and **Tags likeness**.
- **Most Different** shows up to 16 photos where the two runs are furthest apart. To open one in the Library, click it.
- Under those, each run's own report sits in a column, with a pop-up menu above it to choose the run. The two columns never show the same run.

What counts as agreeing depends on the kind. Two Classify runs agree when both give the same class. Two Score runs agree on the same step, partly agree when they are one step apart on a 0 to 9 scale (the gap grows on finer scales), and disagree beyond that. For Describe, Protos reads the likeness of the two texts and the share of tags they have in common, each as a level.
